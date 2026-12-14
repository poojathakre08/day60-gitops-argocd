# DevOps Winter Arc - Day 60: GitOps with ArgoCD, Kustomize & Helm

Declarative Kubernetes GitOps workflow built with **ArgoCD**, **Kustomize**, and **Helm**. Instead of applying manifests imperatively with `kubectl apply`, Git serves as the single source of truth—ArgoCD continuously monitors the repository, reconciles environment-specific Kustomize overlays (`dev` and `prod`), and automatically self-heals manual configuration drift back to the desired state.

---

## Architecture Overview

![Terraform CI/CD Architecture](screenshots/architecture-diagram.png)

```mermaid
flowchart LR
    Dev[Developer / WSL] -->|git push| GitHub[(GitHub Repo<br/>day60-gitops-argocd)]
    
    subgraph Git_Structure [Repository Structure]
        Base[base/<br/>Deployment & Service] --> KustDev[overlays/dev<br/>prefix: dev- | replicas: 1]
        Base --> KustProd[overlays/prod<br/>prefix: prod- | replicas: 3]
        AppCR[argocd/application-dev.yaml]
    end
    
    GitHub --- Git_Structure

    subgraph K8s_Cluster [Local Kubernetes Cluster - Docker Desktop / WSL]
        subgraph ArgoCD_NS [Namespace: argocd]
            Controller[ArgoCD Application Controller]
            RepoServer[ArgoCD Repo Server]
        end

        subgraph Dev_NS [Namespace: dev]
            Deploy[Deployment: dev-web-app<br/>nginx:1.27-alpine | 1 replica]
            Svc[Service: dev-web-app]
        end

        RepoServer -->|1. Poll & Render Kustomize| GitHub
        Controller -->|2. Compare Desired vs Live| RepoServer
        Controller -->|3. Sync & Self-Heal Drift| Deploy
        Controller -->|3. Sync| Svc
    end
```

### How the GitOps Pipeline Works
1. **Declarative Source of Truth (Git):** Kubernetes base manifests (`base/`), environment overlays (`overlays/dev` and `overlays/prod`), and the ArgoCD `Application` manifest (`argocd/application-dev.yaml`) are version-controlled in GitHub (`main` branch).
2. **Environment Customization (Kustomize):** Kustomize composes environment-specific deployments from shared base resources using `namePrefix` (`dev-` vs. `prod-`) and strategic replica patches (`1` replica in `dev`, `3` replicas in `prod`) without duplicating YAML.
3. **Continuous Reconciliation Loop (ArgoCD):** The ArgoCD application controller running inside the `argocd` namespace polls `https://github.com/poojathakre00/day60-gitops-argocd.git`, renders `overlays/dev`, compares desired state against live cluster resources in the `dev` namespace, and syncs automatically (`CreateNamespace=true`, `prune: true`).
4. **Automated Drift Self-Healing:** When an imperative change occurs in the cluster (such as scaling `dev-web-app` manually to `4` replicas), ArgoCD detects `OutOfSync` drift and reverts the deployment back to `1` replica (`selfHeal: true`).

---

## Repository Structure

```text
day60-gitops-argocd/
├── argocd/
│   └── application-dev.yaml        # ArgoCD Application CR targeting overlays/dev on main
├── base/
│   ├── deployment.yaml             # Base Nginx deployment (nginx:1.27-alpine)
│   ├── service.yaml                # Base ClusterIP service on port 80
│   └── kustomization.yaml          # Base Kustomize resource list
├── overlays/
│   ├── dev/
│   │   ├── kustomization.yaml      # Dev overlay (namePrefix: dev-, replica patch)
│   │   └── replica-patch.yaml      # Sets dev replica count to 1
│   └── prod/
│       ├── kustomization.yaml      # Prod overlay (namePrefix: prod-, replica patch)
│       └── replica-patch.yaml      # Sets prod replica count to 3
├── screenshots/
│   ├── 01-argocd-synced.png        # ArgoCD Application web-app-dev Synced & Healthy
│   └── 02-drift-self-heal.png      # Watch output showing 4/4 -> 1/1 self-healing
├── .gitignore                      # Excludes .dist/, demo-chart/, secrets & local artifacts
└── README.md                       # Project documentation, runbook & interview notes
```

---

## Key Manifest Configurations

