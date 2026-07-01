# Architecture

SnipVault is a **single frontend** that runs in two environments — a Next.js web server and a Tauri desktop shell — sharing all UI code but swapping the storage backend.

## The dual-runtime bridge

The key abstraction is [`lib/tauri-api.ts`](https://github.com/FranciszekRyszka/Snippet-Vault/blob/main/lib/tauri-api.ts). It exposes the same functions — `getSnippets`, `createSnippet`, `updateSnippet`, `deleteSnippet` — and picks a backend at runtime:

```ts
export function isTauri(): boolean {
  return typeof window !== "undefined" && "__TAURI_INTERNALS__" in window;
}
```

- **In Tauri**, it calls Rust via `invoke("get_snippets", …)`.
- **In the browser**, it calls the REST API via `fetch("/api/snippets")`.

The React components never know which one they're talking to.

```
                       ┌─────────────────────────────┐
                       │   React UI (components/)     │
                       │   Snippet form, search, …    │
                       └──────────────┬──────────────┘
                                      │
                          lib/tauri-api.ts (isTauri?)
                          ┌───────────┴───────────┐
                   browser│                       │Tauri
                          ▼                       ▼
              app/api/snippets/*          src-tauri (#[tauri::command])
                 (Next.js routes)              lib.rs → db.rs
                          │                       │
                 better-sqlite3               rusqlite
                          ▼                       ▼
               ./data/snippets.db      <local data dir>/snipvault/snippets.db
```

## Web runtime

- **Routes:** `app/api/snippets/route.ts` (GET list, POST create) and `app/api/snippets/[id]/route.ts` (PUT update, DELETE).
- **Storage:** [`lib/db.ts`](https://github.com/FranciszekRyszka/Snippet-Vault/blob/main/lib/db.ts) opens a `better-sqlite3` database at `./data/snippets.db`, enables WAL mode, and creates the schema on first import.

## Desktop runtime

- **Commands:** [`src-tauri/src/lib.rs`](https://github.com/FranciszekRyszka/Snippet-Vault/blob/main/src-tauri/src/lib.rs) registers four `#[tauri::command]`s and holds a `Mutex<AppState>` with the DB handle.
- **Storage:** [`src-tauri/src/db.rs`](https://github.com/FranciszekRyszka/Snippet-Vault/blob/main/src-tauri/src/db.rs) uses `rusqlite`, storing the DB under the OS local data dir (`dirs::data_local_dir()/snipvault/snippets.db`), WAL mode, same schema.

## Build-time reconciliation

Because Next.js static export (`output: "export"`) can't coexist with `app/api` route handlers, the desktop build temporarily removes `app/api` during export. See [[Building and Packaging]] for the mechanics of `scripts/build-tauri.mjs`.

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router, Turbopack), React 19 |
| Desktop shell | Tauri 2 (Rust) |
| UI components | shadcn/ui + Radix UI |
| Styling | Tailwind CSS 3 |
| Forms/validation | React Hook Form + Zod |
| Syntax highlighting | highlight.js |
| Theming | next-themes |
| Web DB | better-sqlite3 |
| Desktop DB | rusqlite (+ serde, chrono, dirs) |

## Consistency notes

The web and desktop backends implement the **same** query logic (language/tag/search-mode filters, newest-first ordering) and the **same** schema, so data and behavior are portable between them. The `Snippet` shape is mirrored in TypeScript (`lib/tauri-api.ts`, `lib/db.ts`) and Rust (`db.rs`). See **[[Data Storage]]** and **[[API and Commands]]**.
