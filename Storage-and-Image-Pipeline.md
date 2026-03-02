# Storage and Image Pipeline

This page documents image ingestion, storage classes, and clone-backed VM disk workflows.

## Storage domains

### Golden image storage

- primary image repository PVC: `golden-images`
- can be provisioned as hostPath-backed or class-backed depending on setup flags

### VM instance disks

- clone-based PVC disks from image source PVC when VM clone storage class is configured
- each instance gets isolated disk PVC lifecycle

### Database storage

- Postgres data path backed by hostPath PV/PVC (control node affinity)

## Image ingestion flow

1. admin uploads image
2. CDI/DataVolume path is preferred when available
3. backend finalization/import jobs validate and normalize image metadata
4. image record tracks source PVC for clone launches

## Clone launch requirements

VM launch path expects:

- configured VM clone storage class
- image source PVC present and ready

If clone prerequisites are missing, start requests are rejected with explicit API errors.

## Warm pool behavior

Templates can define min/max pre-cloned PVC availability.

- autoscaler tracks recent launch rate
- pool refill logic maintains ready clone inventory
- launches can reserve warm PVCs to reduce startup latency

## Longhorn guidance

When Longhorn is installed, setup can tune defaults and create a clone class (for example `longhorn-r1`).

Typical recommendations for ephemeral lab disks:

- low replica count for clone class
- monitor nodefs/PVC pressure
- keep cleanup automation enabled

## Useful commands

```bash
kubectl -n labs get pvc
kubectl -n labs get dv
kubectl -n labs get jobs
kubectl -n labs describe pvc <name>
```

## Common failure points

- insufficient free capacity
- storage class mismatch between image source and clone class
- delayed PVC binding or attach/mount errors
- stale upload artifacts from interrupted workflows

Related pages:

- [Setup Script](Setup-Script)
- [Monitoring and Alerts](Monitoring-and-Alerts)
- [Troubleshooting](Troubleshooting)
