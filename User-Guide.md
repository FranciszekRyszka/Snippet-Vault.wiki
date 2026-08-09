# User Guide

How to use SnipVault day to day. The interface is identical in the web and desktop versions.

## Creating a snippet

1. Click **New** in the header.
2. Fill in the form:
   | Field | Required | Notes |
   | --- | --- | --- |
   | **Type** | ✅ | *(v2.3.0)* **Prompt** or **Code snippet** — defaults to Prompt; see [Prompt vs. code snippet](#prompt-vs-code-snippet) below |
   | **Title** | ✅ | Up to 255 characters |
   | **Description** | — | A short one-line summary |
   | **Language** | ✅ | Pick from 35 languages; drives syntax highlighting |
   | **Model / target** | — | *(v2.0.0)* Which model or tool the prompt is for; see [Model metadata](#model--target-metadata) below |
   | **Tags** | — | Up to 20; see [Tags](#tags) below |
   | **Prompt / Code** | ✅ | The entry body itself; a live character (and, for prompts, token) count is shown above it |
3. Click **Save**.

## Prompt vs. code snippet

*(added in v2.3.0)*

At the top of the form, choose whether the entry is a **Prompt** or a **Code snippet**. New entries default to **Prompt**, and you can switch an existing entry's type by editing it.

The type is a light-touch distinction that keeps the UI honest:

- **Token estimate** — shown only for prompts. For a code snippet the "~tokens" figure is meaningless, so it's hidden everywhere (form, card, and detail); the character (and, in detail, word) counts still show. See [Token & character count](#token--character-count).
- **Labelling** — the form's heading and buttons read "Prompt" or "Snippet" to match, and code snippets carry a small **Code** badge on the card and in the detail view. Prompts, the common case, stay unbadged.

The type is stored per entry and travels with [import/export](#importing--exporting-prompts) and [sync](#syncing-across-computers-desktop). Entries created before v2.3.0 (and any synced from an older app) are treated as **prompts**.

## Copying a snippet

Hover a snippet card and click the **copy** icon (to the left of edit/delete) to copy the snippet body to your clipboard. The icon briefly turns into a green checkmark to confirm. There's also a copy button inside the code block itself. Each copy is counted — see [Usage tracking](#usage-tracking). If the prompt contains [variables](#prompt-variables), copying opens a fill-in dialog first.

## Prompt variables

*(added in v2.4.0)*

Prompts can contain **`{{placeholders}}`** — for example `Write about {{topic}} in a {{tone}} tone`. When you copy a prompt that has them, a small **fill-in dialog** opens with one field per variable and a live preview; **Copy filled** puts the completed text on your clipboard.

- Prompts **without** variables copy in one click, exactly as before.
- Variable names can use letters, numbers, dots, and hyphens (`{{user.name}}`, `{{tone-hint}}`); spacing inside the braces is ignored, and a repeated variable is filled everywhere it appears. An empty field just removes its placeholder.
- **Code snippets keep their literal braces** — `{{ }}` is only treated as a variable for entries marked as a [prompt](#prompt-vs-code-snippet).
- A small **`{{ }}` badge** (with the count) marks prompts that have variables, and the detail view notes "N variables".

Variables are read from the prompt body at copy time — there's nothing extra to configure or store, and they travel with the prompt through export and sync automatically.

## Editing & deleting

- **Edit** — click a snippet card's edit action (or **Edit** in the [detail view](#views--detail-view)), change fields, then **Update**.
- **Delete** *(changed in v2.0.0)* — click delete on a card. The prompt is removed immediately and an **Undo** toast appears at the bottom for a few seconds. Click **Undo** to restore it exactly as it was — its pin state, model, usage count, and original dates are all preserved. If the toast times out the prompt leaves your library, but it can still be recovered from the [Trash](#trash-recently-deleted).

## Trash (recently deleted)

*(added in v2.4.0)*

Deletions are kept as recoverable records, and the **Trash** button in the header (the trash-can icon) lists everything you've deleted, most recent first, with how long ago each one went. Click **Restore** on any entry to bring it back exactly as it was — pin state, model, usage count, and dates preserved — and it reappears in your library.

Trash complements the few-second **Undo** toast: Undo is the quick catch right after a delete, while Trash is the safety net for deletions you want back later. Restoring re-syncs as an ordinary update, so bringing an entry back on one machine won't leave a duplicate on another.

## Model / target metadata

*(added in v2.0.0)*

Each prompt can record which **model or tool** it's written for — e.g. `Claude Opus 4.8`, `GPT-4o`, or `Midjourney`.

- The **Model / target** field on the form is free-text with a dropdown of common suggestions; type anything or pick one. It's optional.
- When set, the model appears as a badge on the card and in the detail view. **Click the badge to filter** to just prompts for that model; a chip near the top shows the active model filter — click it (or the badge again) to clear.
- The model is also matched by **All Fields** search.

## Token & character count

*(added in v2.0.0)*

To help a prompt fit a model's context window, SnipVault shows its size:

- On the **form**, a live `N characters · ~N tokens` readout sits above the prompt box as you type.
- On each **card** and in the **detail view**, a compact `~N tok` estimate is shown (the detail view also shows characters and words).

The token figure is a rough estimate (about 4 characters per token), not a model-specific tokenizer, so it's labelled with a `~`.

Since **v2.3.0**, the token estimate is shown **only for prompts**. Entries marked as a [code snippet](#prompt-vs-code-snippet) hide it (the count isn't meaningful for code); character and word counts still appear.

## Usage tracking

*(added in v2.0.0)*

Every time you copy a prompt — from a card, the code block, or the detail view — SnipVault increments that prompt's **copy count** and records when it was last copied. Cards show `copied N×`, and the detail view shows the full count and the last-copied time. It's a private, local signal to see which prompts you actually reach for.

## Favorites-only filter

*(added in v2.0.0)*

Click the **Favorites** star toggle in the toolbar (next to the language filter) to show only your [pinned](#favorites-pinning) prompts. Click it again to show everything. It combines with search and the other filters.

## Views & detail view

*(added in v2.0.0)*

- **Grid / list toggle** — the two buttons at the end of the toolbar switch between the default two-column **grid** (with code previews) and a compact **list** of rows. Your choice is remembered.
- **Detail view** — click a prompt's **title** (grid) or **row** (list) to open a full-screen view showing the entire prompt, all its metadata (created/updated, copy count, last copied, size), and every action (copy, export, edit, pin, delete). Press **Esc** or click outside to close.

## Favorites (pinning)

*(added in v1.5.0)*

Mark the prompts you reach for most so they stay at the top of the list.

- Click the **star** on a snippet card to pin it. Pinned cards show a filled star at all times (unpinned cards reveal an empty star on hover, alongside the other actions).
- Pinned prompts float to the **top** of the list; within the pinned and unpinned groups, prompts stay ordered newest first.
- Click the star again to unpin.

Pin state is stored in the database, so it persists across restarts and is shared between the web and desktop apps using the same `snippets.db`.

## Importing & exporting prompts

*(added in v1.5.0; whole-library export and merge-on-import in v2.4.0)*

SnipVault reads and writes a simple JSON format, so you can move prompts between databases, back them up, or share individual ones.

- **Export a single prompt** — click the **download** icon on a snippet card. It saves a `.json` file containing that prompt's title, description, language, tags, model, type *(v2.3.0)*, and body.
- **Export the whole library** *(v2.4.0)* — click the **Export library** (download) button in the header to save your entire library as one `snipvault-library-<date>.json` file. A clean backup, and it round-trips losslessly.
- **Import** — click the **import** (upload) button in the header and choose a JSON file. SnipVault detects what kind of file it is:
  - a **single prompt** or an **array** of prompts (as produced by single-prompt export) — each valid entry is added as a **new** prompt; entries missing a title or body are skipped, and an unrecognized `language` falls back to **Plain Text**.
  - a **whole-library export** *(v2.4.0)* — entries are **merged by identity**: re-importing updates existing entries in place (keeping the most recent edit) instead of creating duplicates. That makes import safe to repeat, and ideal for restoring a backup or seeding a new machine.

A short notice reports the result. Because export and import share the same shape, a file you export always imports cleanly.

## Keyboard shortcuts

*(added in v1.3.0)*

| Shortcut | Action |
| --- | --- |
| **Ctrl / ⌘ + N** | New prompt |
| **Ctrl / ⌘ + K** or **/** | Focus the search box |
| **Esc** | Close the open dialog (form, settings, or detail view) |

The `/` shortcut is ignored while you're typing in a field, and the creation/search shortcuts are disabled while a dialog is open.

## Library stats

*(added in v1.3.0)*

A stats bar under the search area shows your whole library at a glance — the total number of **prompts**, distinct **languages**, and **tags**. These counts reflect the full collection, independent of any active search or filter. When a filter is active, a separate line shows how many prompts matched.

## Tags

Tags help you group and find related snippets.

- Type a tag and press **Enter**, **Tab**, or **comma** to add it.
- **Tag autocomplete** *(added in v1.1.0)*: as you type, a dropdown suggests tags you've used on other snippets.
  - **↑ / ↓** to move through suggestions
  - **Enter** or **Tab** to accept the highlighted one (or your raw text if none is highlighted)
  - **Click** a suggestion to add it
  - **Esc** to dismiss the dropdown
- **Backspace** on an empty tag box removes the last tag.
- Tags are automatically **lowercased and trimmed**; duplicates are ignored. Max **20** per snippet.

## Searching & filtering

The search bar supports three **search modes** (dropdown next to the box):

| Mode | Searches |
| --- | --- |
| **All Fields** (default) | Title, description, tags, and model |
| **Title / Desc** | Title and description only |
| **Tags Only** | Tags only |

Additional filters:

- **Language filter** — narrow to a single language.
- **Favorites only** *(v2.0.0)* — the star toggle limits the list to pinned prompts.
- **Model filter** *(v2.0.0)* — click a model badge to filter to that model.
- **Tag cloud** — click any tag chip to filter to snippets with that tag; click again (or **Clear**) to remove the filter.

These filters combine, so you can, for example, show only your favorite Python prompts for a given model.

Search is case-insensitive and matches partial text. Results are ordered with **pinned prompts first**, then newest first within each group.

## Themes

SnipVault supports **light** and **dark** themes and follows your **system** setting by default. Toggle it from the header. The syntax-highlighting theme adjusts to match.

## Syntax highlighting

Snippet bodies are highlighted with [highlight.js](https://highlightjs.org/) based on the selected language. Choose **Plain Text** if you don't want highlighting. See [[API and Commands]] for the full language list source.

## Database & backups (desktop)

*Available in the desktop app.*

### First-run setup

The first time you launch the desktop app, a welcome dialog asks where to store your data:

- **Create a new database** — starts fresh in the default app-data folder.
- **Use an existing database** — pick a `snippets.db` you already have (for example, one kept in a Dropbox/OneDrive folder so it syncs across machines).
- **Connect to a sync server** *(v2.2.0)* — create a local library and pull an existing library from a [self-hosted server](#syncing-across-computers-desktop). Good for setting up a second machine.

Your choice is remembered, so you won't be asked again. (If you already had a database from a previous version, it's adopted automatically and you won't see this dialog.)

### Settings

Open **Settings** from the gear icon in the header. There you can:

- **See the current database location.**
- **Change database…** — switch to a different `snippets.db`. The app reloads to show its contents.
- **Back up database…** — save a copy of the current database to a location you choose. The suggested filename is timestamped (e.g. `snippets-backup-20260701-142530.db`). Backups use SQLite's online backup, so they're safe to take while the app is running.

See [[Data Storage]] for exact file locations and schema details.

## Syncing across computers (desktop)

*(added in v2.2.0)*

If you run SnipVault on more than one computer, you can keep them in sync through a small **self-hosted server**. Each app still keeps its own local library and works offline; syncing reconciles them so new prompts, edits, and deletions flow between machines.

- **Set it up** — in **Settings → Sync server**, enter the server URL and access token and click **Test & save**. The app verifies the server and runs a first sync. (On a brand-new machine you can instead pick **Connect to a sync server** on the first-run screen.)
- **Sync** — it runs automatically on startup, and you can trigger it any time with **Sync now** in Settings.
- **See sync status** *(v2.4.0)* — once a server is configured, a small indicator in the header shows when you last synced ("Synced 2m ago"), spins while a sync is running, and shows a **"Sync failed"** state you can hover for the reason. **Click it to sync on demand** — no need to open Settings. The last-synced time is remembered across launches.
- **Stop** — **Remove server** in Settings returns you to a purely local library, unchanged.

When the same prompt was edited on two machines, the **most recently edited** version wins. Deleting a prompt removes it everywhere on the next sync. Keep your machines' clocks roughly in sync, and sync often if you edit offline on more than one machine at once.

Setting up the server itself (Docker or bare Node) is covered in **[[Syncing]]**.

## Updating the app (desktop)

*(added in v1.4.0)*

The desktop app can update itself — no need to re-download installers from the Releases page.

- **Automatic check** — on startup the app checks GitHub for a newer version. If one is found, a banner appears at the top with an **Update now** button. After it downloads and installs, click **Restart now** to finish.
- **Manual check** — open **Settings** and use **Check for updates** under the *Updates* section. It shows your current version and, if you're up to date, says so.
- **Turn off automatic checks** — untick **"Check for updates automatically on startup"** in Settings. You can still check manually anytime.

Updates replace only the application itself — your **snippets database is never touched**, so updating can't lose your data.

**A few notes:**

- Auto-update works only for versions that already include the updater (v1.4.0 and later). If you're on an older build, install v1.4.0 once from the [Releases page](https://github.com/FranciszekRyszka/Snippet-Vault/releases); after that, updates are automatic.
- On **Linux**, only the **AppImage** self-updates; `.deb`/`.rpm` installs update through your system package manager instead.
- The first-launch "unidentified developer / unknown publisher" warnings (see [[Installation]]) are unrelated to updates and still apply to fresh installs.
