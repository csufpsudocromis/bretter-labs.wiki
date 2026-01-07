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
1) Build and push images (edit tags as needed):
```bash
podman build -t ghcr.io/csufpsudocromis/bretter-backend:latest -f backend/Dockerfile .
podman push ghcr.io/csufpsudocromis/bretter-backend:latest
podman build -t ghcr.io/csufpsudocromis/bretter-frontend:latest -f frontend-vite/Dockerfile .
podman push ghcr.io/csufpsudocromis/bretter-frontend:latest
```

2) Apply manifests:
```bash
kubectl apply -f deploy/app.yaml
```

3) Open the UI and log in:
- UI NodePort: `http://<node-ip>:30073`
- API NodePort: `http://<node-ip>:30080`
- Default admin: `admin` / `admin` (forced change on first login)

See [Deployment](Deployment) for full cluster details.
