# Troubleshooting

## Quick triage checklist

```bash
kubectl -n labs get pods -o wide
kubectl -n labs get deploy bretter-backend bretter-frontend
kubectl -n labs get svc bretter-backend bretter-frontend
kubectl get nodes
```

If any deployment is not available, inspect events/logs immediately.

## Frontend/API inaccessible

```bash
kubectl -n labs get svc bretter-frontend bretter-backend
kubectl -n labs describe svc bretter-frontend
kubectl -n labs describe svc bretter-backend
```

Validate:

- correct `NODE_EXTERNAL_HOST`
- NodePort reachability from client network
- TLS expectations vs browser URL scheme

## VM stuck in Pending

Common causes:

- insufficient CPU/memory
- PVC provisioning delays/failures
- node pressure or taints
- unschedulable due to selector constraints

Commands:

```bash
kubectl -n labs get pods | grep '^vm-'
kubectl -n labs describe pod <vm-pod-name>
kubectl get events -A --sort-by=.lastTimestamp | tail -n 100
kubectl get nodes -o wide
```

## Image upload/finalize failures

Check backend logs and CDI resources:

```bash
kubectl -n labs logs deploy/bretter-backend --tail=300
kubectl -n labs get dv,pvc,pod,job
kubectl -n cdi get pods
```

## Disk pressure

Symptoms:

- pods unschedulable
- frequent storage warnings
- node taints with disk pressure

Commands:

```bash
kubectl describe node <node>
kubectl get pvc -A
kubectl -n longhorn-system get pods
```

Actions:

- free node storage
- clean stale artifacts
- tune cleanup thresholds and storage capacity

## Invalid token / auth issues

- confirm frontend points to correct backend URL/scheme
- inspect browser storage/token state
- check backend auth logs

## Alert/health investigation

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get svc
kubectl -n labs logs deploy/bretter-backend --tail=500
```

## Reset path (non-destructive)

1. verify manifests/image tags
2. rerun `scripts/setup.sh` with explicit key variables
3. wait for rollout completion
4. test start/stop/connect end-to-end

## Related pages

- [Operations Runbook](Operations-Runbook)
- [Backup and Restore](Backup-and-Restore)
- [Disaster Recovery](Disaster-Recovery)
- [Monitoring and Alerts](Monitoring-and-Alerts)
- [Storage and Image Pipeline](Storage-and-Image-Pipeline)
