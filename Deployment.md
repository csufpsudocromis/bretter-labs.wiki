# Deployment

## Kubernetes manifest
The primary manifest is:
- `deploy/app.yaml`

It includes:
- ServiceAccount + RBAC for the backend
- Backend and frontend Deployments
- NodePort Services
- Backend PV/PVC

## Services and ports
- Frontend: NodePort `30073` (HTTP)
- Backend: NodePort `30080` (HTTP)

## Storage
- Golden images PVC: `golden-images`
  - Create RWX PVC if needed: `kubectl apply -f deploy/golden-pvc.yaml`
- Backend SQLite DB PVC: `backend-data` (hostPath `/home/cbeis/backend-data` on `kub1`)

## Images
- Backend image: `backend/Dockerfile`
- Frontend image: `frontend-vite/Dockerfile`
- Runner image: `ghcr.io/csufpsudocromis/win-vm-runner:latest`
  - Ensure this image is available to the node runtime (containerd) if pulling is restricted.

## Secrets
- Image pull secret: `ghcr-creds` (namespace `labs`)
  - Required only if images are private (GHCR or other private registry).

## SPICE console
- The SPICE embed HTML is served via the runner container.
- A ConfigMap named `spice-embed` provides `spice-embed.html` and is mounted into VM pods.

## Node scheduling
- Backend is pinned to `kub1` via nodeSelector in `deploy/app.yaml`.
- Frontend currently has no nodeSelector (schedules to any ready node).

## Apply
Recommended:
```bash
./scripts/setup.sh
```

Manual apply:
```bash
kubectl apply -f deploy/app.yaml
```

## Rollout status
```bash
kubectl -n labs rollout status deployment/bretter-backend
kubectl -n labs rollout status deployment/bretter-frontend
```
