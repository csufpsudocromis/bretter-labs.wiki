# Disaster Recovery

This page covers cluster-level failure scenarios and recovery order.

## Recovery priorities

1. Restore control plane/API availability.
2. Restore Postgres and backend API.
3. Restore image storage and template launch path.
4. Restore user VM launch and console connectivity.

## Assumptions

- Backup artifacts exist from [Backup and Restore](Backup-and-Restore).
- Setup profile for `scripts/setup.sh` is versioned and available.
- Access to container registry and Kubernetes admin credentials is available.

## Scenario A: Worker node failure

Symptoms:

- VM pods remain pending or fail placement.
- One node shows `NotReady`.

Actions:

1. Cordon failed node.
2. Drain if reachable.
3. Ensure backend/frontend replicas are still healthy on remaining node(s).
4. Replace/rejoin worker node.
5. Uncordon node and validate new scheduling.

```bash
kubectl cordon <worker-node>
kubectl drain <worker-node> --ignore-daemonsets --delete-emptydir-data
kubectl get nodes -o wide
```

## Scenario B: Control node failure

Symptoms:

- API instability for core workloads pinned to control node.
- Postgres and backend may be unavailable.

Actions:

1. Restore control node host and kubelet.
2. Re-establish Kubernetes control-plane health.
3. Verify PVCs for backend/postgres are reattached.
4. Restart `bretter-postgres`, then `bretter-backend`, then `bretter-frontend`.
5. If DB corruption is suspected, perform Postgres restore from backup.

## Scenario C: Storage outage or severe disk pressure

Symptoms:

- PVC provisioning failures.
- upload/finalize/import tasks fail repeatedly.
- node conditions include `DiskPressure=True`.

Actions:

1. Stop new image uploads and non-essential lab starts.
2. Free space (stale uploads/jobs/old images).
3. Restore storage backend health.
4. Validate `golden-images` and `img-src-*` PVC readiness.
5. Resume normal operations after smoke tests.

```bash
kubectl -n labs get pvc
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"  DiskPressure="}{range .status.conditions[?(@.type=="DiskPressure")]}{.status}{end}{"\n"}{end}'
kubectl -n labs get jobs
kubectl -n labs get dv
```

## Scenario D: Namespace deletion or unrecoverable app-state loss

Actions:

1. Recreate namespace and baseline deployment using `scripts/setup.sh`.
2. Restore Postgres dump.
3. Restore image storage snapshots/backups.
4. Validate templates, images, and settings.
5. Run end-to-end Linux and Windows launch tests.

## Recovery validation checklist

After any DR event, verify:

1. `/health` returns `ok`.
2. admin auth works and token issuance is valid.
3. `/admin/resources` reports expected nodes and storage health.
4. image upload pipeline reaches `completed` on a test image.
5. user labs can start, run, and stop on both nodes.

## DR drill policy

- Run DR drills quarterly.
- Alternate scenarios each quarter (worker loss, storage outage, full rebuild).
- Track measured RTO/RPO and corrective actions.

## Related pages

- [Backup and Restore](Backup-and-Restore)
- [Upgrade and Rollback](Upgrade-and-Rollback)
- [Operations Runbook](Operations-Runbook)
