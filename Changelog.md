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

- Prompt vs. code snippet, token counts, favorites, import/export, usage
  tracking, views, keyboard shortcuts, stats, tags → **[[User Guide]]**
- Two-way sync and the self-hosted server → **[[Syncing]]**
- Auto-updater, first-run setup, backups → **[[User Guide]]** (desktop sections)
- Schema changes (e.g. the `kind`, `uuid`, `deleted` columns) → **[[Data Storage]]**
- API routes, Tauri commands, and the `Snippet` / `SyncRecord` shapes →
  **[[API and Commands]]**
