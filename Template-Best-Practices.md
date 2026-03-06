# Template Best Practices

Practical defaults for stable VM/container templates.

Last reviewed: March 6, 2026.

## VM templates

### Sizing

- Start with realistic minimum CPU/RAM per workload.
- Avoid over-requesting resources to reduce pending incidents.

Baseline examples:

- Lightweight Linux lab: 2 vCPU / 2-4 GB RAM
- General Windows lab: 2-4 vCPU / 4-8 GB RAM

### Network mode

- Default to `bridge` unless isolation requires no egress.
- Use `isolated`/`none` only when template does not need outbound deps.

### Disk and image

- Keep golden image clean and fully shut down before capture.
- Use pre-clone warm pool for popular templates.

### Idle timeout

- Set explicit idle timeout aligned with session policy.
- Validate idle prompt/cleanup behavior after template changes.

## Container templates

### Sizing

- Set CPU in full cores and memory based on observed steady-state + startup peak.
- Keep request/limit decisions consistent across templates.

### Readiness

- Prefer HTTP readiness checks when app has stable health endpoint.
- Set expected status code and optional success path.
- Tune startup timeout per app initialization behavior.

### Dependencies

- Use dependency checks for DB/redis/external services.
- Ensure host:port checks reflect actual service DNS and ports.

### Network mode

- Use `bridge` default.
- Move to `isolated`/`none` only for intentionally closed labs.

### Security

- Enable non-root and read-only rootfs where image supports it.
- Avoid unnecessary privileged patterns.

## Concurrency and user experience

- Keep template concurrency limits aligned with node capacity.
- Surface clear status transitions: queued -> building -> starting -> running.
- Only enable connect when readiness is met.

## Validation checklist before enabling template

1. Start lab from clean user account.
2. Verify status progression and time-to-running.
3. Verify connect works on first attempt.
4. Verify idle timeout prompt and deletion path.
5. Verify restart/delete behavior.

## Related pages

- [Network Modes Reference](Network-Modes-Reference)
- [Post-Deploy Validation SOP](Post-Deploy-Validation-SOP)
