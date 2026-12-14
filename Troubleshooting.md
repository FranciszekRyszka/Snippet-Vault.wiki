# Troubleshooting

## App won't open on macOS ("damaged" / unidentified developer)

The build isn't signed with an Apple Developer ID, so Gatekeeper doesn't trust it. Right-click the app → **Open**, or run:

```bash
xattr -cr /Applications/SnipVault.app
```

See [[Installation]] for details.

## Windows SmartScreen blocks the installer

Unsigned build. Click **More info → Run anyway**.

## pnpm keeps trying to reinstall / crashes after moving the project

**Symptom:** running any `pnpm` command triggers a reinstall, prompts to purge `node_modules`, or crashes (e.g. `ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY`, or a libuv assertion on Windows).

**Cause:** pnpm's *isolated* `node_modules` bakes the project's absolute path into `node_modules/.modules.yaml`. If you **move or rename the project folder** after installing, the recorded path no longer matches and pnpm considers the store invalid.

**Fix:** reinstall in the new location.

```bash
rm -rf node_modules
pnpm install --frozen-lockfile
```

## Tauri build fails reading a permission file at an old path

**Symptom:** `failed to read plugin permissions: failed to read file '…\<old path>\src-tauri\target\…'` — the path is the project's **previous** location.

**Cause:** the Rust `target/` cache stores absolute paths from before the folder was moved.

**Fix:** clear the Rust build cache and rebuild.

```bash
cargo clean --manifest-path src-tauri/Cargo.toml
pnpm tauri:build
```

## `ERR_UNKNOWN_BUILTIN_MODULE: No such built-in module: node:sqlite`

**Cause:** pnpm 11 requires **Node ≥ 22.13**; you're on an older Node (e.g. 20).

**Fix:** upgrade Node to 22+. In CI, set `node-version: 22`.

## `next dev`: "Failed to benchmark file I/O … (os error 3)"

Harmless Turbopack probe warning on Windows. The dev server still starts and serves normally; you can ignore it.

## Type-check or build can't find `tsc` / native modules

Usually the same "moved folder" problem above, or a partial install. Re-run:

```bash
pnpm install --frozen-lockfile
pnpm exec tsc --noEmit
```

## Desktop app shows no data / different data than the web app

They use **separate** database files by design (see [[Data Storage]]). The web app reads `./data/snippets.db`; the desktop app reads `<local data dir>/snipvault/snippets.db`. Copy the `snippets.db` file between locations to move data.

## Sync: "Couldn't reach the server" / "Server rejected the token"

*(v2.2.0 — see [[Syncing]])*

- **Couldn't reach the server** — the URL is wrong or the server isn't running. Check the host/port and confirm `curl http://<host>:3000/api/health` responds from that machine; make sure nothing (firewall/VPN) is blocking the LAN.
- **Couldn't reach the server on macOS, but `curl` / the browser work** — macOS **Local Network** privacy is blocking SnipVault (Terminal and your browser have their own grant). Open **System Settings → Privacy & Security → Local Network** and switch **SnipVault** on. Versions before **v4.0.1** didn't declare Local Network access, so newer macOS (macOS 27) could block them without ever asking — update to v4.0.1+ and click **Allow** when prompted. Since v4.0.1 the error message also includes the underlying network error.
- **macOS, from v4.2.0: Open Local Network settings** — when sync fails with `os error 65`, the error in Settings (and in the first-run setup) has a button that opens the right pane; switch **SnipVault** off and on there. Up to v4.2.0 builds were only ad-hoc signed, so an update could silently drop the permission ([#29](https://github.com/FranciszekRyszka/Snippet-Vault/issues/29)). **v4.2.1** is the first version signed with a stable certificate: after updating to it, switch SnipVault off and on once; later updates keep the permission.
- **Reading the diagnostic (v4.0.2+)** — the error ends with `DNS … · TCP <ip:port>: … · HTTP: …`. A DNS failure means the app gets a different answer than other apps. `TCP …: No route to host (os error 65)` on macOS means Local Network access is blocked. Toggle SnipVault off and on under **Privacy & Security → Local Network** and restart the Mac. To confirm, launch `/Applications/SnipVault.app/Contents/MacOS/SnipVault` from Terminal, which runs it under Terminal's own Local Network grant. `TCP ok` with an HTTP error points at a proxy, TLS, or the reverse proxy.
- **Server rejected the token** — the token doesn't match the server's `SNIPVAULT_TOKEN`. Re-enter it in **Settings → Sync server**. (If the server was started with no token set, the API is open and no token is required.)

On the server, check that the container is healthy and read its logs — `docker ps` (look for `(healthy)`), `docker logs -f snipvault`, or a log viewer like Dozzle. See [Monitoring the server](https://github.com/FranciszekRyszka/Snippet-Vault/wiki/Syncing#monitoring-the-server) in [[Syncing]].

## Desktop: "… is encrypted, but its key isn't in this device's keychain"

*(v4.2.0)* The library (or a backup you picked) was encrypted on another device, or the keychain entry was removed. Encrypted libraries open only with the key in the keychain of the device that encrypted them. Open it on that device, or choose another library in the setup dialog. To move prompts between devices, use sync or **Export JSON** instead of copying the encrypted file.

## Desktop build on Windows fails building OpenSSL

*(v4.2.0+)* The desktop app's SQLCipher build compiles OpenSSL, which needs a native Perl on Windows. Install [Strawberry Perl](https://strawberryperl.com/) (`winget install StrawberryPerl.StrawberryPerl`) and, if another Perl comes first on `PATH` (Git's), set `OPENSSL_SRC_PERL=C:\Strawberry\perl\bin\perl.exe`. See `docs/TAURI_BUILD.md`.

## Sync: a deleted prompt won't stay gone, or an edit reverted

Both are expected consequences of the sync rules. Deletions and edits are resolved by **most-recent `updated_at`** across machines, so a machine with a newer copy will win on the next sync. If an edit keeps reverting, one machine's clock is likely wrong — sync compares timestamps, so keep clocks roughly aligned. Deleting again (or re-editing) on the machine you consider authoritative, then syncing, resolves it.

## CI: macOS/Windows/Linux job stuck "pending" (self-hosted)

The matching runner/agent isn't online. For a laptop runner (e.g. a MacBook), it must be powered on, connected to your network/VPN, and running its runner agent. The GitLab `release` job waits for **all** build jobs, so one offline runner blocks the release.
