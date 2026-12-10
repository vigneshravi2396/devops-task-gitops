# Local Kubernetes GitOps Deployment Using Helm and ArgoCD

## 1. Overview

This project demonstrates GitOps-based application deployment using ArgoCD on a local Minikube Kubernetes cluster.

The application is deployed into two separate environments:

- Stage
- Production

Both environments run on the same Kubernetes cluster using separate Kubernetes namespaces.

Helm is used to manage Kubernetes manifests, and ArgoCD continuously monitors the GitOps repository to synchronize application configurations with the cluster.

## 2. Architecture

The architecture consists of:

- GitHub – Source control for application and GitOps repositories.
- Docker Hub – Stores application Docker images.
- Minikube – Local Kubernetes cluster.
- ArgoCD – GitOps continuous delivery tool.
- Helm – Kubernetes application packaging and configuration management.

## 3. Technologies Used

- Docker
- Kubernetes
- Minikube
- Helm
- ArgoCD
- GitHub
- Docker Hub
- GitHub Actions

## 4. Architecture Overview

The setup contains three Kubernetes namespaces:

| Namespace | Purpose |
|---|---|
| argocd | ArgoCD installation and application management |
| stage | Stage application deployment |
| prod | Production application deployment |

Two separate ArgoCD Applications are configured:

- `stage-app`
- `prod-app`

Both applications monitor the GitOps repository's `main` branch.

Each application uses its respective Helm values file to maintain environment-specific configurations.

## 5. Repository Structure

```text
devops-task-gitops/
├── README.md
├── Chart.yaml
├── values.yaml
│
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── serviceaccount.yaml
│
├── environments/
│   ├── stage/
│   │   └── values.yaml
│   └── prod/
│       └── values.yaml
│
└── argocd/
    ├── stage-app.yaml
    └── prod-app.yaml
```

## 6. Prerequisites

Install the following tools:

- Docker
- kubectl
- Minikube
- Helm
- Git

## 7. Setup and Deployment

### Start Minikube

```bash
minikube start --driver=docker
```

### Verify the cluster

```bash
kubectl get nodes
minikube status
```

### Create namespaces

```bash
kubectl create namespace argocd
kubectl create namespace stage
kubectl create namespace prod
```

### Install ArgoCD

```bash
kubectl apply -n argocd \
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for ArgoCD pods:

```bash
kubectl get pods -n argocd
```

### Apply ArgoCD Applications

```bash
kubectl apply -f argocd/stage-app.yaml
kubectl apply -f argocd/prod-app.yaml
```

ArgoCD monitors the GitOps repository and synchronizes the Helm chart with the Kubernetes cluster.

## 8. Verify Deployment

Check cluster status:

```bash
minikube status
kubectl get nodes
```

Check namespaces:

```bash
kubectl get namespaces
```

Check ArgoCD applications:

```bash
kubectl get applications -n argocd
```

Check Stage pods:

```bash
kubectl get pods -n stage
```

Check Production pods:

```bash
kubectl get pods -n prod
```

Check services:

```bash
kubectl get svc -n stage
kubectl get svc -n prod
```

## 9. Environment Configuration

| Configuration | Stage | Production |
|---|---|---|
| Namespace | stage | prod |
| Replicas | 2 | 3 |
| Service Type | LoadBalancer | LoadBalancer |
| Service Port | 5005 | 5000 |
| Container Port | 5000 | 5000 |
| Helm Values | environments/stage/values.yaml | environments/prod/values.yaml |

Both environments use the same Helm chart with different values files.

## 10. GitOps Workflow

1. Developer makes changes to the application or deployment configuration.
2. Application Docker image is built and pushed to Docker Hub.
3. The GitOps repository's environment-specific image tag is updated.
4. Changes are pushed to the GitOps repository's `main` branch.
5. ArgoCD detects the Git repository changes.
6. ArgoCD synchronizes the Helm configuration with Kubernetes.
7. The updated application runs in the respective namespace.

## 11. Stage and Production Deployment

### Stage Deployment

- Stage ArgoCD Application monitors `main`.
- Uses `environments/stage/values.yaml`.
- Deploys two application replicas in the `stage` namespace.
- Uses port 5005 for the Kubernetes Service.

### Production Deployment

- Production ArgoCD Application monitors `main`.
- Uses `environments/prod/values.yaml`.
- Deploys three application replicas in the `prod` namespace.
- Uses port 5000 for the Kubernetes Service.

## 12. ArgoCD Sync Policy

Both ArgoCD Applications are configured with automated synchronization.

Configured policies:

- Automated Sync: Enabled
- Self-Heal: Enabled
- Prune: Enabled

### Self-Heal

If the live Kubernetes resources are manually modified, ArgoCD can reconcile them with the desired Git configuration.

### Prune

Resources removed from the Git-managed configuration can be removed from the cluster during synchronization.

## 13. Helm

Helm is used to package and manage Kubernetes resources.

The Helm chart contains:

- Chart.yaml – Chart metadata.
- values.yaml – Default configuration.
- templates/ – Kubernetes resource templates.
- environments/stage/values.yaml – Stage configuration.
- environments/prod/values.yaml – Production configuration.

The same Helm chart is reused for both environments with separate values files.

## 14. Production Improvements

Possible improvements for a real production environment:

1. Configure resource requests and limits.
2. Add appropriate startup, readiness and liveness probes.
3. Configure Horizontal Pod Autoscaler.
4. Integrate centralized monitoring and alerting.
5. Use secure external secrets management.
6. Configure backups and disaster recovery.
7. Implement Kubernetes network policies.

## 15. Scope and Limitations

This project uses Minikube for local Kubernetes deployment.

It demonstrates environment separation, Helm-based configuration management, and GitOps continuous delivery using ArgoCD.

It is a local demonstration and not a production-grade managed Kubernetes infrastructure.

## 16. Related Repository

**GitOps Repository:** https://github.com/vigneshravi2396/devops-task-gitops

**Application Repository:** https://github.com/vigneshravi2396/python-app.git

