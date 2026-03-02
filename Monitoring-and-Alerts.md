# Monitoring and Alerts

Bretter Labs supports integrated monitoring and alert surfaces.

## Stack components

Optional setup integrations:

- kube-prometheus-stack (Prometheus + Alertmanager + Grafana)
- metrics-server

Setup flags:

- `ENABLE_MONITORING=1`
- `ENABLE_METRICS_SERVER=1`

## App-level alert surface

Admin -> Alerts and Errors page includes:

- active alerts fetched from Alertmanager API
- backend error log view with capped rolling size
- paginated error browsing and clear action

Relevant runtime env vars:

- `BLABS_ALERTMANAGER_API_URL`
- `BLABS_ALERTMANAGER_TIMEOUT_SECONDS`
- `BLABS_ERROR_LOG_FILE_PATH`
- `BLABS_ERROR_LOG_MAX_BYTES`

## Resource visibility

Admin -> Resources page surfaces:

- node and pod capacity trends
- pending pod blockers
- storage pressure indicators
- longhorn-related health hints when available

## Setup-level alert thresholds

Cleanup/guardrail thresholds include:

- nodefs warn/critical/emergency percentages
- PVC path warn/critical/emergency percentages
- restart alert counts

See full variable defaults:

- [Setup Environment Reference](Setup-Environment-Reference)

## Useful cluster checks

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get svc
kubectl -n labs logs deploy/bretter-backend --tail=500
```

## Operational recommendation

Treat alert configuration as code:

- pin chart versions for monitoring stack changes
- document receiver routes and escalation paths
- validate alert delivery after each environment rollout
