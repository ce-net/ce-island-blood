# `cell:ce.island@1.0.0` — Native Mac Dynamic Island Capability Cell

- **URI:** `ce://island`
- **Protocol:** `CE-ISLAND-CAP-1.0`
- **Engine:** Pure Blood `0.0.26` (16-worker concurrent HTTP/1.1, zero Python/Node runtime)
- **License:** `MIT OR Apache-2.0`
- **Scope:** `CE-SCOPE-20` (loopback-only behind PQC `ce-scale`)

## Endpoints
- `GET /.well-known/ce-capability.json` — capability manifest
- `GET /api/health` — liveness & active pill count
- `GET /api/island/state` — priority-ordered, TTL-pruned active pills for native macOS `Foreman Island.app`
- `POST /api/island/publish` — capability-gated (`Right.IslandPublish`) pill publish/upsert; strictly rejects `http://`, `https://`, `127.0.0.1`, `localhost`, secrets, and passkey-locked actions fail-closed
- `DELETE /api/island/<pill_id>` — capability-gated (`Right.IslandDismiss`) dismissal
- `GET /api/verify-deny` — fail-closed security probe (returns `403 MissingGrant` without `Right.IslandPublish`)
- `GET /` — Twinton Observatory preview & test console

## Passkey Locks
`Pay`, `SignLegal`, `PermanentDelete`, and `ExternalSend` are unconditionally rejected fail-closed and redirected to `ce://approve`.
