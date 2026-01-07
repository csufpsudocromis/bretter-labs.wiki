# Setup Script

The Kubernetes setup script bootstraps Bretter Labs on Ubuntu/Debian systems. It installs prerequisites, prepares Kubernetes resources, and optionally builds/pushes images.

## Location
- `scripts/setup.sh`

## Quick usage
```bash
./scripts/setup.sh
```

## What it does
- Installs prerequisites (Ubuntu/Debian) when missing.
- Validates kubeconfig access.
- Optionally builds and pushes images.
- Optionally creates `ghcr-creds` for private image pulls.
- Updates the SPICE embed ConfigMap.
- Applies `deploy/app.yaml`.

## Environment variables
| Variable | Default | Notes |
| --- | --- | --- |
| `PUSH_IMAGES` | `0` | Build and push backend/frontend images when set to `1`. |
| `CREATE_PULL_SECRET` | `0` | Create `ghcr-creds` when set to `1`. |
| `BACKEND_IMAGE` | `ghcr.io/csufpsudocromis/bretter-backend:latest` | Backend image tag to deploy. |
| `FRONTEND_IMAGE` | `ghcr.io/csufpsudocromis/bretter-frontend:latest` | Frontend image tag to deploy. |
| `NAMESPACE` | `labs` | Kubernetes namespace to deploy into. |
| `KUBECONFIG` | unset | kubeconfig path; if unset, uses default. |
| `APPLY_GOLDEN_PVC` | `0` | Apply `deploy/golden-pvc.yaml` when set to `1`. |
| `GHCR_USERNAME` | unset | GHCR username (required if `PUSH_IMAGES=1` or `CREATE_PULL_SECRET=1`). |
| `GHCR_TOKEN` | unset | GHCR token (required if `PUSH_IMAGES=1` or `CREATE_PULL_SECRET=1`). |

## Examples
Deploy using prebuilt public images:
```bash
./scripts/setup.sh
```

Build/push images and deploy:
```bash
PUSH_IMAGES=1 GHCR_USERNAME=youruser GHCR_TOKEN=yourtoken ./scripts/setup.sh
```

Use custom image tags:
```bash
BACKEND_IMAGE=ghcr.io/you/bretter-backend:dev \
FRONTEND_IMAGE=ghcr.io/you/bretter-frontend:dev \
./scripts/setup.sh
```

## Notes
- If you use prebuilt public images, you can skip GHCR entirely.
- If your cluster can only pull from a private registry, set `CREATE_PULL_SECRET=1`.
- The script assumes Ubuntu/Debian (uses `apt-get`).
