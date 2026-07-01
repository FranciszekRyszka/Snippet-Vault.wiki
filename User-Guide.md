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

## Editing & deleting

- **Edit** — click a snippet card's edit action, change fields, then **Update**.
- **Delete** — click delete on a card and confirm in the dialog.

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

Search is case-insensitive and matches partial text. Results are ordered by newest first.

## Themes

SnipVault supports **light** and **dark** themes and follows your **system** setting by default. Toggle it from the header. The syntax-highlighting theme adjusts to match.

## Syntax highlighting

Snippet bodies are highlighted with [highlight.js](https://highlightjs.org/) based on the selected language. Choose **Plain Text** if you don't want highlighting. See [[API and Commands]] for the full language list source.
