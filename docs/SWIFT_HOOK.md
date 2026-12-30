# Native macOS `Foreman Island.app` Integration Hook (`ce://island`)

## Verified Source Locations (Read-Only Inspection)
- **Installed app bundle:** `~/Applications/Foreman Island.app` (`CFBundleIdentifier`: `com.ce.screen-show-island`, executable: `screen-show-island`, `LSUIElement: 1`, `CEIslandWebPreview: 1`).
- **Swift reference source:** `~/dev/screen-show/crates/screen-show/assets/island-mac.swift` (non-activating `NSPanel` + `WKWebView`, hardware-input filter `eventSourceUnixProcessID == 0`, Touch ID Secure Enclave signer, loads URL from `readLine()` on line 281 and calls `web.load(URLRequest(url: url))` on line 244).
- **Pure-Rust native binary source:** `~/dev/screen-show/crates/screen-show/src/bin/screen_show_island.rs` (`SSFirstMouseWebView` + `NSPanel`, validates `http://` / `https://` at line 1768 before loading into `WKWebView`).
- **Other worktree copies present:** `~/dev/.worktrees/island-next`, `~/dev/.worktrees/island-latency`, `~/dev/.worktrees/island-detail`.

## Exact 5-Line Swift Hook (`island-mac.swift` inside `class Island`)
Paste right after `panel.orderFrontRegardless()` (line 245) in `island-mac.swift` (or invoke via `ce-open` / local `ce-scale` URL handler) so the native macOS Dynamic Island notch client consumes `ce://island/api/island/state` cleanly:

```swift
Timer.scheduledTimer(withTimeInterval: 1.5, repeats: true) { [weak self] _ in
    let p = Process(); p.executableURL = URL(fileURLWithPath: "/usr/bin/env")
    p.arguments = ["ce-scale", "open", "ce://island/api/island/state"] // PQC tunnel, zero loopback leaks
    let out = Pipe(); p.standardOutput = out; try? p.run()
    let data = out.fileHandleForReading.readDataToEndOfFile()
    if let json = String(data: data, encoding: .utf8) { DispatchQueue.main.async { self?.web.evaluateJavaScript("window.onCeIslandState && window.onCeIslandState(\(json))", completionHandler: nil) } }
}
```

## Notes
- For the Rust `screen-show-island` binary (`screen_show_island.rs`), perform the same read via `ce-scale open ce://island/api/island/state` (or register a `WKURLSchemeHandler` for `ce://` backed by `ce-scale`) on a background thread and push updates with `evaluateJavaScript("window.onCeIslandState(...)")` so Touch ID hardware-input isolation and Secure Enclave signing stay untouched.
- Never hardcode `http://127.0.0.1:7780/...` in `Foreman Island.app` or published pills.
- Note on `action_uri`: tapping a pill in the notch opens its `ce://...` action via `ce-open <action_uri>` (never raw `http://`).

## Publishing From Any `ce://` App
Any app (`ce://trana`, `ce://foreman`, `ce://market`, `ce://maps`, `ce://content-factory`, `ce://dungeon`) publishes a pill over PQC `ce-scale` using:
- Method/Route: `POST /api/island/publish` on `ce://island`
- Required Header: `X-Ce-Cap: ceg1|<id>|<subject>|ce://<app>|island.publish|<expires_at_s>` (or `net.scale:app:island`)
- Payload:
  ```json
  {
    "pill_id": "render-1080p",
    "app_uri": "ce://content-factory",
    "title": "Rendering Episode 4",
    "subtitle": "Scene 3 of 5 · H.264 1080p",
    "progress_pct": 62,
    "state": "running",
    "action_uri": "ce://content-factory",
    "ttl_s": 300
  }
  ```
- Dismiss: `DELETE /api/island/render-1080p` with `Right.IslandDismiss`.
