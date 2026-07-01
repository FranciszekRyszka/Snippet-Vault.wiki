# Data Storage

SnipVault stores everything in a single local **SQLite** database. There is no cloud, no account, and no telemetry of your snippets.

## Location

| Runtime | Path |
| --- | --- |
| **Web app** | `./data/snippets.db` (relative to the project working directory) |
| **Desktop — Windows** | `C:\Users\<you>\AppData\Local\snipvault\snippets.db` |
| **Desktop — macOS** | `~/Library/Application Support/snipvault/snippets.db` |
| **Desktop — Linux** | `~/.local/share/snipvault/snippets.db` |

The desktop path comes from the OS local data directory (`dirs::data_local_dir()`) plus a `snipvault/` folder. Both runtimes enable **WAL mode**, so you may also see `snippets.db-wal` and `snippets.db-shm` files alongside the main database.

## Backing up

Copy the `snippets.db` file (and, to be safe, the `-wal`/`-shm` siblings) while the app is closed. Restoring is just putting the file back at the same path.

## Schema

The database has a single table, `snippets`:

```sql
CREATE TABLE IF NOT EXISTS snippets (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    title       TEXT NOT NULL,
    description TEXT DEFAULT '',
    code        TEXT NOT NULL,
    language    TEXT NOT NULL,
    tags        TEXT DEFAULT '[]',            -- JSON array of strings
    created_at  TEXT DEFAULT (datetime('now')),
    updated_at  TEXT DEFAULT (datetime('now'))
);
CREATE INDEX IF NOT EXISTS idx_snippets_language   ON snippets(language);
CREATE INDEX IF NOT EXISTS idx_snippets_created_at ON snippets(created_at);
```

### Field notes

- **`tags`** is stored as a **JSON-encoded array of strings** (e.g. `["react","hooks"]`), not a separate table. Both backends parse it to/from a real array. Tag filtering uses a `LIKE '%"tag"%'` match against this JSON text.
- **`created_at` / `updated_at`** are `TEXT` timestamps in `YYYY-MM-DD HH:MM:SS` (UTC). `updated_at` is refreshed on every update.
- Tags are normalized to **lowercase**, trimmed, de-duplicated, and capped at **20** per snippet.
- **`title`** is limited to 255 characters; `language` must be one of the recognized values (see [[API and Commands]]).

## Migrations

The schema is created idempotently (`CREATE TABLE IF NOT EXISTS …`) on startup by both backends. The `scripts/` folder also contains the historical SQL migrations for reference:

- `scripts/001-create-snippets-table.sql`
- `scripts/002-add-tags-column.sql`

The schema is intentionally identical between the web and desktop runtimes, so a `snippets.db` is portable between them.
