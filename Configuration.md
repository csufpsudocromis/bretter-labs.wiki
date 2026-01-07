# Configuration

## Backend settings (env vars)
Backend settings use the `BLABS_` prefix. Defaults below reflect `backend/src/config.py`.

| Variable | Default | Notes |
| --- | --- | --- |
| `BLABS_ADMIN_DEFAULT_USERNAME` | `admin` | Default admin username (forced change on first login). |
| `BLABS_ADMIN_DEFAULT_PASSWORD` | `admin` | Default admin password. |
| `BLABS_MAX_CONCURRENT_VMS` | `50` | Global VM concurrency limit. |
| `BLABS_PER_USER_VM_LIMIT` | `2` | Per-user concurrency limit. |
| `BLABS_IDLE_TIMEOUT_MINUTES` | `30` | Default idle timeout (templates can override). |
| `BLABS_STORAGE_ROOT` | `/home/cbeis/golden-images` | Image storage root in local dev. |
| `BLABS_DATABASE_PATH` | `backend/data/app.db` | SQLite path (local dev). |
| `BLABS_KUBE_NAMESPACE` | `labs` | Target namespace. |
| `BLABS_KUBE_IMAGE_PVC` | `golden-images` | PVC name for images. |
| `BLABS_KUBE_RUNTIME_CLASS` | `` | Optional RuntimeClass name. |
| `BLABS_REAPER_INTERVAL_SECONDS` | `60` | Idle reaper loop interval. |
| `BLABS_RUNNER_IMAGE` | `ghcr.io/csufpsudocromis/win-vm-runner:latest` | VM runner image. |
| `BLABS_IMAGE_PULL_SECRET` | `ghcr-creds` | Image pull secret name. |
| `BLABS_KUBE_NODE_SELECTOR_KEY` | `kubernetes.io/hostname` | Node selector key. |
| `BLABS_KUBE_NODE_SELECTOR_VALUE` | `` | Node selector value (pinning). |
| `BLABS_KUBE_USE_KVM` | `true` | Enable `/dev/kvm` passthrough. |
| `BLABS_KUBE_SPICE_EMBED_CONFIGMAP` | `spice-embed` | ConfigMap providing `spice-embed.html`. |
| `BLABS_KUBE_NODE_EXTERNAL_HOST` | `10.68.48.105` | Host/IP for console URLs. |

## Frontend settings (env vars)
| Variable | Default | Notes |
| --- | --- | --- |
| `VITE_API_BASE` | `http://127.0.0.1:8000` | API base URL for the UI. |

## Template settings
- Each template can override `idle_timeout_minutes` in the Admin UI.
- Per-template idle timeout is passed into the SPICE console via query string.

## Tips
- For Kubernetes, set `BLABS_STORAGE_ROOT` to the PVC mount path (e.g. `/mnt/lab-images`).
- If you change `BLABS_KUBE_NODE_EXTERNAL_HOST`, restart the backend so console URLs use the new host.
