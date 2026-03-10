# Setup Script

The setup script (`scripts/setup.sh`) is the authoritative installer/renderer for Kubernetes deployments.

## File

- `scripts/setup.sh`

## What it does

At a high level the script:

1. Validates configuration inputs and prerequisites.
2. Determines control node and external host defaults.
3. Optionally builds/pushes/preloads images.
4. Configures storage prerequisites and manifests.
5. Installs/validates dependencies (CDI, metrics-server, monitoring stack).
6. Renders and applies app manifests.
7. Applies supporting objects (TLS secret, pull secrets, cleanup jobs, etc.).

## Execution phases

### Phase 1: validation

- validates scheme, TLS options, numeric thresholds, networking mode, and storage guardrails
- checks Kubernetes access and target namespace readiness

### Phase 2: image handling

Depending on flags:

- `LOAD_LOCAL_IMAGES=1`: build local images and import into node runtime
- `PUSH_IMAGES=1`: push backend/frontend/runner images to registry
- `CREATE_PULL_SECRET=1`: create/update `ghcr-creds` in target namespace

### Phase 3: platform services

Optional automated installations:

- CDI (`INSTALL_CDI=1`)
- metrics-server (`ENABLE_METRICS_SERVER=1`)
- monitoring stack (`ENABLE_MONITORING=1`)

### Phase 4: manifest render/apply

- renders `deploy/app.yaml` placeholders
- applies core app workloads and services
- applies golden-images storage manifests based on flags

### Phase 5: operational automations

Optional:

- cleanup cron automation (`ENABLE_AUTOCLEANUP=1`)
- storage and disk-pressure guardrails
- Longhorn tuning profiles

## Common command patterns

### Standard deploy

```bash
./scripts/setup.sh
```

### Pin control node and external host

```bash
CONTROL_NODE=<CONTROL_NODE_NAME> NODE_EXTERNAL_HOST=<NODE_EXTERNAL_HOST_OR_FQDN> ./scripts/setup.sh
```

### Push tagged images and deploy

```bash
PUSH_IMAGES=1 \
BACKEND_IMAGE=ghcr.io/csufpsudocromis/bretter-backend:<tag> \
FRONTEND_IMAGE=ghcr.io/csufpsudocromis/bretter-frontend:<tag> \
RUNNER_IMAGE=ghcr.io/csufpsudocromis/win-vm-runner:<tag> \
./scripts/setup.sh
```

### Use explicit VM clone class

```bash
VM_STORAGE_CLASS=longhorn-r1 ./scripts/setup.sh
```

## Full variable list

The complete setup env variable matrix (all variables + defaults) is maintained in:

- [Setup Environment Reference](Setup-Environment-Reference)

## Notes

- Script behavior is optimized for Ubuntu/Debian hosts.
- Prefer rerunning setup for drift correction instead of manual YAML edits.
- For production changes, pin image tags and keep a rollout log.
