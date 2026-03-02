# Deployment

This page describes what Bretter Labs deploys into Kubernetes and how components are wired.

## Deployment model

Primary path:

- `scripts/setup.sh` renders and applies `deploy/app.yaml`

The rendered manifest is environment-aware (namespace, node host, image tags, TLS secret, storage paths).

## Core workloads

### Backend (`bretter-backend`)

- FastAPI API service
- typically deployed with `replicas: 2`
- startup/readiness/liveness probes enabled
- anti-affinity + topology spread enabled for node-level resilience
- ServiceAccount + RBAC for pod/service/PVC/job/networkpolicy operations

### Frontend (`bretter-frontend`)

- React static app served by NGINX
- typically deployed with `replicas: 2`
- startup/readiness/liveness probes enabled
- anti-affinity + topology spread enabled

### Postgres (`bretter-postgres`)

- in-cluster control-plane database
- single replica, pinned to `CONTROL_NODE`
- hostPath-backed persistence (via `POSTGRES_DATA_HOSTPATH`)

### VM runner pods

- created dynamically per lab instance by backend
- run QEMU + SPICE/websockify using runner image
- scheduled based on selector/toleration/runtime settings

## Services and ports

Default NodePorts:

- frontend: `30073` (TLS endpoint)
- backend: `30080` (TLS endpoint)

Backend also creates per-VM NodePort services for console connectivity.

## Storage model

### Golden image storage

- image repository PVC: `golden-images`
- can be hostPath-backed or external class-backed depending on setup options

### VM disks

- clone-based per-instance PVC workflow when VM clone StorageClass is configured
- warm-pool preclone path can pre-stage clone PVCs for faster startup

### Database

- Postgres is source of truth for app state

## Security and access

- backend uses namespace-scoped ServiceAccount + ClusterRole/Binding
- image pulling uses `ghcr-creds` pull secret when needed
- TLS secret mounted into backend/frontend/runner paths when enabled

## HA posture

- backend/frontend: multi-replica + PDB + anti-affinity/topology spread
- Postgres: single replica by default (not HA database setup)

## Rollout commands

```bash
kubectl -n labs rollout status deploy/bretter-backend
kubectl -n labs rollout status deploy/bretter-frontend
kubectl -n labs get pods -o wide
```

## Upgrade path

Preferred upgrade path:

1. Build/push new images.
2. Re-run `scripts/setup.sh` with pinned image tags.
3. Validate health and start-lab path.

For advanced rollout patterns, see [Operations Runbook](Operations-Runbook) and [Upgrade and Rollback](Upgrade-and-Rollback).
