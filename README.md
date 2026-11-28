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
| Helm chart | Done |
| Pinned image tag instead of `latest` | Done in the Helm chart |
| CPU-based autoscaling (HPA) with metrics-server | Done |
| ConfigMap, Ingress | Planned |

## Prerequisites

- Docker Desktop
- [kind](https://kind.sigs.k8s.io/) and `kubectl`
- [Helm](https://helm.sh/) for the chart and metrics-server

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

## Install with Helm

The chart in `charts/task-api` deploys the same workload, with the values in one place and an autoscaler on top.

Autoscaling needs metrics-server. Install it once per cluster, at a fixed chart version rather than whatever is latest:

```powershell
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm repo update
helm install metrics-server metrics-server/metrics-server -n kube-system --version 3.14.0 --set "args[0]=--kubelet-insecure-tls"
kubectl top nodes
```

kind's kubelets use self-signed certificates, so `--kubelet-insecure-tls` is needed on a local cluster. Never use it in production.

Then install the chart. Use either the chart or `k8s/`, not both: they create resources with the same names.

```powershell
helm install task-api charts/task-api -n task-api --create-namespace
kubectl get pods,hpa -n task-api
```

After a change to the chart, run `helm upgrade task-api charts/task-api -n task-api`. To remove it, run `helm uninstall task-api -n task-api`.

| Value | Default | Meaning |
|---|---|---|
| `image.tag` | `b797a29` | Image built from a known commit of project 2, not `latest` |
| `replicaCount` | `2` | Used only when autoscaling is off |
| `autoscaling.enabled` | `true` | Creates a HorizontalPodAutoscaler |
| `autoscaling.minReplicas` / `maxReplicas` | `2` / `5` | Range the autoscaler works in |
| `autoscaling.targetCPUUtilizationPercentage` | `50` | Average CPU, as a share of the 100m request |

When autoscaling is on, the Deployment has no `replicas` field. Otherwise every `helm upgrade` would reset the pod count to 2 and undo the autoscaler's work.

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
├── charts/
│   └── task-api/
│       ├── templates/
│       │   ├── deployment.yaml
│       │   ├── hpa.yaml
│       │   └── service.yaml
│       ├── Chart.yaml
│       └── values.yaml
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
- How a Helm chart turns fixed manifests into templates driven by `values.yaml`, and why templates must live in `templates/`.
- How a HorizontalPodAutoscaler relies on metrics-server and on the pods' CPU requests.
- Why I pin versions, both the image tag and the metrics-server chart, instead of trusting `latest`.
