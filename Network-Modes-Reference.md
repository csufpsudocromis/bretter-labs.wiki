# Network Modes Reference

This page documents VM/container template network modes, behavior, and recommended defaults.

Last reviewed: March 6, 2026.

## Summary

Network mode is applied per template at launch time.

- VM templates support: `bridge`, `none`, `isolated`, `unrestricted` (`host` is treated as `unrestricted`)
- Container templates support: `bridge`, `none`, `isolated`, `unrestricted`

For `unrestricted`, no per-instance NetworkPolicy is enforced.

## Mode behavior

### `bridge` (recommended default)

Behavior:

- Ingress: app/connect ports allowed
- Egress: DNS (53 TCP/UDP), HTTP (80), HTTPS (443)

Best for:

- Most web-based lab scenarios

Risk:

- Allows internet egress on 80/443 by design

### `isolated`

Behavior:

- Ingress: app/connect ports allowed
- Egress: denied

Best for:

- Strictly isolated labs with no outbound dependency

Risk:

- Apps needing package repos or external APIs will fail startup/runtime

### `none`

Behavior:

- Equivalent to isolated egress policy behavior in current implementation

Best for:

- Explicit no-egress policy requirements

Risk:

- Same as isolated; external dependency checks fail unless disabled

### `unrestricted`

Behavior:

- Removes per-instance NetworkPolicy controls

Best for:

- Trusted/internal testing where strict egress policy is not needed

Risk:

- Largest blast radius; bypasses egress restrictions

## Recommendations

- Use `bridge` as the default for most templates.
- Use `isolated`/`none` for high-control labs after verifying no external dependencies.
- Reserve `unrestricted` for controlled admin/trusted environments only.
- Document per-template network intent in template description.

## Validation commands

```bash
kubectl -n labs get networkpolicy
kubectl -n labs describe networkpolicy <policy-name>
kubectl -n labs get pods -o wide | rg '^vm-|^ct-'
```

## Related pages

- [Template Best Practices](Template-Best-Practices)
- [Troubleshooting](Troubleshooting)
