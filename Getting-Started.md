# Getting Started

This page gives the fastest path to a working Bretter Labs cluster deployment.

## Prerequisites

Minimum:

- Kubernetes cluster access (`kubectl get nodes` works)
- Linux host with Bash to run setup (Ubuntu/Debian recommended)
- outbound access to required registries and manifests

Recommended host tooling:

- `kubectl`
- `python3`
- `git`
- `podman` (setup can install when needed)

## Quick deploy

```bash
git clone https://github.com/csufpsudocromis/bretter-labs.git
cd bretter-labs
./scripts/setup.sh
```

By default this deploys into namespace `labs` with TLS enabled and NodePort exposure.

## Verify deployment

```bash
kubectl -n labs get deploy bretter-backend bretter-frontend
kubectl -n labs get pods -o wide
kubectl -n labs get svc bretter-backend bretter-frontend
```

Expected defaults:

- frontend NodePort: `30073`
- backend NodePort: `30080`

## Access

- UI: `https://<NODE_EXTERNAL_HOST>:30073`
- API: `https://<NODE_EXTERNAL_HOST>:30080`

Default bootstrap admin:

- username: `admin`
- password: `admin`

The app forces password change on first login.

## First-time admin workflow

1. Sign in as admin and change password.
2. Upload image(s) under Admin -> Images.
3. Create template(s) under Admin -> Templates.
4. Enable templates.
5. Validate user launch path from User view.

## Typical first-time setup command

```bash
NAMESPACE=labs \
NODE_EXTERNAL_HOST=<your-node-ip-or-dns> \
CONTROL_NODE=<control-plane-node-name> \
VM_STORAGE_CLASS=longhorn-r1 \
./scripts/setup.sh
```

## Next pages

- [Deployment](Deployment)
- [Setup Script](Setup-Script)
- [Configuration](Configuration)
