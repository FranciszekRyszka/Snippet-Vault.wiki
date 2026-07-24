# Syncing across computers

*(added in v2.2.0)*

SnipVault can keep **one library in sync across several computers** through a small server you host yourself (a homeserver, NAS, or spare PC). Each desktop app keeps its **own local database** and reconciles with the server, so your snippets are always available — even offline — and every machine converges on the same set.

> Syncing is entirely **opt-in and per-machine**. With no server configured, SnipVault behaves exactly as before: a purely local library, no network, no account.

## How it works

Every snippet has a stable id (a `uuid`) and a last-modified time, so the *same* snippet is recognised across machines. On each sync the app makes a single request that pushes its records and pulls the server's, and both sides converge:

- **Both directions merge.** Snippets that exist on only one side are copied to the other — the result is the **union** of everything.
- **Newest edit wins.** If the same snippet was changed on two machines, the one with the most recent `updated_at` is kept (the older edit is overwritten).
- **Deletes propagate.** Deleting a snippet marks it as removed (a *tombstone*) rather than erasing it; that flag syncs, so the snippet disappears everywhere and can't be silently resurrected by a machine that still had a copy.

Sync runs automatically **on app startup** (when a server is configured) and on demand via **Settings → Sync now**. Between syncs you keep working against your local copy.

See [[Data Storage]] for the `uuid`/`deleted` schema and [[API and Commands]] for the `/api/sync` endpoint and the desktop sync commands.

## Connecting a desktop app to a server

1. Open **Settings** (gear icon), or choose **Connect to a sync server** on the first-run screen of a fresh install.
2. Enter the server URL (e.g. `http://192.168.1.50:3000`) and the access token.
3. **Test & save.** The app verifies the server, stores it, and runs a first sync — pulling the server's snippets into this machine's local library.

Repeat on every machine with the same URL and token. To stop syncing, use **Remove server** in Settings; your local library is left untouched.

## Running the server

The server is the SnipVault web app in a container. Quick start with Docker on the host:

```bash
git clone https://github.com/FranciszekRyszka/Snippet-Vault.git
cd Snippet-Vault
cp .env.example .env      # set SNIPVAULT_TOKEN to a long random value
docker compose up -d
```

It listens on port **3000** and stores its database in the `snipvault-data` volume. A prebuilt image is also published to **`ghcr.io/franciszekryszka/snippet-vault`** (see [[Continuous Integration]]).

Full instructions — a bare Node + systemd alternative, TLS via a reverse proxy, and security notes — are in [**`docs/self-hosting.md`**](https://github.com/FranciszekRyszka/Snippet-Vault/blob/main/docs/self-hosting.md) in the repo.

## Monitoring the server

The `docker-compose.yml` is set up so you can see the server's health and read its logs without extra configuration.

### Health check

The container runs a built-in **health check** against `/api/health` (which also confirms the database is readable). Docker reports the result in `docker ps` under `STATUS` as `(healthy)` / `(unhealthy)`:

```bash
docker ps
# ... snipvault ... Up 2 minutes (healthy) ...

# just the health state:
docker inspect --format '{{.State.Health.Status}}' snipvault
```

Details of the check (interval 30s, a 20s start-up grace period, 3 retries):

- Because `/api/health` sits behind the token gate, the check sends the same `SNIPVAULT_TOKEN` from the container's environment.
- It uses **Node** (always present in the image) rather than `curl`/`wget`, which the slim runtime image doesn't include.

### Logs

The app logs to **stdout** using Docker's `json-file` driver with rotation (`max-size: 10m`, `max-file: 3`), so logs stay bounded and are readable by any Docker log viewer:

```bash
docker logs -f snipvault          # follow the logs
docker compose logs -f snipvault  # same, via compose
```

**[Dozzle](https://dozzle.dev/)** and similar web log viewers work out of the box — they read the Docker socket, so once running they'll list the `snipvault` container and stream its logs. `docker-compose.yml` includes an optional, **commented-out `dozzle` service**: uncomment it to run Dozzle alongside SnipVault, then open `http://<this-host>:8080`. (You typically run one Dozzle per host, so skip it if you already have one.)

## Access control

Access is protected by a **bearer token** you choose (`SNIPVAULT_TOKEN`). It's required on every `/api` request, checked in constant time by [`proxy.ts`](https://github.com/FranciszekRyszka/Snippet-Vault/blob/main/proxy.ts). **Always set it on a real deployment** — with no token the API is open to anyone who can reach the server.

Traffic is plain HTTP, which is fine on a trusted LAN. To expose the server more widely, put a reverse proxy (Caddy, nginx, Traefik) in front to terminate HTTPS and point the app at the `https://` URL.

## Good to know

- **Keep clocks roughly in sync.** "Newest wins" compares each machine's clock; a badly-wrong clock could let a stale edit win. On a normal LAN this is a non-issue.
- **Editing the same snippet on two *offline* machines** before they next sync keeps only the most recent version — the other edit is lost. Sync often to avoid surprises.
- **First launch of v2.2.0 upgrades the local database in place** (adds the `uuid`/`deleted` columns and backfills). This is automatic and lossless, but it means a v2.2.0 database shouldn't be opened by an older v2.1.0 build afterward.
- **History:** v2.1.0 shipped a live "remote mode" (the app talked to the server directly, no local copy). v2.2.0 **replaced** it with the local-first two-way sync described here.
