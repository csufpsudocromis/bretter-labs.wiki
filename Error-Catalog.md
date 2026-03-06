# Error Catalog

This page maps common UI/API errors to root causes and direct fix steps.

Last reviewed: March 6, 2026.

## Startup, connect, and upload errors

### `{"detail":"container connect proxy failed: ('Connection aborted.', RemoteDisconnected('Remote end closed connection without response'))"}`

Where seen:

- User connect tab or API response while opening container lab

Likely causes:

- Target container process exited/crashed
- Service endpoint exists but app is not actually accepting connections yet
- Protocol mismatch (HTTP vs HTTPS upstream)

Fix steps:

1. Check container pod status and restart count.
2. Check backend connect proxy logs.
3. Verify template port and readiness settings match the app.
4. Retry after status is `Running` (not `Starting`).

Verify:

```bash
kubectl -n labs get pods | rg '^ct-'
kubectl -n labs logs deploy/bretter-backend --tail=400 | rg -i 'container connect proxy|upstream|websocket|error'
```

### `failed to normalize image format`

Where seen:

- `/admin/images` upload flow

Likely causes:

- Unsupported/corrupt source image
- Source file extension does not match actual disk format

Fix steps:

1. Validate source image with `qemu-img info`.
2. Re-export or re-convert image from source hypervisor.
3. Re-upload after validation.

Verify:

```bash
qemu-img info <image-file>
kubectl -n labs logs deploy/bretter-backend --tail=400 | rg -i 'normalize|convert|upload|error'
```

### `failed to convert qcow to raw`

Where seen:

- VM image finalization

Likely causes:

- Disk full on node/PVC
- Corrupted qcow/qcow2 source

Fix steps:

1. Check nodefs/PVC free space.
2. Validate image integrity.
3. Re-run upload/finalize.

Verify:

```bash
kubectl -n labs get pvc
kubectl describe nodes | rg -n 'DiskPressure|nodefs|imagefs'
kubectl -n labs logs deploy/bretter-backend --tail=400 | rg -i 'convert|qcow|raw|error'
```

### `You already have a virtual lab running. Delete the current lab before starting a new one.`

Where seen:

- User start flow for VM/container templates

Meaning:

- Single active lab policy blocked a second launch

Fix steps:

1. Delete the existing running/pending lab.
2. Start a new lab after cleanup completes.

Verify:

```bash
kubectl -n labs get pods | rg '^vm-|^virt-launcher-|^ct-'
```

### Status stuck as `Pending` with reason `waiting for available resources`

Where seen:

- User running lab status

Likely causes:

- CPU/memory/nodefs pressure
- Template/cluster concurrency limit reached

Fix steps:

1. Check scheduler events and node pressure.
2. Reduce active workloads or increase cluster capacity.

Verify:

```bash
kubectl -n labs get pods
kubectl -n labs describe pod <pod-name>
kubectl describe nodes | rg -n 'Pressure|Allocatable|Capacity'
```

### `/admin/settings/storage`: `StorageClass <name> lookup failed: Forbidden`

Where seen:

- Storage validation tile

Likely cause:

- Backend service account lacks permission to read StorageClass objects

Fix steps:

1. Grant cluster role for `storageclasses` get/list/watch.
2. Re-check storage validation page.

Verify:

```bash
kubectl auth can-i get storageclasses --as=system:serviceaccount:labs:default
kubectl get storageclass
```

### Connect page shows `invalid token`

Where seen:

- Login/connect flows

Likely causes:

- Expired or missing auth/connect cookies
- Frontend/backend URL scheme mismatch

Fix steps:

1. Re-login in a fresh browser tab.
2. Confirm app/API use same host/scheme expectations.
3. Confirm cookie security/samesite config for your deployment path.

Verify:

```bash
kubectl -n labs logs deploy/bretter-backend --tail=300 | rg -i 'invalid token|auth|cookie|connect'
```

## Related pages

- [Troubleshooting](Troubleshooting)
- [Connect Flow Deep Dive](Connect-Flow-Deep-Dive)
- [Storage Capacity Playbook](Storage-Capacity-Playbook)
