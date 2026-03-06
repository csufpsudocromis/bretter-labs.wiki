# Post-Deploy Validation SOP

Standard pass/fail checklist after rollout.

Last reviewed: March 6, 2026.

## Preconditions

- Backend/frontend rollout completed successfully.
- Cluster namespace is healthy.
- At least one enabled VM template and one enabled container template exist.

## Step 1: control-plane health

Commands:

```bash
kubectl -n labs rollout status deploy/bretter-backend --timeout=300s
kubectl -n labs rollout status deploy/bretter-frontend --timeout=300s
kubectl -n labs get pods -o wide
```

Pass criteria:

- Deployments available and ready.
- No crashlooping platform pods.

## Step 2: admin path validation

Checks:

1. Admin login works from fresh browser session.
2. `/admin/resources` loads without API errors.
3. `/admin/alerts-errors` loads alerts and paged log view.

Pass criteria:

- No `Failed to load ...` messages.

## Step 3: VM end-to-end validation

Checks:

1. Start VM lab from user page.
2. Observe state progression to `Running`.
3. Connect and confirm interactive console.
4. Delete VM lab.

Pass criteria:

- No stuck pending beyond normal scheduler delay.
- Connect succeeds without proxy/token errors.

## Step 4: container end-to-end validation

Checks:

1. Start container lab.
2. Observe `Building -> Starting -> Running`.
3. Click Connect and confirm app loads.
4. Delete container lab.

Pass criteria:

- Connect button only active at `Running`.
- No connect proxy error response.

## Step 5: single active lab policy

Checks:

1. Start one lab.
2. Attempt starting second lab.

Pass criteria:

- User sees: `You already have a virtual lab running. Delete the current lab before starting a new one.`
- Message clears after deleting active lab.

## Step 6: idle timeout behavior

Checks:

1. Leave lab idle until prompt appears.
2. Validate prompt appears on user page and connect tab.
3. Validate continue and auto-end behavior.

Pass criteria:

- Prompt appears and behaves consistently.

## Step 7: storage and capacity quick checks

Commands:

```bash
kubectl -n labs get pvc
kubectl describe nodes | rg -n 'DiskPressure|nodefs|imagefs'
```

Pass criteria:

- No active DiskPressure.
- No PVC expansion/binding failures for active tests.

## Failure handling

If any step fails:

1. Capture exact UI error and timestamp.
2. Capture backend logs around failure window.
3. Capture pod describe/events for affected workload.
4. Open/append incident note with command output.

## Related pages

- [Operations Runbook](Operations-Runbook)
- [Error Catalog](Error-Catalog)
- [Connect Flow Deep Dive](Connect-Flow-Deep-Dive)
