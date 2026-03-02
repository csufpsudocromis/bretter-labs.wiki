# Upgrade and Rollback

This page defines the safe upgrade sequence and fallback path.

## Pre-upgrade checklist

1. Confirm backup completed and is restorable.
2. Confirm no critical alerts are active.
3. Confirm free storage headroom and no DiskPressure.
4. Record currently running image tags.

```bash
NS=labs
kubectl -n "$NS" get deploy bretter-backend bretter-frontend -o jsonpath='{range .items[*]}{.metadata.name}{"="}{.spec.template.spec.containers[0].image}{"\n"}{end}'
kubectl -n "$NS" get pods -o wide
kubectl -n "$NS" get events --sort-by=.lastTimestamp | tail -n 80
```

## Preferred upgrade path

Use pinned image tags and rerun `scripts/setup.sh` with explicit values.

- backend image tag
- frontend image tag
- runner image tag
- setup env profile

If changing manifests manually, update deployment images directly:

```bash
kubectl -n labs set image deploy/bretter-backend backend=<backend-image:tag>
kubectl -n labs set image deploy/bretter-frontend frontend=<frontend-image:tag>
```

## Rollout verification

```bash
NS=labs
kubectl -n "$NS" rollout status deploy/bretter-postgres
kubectl -n "$NS" rollout status deploy/bretter-backend
kubectl -n "$NS" rollout status deploy/bretter-frontend
kubectl -n "$NS" get pods -o wide
kubectl -n "$NS" logs deploy/bretter-backend --tail=200
```

Functional smoke tests:

1. Login as admin.
2. Load `/admin/resources` and `/admin/alerts-errors`.
3. Upload a small test image (or poll an existing upload task).
4. Launch Linux VM and Windows VM.
5. Confirm status transitions reach `Running` and console opens.

## Database migration notes

- Backend startup runs Alembic migrations.
- On startup failures after image update, inspect backend logs first for migration errors.
- Do not continue rollout if backend cannot complete startup and readiness.

## Rollback triggers

Rollback immediately if any of these persist after initial troubleshooting:

- repeated backend/frontend crash loops
- failed auth or token validation system-wide
- VM launch failure rate is high
- upload pipeline stuck/failed for standard test image

## Fast rollback steps

1. Reapply previous known-good backend/frontend image tags.
2. Wait for rollout success.
3. Re-run smoke tests.
4. Keep upgraded artifacts for postmortem, but restore stable service first.

```bash
kubectl -n labs set image deploy/bretter-backend backend=<previous-backend-image:tag>
kubectl -n labs set image deploy/bretter-frontend frontend=<previous-frontend-image:tag>
kubectl -n labs rollout status deploy/bretter-backend
kubectl -n labs rollout status deploy/bretter-frontend
```

## Post-change record

Record each change window with:

- old/new image tags
- exact start/end time (UTC)
- validation checklist result
- rollback yes/no and reason

## Related pages

- [Operations Runbook](Operations-Runbook)
- [Backup and Restore](Backup-and-Restore)
- [Troubleshooting](Troubleshooting)
