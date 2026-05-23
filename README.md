# App of Apps — Argo CD Demo

A working demonstration of the **App of Apps** pattern with Argo CD.  
One parent `Application` watches a folder of child `Application` manifests and bootstraps an entire stack — frontend, backend, and database — from a single `kubectl apply`.

---

## Prerequisites

You need a running Kubernetes cluster and `kubectl` configured to point at it. Choose one:

### Local — Minikube

```bash
# Install minikube (macOS)
brew install minikube

# Start a local cluster
minikube start

# Verify kubectl is pointing at it
kubectl get nodes
```

> Minikube is the easiest way to try this locally. It runs a single-node Kubernetes cluster on your machine inside a VM or container.

### Cloud — managed Kubernetes

Any managed cluster works. Examples:

| Provider | Create cluster |
|---|---|
| **AWS EKS** | `eksctl create cluster --name demo --region eu-west-1` |
| **Azure AKS** | `az aks create -g myResourceGroup -n demo --node-count 1` |
| **GCP GKE** | `gcloud container clusters create demo --zone europe-west1-b` |

After creation, configure `kubectl`:

```bash
# EKS
aws eks update-kubeconfig --name demo --region eu-west-1

# AKS
az aks get-credentials --resource-group myResourceGroup --name demo

# GKE
gcloud container clusters get-credentials demo --zone europe-west1-b
```

---

## Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for all pods to be ready:

```bash
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=120s
```

Get the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d && echo
```

Access the Argo CD UI (optional but useful to watch the sync happen):

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Open https://localhost:8080  —  user: admin, password: from above
```

---

## Bootstrap

Apply the parent Application once:

```bash
kubectl apply -f app-of-apps-parent.yaml
```

That's it. Argo CD will:
1. Detect the `apps/` folder in this repo
2. Create the `front`, `back`, and `database` child Applications
3. Each child app will then sync its own manifests folder and create its namespace automatically

Watch the sync in the UI, or via CLI:

```bash
kubectl get applications -n argocd
```

---

## How this repo is structured — and why

Understanding the structure is the whole point of this repo.

```
├── app-of-apps-parent.yaml      # The entry point — apply this once
├── apps/
│   ├── front-app.yaml           # Argo CD Application → points to manifests/front/
│   ├── back-app.yaml            # Argo CD Application → points to manifests/back/
│   └── database-app.yaml        # Argo CD Application → points to manifests/database/
└── manifests/
    ├── front/
    │   └── nginx.yaml           # Kubernetes Deployment + Service for the frontend
    ├── back/
    │   └── dummy-backend.yaml   # Kubernetes Deployment + Service for the backend
    └── database/
        ├── postgres-secret.yaml # Credentials Secret
        └── postgres.yaml        # Kubernetes Deployment + Service for the database
```

### Layer 1 — The parent Application (`app-of-apps-parent.yaml`)

This is the only manifest you ever apply manually. It tells Argo CD:

> "Watch the `apps/` folder of this Git repo. Whatever `Application` manifests you find there — create them."

```yaml
spec:
  source:
    repoURL: https://github.com/diomidispt/app-of-apps-demo.git
    path: apps        # <-- Argo CD watches this folder
  destination:
    namespace: argocd # <-- child Application objects live here
```

From this point on, Git is the source of truth. You never manually register apps in Argo CD again.

### Layer 2 — The child Applications (`apps/`)

Each file in `apps/` is an Argo CD `Application` manifest — not a Kubernetes workload, but a description of *where to find* a workload.

For example, `front-app.yaml` says:

> "Go to `manifests/front/` in this repo and apply whatever you find there, into the `front` namespace."

```yaml
spec:
  source:
    path: manifests/front   # <-- where the actual Kubernetes manifests live
  destination:
    namespace: front        # <-- which namespace to deploy into
  syncPolicy:
    automated:
      prune: true           # delete resources removed from Git
      selfHeal: true        # revert manual changes in the cluster
    syncOptions:
      - CreateNamespace=true  # create the namespace if it doesn't exist
```

Adding a new service to the stack is as simple as dropping a new `Application` YAML into `apps/` and pushing to Git. Argo CD picks it up automatically — no `kubectl apply` needed.

### Layer 3 — The Kubernetes manifests (`manifests/`)

These are plain Kubernetes manifests — `Deployment`, `Service`, `Secret`. Each subfolder maps to one child Application and one namespace.

Each workload includes:
- **Pinned image tags** — no `latest`, so deployments are reproducible
- **Resource requests and limits** — the scheduler knows what to reserve; the node knows when to evict
- **Liveness and readiness probes** — Kubernetes knows when a pod is healthy and when to send it traffic
- **Credentials via Secret** — no plaintext values in Deployment manifests

### The sync flow end to end

```
Git push
   └── Argo CD detects change
         ├── parent app re-syncs apps/
         │     └── creates/updates child Application objects
         └── each child app re-syncs its manifests/ subfolder
               └── applies Deployments, Services, Secrets to the cluster
```

Every change goes through Git. The cluster converges to whatever is in the repo.

---

## Secrets

Credentials are stored in a Kubernetes `Secret` (`manifests/database/postgres-secret.yaml`). The values in this repo are base64-encoded placeholders safe for a local demo cluster.

For a real environment, **do not commit real credentials** — use one of:

- **[Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets)** — encrypt the Secret with a cluster-side key so it is safe to commit to Git
- **[External Secrets Operator](https://external-secrets.io/)** — pull secrets at runtime from AWS Secrets Manager, Azure Key Vault, GCP Secret Manager, HashiCorp Vault, etc.

---

## Note

This repo demonstrates one way to implement the App of Apps pattern. In practice, there are many valid approaches:

- Separating the parent app repo from the manifests repo
- Using Helm or Kustomize instead of plain YAML
- Organising by environment (`apps/staging/`, `apps/production/`) instead of by service
- Using ApplicationSets to generate child Applications dynamically from a template

The pattern itself — a parent Application that manages child Applications — stays the same. The structure around it should fit your team and your workflow.
