# Architecture

## Overview
Bretter Labs provisions per-user lab VMs as Kubernetes pods and exposes them through a browser-based SPICE console.

## Core components
- **Frontend (`frontend-vite`)**: React UI for login, admin, and user workflows. Loads appearance/SSO settings, starts labs, opens console URLs, and drives idle prompts in the main UI.
- **Backend (`backend/src`)**: FastAPI API for users, templates, images, and VM instances. Uses SQLModel + SQLite and runs a background reaper to clean up idle labs.
- **VM runner (`runner`)**: QEMU + SPICE container image that runs the VM and serves the spice-html5 assets via websockify.
- **Kubernetes**: Backend uses the Kubernetes Python client to create pods, per-VM NodePort services, and NetworkPolicies.
- **Storage**: `golden-images` PVC for uploaded images; per-VM disks live on `emptyDir`; backend state uses a PVC-backed SQLite DB.

## Request flow
1) Admin uploads an image; backend writes it into the image PVC and stores metadata/checksum in SQLite.
2) Admin creates a template with CPU/RAM, network mode, auto-delete, and idle timeout.
3) User starts a template; backend creates a VM pod and a NodePort service for SPICE/websockify.
4) Backend returns a console URL built from `BLABS_KUBE_NODE_EXTERNAL_HOST`; the UI opens it in a new tab.

## Idle handling and cleanup
- User UI polls `/user/pods`, which refreshes `last_active_at` for running labs.
- Both the main UI and console tab show idle prompts; timeouts trigger VM deletion.
- Backend reaper deletes instances idle past the template or global timeout.
- Stopped/completed instances are auto-deleted after `auto_delete_minutes`.

## Networking and isolation
- Default `bridge` mode applies NetworkPolicies allowing DNS + 80/443 egress and SPICE ingress.
- `isolated`/`none` block egress; `host`/`unrestricted` skip NetworkPolicy and may use host networking.

## Auth and settings
- Local username/password auth with bcrypt hashing; bearer tokens are issued from `/auth/login`.
- Default admin is created on first startup and forced to change password.
- Runtime settings are configured via `BLABS_*` env vars (namespace, runtime class, KVM, node selector, image pull secret, node external host, etc.).
- Appearance and SSO settings are stored in the config table; SSO is configuration-only (no backend flow yet).

## Deployment notes
- `scripts/setup.sh` installs prerequisites on Ubuntu/Debian, updates the SPICE embed ConfigMap, and applies `deploy/app.yaml`.
- The manifest creates NodePort services for backend/frontend and grants the backend RBAC to manage pods/services/network policies.
