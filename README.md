# task-api-kubernetes

[![CI](https://github.com/Atemkeng23/task-api-kubernetes/actions/workflows/ci.yml/badge.svg)](https://github.com/Atemkeng23/task-api-kubernetes/actions/workflows/ci.yml)
![Kubernetes](https://img.shields.io/badge/kubernetes-kind-326CE5)
![Helm](https://img.shields.io/badge/helm-chart-0F1689)
![License](https://img.shields.io/badge/license-MIT-green)

This project deploys a small FastAPI service on a local kind cluster. It started as plain manifests and grew into a Helm chart with probes, resource limits, a hardened security context and autoscaling. A CI pipeline checks the chart on a throw-away cluster.

## Why this project

This is the third step of my DevOps learning path:

1. [`task-api-cicd`](https://github.com/Atemkeng23/task-api-cicd) automated the tests.
2. [`task-api-docker`](https://github.com/Atemkeng23/task-api-docker) packaged the API as a scanned Docker image.
3. `task-api-kubernetes` (this repository) runs that image the way it would run in production. The service heals itself, scales with load, and is described as code.

Everything runs locally and for free on kind, so I can break things and watch how Kubernetes reacts.

## Status

| Item | State |
|---|---|
| Plain manifests (namespace, deployment, service) | Done |
| Liveness and readiness probes | Done |
| Resource requests and limits | Done |
| Security context (non-root, read-only filesystem) | Done |
| Helm chart with a pinned image tag | Done |
| Horizontal Pod Autoscaler | Done |
| CI: lint, install and smoke test on a kind cluster | Done |
| Dependabot | To do |
| Deployment to a managed cloud cluster | Planned (later project) |

## Prerequisites

- Docker Desktop
- [kind](https://kind.sigs.k8s.io/), [kubectl](https://kubernetes.io/docs/tasks/tools/) and [Helm](https://helm.sh/)

## Quick start

```powershell
kind create cluster --name devops
helm install task-api charts/task-api -n task-api --create-namespace
kubectl get pods -n task-api
kubectl port-forward -n task-api svc/task-api 8080:80
```

In another terminal:

```powershell
Invoke-RestMethod http://127.0.0.1:8080/health
```

The answer is `status: ok`, and the Swagger UI is at `http://127.0.0.1:8080/docs`.

To clean up, run `helm uninstall task-api -n task-api`, then `kind delete cluster --name devops`.

The image is built by [task-api-docker](https://github.com/Atemkeng23/task-api-docker) and pulled from `ghcr.io/atemkeng23/task-api`. The chart pins it to a commit tag in `values.yaml` instead of `latest`.

Use either the chart or the plain manifests in `k8s/`, never both in the same cluster: they create resources with the same names.

## What is in the chart

| Choice | Why |
|---|---|
| 2 replicas minimum | The service survives the loss of a pod |
| Readiness probe on `/health` | A pod receives traffic only once it can answer |
| Liveness probe on `/health` | A stuck container gets restarted |
| Requests 100m CPU / 128Mi, limits 500m / 256Mi | Fair scheduling, and a ceiling against runaway usage |
| `runAsNonRoot`, `runAsUser: 10001` | Kubernetes enforces what the image already does |
| `readOnlyRootFilesystem`, no privilege escalation, all capabilities dropped | A compromised container can do very little |
| `seccompProfile: RuntimeDefault` | Dangerous system calls are filtered |
| HPA between 2 and 5 replicas at 50% CPU | The service adapts to load |
| Pinned image tag | Two deployments of the same chart run the same code |

When autoscaling is on, the Deployment has no `replicas` field. Otherwise every `helm upgrade` would reset the pod count and undo the autoscaler's work. Setting `autoscaling.enabled=false` falls back to a fixed `replicaCount`.

Two commands confirm the security context on the running pods:

```powershell
kubectl exec -n task-api deploy/task-api -- id
# uid=10001(appuser) gid=10001(appuser) groups=10001(appuser)

kubectl exec -n task-api deploy/task-api -- sh -c "touch /app/test"
# touch: cannot touch '/app/test': Read-only file system
```

## Autoscaling demo

The HPA needs metrics-server. I install it at a fixed chart version, not at whatever is latest. On kind it also needs `--kubelet-insecure-tls`, because the kubelets use self-signed certificates. Never use that flag on a real cluster.

```powershell
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm install metrics-server metrics-server/metrics-server -n kube-system --version 3.14.0 --set "args[0]=--kubelet-insecure-tls"
kubectl run load1 -n task-api --image=busybox:1.36 --restart=Never -- /bin/sh -c "while true; do wget -q -O- http://task-api/health; done"
kubectl get hpa -n task-api -w
```

In my test, two load pods pushed the CPU far above the 50% target. In about a minute the HPA grew the deployment from 2 to 4 pods, then to the maximum of 5. After I deleted the load pods (`kubectl delete pod load1 load2 -n task-api`), it waited through the default 5-minute stabilization window before it shrank back to 2.

## CI pipeline

`.github/workflows/ci.yml` runs on every pull request and on every push to `main`. It has read-only permissions and uses only GitHub's own `checkout` action.

1. `helm lint` and `helm template` check that the chart is valid.
2. A throw-away kind cluster is created on the runner.
3. The chart is installed with `--wait`, so the job fails if the probes never pass. Autoscaling is turned off there, because the runner has no metrics-server.
4. The rollout is checked, then `/health` is called through the Service.
5. On failure, the job prints the pods, their events and the logs.

## Repository structure

```text
.
├── k8s/                      # first version: plain manifests
│   ├── 00-namespace.yaml
│   ├── deployment.yaml
│   └── service.yaml
├── charts/
│   └── task-api/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           ├── service.yaml
│           └── hpa.yaml
├── .github/
│   └── workflows/ci.yml
├── .gitignore
├── CHANGELOG.md
├── LICENSE
└── README.md
```

The `k8s/` folder is how I started. The Helm chart is now the reference deployment. In `k8s/`, the `00-` prefix makes `kubectl apply -f k8s/` create the namespace before anything else.

## What I learned

- A Deployment keeps the declared number of pods alive. If one disappears, it creates a replacement.
- A readiness probe and a liveness probe do different jobs. A failing readiness probe blocks a rollout without taking the old version down.
- The files in the repository, not one-off commands, must be the source of truth. A manual change drifts away from them.
- An HPA computes replicas from CPU usage compared with the requests, and it scales down more slowly than it scales up.
- Helm keeps a history of releases, and `helm rollback` returns to an earlier revision.
- YAML indentation matters: one wrong level silently moved the probes and resources out of the container.

## License

Released under the MIT License, see [LICENSE](LICENSE).
