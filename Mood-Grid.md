# Mood Grid

Build an editable N×M board where each cell pairs a custom label with one item from your collections — perfect for "About Me" boards, year-in-review awards, or themed showcases. (in v0.29.0)

## Overview

A Mood Grid is the second board type inside the **Tier Lists** section, alongside the classic ranked tier list. Instead of placing many items into a few tiers, a Mood Grid gives each cell a single category label (e.g. *Favorite Game*) and one media item that fills it.

* The same item can appear in any number of cells.
* The grid is **not tied to a collection** — items are picked from across all your collections and the grid lives independently.
* Mood Grids are included in full app backups but **not** in `.xcoll` / `.xcollx` collection exports.

## Creating a Mood Grid

1. Go to the **Tier Lists** tab (leaderboard icon).
2. Tap the **+** FAB → **Create Mood Grid**.
3. Pick a name (default: `About Me: Tonkatsu Box`).
4. Choose a preset:
   * **About Me: Tonkatsu Box** — 1×5 board with five labels: *Favorite Game*, *Favorite Movie*, *Favorite TV Show*, *Favorite Anime*, *Favorite Manga*.
   * **Blank** — empty grid; pick **Rows** and **Columns** with the steppers.
5. Tap **Create**. The detail screen opens and you can start filling cells.

## Filling cells

* **Tap an empty cell** → the item picker opens. Pick any item from any of your collections.
* **Tap a filled cell** → the picker opens preselected with a *Replace* action.
* **Right-click** (desktop) or **long-press** (mobile) a cell to open the contextual menu:
  * **Edit label** — change the category text under the cover
  * **Pick / Replace item** — open the picker
  * **Clear item** — remove the cover but keep the label

The picker supports searching by name and filtering by a specific collection — *All collections* by default.

## Resizing on the fly

A compact stepper toolbar above the grid shows the current size and lets you adjust rows and columns one step at a time. Growing adds empty cells in the new positions. Shrinking shows a confirmation — cells outside the new bounds are deleted.

Cell content is preserved at its `(row, col)` coordinates across resizes, even when the column count changes.

## Export as image

The **Export as image** FAB action renders the grid off-screen as PNG with a `made by Tonkatsu Box` watermark and saves through your system's file picker:

* **Desktop** — native Save dialog. If you remove `.png` from the file name, the extension is appended automatically.
* **Android / iOS** — system Storage Access Framework picker; pick any folder, including Files / Drive / Photos shortcuts.

## Cell rendering when an item is missing

Cells hold a denormalised reference `(mediaType, externalId, platformId)` — there's no foreign key to a collection item. Consequences:

* If you remove the item from every collection, the cell **still renders**, drawing the cover and title from the local cache.
* If you wipe the database cache too, the cell shows a placeholder with the media-type icon and the label until you next look the item up — the cache repopulates and the cover comes back.

## Backups

Full app backups (Settings → Database → Backup) now include `mood_grids.json` alongside collections, wishlist, and tracker data. The backup format version was bumped to **v2**, but v1 archives still restore — they simply have no mood grids.

## Tips

* The Mood Grid card on the Tier Lists listing carries a `Mood Grid` badge and shows the current size.
* The same media can be placed in multiple cells — no uniqueness constraint.
* Long-press / right-click any Mood Grid card in the listing to **Rename** or **Delete** it.
* PNG export works at 2× pixel ratio — covers stay crisp when shared.
