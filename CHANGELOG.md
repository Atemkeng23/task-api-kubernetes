# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.0.0] - 2026-11-28

### Added
- Plain Kubernetes manifests: namespace, deployment, service.
- Liveness and readiness probes on `/health`.
- Resource requests and limits.
- Security context: non-root user, read-only root filesystem, dropped capabilities, `RuntimeDefault` seccomp profile.
- Helm chart, with the image pinned to a commit tag instead of `latest`.
- Horizontal Pod Autoscaler (2 to 5 replicas at 50% CPU), backed by metrics-server.
- GitHub Actions CI: chart lint, install and smoke test on a kind cluster.
- Project README, changelog and MIT license.
