# task-api-kubernetes

Kubernetes manifests that run the task API on a local [kind](https://kind.sigs.k8s.io/) cluster.

## Why this project

This is the third step of my DevOps learning path:

1. [`task-api-cicd`](https://github.com/Atemkeng23/task-api-cicd): a FastAPI app with tests and a CI pipeline.
2. [`task-api-docker`](https://github.com/Atemkeng23/task-api-docker): the same app as a scanned Docker image, published to GitHub Container Registry.
3. `task-api-kubernetes` (this repository): running that image on Kubernetes.

No application code lives here. The cluster pulls the image `ghcr.io/atemkeng23/task-api` built by project 2, and this repository only describes how to run it.

## Status

| Item | State |
|---|---|
| Namespace, Deployment (2 replicas) and Service | Done |
| Resource requests and limits | Done |
| Liveness and readiness probes | Done |
| Hardened security context | Done |
| Pinned image tag instead of `latest` | To do |
| ConfigMap, Ingress, autoscaling | Planned |

## Prerequisites

- Docker Desktop
- [kind](https://kind.sigs.k8s.io/) and `kubectl`

## Quick start

```powershell
kind create cluster --name devops
kubectl apply -f k8s/
kubectl rollout status deployment/task-api -n task-api
kubectl get pods -n task-api
```

Then forward a local port to the Service, and keep that terminal open:

```powershell
kubectl port-forward -n task-api svc/task-api 8080:80
```

In a second terminal:

```powershell
curl.exe http://localhost:8080/health
```

The answer should be `{"status":"ok"}`, and the Swagger UI is at `http://localhost:8080/docs`.

To remove everything, run `kubectl delete -f k8s/`, or `kind delete cluster --name devops` to drop the whole cluster.

## Manifests

| File | What it creates |
|---|---|
| `k8s/00-namespace.yaml` | The `task-api` namespace |
| `k8s/deployment.yaml` | The API Deployment with 2 replicas |
| `k8s/service.yaml` | A ClusterIP Service on port 80, forwarding to port 8000 of the pods |

`kubectl apply -f k8s/` reads the files in alphabetical order. The `00-` prefix makes sure the namespace exists before anything is created inside it. Without it, the Deployment fails on a fresh cluster.

## Deployment details

| Setting | Value | Why |
|---|---|---|
| Replicas | 2 | If one pod dies, the other keeps serving while Kubernetes replaces it |
| Requests | 100m CPU, 128Mi memory | What the scheduler reserves for each pod |
| Limits | 500m CPU, 256Mi memory | A pod can't starve its neighbours on the node |
| Readiness probe | `GET /health` every 5 s | A pod only receives traffic once it answers |
| Liveness probe | `GET /health` every 3 s, after 10 s | A pod that stops answering gets restarted |

## Security

The pod runs with a restrictive security context:

- `runAsNonRoot` and `runAsUser: 10001`, the `appuser` created in the Dockerfile.
- `allowPrivilegeEscalation: false`, so the process can't gain more rights than it starts with.
- `readOnlyRootFilesystem: true`. The API doesn't need to write to disk, so nobody can.
- Every Linux capability is dropped.
- The `RuntimeDefault` seccomp profile limits the system calls the container can make.

Two quick checks confirm it on the running pods:

```powershell
kubectl exec -n task-api deploy/task-api -- id
# uid=10001(appuser) gid=10001(appuser) groups=10001(appuser)

kubectl exec -n task-api deploy/task-api -- sh -c "touch /app/test"
# touch: cannot touch '/app/test': Read-only file system
```

## Things to try

- **Self-healing.** Delete a pod with `kubectl delete pod <pod-name> -n task-api`. A new one appears within seconds, because the Deployment always wants 2 replicas.
- **Rolling update.** Change something in the pod template, apply it again, and follow `kubectl rollout status`. The new pods replace the old ones without downtime.

## Repository structure

```text
.
├── k8s/
│   ├── 00-namespace.yaml
│   ├── deployment.yaml
│   └── service.yaml
├── .gitignore
└── README.md
```

## What I learned

- How a Deployment, its ReplicaSet and its pods relate to each other.
- The difference between a Service `port` and a `targetPort`.
- Why a pod needs resource requests and limits.
- The difference between a readiness probe and a liveness probe.
- How to lock a container down with a security context, and how to check that it works.
- Why YAML indentation matters: one wrong level silently moved the probes and resources out of the container.
