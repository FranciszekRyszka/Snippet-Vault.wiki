# Changelog

The complete, authoritative changelog lives in the repository:
**[CHANGELOG.md](https://github.com/FranciszekRyszka/Snippet-Vault/blob/main/CHANGELOG.md)**
(Keep a Changelog format, one section per released version). Every tagged
version also has a **[GitHub Release](https://github.com/FranciszekRyszka/Snippet-Vault/releases)**
with signed desktop installers and the updater `latest.json`.

This page is a high-level tour of the **major changes** across releases. For the
full per-version detail, follow the links above.

## Highlights by release

| Version | Date | Headline changes |
| --- | --- | --- |
| **4.2.1** | 2026-12-14 | **macOS builds are signed with a stable certificate**, so the Local Network permission survives updates (fixes [#29](https://github.com/FranciszekRyszka/Snippet-Vault/issues/29)). 4.2.0 was meant to be the first signed version, but its certificate import failed silently. **One-time step:** after updating, switch SnipVault off and on under System Settings → Privacy & Security → Local Network. The release build now fails instead of shipping ad-hoc builds, and checks the app's signature before publishing. |
| **4.2.0** | 2026-12-13 | **Optional library encryption, a fix for macOS LAN sync, and a broad security pass.** The local library can be **encrypted at rest** (SQLCipher, AES-256) from **Settings → Encryption**, with a random key kept in the system keychain, so there's no password to remember. Backups of an encrypted library are encrypted too. When macOS blocks sync to a LAN server (`os error 65`), the error explains the fix and has an **Open Local Network settings** button. Signing macOS builds with a stable certificate was set up but didn't apply to this release's builds; fixed in 4.2.1. Security: the AI key, file paths and the sync token no longer reach the webview, each window gets only the commands it needs, the CSP has no `'unsafe-inline'` scripts, the sync server gets input limits, security headers and protection for unauthenticated mode, and its Docker image is hardened (read-only, no npm, Debian updates, Trivy scanning). Node 26 for the server and CI, TypeScript 7, Tauri 2.13. |
| **4.1.0** | 2026-10-23 | **Security release. Update your sync server.** Next.js 16.4.2 fixes two critical **unauthenticated remote code execution** advisories and a DoS, so pull the new server image. Rust TLS certificate validation is fixed. The auth rate limit can no longer be bypassed with a forged `X-Forwarded-For`. Release-pipeline actions are pinned to commit SHAs. `install.sh` and the desktop config file get stricter permissions. Plus small defence-in-depth fixes: markdown link scheme check, the `?sort=` lookup, and no `X-Powered-By` header. |
| **4.0.2** | 2026-10-18 | **Sync connection diagnostics.** When the desktop app can't reach the sync server, the error now says which step failed: DNS lookup, TCP connect to each resolved address, or the HTTP request with its full error chain. Before, it only said "error sending request for url". Causes like a macOS Local Network block, a wrong DNS answer, or a proxy are now visible. |
| **4.0.1** | 2026-10-18 | **macOS sync fix & security updates.** The desktop app now declares macOS **Local Network** access, so it asks for permission instead of being silently blocked from a sync server on your LAN (seen on macOS 27 even when the server worked in a browser). "Couldn't reach the server" errors now show the underlying cause. Dependency security updates: Next.js 16.3.8 (server) and patched Rust networking/TLS crates; the updater no longer bundles the unused `zip` crate. |
| **4.0.0** | 2026-08-15 | **Faster search, a real code editor, and an optional AI assistant.** Search now runs on a **full-text index (FTS5)** — fast at any size and it now **searches the prompt body**, not just the title/tags. Editing a **code snippet** uses a **syntax-highlighting editor** (CodeMirror). An opt-in, bring-your-own-key **AI assistant** adds **Improve / Suggest title / Suggest tags** in the prompt editor (desktop; key stored in the OS keyring). Plus **conflict visibility** (a sync that overwrites your local edit now saves the old version to History instead of dropping it), **import from Claude & Gemini** exports, **per-prompt emoji icons**, and a **configurable backup frequency**. Server: a public token-free **`GET /api/version`**. _(At-rest encryption arrived in 4.2.0.)_ |
| **3.6.0** | 2026-08-15 | **Collections & ChatGPT import.** Group your library with **collections** (folders): give each prompt a single free-form label (with autocomplete over ones you already use), then narrow the list with a **collection filter** in the toolbar. And **import your ChatGPT history** — drop a ChatGPT data export (`conversations.json`) and each conversation becomes a prompt (its title plus the first user message), tagged `chatgpt` and filed into a **ChatGPT** collection so the whole import is easy to review. The collection is a sync-safe field that travels through export/import. |
| **3.5.5** | 2026-08-14 | **Per-prompt color, templates, split diff, and self-host polish.** Tag prompts with a **color** for fast scanning; mark entries as **templates** and start a new prompt from one via a dropdown beside **New**; a **Split** (side-by-side) view in the History diff; an **import-time duplicate** heads-up; **per-field variable hints** (`{{topic\|what to write about}}`); desktop **Trash auto-purge** (clear old deleted items on a schedule) and **per-device names** ("Last edited on <device>"); and a **one-command server installer** (`install.sh`) plus a Portainer/Unraid stack. |
| **3.4.0** | 2026-08-11 | **Markdown library export, background auto-sync, version compare & bulk tagging.** Export the whole library as one readable `.md` document (Settings → Library). Opt into **background auto-sync** on an interval (Settings → Sync server) on top of startup/manual sync. In a prompt's **History**, diff a past version against the current one **or any other version**. And in **selection mode**, a new **Tag** action adds a tag to every selected entry at once. |
| **3.3.0** | 2026-08-11 | **Linked prompts & duplicate detection.** Reference another prompt by title with `[[Its title]]`; the detail view shows **Links to** (click to open) and **Referenced by** (backlinks). And the **Usage insights** panel gains **Possible duplicates**, grouping entries whose content is effectively identical so you can tidy up. Both are prompt-only and derived from the text — nothing to store. |
| **3.2.0** | 2026-08-11 | **Typed variables & defaults** — a prompt's `{{placeholders}}` can declare a type and a default value inline, so the fill-in dialog shows the right control: `{{tone:select(formal,playful)}}` a dropdown, `{{notes:multiline}}` a text area, `{{when:date}}` a date picker, `{{count:number}}` a number field, and `{{topic=AI safety}}` a pre-filled default. Plain `{{name}}` is unchanged; the definition travels with the prompt through export/sync. Also fixes a startup hydration-mismatch console error in the syntax-highlight theme. |
| **3.1.0** | 2026-08-11 | **Tray quick-capture (desktop)** — SnipVault now lives in the system tray and answers a **global hotkey** (default **Ctrl/⌘+Shift+V**) that pops up a small always-on-top window from anywhere: **Capture** (paste/type → save) or **Find & copy** (fuzzy-search → clipboard). Closing the pop-up hides it; the tray menu offers Quick capture / Open / Quit. Configure or disable it in **Settings → Quick capture**. Desktop-only; web app and sync unaffected. |
| **3.0.1** | 2026-08-11 | **nginx and Traefik reverse-proxy examples** for HTTPS, alongside the existing Caddy option — pick whichever proxy you prefer. Commented, ready-to-enable services in `docker-compose.yml` plus a new `nginx.example.conf`, all documented in `docs/self-hosting.md`. |
| **3.0.0** | 2026-08-11 | **Multi-user sync server** — set `SNIPVAULT_TOKENS=alice:tokA,bob:tokB` and each user gets a **private vault** (`data/users/<user>/snippets.db`) keyed by their own token; structurally isolated, desktop app unchanged, single-user servers keep working as before. Plus server **hardening**: an auth **rate-limit** (429 on repeated failed attempts), a richer per-user **`/api/status`** endpoint, and a ready-to-enable **Caddy/HTTPS** compose profile. |
| **2.15.1** | 2026-08-10 | **UI tidy-up** — **Import**, **Export**, **Trash**, and the **accent-colour** picker moved from the header into **Settings** (new **Library** and **Appearance** sections). Settings is now available in the web app too. No behaviour changes. |
| **2.15.0** | 2026-08-10 | **Global tag manager** — rename, merge, or delete a tag across the whole library in one step; a **"Run in…" launcher** that copies a prompt and opens it in ChatGPT / Claude / Gemini / AI Studio (or a custom target you add); and **live highlighting of `{{placeholders}}`** in the detail view. |
| **2.14.0** | 2026-08-10 | **Multi-select bulk actions** — a **Select** mode with per-entry checkboxes and a bottom bar to pin/unpin, set kind (prompt/code), export, or delete many entries at once. |
| **2.13.0** | 2026-08-10 | **Markdown preview for prompts** — a **Raw / Preview** toggle in the detail view that renders a prompt's Markdown (headings, bold/italic, code, links, lists…) with a built-in, safe renderer. |
| **2.12.0** | 2026-08-10 | **Export as Markdown (.md)**, **keyboard navigation** (j / k / ↑ / ↓ to move a highlight, Enter to open), and a **hover preview** in list view. |
| **2.11.0** | 2026-08-10 | **Empty Trash** and **Restore all** in the Trash view — emptying is sync-safe (it blanks the content but keeps the deletion tombstone). |
| **2.10.0** | 2026-08-09 | **Saved searches (views)** — save a filter combo and re-apply it in one click; and **accent themes** (blue, violet, emerald, rose, orange, teal). |
| **2.9.0** | 2026-08-09 | **Duplicate a prompt**, a **usage insights** panel (most/recently/never used), **drag-and-drop import** (JSON / .md / .txt, multi-file), and **Copy as Markdown**. |
| **2.8.0** | 2026-08-09 | **Diff view in prompt history** — expand a past version to see a line-by-line diff (`+N −M`) against the current one. |
| **2.7.0** | 2026-08-09 | **Prompt history (versioning)** — every edit records the previous version; preview and **Restore** from a **History** section. Local to each database (not synced). |
| **2.6.0** | 2026-08-09 | **Whole-database backup & restore** (desktop) — a stable Backups folder of consistent timestamped snapshots, validated one-click restore, and opt-in backup-on-launch. **Sync token moved to the OS credential store** (Keychain / Credential Manager / Secret Service). |
| **2.5.0** | 2026-08-09 | **Command palette** (Ctrl/⌘-K) to fuzzy-find and copy any entry; a **kind quick-filter** (All / Prompts / Code); **sort options** (Newest / Most used / Recently used / A–Z); and **remembered last-used variable values**. |
| **2.4.0** | 2026-08-09 | **Prompt variables** — `{{placeholders}}` you fill in when copying; **whole-library export / import** that merges by entry id (re-import updates instead of duplicating); a **Trash** view to restore deleted entries; a header **sync status indicator** (last-synced time, spinner, retry); and an automated **test suite + CI** (unit + HTTP integration). |
| **2.3.3** | 2026-08-07 | Download/import confirmations are easier to spot: a **distinct color**, they name **where the file was saved**, and they **stack** (up to three) instead of replacing one another. |
| **2.3.2** | 2026-08-06 | Download/import confirmation becomes a **rounded popup at the bottom of the screen**; a token-protected sync server now serves a small **status page** at its root instead of a non-functional UI. |
| **2.3.1** | 2026-07-26 | Header create button now reads **"New Prompt/Snippet"**; **exporting a prompt/snippet shows a download confirmation** toast instead of saving silently. |
| **2.3.0** | 2026-07-26 | **Entry kind: prompt vs. code snippet.** Mark each entry as a prompt or a code snippet; the ~token estimate is hidden for code, where it isn't meaningful. |
| **2.2.2** | 2026-07-25 | **Security hardening** of the self-hosted sync server and desktop sync (size/record caps, incoming-record sanitization, stricter production token gate). |
| **2.2.1** | 2026-07-24 | Sync works with servers on **non-default ports**; several **self-hosting/container fixes** (health check, logging, GHCR-based compose). |
| **2.2.0** | 2026-07-24 | **Two-way incremental sync** — edits and deletions converge across machines via per-record UUIDs and soft-delete tombstones (newest edit wins). |
| **2.1.0** | 2026-07-23 | **Self-hosted sync server** and desktop **remote mode**. |
| **2.0.2** | 2026-07-10 | **Choose the database location** during first-run setup. |
| **2.0.1** | 2026-07-04 | Fixed 33 audited bugs; hardened web/desktop runtime parity. |
| **2.0.0** | 2026-07-03 | **Token counts**, **model/target metadata** + filter, **favorites filter**, **undo-after-delete**, **usage tracking**, and **list/detail views**. |
| **1.5.0** | 2026-07-03 | **Favorites** (pinning), **prompt import**, and **single-prompt export**. |
| **1.4.1** | 2026-07-03 | Security hardening. |
| **1.4.0** | 2026-07-02 | **In-app auto-updater** (signed updates). |
| **1.3.0** | 2026-07-02 | **Copy button**, **keyboard shortcuts**, and **library stats**. |
| **1.2.0** | 2026-07-01 | **First-run database setup** and **database backup** (desktop). |
| **1.1.0** | 2026-07-01 | **Tag autocomplete**. |
| **1.0.0** | 2026-06-14 | Initial release — local-first prompt/snippet vault (desktop + web). |

## Where features are documented

Most of the changes above have a dedicated section in the wiki:

- Prompt vs. code snippet, **prompt variables** (and remembered values), token
  counts, favorites, **command palette**, **kind filter & sort**, **saved views**,
  **prompt history & diff**, **duplicate**, **usage insights**, **Markdown
  preview**, **"Run in…" launcher**, **bulk actions**, the **tag manager**,
  **whole-library export / import**, **Markdown / .md export**, **drag-and-drop
  import**, **Trash (restore / empty)**, **accent themes**, **tray quick-capture**,
  usage tracking, views, keyboard shortcuts, stats, tags → **[[User Guide]]**
- Two-way sync, the **sync status indicator**, and the self-hosted server →
  **[[Syncing]]**
- Auto-updater, first-run setup, **whole-database backup & restore** →
  **[[User Guide]]** (desktop sections)
- Schema (e.g. the `kind`, `uuid`, `deleted` columns) and the
  **`snippet_revisions`** history table → **[[Data Storage]]**
- API routes (incl. `/api/tags`, `/api/snippets/:id/revisions`,
  `/api/snippets/purge`), Tauri commands, and the `Snippet` / `SyncRecord` shapes
  → **[[API and Commands]]**
- The automated **test suite and CI** (unit + HTTP integration) →
  **[[Continuous Integration]]**
