# Connect Flow Deep Dive

Container connect flow and token/cookie transitions.

Last reviewed: March 6, 2026.

## Flow summary

1. User is authenticated by session cookie.
2. UI requests one-time connect grant token.
3. Browser opens connect URL.
4. Backend consumes grant token and mints connect session cookie.
5. HTTP proxy and websocket proxy use connect session cookie.
6. Idle bridge script is injected for activity/prompt behavior.

## Token and cookie model

- Auth cookie: regular app session (`HttpOnly`)
- Connect grant cookie: one-time, short-lived
- Connect session cookie: short-lived session for connect path

Grant cookie is deleted after session cookie issuance.

## Sequence diagram

```mermaid
sequenceDiagram
  participant U as User Browser
  participant FE as Frontend
  participant BE as Backend API
  participant CT as Container Pod Service

  U->>FE: Click Connect
  FE->>BE: POST /user/containers/{id}/connect-token
  BE-->>U: Set-Cookie blabs_connect_grant + connect_url
  U->>BE: GET /user/containers/{id}/connect/
  BE->>BE: consume grant token
  BE-->>U: Set-Cookie blabs_connect_session (grant removed)
  BE->>CT: Proxy HTTP request
  CT-->>BE: App response
  BE-->>U: Proxied app response (+ idle bridge script)
  U->>BE: WS /user/containers/{id}/connect/{path}
  BE->>CT: Upstream websocket
  CT-->>U: Interactive stream
```

## Common failure points

### Missing/expired connect cookie

Typical error:

- `missing connect token`
- `invalid connect session`

Action:

- Re-open connect from user panel (new connect token issuance).

### Upstream unavailable

Typical error:

- `container connect proxy failed: ...`

Action:

- Confirm container pod is running and app port is listening.
- Confirm template port/protocol matches app.

### Origin/scheme mismatch

Symptoms:

- Connect works intermittently
- Browser console shows origin mismatch warnings

Action:

- Keep public scheme/host consistent across frontend/backend/access URLs.

### Websocket handshake failures

Action:

- Check backend logs for websocket proxy errors.
- Confirm session cookie still valid and attached on ws requests.

## Verification commands

```bash
kubectl -n labs logs deploy/bretter-backend --tail=500 | rg -i 'connect|proxy|websocket|token|cookie|error'
kubectl -n labs get pods | rg '^ct-'
```

## Related pages

- [Error Catalog](Error-Catalog)
- [Troubleshooting](Troubleshooting)
