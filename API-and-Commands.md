# API and Commands

The frontend calls one of two backends depending on runtime (see [[Architecture]]). Both expose the same operations over the same `Snippet` model.

## The `Snippet` model

```ts
type Snippet = {
  id: number;
  title: string;
  description: string;
  code: string;
  language: string;
  tags: string[];
  favorite: boolean;        // pinned to the top of the list (added in v1.5.0)
  model: string;            // model/target metadata, "" if unset (added in v2.0.0)
  copy_count: number;       // times copied (added in v2.0.0)
  last_used_at: string | null; // last copied, UTC (added in v2.0.0)
  created_at: string;       // "YYYY-MM-DD HH:MM:SS" (UTC)
  updated_at: string;
};
```

Create/update inputs:

```ts
type CreateSnippetInput = {
  title: string;
  description?: string;
  code: string;
  language: string;
  tags?: string[];
  model?: string;   // added in v2.0.0
};
// UpdateSnippetInput has the same shape.
```

`copy_count` and `last_used_at` are managed by the backend (via the copy endpoint/command below), not set through create/update.

## Validation rules (both backends)

- `title`, `code`, `language` are **required**.
- `title` ≤ **255** characters.
- `language` must be one of the recognized language values (below).
- `tags` are lowercased, trimmed, emptied-filtered, and capped at **20**.

---

## Web: REST API

Base path: `/api/snippets`

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| `GET` | `/api/snippets` | — | `Snippet[]` |
| `POST` | `/api/snippets` | `CreateSnippetInput` | `201` + `Snippet` |
| `PUT` | `/api/snippets/:id` | `UpdateSnippetInput` | `Snippet` (or `404`) |
| `PATCH` | `/api/snippets/:id` | `{ favorite: boolean }` | `Snippet` (or `404`) |
| `POST` | `/api/snippets/:id/copy` | — | `Snippet` (or `404`) |
| `POST` | `/api/snippets/restore` | a full `Snippet` | `201` + `Snippet` |
| `DELETE` | `/api/snippets/:id` | — | `{ success: true }` (or `404`) |

- `PATCH` is a partial update used to pin/unpin a snippet *(added in v1.5.0)*.
- `POST /:id/copy` records a copy — it bumps `copy_count` and stamps `last_used_at` *(added in v2.0.0)*.
- `POST /restore` re-inserts a full snippet, preserving its `favorite`, `model`, `copy_count`, `last_used_at`, and timestamps (a new `id` is assigned). It backs undo-after-delete *(added in v2.0.0)*.

### `GET` query parameters

| Param | Values | Meaning |
| --- | --- | --- |
| `search` | any text | Substring match (case-insensitive) |
| `searchMode` | `all` (default), `title`, `tags` | Which fields `search` applies to |
| `language` | a language value | Filter to one language |
| `tag` | a tag | Filter to snippets containing that tag |

Results are ordered **pinned first, then newest first** (`favorite DESC, created_at DESC`).

**Examples**

```bash
# All snippets
curl http://localhost:3000/api/snippets

# Search titles/descriptions for "auth"
curl "http://localhost:3000/api/snippets?search=auth&searchMode=title"

# Filter by language and tag
curl "http://localhost:3000/api/snippets?language=python&tag=cli"

# Create
curl -X POST http://localhost:3000/api/snippets \
  -H "Content-Type: application/json" \
  -d '{"title":"Hello","code":"print(1)","language":"python","tags":["demo"]}'
```

Error responses use `{ "error": "…" }` with `400` (validation), `404` (not found), or `500`.

---

## Desktop: Tauri commands

Invoked from the frontend via `@tauri-apps/api/core`'s `invoke(...)`. Defined in `src-tauri/src/lib.rs`.

| Command | Arguments | Returns |
| --- | --- | --- |
| `get_snippets` | `search?`, `language?`, `tag?`, `searchMode?` | `Snippet[]` |
| `create_snippet` | `input: CreateSnippetInput` | `Snippet` |
| `update_snippet` | `id: number`, `input: UpdateSnippetInput` | `Snippet \| null` |
| `set_favorite` | `id: number`, `favorite: boolean` | `Snippet \| null` |
| `record_copy` | `id: number` | `Snippet \| null` |
| `restore_snippet` | `snippet: Snippet` | `Snippet` |
| `delete_snippet` | `id: number` | `boolean` |

`record_copy` and `restore_snippet` *(added in v2.0.0)* are the desktop equivalents of the copy and restore REST endpoints above.

```ts
import { invoke } from "@tauri-apps/api/core";
const snippets = await invoke("get_snippets", {
  search: "auth", language: null, tag: null, searchMode: "all",
});
```

The command layer delegates to `src-tauri/src/db.rs`, which runs the equivalent SQL with the same filter semantics as the REST API.

### Database management commands (desktop only)

These back the first-run setup and backup features (see [[User Guide]] and [[Data Storage]]). They have no web equivalent.

| Command | Arguments | Returns | Purpose |
| --- | --- | --- | --- |
| `get_init_status` | — | `{ initialized: boolean, db_path: string \| null }` | Whether a database is configured (drives first-run setup) |
| `initialize_new_db` | `path?: string` | `string` (path) | Create a new database (default location if `path` omitted) |
| `use_existing_db` | `path: string` | `string` (path) | Adopt an existing `snippets.db` |
| `get_database_path` | — | `string \| null` | Current database path |
| `backup_database` | `destination: string` | `string` (dest) | Write a consistent copy via SQLite's online backup API |

The chosen database path is persisted to a `config.json` in the app data folder and reopened on the next launch. Data commands (`get_snippets`, etc.) return an error until a database has been initialized.

---

## Import & export

*(added in v1.5.0)* Import and export are handled entirely in the frontend and add no backend endpoints or commands:

- **Export** builds a JSON object (`title`, `description`, `code`, `language`, `tags`, `model`) for one snippet and downloads it as a Blob — works identically in the browser and the Tauri webview, so no filesystem plugin is required.
- **Import** reads the chosen JSON file (a single object or an array), and calls the normal **create** path (`POST /api/snippets` or the `create_snippet` command) once per valid entry. So imported prompts go through the same validation as any other new prompt.

---

## Supported languages

35 languages are defined in [`lib/languages.ts`](https://github.com/FranciszekRyszka/Snippet-Vault/blob/main/lib/languages.ts) as `{ value, label }` pairs (e.g. `text` → *Plain Text*, `typescript` → *TypeScript*, `python` → *Python*). The `value` is what's stored in the `language` column and validated by both backends; it also selects the highlight.js grammar. To add a language, add an entry there.
