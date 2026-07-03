# User Guide

How to use SnipVault day to day. The interface is identical in the web and desktop versions.

## Creating a snippet

1. Click **New** in the header.
2. Fill in the form:
   | Field | Required | Notes |
   | --- | --- | --- |
   | **Title** | ✅ | Up to 255 characters |
   | **Description** | — | A short one-line summary |
   | **Language** | ✅ | Pick from 35 languages; drives syntax highlighting |
   | **Tags** | — | Up to 20; see [Tags](#tags) below |
   | **Prompt / Code** | ✅ | The snippet body itself |
3. Click **Save**.

## Copying a snippet

Hover a snippet card and click the **copy** icon (to the left of edit/delete) to copy the snippet body to your clipboard. The icon briefly turns into a green checkmark to confirm. There's also a copy button inside the code block itself.

## Editing & deleting

- **Edit** — click a snippet card's edit action, change fields, then **Update**.
- **Delete** — click delete on a card and confirm in the dialog.

## Favorites (pinning)

*(added in v1.5.0)*

Mark the prompts you reach for most so they stay at the top of the list.

- Click the **star** on a snippet card to pin it. Pinned cards show a filled star at all times (unpinned cards reveal an empty star on hover, alongside the other actions).
- Pinned prompts float to the **top** of the list; within the pinned and unpinned groups, prompts stay ordered newest first.
- Click the star again to unpin.

Pin state is stored in the database, so it persists across restarts and is shared between the web and desktop apps using the same `snippets.db`.

## Importing & exporting prompts

*(added in v1.5.0)*

SnipVault reads and writes a simple JSON format, so you can move prompts between databases or share individual ones.

- **Export a single prompt** — click the **download** icon on a snippet card. It saves a `.json` file containing that prompt's title, description, language, tags, and body.
- **Import** — click the **import** (upload) button in the header and choose a JSON file. It accepts either:
  - a **single prompt** object (as produced by export), or
  - an **array** of prompt objects.

  Every valid entry is added as a new prompt. Entries missing a title or body are skipped, and an unrecognized `language` falls back to **Plain Text**. A short notice reports how many prompts were imported.

Because export and import use the same shape, a file you export always imports cleanly. Imported prompts are always created as **new** entries (import never overwrites or de-duplicates), so re-importing the same file adds copies.

## Keyboard shortcuts

*(added in v1.3.0)*

| Shortcut | Action |
| --- | --- |
| **Ctrl / ⌘ + N** | New prompt |
| **Ctrl / ⌘ + K** or **/** | Focus the search box |
| **Esc** | Close the open dialog (form, settings, or delete confirmation) |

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
| **All Fields** (default) | Title, description, and tags |
| **Title / Desc** | Title and description only |
| **Tags Only** | Tags only |

Additional filters:

- **Language filter** — narrow to a single language.
- **Tag cloud** — click any tag chip to filter to snippets with that tag; click again (or **Clear**) to remove the filter.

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

Your choice is remembered, so you won't be asked again. (If you already had a database from a previous version, it's adopted automatically and you won't see this dialog.)

### Settings

Open **Settings** from the gear icon in the header. There you can:

- **See the current database location.**
- **Change database…** — switch to a different `snippets.db`. The app reloads to show its contents.
- **Back up database…** — save a copy of the current database to a location you choose. The suggested filename is timestamped (e.g. `snippets-backup-20260701-142530.db`). Backups use SQLite's online backup, so they're safe to take while the app is running.

See [[Data Storage]] for exact file locations and schema details.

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
