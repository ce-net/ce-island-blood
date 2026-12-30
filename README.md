# `ce-island-blood` (`cell:ce.island@1.0.0`)

Standalone Pure Blood `0.0.26` capability cell exposing **`ce://island`** (`CE-ISLAND-CAP-1.0`) so any `ce://` app (`ce://trana`, `ce://foreman`, `ce://market`, `ce://maps`, `ce://content-factory`, `ce://dungeon`) can publish live, prioritized, expiring Dynamic Island pills for the native macOS `Foreman Island.app` notch client.

- **License:** `MIT OR Apache-2.0`
- **Protocol:** `CE-ISLAND-CAP-1.0`
- **Concurrency:** 16 workers (`std.tasks.PoolTasks` + `std.sync.Channel<std.os.Fd>` + `Shared<Mutex<IslandStore>>`)
- **Fail-Closed Security:**
  - `POST /api/island/publish` and `DELETE /api/island/<pill_id>` strictly require valid `X-Ce-Cap` grants (`Right.IslandPublish` / `Right.IslandDismiss`) and honor app-scoped attenuation (`ce://<slug>`), expiration, and revocation.
  - Strictly rejects non-`ce://` URIs (`http://`, `https://`, `127.0.0.1`, `localhost`, `:7780`, `..`, `%2e`, control chars) fail-closed.
  - Rejects all 10 secret token families fail-closed (never stored in notch pills).
  - Unconditionally denies Leif's 4 personal-signature passkey locks (`Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend` -> `ce://approve`).
- **Native macOS Hook:** See [docs/SWIFT_HOOK.md](docs/SWIFT_HOOK.md) for the verified `Foreman Island.app` inspection and 5-line Swift hook.
