# Operations Runbook

This page is the operator index for day-2 actions in Bretter Labs.

## Fast links

- [Backup and Restore](Backup-and-Restore)
- [Upgrade and Rollback](Upgrade-and-Rollback)
- [Disaster Recovery](Disaster-Recovery)
- [Monitoring and Alerts](Monitoring-and-Alerts)
- [Troubleshooting](Troubleshooting)

## Daily checks

1. Verify app deployments and pods are healthy.
2. Verify no sustained pending VM launches.
3. Verify storage headroom and no node disk pressure.
4. Check active alerts and backend error log pages.

```bash
kubectl -n labs get deploy bretter-backend bretter-frontend bretter-postgres
kubectl -n labs get pods -o wide
kubectl -n labs get events --sort-by=.lastTimestamp | tail -n 80
kubectl -n labs get pvc
```

## Weekly checks

- Review warm-pool behavior for popular templates.
- Confirm stale upload/finalize/import jobs are not accumulating.
- Confirm image ingest path (CDI direct upload) is functioning.
- Validate alert delivery path from Alertmanager to admin UI.

```bash
kubectl -n labs get jobs
kubectl -n labs get dv
kubectl -n labs top nodes
kubectl -n labs top pods
```

## Monthly checks

- Run a full backup and test restore in a separate namespace/cluster.
- Run an upgrade rehearsal followed by rollback rehearsal.
- Review template sizing and adjust CPU/RAM defaults.
- Rotate credentials and verify pull secret validity.

## Incident triage checklist

1. Identify scope: single user, single template, or cluster-wide issue.
2. Check active alerts and most recent backend errors.
3. Inspect pod scheduling, PVC binding, and node pressure conditions.
4. Apply one change at a time; validate after each change.
5. Record timeline and exact command outputs for postmortem.

## Change management

- Pin and record backend/frontend/runner image tags for each rollout.
- Keep setup environment values in version-controlled ops docs.
- Require smoke-test signoff after each change window.
- Maintain a rollback point for each production change.

## Related pages

- [Deployment](Deployment)
- [Configuration](Configuration)
- [Setup Script](Setup-Script)
