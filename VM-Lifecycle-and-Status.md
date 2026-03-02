# VM Lifecycle and Status

This page documents lab instance lifecycle semantics and user-visible status behavior.

## Lifecycle stages

Canonical persisted instance states:

- `pending`
- `running`
- `stopped`
- `completed`
- `failed`
- `unknown`

User UI stage labels are derived from runtime signals and can include:

- Pending
- Building
- Starting
- Running
- Stopped
- Completed
- Failed

## Status derivation

The backend polls pod state and maps Kubernetes signals to instance state.

Sources used:

- pod phase (`Pending`, `Running`, `Succeeded`, `Failed`, `Unknown`)
- pod reason/message
- waiting reason/message from init/container states
- pod scheduled condition (`PodScheduled=False`) for unschedulable diagnostics
- readiness of container statuses

## Stage heuristics

### Pending

Used when pod is in queue/scheduling path.

Typical user message for this state:

- `waiting for available resources`

### Building

Used when signals suggest pre-run assembly work, such as:

- container creating
- image pull/backoff
- volume mount/attach operations
- pod initializing

### Starting

Used when pod is running but not fully ready.

### Running

Used when pod is running and ready.

### Completed/Stopped/Failed

Used when pod or requested action indicates terminal/non-running state.

## User actions by state

- Connect: enabled only when stage is `Running`
- Delete: available for all visible entries

## Startup flow

1. user requests start
2. backend validates limits + template/image readiness
3. backend creates pod + per-instance service
4. frontend polls `/user/pods`
5. stage moves toward running as scheduler/runtime progress

## Stop/restart flow

- stop sets non-running state and halts VM process
- restart re-creates runtime resources and returns to pending/building/starting/running stages

## Operational implications

If status remains `Pending` for long durations, inspect:

- node allocatable CPU/memory
- PVC provisioning/events
- taints/selectors/affinity
- storage pressure and scheduler events

Related page:

- [Troubleshooting](Troubleshooting)
