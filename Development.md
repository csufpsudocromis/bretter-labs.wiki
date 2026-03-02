# Development

## Local backend

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
uvicorn backend.src.main:app --reload --host 0.0.0.0 --port 8000
```

## Local frontend

```bash
cd frontend-vite
npm install
npm run dev -- --host --port 5173
```

Set frontend API base when needed:

```bash
export VITE_API_BASE=http://127.0.0.1:8000
```

## Backend migration workflow

- migrations are in `backend/alembic/versions`
- app runs migrations at startup

Useful commands:

```bash
python3 -m compileall backend/src
```

## Build images

Setup script uses `podman` by default for build/push flows.

Manual examples (podman):

```bash
podman build -t ghcr.io/csufpsudocromis/bretter-backend:<tag> -f backend/Dockerfile .
podman build -t ghcr.io/csufpsudocromis/bretter-frontend:<tag> -f frontend-vite/Dockerfile .
podman build -t ghcr.io/csufpsudocromis/win-vm-runner:<tag> -f runner/Dockerfile runner
```

## Frontend quality checks

```bash
npm --prefix frontend-vite run build
```

## Kubernetes dev loop

- deploy tag-specific images to test namespace
- verify rollout status and logs
- test VM launch + connect path

## Contributor expectations

- keep commits focused and small
- include operational impact notes in PR descriptions
- update wiki pages when behavior/config changes
