# Contributing

## Getting set up

Follow **[[Development Setup]]** to install prerequisites and run the app.

## Workflow

1. Branch off `main`.
2. Make your change. Keep the web and desktop backends behaviorally in sync — if you change query logic or the schema, update **both** `app/api/snippets/*` / `lib/db.ts` **and** `src-tauri/src/db.rs`.
3. Verify:
   ```bash
   pnpm lint
   pnpm exec tsc --noEmit
   pnpm dev            # smoke-test the web app
   pnpm tauri:dev      # smoke-test the desktop app (if touching Rust/desktop)
   ```
4. Open a PR against `main`.

## Where things live

| Change | Files |
| --- | --- |
| UI / components | `components/`, `components/ui/` (shadcn) |
| Web API | `app/api/snippets/` |
| Web storage | `lib/db.ts` |
| Runtime bridge | `lib/tauri-api.ts` |
| Desktop commands | `src-tauri/src/lib.rs` |
| Desktop storage | `src-tauri/src/db.rs` |
| Languages list | `lib/languages.ts` |

See **[[Architecture]]** for how these interact and **[[API and Commands]]** for the contract both backends implement.

## Adding a language

Add a `{ value, label }` entry to `lib/languages.ts`. The `value` is stored in the DB, validated by both backends, and used to select the highlight.js grammar — so use a value highlight.js recognizes.

## Keeping the `Snippet` model consistent

The `Snippet` shape is declared in three places and must stay aligned:

- `lib/tauri-api.ts` (TS, frontend)
- `lib/db.ts` (TS, web backend)
- `src-tauri/src/db.rs` (Rust, desktop backend)

## Releasing

Bump the version in **all three** manifests (`package.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml`), commit, then tag:

```bash
git tag vX.Y.Z
git push --follow-tags
```

The tag drives the CI pipelines and produces installers — see **[[Continuous Integration]]** and **[[Building and Packaging]]**.

## Commit conventions

Short, imperative subject lines (e.g. *"Add tag autocomplete"*). Group related changes into a single commit where practical.
