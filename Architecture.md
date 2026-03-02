# Architecture

## Overview

Bretter Labs provisions per-user virtual labs as Kubernetes workloads and exposes browser consoles for interactive access.

Primary stack:

- frontend: React (Vite)
- backend: FastAPI + SQLModel + Alembic migrations
- runtime: VM runner pods (QEMU + SPICE/websockify)
- platform: Kubernetes services, PVCs, jobs, policies

## Components

### Frontend (`frontend-vite`)

- user dashboard (launch, status, connect, lifecycle actions)
- admin pages (images, templates, runtime/storage settings, resources, alerts/errors, appearance)
- polls backend APIs for live state

### Backend (`backend/src`)

- auth/token issuance and role checks
- admin APIs for users/templates/images/settings
- user APIs for VM lifecycle operations
- Kubernetes orchestration via Python client
- background reaper + warm-pool maintenance loops

### VM runner (`runner`)

- runs guest VM via QEMU
- exposes SPICE over websocket/http(s) path
- receives runtime args (disk path, machine type, firmware mode, cpu model, networking)

### Kubernetes resources

- deployments/services for backend/frontend/postgres
- dynamic VM pod + service per instance
- dynamic networkpolicy for isolation modes
- PVC clone workflows for per-instance lab disks

## Data and state model

Core entities:

- `User`
- `Image`
- `Template`
- `Instance`
- `Config`

Persistence:

- Postgres in cluster (primary)
- Alembic migrations run on backend startup

## VM lifecycle flow

1. user requests start for a template
2. backend validates limits and template/image readiness
3. backend reserves warm-pool PVC when available
4. backend creates runner pod + console service
5. backend persists instance record
6. frontend polls status and surfaces stage (Pending/Building/Starting/Running)

Stop/delete path:

- stop requests graceful VM termination
- delete requests pod/service/PVC cleanup and record removal

## Image pipeline flow

1. admin initiates upload
2. upload data lands through CDI/DataVolume path when available
3. backend finalization/import jobs validate/normalize and promote image
4. source PVC is tracked for clone-based launch

## Scheduling and placement

Placement controls include:

- optional node selector pinning
- anti-affinity/topology spread for runner/backend/frontend
- tolerations for control-plane and disk-pressure scenarios

## Networking model

- default VM backend: `tap-nat`
- network policy modes configurable per template/runtime
- per-VM console service generated for browser connectivity

## Observability model

- admin resources page for runtime headroom and pressure indicators
- alerts ingestion from Alertmanager API
- capped rolling backend error log surfaced in admin page

## Related pages

- [VM Lifecycle and Status](VM-Lifecycle-and-Status)
- [Storage and Image Pipeline](Storage-and-Image-Pipeline)
- [Monitoring and Alerts](Monitoring-and-Alerts)
- [API Reference](API-Reference)
- [Screenshots and Diagrams](Screenshots-and-Diagrams)
