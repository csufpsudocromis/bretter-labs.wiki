# Setup Environment Reference

This page lists setup-time environment variables consumed by `scripts/setup.sh`.

Notes:

- Export variables inline or in your shell before running setup.
- Avoid storing secrets directly in shell history.
- `KUBECONFIG` is honored indirectly through `KUBECONFIG_PATH="${KUBECONFIG:-}"` in script logic.

## Full variable list (default values)

| Variable | Default |
| --- | --- |
| `APPLY_GOLDEN_HOSTPATH` | `1` |
| `APPLY_GOLDEN_PVC` | `0` |
| `AUTOCLEANUP_FINISHED_MAX_AGE_MINUTES` | `60` |
| `AUTOCLEANUP_HELPER_MAX_AGE_MINUTES` | `30` |
| `AUTOCLEANUP_NODEFS_CRITICAL_PCT` | `85` |
| `AUTOCLEANUP_NODEFS_EMERGENCY_PCT` | `95` |
| `AUTOCLEANUP_NODEFS_WARN_PCT` | `70` |
| `AUTOCLEANUP_PVC_CRITICAL_PCT` | `85` |
| `AUTOCLEANUP_PVC_EMERGENCY_PCT` | `95` |
| `AUTOCLEANUP_PVC_WARN_PCT` | `70` |
| `AUTOCLEANUP_RESTART_ALERT_COUNT` | `3` |
| `AUTOCLEANUP_SCHEDULE` | `*/15 * * * *` |
| `AUTOCLEANUP_STALE_UPLOAD_MAX_MINUTES` | `180` |
| `BACKEND_DATA_HOSTPATH` | `/var/lib/bretter-labs/backend-data` |
| `BACKEND_IMAGE` | `ghcr.io/csufpsudocromis/bretter-backend:latest` |
| `CDI_NAMESPACE` | `cdi` |
| `CDI_UPLOAD_NODEPORT` | `30443` |
| `CDI_UPLOAD_PROXY_URL` | `(empty)` |
| `CDI_VERSION` | `v1.61.0` |
| `CONTROL_NODE` | `(empty)` |
| `CPU_MANAGER_STATIC` | `0` |
| `CREATE_PULL_SECRET` | `0` |
| `ENABLE_AUTOCLEANUP` | `1` |
| `ENABLE_METRICS_SERVER` | `1` |
| `ENABLE_MONITORING` | `1` |
| `FRONTEND_IMAGE` | `ghcr.io/csufpsudocromis/bretter-frontend:latest` |
| `GOLDEN_IMAGES_HOSTPATH` | `/var/lib/bretter-labs/golden-images` |
| `HELM_VERSION` | `v3.15.4` |
| `INSTALL_CDI` | `1` |
| `LINUX_CPU_MODEL` | `host` |
| `LINUX_EFI_ENABLED` | `false` |
| `LINUX_MACHINE_TYPE` | `pc` |
| `LOAD_LOCAL_IMAGES` | `1` |
| `LONGHORN_DEFAULT_DATA_PATH` | `(empty)` |
| `LONGHORN_DEFAULT_REPLICA_COUNT` | `2` |
| `LONGHORN_MIN_AVAILABLE_PERCENT` | `5` |
| `LONGHORN_OVERPROVISION_PERCENT` | `200` |
| `LONGHORN_RESERVED_PERCENT` | `10` |
| `LONGHORN_TUNE` | `1` |
| `LONGHORN_VM_REPLICA_COUNT` | `1` |
| `LONGHORN_VM_STORAGE_CLASS` | `longhorn-r1` |
| `METRICS_SERVER_MANIFEST_URL` | `https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml` |
| `MONITORING_CHART_VERSION` | `(empty)` |
| `MONITORING_DV_STALE_MINUTES` | `60` |
| `MONITORING_NAMESPACE` | `monitoring` |
| `MONITORING_RELEASE_NAME` | `kube-prometheus-stack` |
| `MONITORING_RESTART_ALERT_COUNT` | `3` |
| `MONITORING_WARM_POOL_MIN_READY` | `1` |
| `NAMESPACE` | `labs` |
| `NODE_EXTERNAL_HOST` | `(empty)` |
| `POSTGRES_DATA_HOSTPATH` | `/var/lib/bretter-labs/postgres-data` |
| `POSTGRES_DB` | `bretterlabs` |
| `POSTGRES_PASSWORD` | `bretterpass` |
| `POSTGRES_USER` | `bretter` |
| `PRELOAD_RUNNER_ON_ALL_NODES` | `1` |
| `PUBLIC_SCHEME` | `https` |
| `PUSH_IMAGES` | `0` |
| `RUNNER_IMAGE` | `ghcr.io/csufpsudocromis/win-vm-runner:latest` |
| `RUNNER_NODE_SELECTOR_VALUE` | `(empty)` |
| `SETUP_MIN_FREE_GIB` | `25` |
| `SETUP_WARN_FREE_GIB` | `40` |
| `TLS_CERT_FILE` | `(empty)` |
| `TLS_ENABLED` | `1` |
| `TLS_KEY_FILE` | `(empty)` |
| `TLS_SECRET_NAME` | `bretter-tls` |
| `VM_NET_BACKEND` | `tap-nat` |
| `VM_STORAGE_CLASS` | `(empty)` |
| `WINDOWS_CPU_MODEL` | `host` |
| `WINDOWS_EFI_ENABLED` | `true` |
| `WINDOWS_MACHINE_TYPE` | `q35` |

## Common high-impact variables

- namespace and host: `NAMESPACE`, `CONTROL_NODE`, `NODE_EXTERNAL_HOST`
- storage: `VM_STORAGE_CLASS`, `APPLY_GOLDEN_HOSTPATH`, `APPLY_GOLDEN_PVC`
- image path: `LOAD_LOCAL_IMAGES`, `PUSH_IMAGES`, `CREATE_PULL_SECRET`
- TLS/public URLs: `TLS_ENABLED`, `TLS_SECRET_NAME`, `PUBLIC_SCHEME`
- monitoring/cleanup: `ENABLE_MONITORING`, `ENABLE_AUTOCLEANUP` and thresholds

## See also

- [Setup Script](Setup-Script)
- [Configuration](Configuration)