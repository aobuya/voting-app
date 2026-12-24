# voting-app

The classic multi-service voting demo (vote, worker, Redis, Postgres, result) deployed to Kubernetes with plain manifests and an ArgoCD `Application`. A practice project for running a multi-tier app on a cluster with GitOps.

```mermaid
flowchart LR
  U[User] --> I[Ingress]
  I --> V[vote]
  I --> R[result]
  V --> Redis[(Redis)]
  W[worker] --> Redis
  W --> PG[(Postgres)]
  R --> PG
```

## What this demonstrates
- Five workloads plus an Ingress (`vote.local`, `result.local`) in a `practice` namespace.
- Stateful storage with a PersistentVolumeClaim for Postgres.
- GitOps through `argocd.yaml`.

## Layout
`k8s/` holds one manifest per component: `voting`, `result`, `worker`, `redis`, `postgres`, `ingress`.

## Run
```bash
kubectl create namespace practice
kubectl apply -f k8s/
# or with ArgoCD:
kubectl apply -f argocd.yaml
```
Add `vote.local` and `result.local` to `/etc/hosts`, pointing at your ingress controller (the manifests use Traefik).

> The Postgres credentials in `k8s/postgres.yaml` are demo values for a local lab. See [TODO.md](TODO.md).

Licensed under MIT.
