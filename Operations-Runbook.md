# Operations Runbook

This page is the practical day-2 operations guide.

## Standard rollout

1. build/push updated images
2. rerun setup with pinned tags or set deployment image directly
3. wait for rollout completion
4. run end-to-end validation (login, upload, template start, console connect)

## Health verification checklist

```bash
kubectl -n labs get deploy bretter-backend bretter-frontend
kubectl -n labs get pods -o wide
kubectl -n labs get svc
kubectl -n labs logs deploy/bretter-backend --tail=200
```

## Fast rollback strategy

- keep previously known-good image tags
- set deploy image back to prior tags
- wait for rollout completion and re-test

Example:

```bash
kubectl -n labs set image deploy/bretter-backend backend=<previous-tag>
kubectl -n labs set image deploy/bretter-frontend frontend=<previous-tag>
```

## Capacity operations

Watch for:

- sustained pending labs
- high node memory/cpu usage
- PVC free space and disk pressure taints

Actions:

- adjust template CPU/RAM profiles
- add node capacity
- tune warm pool min/max
- enforce cleanup and stale artifact pruning

## Storage hygiene

Run periodic checks:

```bash
kubectl -n labs get pvc
kubectl -n labs get jobs
kubectl -n labs get pods | grep -E 'img-upload|image-sync|finalize|copy'
```

Ensure stale upload and helper resources are cleaned according to policy.

## Security hygiene

- rotate admin credentials
- rotate pull secret credentials
- replace bootstrap/self-signed certs with managed certs where required
- restrict API exposure to trusted networks

## Suggested change management

- treat setup variables as an environment profile document
- record image tags and rollout timestamps
- require health checklist signoff after deployment

## Related pages

- [Deployment](Deployment)
- [Troubleshooting](Troubleshooting)
- [Monitoring and Alerts](Monitoring-and-Alerts)
