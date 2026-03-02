# Configuration

Bretter Labs configuration is split into two layers:

1. setup-time variables (`scripts/setup.sh`) used to render/apply Kubernetes resources
2. runtime backend variables (`BLABS_*`) consumed by FastAPI services

## Setup-time configuration

Setup variables are read by `scripts/setup.sh`.

- full matrix: [Setup Environment Reference](Setup-Environment-Reference)
- most deployments only need a small subset (`NAMESPACE`, `CONTROL_NODE`, `NODE_EXTERNAL_HOST`, `VM_STORAGE_CLASS`)

## Runtime configuration (`BLABS_*`)

Backend settings are defined in `backend/src/config.py`.

### Identity and auth

| Variable | Default | Purpose |
| --- | --- | --- |
| `BLABS_ADMIN_DEFAULT_USERNAME` | `admin` | bootstrap admin username |
| `BLABS_ADMIN_DEFAULT_PASSWORD` | `admin` | bootstrap admin password |

### Capacity and timeouts

| Variable | Default | Purpose |
| --- | --- | --- |
| `BLABS_MAX_CONCURRENT_VMS` | `50` | global active VM cap |
| `BLABS_PER_USER_VM_LIMIT` | `2` | per-user active VM cap |
| `BLABS_IDLE_TIMEOUT_MINUTES` | `30` | default idle timeout |
| `BLABS_REAPER_INTERVAL_SECONDS` | `60` | backend idle-reaper tick interval |

### Database and storage roots

| Variable | Default | Purpose |
| --- | --- | --- |
| `BLABS_DATABASE_URL` | empty | Postgres URL when set |
| `BLABS_DATABASE_PATH` | `backend/data/app.db` | sqlite fallback/local path |
| `BLABS_STORAGE_ROOT` | `/home/cbeis/golden-images` | local image root path |

### Kubernetes integration

| Variable | Default | Purpose |
| --- | --- | --- |
| `BLABS_KUBE_NAMESPACE` | `labs` | namespace for runtime ops |
| `BLABS_KUBE_IMAGE_PVC` | `golden-images` | image PVC name |
| `BLABS_KUBE_RUNTIME_CLASS` | empty | optional RuntimeClass |
| `BLABS_KUBE_NODE_SELECTOR_KEY` | `kubernetes.io/hostname` | runner selector key |
| `BLABS_KUBE_NODE_SELECTOR_VALUE` | empty | runner selector value |
| `BLABS_KUBE_VM_STORAGE_CLASS` | empty | clone-based VM storage class |
| `BLABS_KUBE_UPLOAD_USE_CDI` | `true` | use CDI upload path |
| `BLABS_KUBE_CDI_NAMESPACE` | `cdi` | CDI namespace |
| `BLABS_KUBE_USE_KVM` | `true` | pass `/dev/kvm` when available |
| `BLABS_KUBE_SPICE_EMBED_CONFIGMAP` | `spice-embed` | custom spice embed page |
| `BLABS_KUBE_NODE_EXTERNAL_HOST` | environment-specific | external host for URLs |
| `BLABS_KUBE_TLS_SECRET` | `bretter-tls` | TLS secret name |

### VM runtime defaults

| Variable | Default | Purpose |
| --- | --- | --- |
| `BLABS_RUNNER_IMAGE` | `ghcr.io/csufpsudocromis/win-vm-runner:latest` | VM runner image |
| `BLABS_IMAGE_PULL_SECRET` | `ghcr-creds` | pull secret name |
| `BLABS_WINDOWS_MACHINE_TYPE` | `q35` | default Windows machine type |
| `BLABS_WINDOWS_EFI_ENABLED` | `true` | default Windows firmware mode |
| `BLABS_WINDOWS_CPU_MODEL` | `host` | default Windows CPU model |
| `BLABS_LINUX_MACHINE_TYPE` | `pc` | default Linux machine type |
| `BLABS_LINUX_EFI_ENABLED` | `false` | default Linux firmware mode |
| `BLABS_LINUX_CPU_MODEL` | `host` | default Linux CPU model |
| `BLABS_VM_NET_BACKEND` | `tap-nat` | VM network backend |
| `BLABS_VM_VHOST_NET_ENABLED` | `true` | vhost-net acceleration |
| `BLABS_VM_NET_MULTIQUEUE_ENABLED` | `true` | virtio-net multiqueue |
| `BLABS_VM_QOS_GUARANTEED` | `true` | guaranteed QoS requests/limits behavior |
| `BLABS_VM_MEMORY_OVERHEAD_MB` | `1024` | runner memory overhead reserve |
| `BLABS_VM_RUNNER_TOPOLOGY_SPREAD_ENABLED` | `true` | topology spread constraints |
| `BLABS_VM_RUNNER_ANTI_AFFINITY_ENABLED` | `true` | anti-affinity scheduling preference |

### Warm pool autoscaling

| Variable | Default | Purpose |
| --- | --- | --- |
| `BLABS_WARM_POOL_AUTOSCALE_ENABLED` | `true` | dynamic warm pool sizing |
| `BLABS_WARM_POOL_WINDOW_MINUTES` | `15` | lookback window for launch rate |
| `BLABS_WARM_POOL_REFILL_MINUTES` | `2` | reconcile interval |
| `BLABS_WARM_POOL_SAFETY_FACTOR` | `1.5` | refill safety multiplier |

### Upload and finalization

| Variable | Default | Purpose |
| --- | --- | --- |
| `BLABS_CDI_DIRECT_UPLOAD_ENABLED` | `true` | UI direct upload path |
| `BLABS_CDI_UPLOAD_PROXY_URL` | empty | explicit uploadproxy URL |
| `BLABS_CDI_UPLOAD_SOURCE_FILENAME` | `disk.img` | upload source filename hint |

### API/web integration and observability

| Variable | Default | Purpose |
| --- | --- | --- |
| `BLABS_PUBLIC_SCHEME` | `https` | generated public URL scheme |
| `BLABS_CORS_ALLOW_HTTP` | `false` | allow HTTP origins when needed |
| `BLABS_ALERTMANAGER_API_URL` | cluster service URL | alert fetch API endpoint |
| `BLABS_ALERTMANAGER_TIMEOUT_SECONDS` | `5` | alert fetch timeout |
| `BLABS_ERROR_LOG_FILE_PATH` | `/data/error.log` | backend error log path |
| `BLABS_ERROR_LOG_MAX_BYTES` | `10485760` | capped error log size (10 MiB) |

## UI-configurable runtime settings

The admin UI also persists settings in the database (for example appearance, storage overrides, runtime behavior, SSO settings). These are exposed through admin API routes and survive pod restarts.

## Configuration precedence

Typical precedence order:

1. runtime env vars (deployment manifest)
2. persisted admin settings (where applicable)
3. hardcoded defaults in `config.py` and SQL model defaults

## Related pages

- [Setup Script](Setup-Script)
- [Setup Environment Reference](Setup-Environment-Reference)
- [Deployment](Deployment)
