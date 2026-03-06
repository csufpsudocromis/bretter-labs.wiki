# Storage Capacity Playbook

Operational guide for preventing and handling storage pressure across nodefs, PVC, and Longhorn.

Last reviewed: March 6, 2026.

## Capacity thresholds

Recommended threshold bands:

- Warning: 70%
- Critical: 85%
- Emergency: 95%

Apply these bands for:

- node filesystem (`nodefs`/`imagefs`)
- image/finalize PVC usage
- Longhorn capacity utilization

## Symptoms

- Labs stuck pending/start queue growth
- Uploads reach 100% then appear stalled
- Conversion/finalization failures
- Node `DiskPressure` taints

## Triage commands

```bash
kubectl describe nodes | rg -n 'DiskPressure|nodefs|imagefs'
kubectl -n labs get pvc
kubectl -n labs get pods -o wide
kubectl -n labs logs deploy/bretter-backend --tail=400 | rg -i 'upload|finaliz|convert|disk|pvc|error'
kubectl -n longhorn-system get nodes.longhorn.io
kubectl -n longhorn-system get volumes.longhorn.io
```

## Cleanup order (least disruptive first)

1. Delete stale/failed upload artifacts and helper jobs.
2. Delete stopped/completed stale lab workloads.
3. Remove unused/old test images not referenced by templates.
4. Clear temporary conversion data and orphaned PVCs.
5. Re-run validation and monitor pressure trend.

## Expansion steps

### Node filesystem

1. Add/extend disk on node.
2. Resize filesystem on host OS.
3. Confirm `DiskPressure` clears.

### PVC / StorageClass capacity

1. Increase backing volume or storage pool.
2. Expand PVC if class supports expansion.
3. Verify bound capacity and free headroom.

### Longhorn

1. Add node disk(s) to Longhorn.
2. Confirm schedulable capacity and replica placement.
3. Keep ephemeral lab clone class replica count low (for example `r1`) if acceptable.

## Preventive controls

- Keep automatic cleanup enabled.
- Keep warning/critical/emergency alerts enabled.
- Review top consumers and pending reasons weekly.
- Keep a minimum headroom budget before large image ingest batches.

## Related pages

- [Storage and Image Pipeline](Storage-and-Image-Pipeline)
- [Operations Runbook](Operations-Runbook)
- [Monitoring and Alerts](Monitoring-and-Alerts)
