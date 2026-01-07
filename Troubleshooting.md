# Troubleshooting

## UI or API not reachable
- Verify NodePorts:
```bash
kubectl -n labs get svc bretter-frontend bretter-backend
```
- Make sure you are using a Ready node IP.
- Check pod status:
```bash
kubectl -n labs get pods -o wide
```

## ImagePullBackOff from GHCR
- Ensure `ghcr-creds` exists and is valid:
```bash
kubectl -n labs get secret ghcr-creds
```
- Recreate the secret with a valid token if needed.

## Node NotReady after reboot
- Check kubelet/containerd status on the node.
- Common cause: swap enabled (kubelet refuses to start).

## DiskPressure on node
- Kubernetes will taint nodes with `node.kubernetes.io/disk-pressure`.
- Free disk space or prune unused images to clear the taint.

## SPICE console issues
- Confirm the console URL uses the correct node IP.
- Ensure `spice-embed` ConfigMap is present and mounted.
- If the console opens but shows a blank screen, verify the runner pod is running and websockify is exposed.

## Idle timeout not triggering
- Verify template idle timeout in Admin.
- Make sure the console URL includes `idle_minutes` in the query string.