### ArgoCD Application (`argocd/application-dev.yaml`)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web-app-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: [https://github.com/poojathakre00/day60-gitops-argocd.git](https://github.com/poojathakre00/day60-gitops-argocd.git)
    targetRevision: main
    path: overlays/dev
  destination:
    server: [https://kubernetes.default.svc](https://kubernetes.default.svc)
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### Dev Overlay (`overlays/dev/kustomization.yaml` & `replica-patch.yaml`)

```yaml
# overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namePrefix: dev-
resources:
  - ../../base
patches:
  - path: replica-patch.yaml
```

```yaml
# overlays/dev/replica-patch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 1
```

---

## Step-by-Step Implementation Runbook

### Step 1: Initialize Repository & `.gitignore`
Set up the GitOps directory layout (`base/`, `overlays/dev/`, `overlays/prod/`, `argocd/`) and exclude temporary build/chart artifacts and sensitive files via `.gitignore`:

```bash
mkdir -p argocd base overlays/dev overlays/prod screenshots
git init -b main
```

Key `.gitignore` exclusions:

```gitignore
.dist/
demo-chart/
*.tgz
.env
*.pem
*.key
kubeconfig*
```

### Step 2: Validate Kustomize Overlays Locally
Verify that Kustomize renders environment-specific YAML cleanly from `base/` before pushing to GitHub:

```bash
kubectl kustomize overlays/dev
kubectl kustomize overlays/prod
```

* `overlays/dev` renders `Deployment/dev-web-app` and `Service/dev-web-app` with `replicas: 1`.
* `overlays/prod` renders `Deployment/prod-web-app` and `Service/prod-web-app` with `replicas: 3`.

### Step 3: Validate Helm Chart Structure & Templating
Scaffolded a sample Helm chart outside tracked manifests (`demo-chart/` excluded via `.gitignore`) to verify linting and value overrides:

```bash
helm create demo-chart
helm lint demo-chart
helm template demo-release ./demo-chart --set replicaCount=2
```

### Step 4: Install ArgoCD & Apply `application-dev.yaml`
On a local Kubernetes cluster in WSL (Docker Desktop / `kind`):

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=240s

kubectl apply -f argocd/application-dev.yaml
kubectl describe application web-app-dev -n argocd
kubectl get all -n dev
```

* ArgoCD automatically created the `dev` namespace (`CreateNamespace=true`) and synced `Service/dev-web-app` and `Deployment/dev-web-app` (`nginx:1.27-alpine`) into a `Synced` and `Healthy` state.

### Step 5: Test Configuration Drift & Self-Healing
1. Introduced manual drift in the cluster outside of Git by scaling `dev-web-app` to `4` replicas:
   ```bash
   kubectl scale deployment dev-web-app -n dev --replicas=4
   ```
2. Monitored the deployment in real time:
   ```bash
   kubectl get deployment dev-web-app -n dev -w
   ```
3. Observed `dev-web-app` scale up to `4/4` ready pods, get flagged as `OutOfSync` by ArgoCD against `overlays/dev` (`replicas: 1`), and automatically reconcile back to `1/1` within seconds (`selfHeal: true`).

---

## Execution Screenshots

1. **ArgoCD Application Synced & Healthy (`web-app-dev`)**
   ![ArgoCD Application Synced](screenshots/01-argocd-synced.png)

2. **Live Drift Detection & Automatic Self-Healing (`4/4` → `1/1`)**
   ![Drift Self-Healing Watch Output](screenshots/02-drift-self-heal.png)

---

## GitOps Anatomy & Key Concepts

### Why Pull-Based GitOps Over Push-Based `kubectl apply`
* **Single Source of Truth:** Every desired cluster state change goes through a Git commit and Pull Request, creating a full audit trail (`who`, `what`, `when`, and `git revert` rollback capability).
* **Zero CI Cluster Write Exposure:** Instead of external CI runners holding cluster-admin kubeconfigs to push changes, ArgoCD pulls desired state from inside the cluster.
* **Continuous Drift Prevention:** Traditional CI pipelines only run when triggered; ArgoCD continuously compares live cluster state against Git and automatically corrects unauthorized or accidental manual edits.

### Sync Policy Options Explained
* **`automated`:** Triggers synchronization automatically whenever a new commit is detected on `targetRevision: main`.
* **`prune: true`:** Deletes resources from the cluster if their manifests are removed from Git, preventing orphaned workloads.
* **`selfHeal: true`:** Reverts manual out-of-band `kubectl edit` or `kubectl scale` changes so live cluster state never diverges from Git.
* **`CreateNamespace=true`:** Ensures the target namespace (`dev`) is created automatically if it does not already exist.

---

## Interview Preparation Notes

* **What is GitOps?** An operational framework that applies DevOps best practices (version control, code review, CI/CD) to infrastructure and application delivery, using Git as the declarative single source of truth and an automated reconciliation agent (like ArgoCD) to converge live cluster state with Git.
* **How does ArgoCD detect and fix drift?** ArgoCD's application controller continuously compares the target state rendered from Git (`overlays/dev`) against the live Kubernetes objects in the cluster. When a mismatch is detected (`OutOfSync`), `selfHeal: true` triggers an automated sync to reapply the Git state.
* **When do you use Kustomize vs. Helm?**
  * **Kustomize** is template-free and overlays patches onto valid base Kubernetes YAML—ideal for environment variations (`dev`, `staging`, `prod`) of internal applications.
  * **Helm** packages parameterized charts (`values.yaml` + Go templates) with release lifecycle management—ideal for distributing reusable applications and third-party software.
* **What happens if `prune: true` is disabled?** Deleting a resource file from Git removes it from ArgoCD's desired state, but ArgoCD leaves the existing resource running in the cluster instead of deleting it.
* **How do you promote changes from `dev` to `prod` in GitOps?** Update the image tag or configuration in `overlays/prod` via a Pull Request; once reviewed and merged to `main`, the `prod` ArgoCD Application reconciles the production namespace.

---

## Cost & Safety Summary

* **Zero Cloud Cost:** Validated locally using Docker Desktop / WSL Kubernetes, Kustomize CLI, Helm CLI, and open-source ArgoCD—no paid cloud clusters or load balancers provisioned.
* **Clean Resource Lifecycle:** ArgoCD `Application` resources and local test workloads are cleaned up via `kubectl delete -f argocd/application-dev.yaml` after verification.
* **Secret Hygiene:** Local build outputs, kubeconfigs, `.env` files, and private keys are excluded via `.gitignore` so plain-text credentials are never committed to Git.