# Getting Started

## Prerequisites
- Python 3.11+ with venv/pip (backend)
- Node.js 18+ with npm (frontend)
- kubectl (for Kubernetes deployments)
- docker or podman (optional, for image builds)

## Local development
Backend:
```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r backend/requirements.txt
uvicorn backend.src.main:app --host 0.0.0.0 --port 8000
```

Frontend:
```bash
cd frontend-vite
npm install
npm run dev -- --host --port 5173
```

## Quickstart (Kubernetes)
1) Run the setup script (auto-installs prerequisites on Ubuntu/Debian):
```bash
./scripts/setup.sh
```

Optional flags:
- `PUSH_IMAGES=1` to build/push images (requires GHCR credentials).
- `CREATE_PULL_SECRET=1` to create `ghcr-creds` for private image pulls.
- `BACKEND_IMAGE` / `FRONTEND_IMAGE` to override image tags.
- `NAMESPACE` to override the namespace (default `labs`).
- `KUBECONFIG` to point at a specific kubeconfig.
- `APPLY_GOLDEN_PVC=1` to apply `deploy/golden-pvc.yaml`.

If you use prebuilt public images, you can skip GHCR entirely (leave `PUSH_IMAGES=0` and `CREATE_PULL_SECRET=0`).

2) Open the UI and log in:
- UI NodePort: `http://<node-ip>:30073`
- API NodePort: `http://<node-ip>:30080`
- Default admin: `admin` / `admin` (forced change on first login)

See [Deployment](Deployment) for full cluster details.
