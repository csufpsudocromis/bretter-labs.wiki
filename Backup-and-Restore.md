# Backup and Restore

This page defines backup scope, restore steps, and validation checks.

## Backup targets

Minimum required artifacts:

1. Postgres data (users, templates, instances, settings, upload task state).
2. Kubernetes resource snapshot for the `labs` namespace.
3. Golden image storage data (`golden-images` PVC and source image PVCs).
4. Setup environment profile used by `scripts/setup.sh`.

## Suggested objectives

- RPO (data loss): <= 24 hours
- RTO (service restore): <= 2 hours for standard outage

## Manual backup procedure

Set working variables:

```bash
NS=labs
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
OUT_DIR="$HOME/backups/bretter-labs/$STAMP"
mkdir -p "$OUT_DIR"
```

### 1) Postgres logical dump

```bash
PG_POD=$(kubectl -n "$NS" get pod -l app=bretter-postgres -o jsonpath='{.items[0].metadata.name}')
kubectl -n "$NS" exec "$PG_POD" -- sh -lc 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc -f /tmp/bretter.dump'
kubectl -n "$NS" cp "$PG_POD:/tmp/bretter.dump" "$OUT_DIR/postgres.dump"
kubectl -n "$NS" exec "$PG_POD" -- rm -f /tmp/bretter.dump
```

### 2) Namespace resource snapshot

```bash
kubectl -n "$NS" get all,cm,secret,pvc,sa,role,rolebinding,networkpolicy -o yaml > "$OUT_DIR/labs-resources.yaml"
```

### 3) PVC inventory snapshot

```bash
kubectl -n "$NS" get pvc -o wide > "$OUT_DIR/pvc-inventory.txt"
kubectl -n "$NS" get pv > "$OUT_DIR/pv-inventory.txt"
```

### 4) Golden image data snapshot/backup

Use your storage backend's snapshot tool (Longhorn backup target, CSI snapshots, or storage-level snapshot) for:

- `golden-images`
- image source PVCs (`img-src-*`)

Also capture image catalog from API:

```bash
# Requires admin token in $TOKEN
curl -sk -H "Authorization: Bearer $TOKEN" https://<api-host>/admin/images > "$OUT_DIR/images.json"
```

## Restore procedure (same cluster or fresh cluster)

### 1) Recreate baseline platform

- Provision Kubernetes.
- Run `scripts/setup.sh` with the target environment profile.
- Confirm `bretter-postgres`, `bretter-backend`, and `bretter-frontend` are deployed.

### 2) Restore Postgres dump

```bash
NS=labs
IN_DIR=<backup-dir>

kubectl -n "$NS" scale deploy bretter-backend --replicas=0
PG_POD=$(kubectl -n "$NS" get pod -l app=bretter-postgres -o jsonpath='{.items[0].metadata.name}')
kubectl -n "$NS" cp "$IN_DIR/postgres.dump" "$PG_POD:/tmp/postgres.dump"
kubectl -n "$NS" exec "$PG_POD" -- sh -lc 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --clean --if-exists /tmp/postgres.dump'
kubectl -n "$NS" exec "$PG_POD" -- rm -f /tmp/postgres.dump
kubectl -n "$NS" scale deploy bretter-backend --replicas=2
```

### 3) Restore golden image storage

- Restore storage snapshots/backups for `golden-images` and `img-src-*` PVCs.
- If storage backend cannot restore in-place, recreate PVCs and repopulate image data before enabling template launches.

### 4) Post-restore validation

```bash
kubectl -n "$NS" rollout status deploy/bretter-postgres
kubectl -n "$NS" rollout status deploy/bretter-backend
kubectl -n "$NS" rollout status deploy/bretter-frontend
kubectl -n "$NS" get pods -o wide
```

Functional checks:

1. Admin login succeeds.
2. `/admin/images` shows expected image catalog.
3. `/admin/templates` shows expected templates and warm-pool settings.
4. Start one Linux and one Windows lab and verify console connect.

## Backup testing policy

- Run a restore drill at least monthly.
- Track actual RTO and compare to target.
- Document any missing artifacts and update this runbook.

## Related pages

- [Operations Runbook](Operations-Runbook)
- [Upgrade and Rollback](Upgrade-and-Rollback)
- [Disaster Recovery](Disaster-Recovery)
