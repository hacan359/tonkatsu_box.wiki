# Item Details

The detail screen shows everything about a single item in your collection — metadata, your rating, status, notes, and activity dates.

## Overview

![Screenshot_2026-03-01-18-59-35-880_com hacan359 tonkatsubox](https://github.com/user-attachments/assets/e867604b-6246-47af-8bb3-70ca99d763b0)

The screen has several sections from top to bottom:

## Cover and metadata

At the top — the cover image, title, and key information:

* **Rating** — API score (from IGDB/TMDB) and your personal rating (1-10)
* **Year** — release year
* **Genres** — from the database
* **Description** — summary/overview
* For games: **platforms**
* For TV shows: **seasons and episodes count**
* For movies: **runtime**
* For manga: **chapters and volumes**
* For visual novels: **length, developers, platforms**

## Time Spent

In the header row, next to the source badge and media type, a small timer icon shows total time you've spent on the item (e.g. `⏱ 2h 30m`). If no time is logged, it shows `⏱ —`.

Tap the timer to open a dialog where you enter hours and minutes. The value replaces the current total. You can enter any number in the minutes field (e.g. 90 minutes = 1h 30m).

Time Spent is included in `.xcollx` exports when "Include user data" is enabled.

## Tag

If the collection has tags, a tag chip appears in the header next to the source badge and media type. Tap it to assign or change the tag. See [[Collections|Collections]] for more about tags.

## Status

<!-- ![Status selector](screenshot) -->

Tap the status chip to change it:

* Not Started → In Progress → Completed → Dropped → Planned

When you set "In Progress" — the **Started** date is automatically set to today (if not already set).
When you set "Completed" — the **Completed** date is automatically set.

## Your rating

Tap the rating section to rate from 1 to 10. Your rating is shown alongside the API rating for easy comparison.

## Comments

Two comment fields:

* **Author comment** — your notes visible when sharing the collection (e.g. "Must play!", "Best RPG of 2024")
* **Personal comment** — private notes only for you (e.g. "Stuck on chapter 5", "Need to rewatch")

Both comment fields auto-save with a 1-second debounce — no need to press a save button.

**Tap-to-edit anywhere in the block** — no longer need to find the ✏️ icon: a single click anywhere on the notes or review block puts the field into editing mode. Markdown links inside rendered text still work (tapping a link opens it instead of starting an edit). For read-only collections, tapping the author review is a no-op.

## Activity dates

<!-- ![Activity dates](screenshot) -->

* **Added** — when you added the item (automatic, read-only)
* **Started** — when you started playing/watching (editable, tap to pick date)
* **Completed** — when you finished (editable, tap to pick date)
* **Last Activity** — last time you changed anything (automatic)

Tap the edit icon next to Started or Completed to change the date manually.

When both Started and Completed dates are set, a **Completion time** is displayed (e.g. "Completed in 2 weeks").

## ScreenScraper gallery (games only)

For games on supported platforms (52 systems including NES, SNES, Mega Drive, PlayStation, Saturn, Dreamcast, Game Boy family, DS/3DS, Wii/Wii U, arcade, etc.), a horizontal media gallery appears with images from [ScreenScraper](https://www.screenscraper.fr/).

Available media types depend on what's in the ScreenScraper database for that game:

* **Box** (2D front and back, 3D)
* **Wheel** — selector artwork
* **Marquee** — arcade-style banner
* **Title screen** and **in-game screenshots**
* **Fan art** and **mix renders**

Tap any thumbnail to open a fullscreen viewer with swipe / arrow-key navigation, pinch-to-zoom, and an Escape-to-close shortcut.

Results are cached for 30 days on disk, so re-opening the same game makes no network call. Requires a free ScreenScraper account — see [[API Keys Setup#screenscraper--for-extended-game-media-optional|API Keys Setup]].

## RetroAchievements tracker (games only)

For games imported from RetroAchievements, a dedicated tracker section appears showing your achievement progress:

* **Progress bars** — normal and hardcore completion with earned/total counts
* **Award badge** — Mastered, Beaten, Hardcore Mastered, or Hardcore Beaten (if earned)
* **Points** — earned vs total achievement points
* **Recent Unlocks** — your last 3 unlocked achievements with badge icons, descriptions, and dates
* **Up Next** — next 3 locked achievements (sorted by display order), with "MISSABLE" warnings where applicable
* **View All** — expand to see the full achievement list

Achievement details load automatically (lazy loading) the first time you open a game card, and are cached for fast subsequent access. Use the **Refresh** button to fetch the latest data from RetroAchievements.

On wide screens (600px+), the tracker section and comments are shown side by side for better use of space.

> See [[RetroAchievements Import|RetroAchievements-Import]] for how to set up the import.

## Episode tracker (TV shows & anime)

For TV shows and anime series, an episode tracker appears:

<img width="940" height="536" alt="series_tracker" src="https://github.com/user-attachments/assets/87bd8b49-9233-40d4-bdf5-a75be54be624" />

* See all seasons and episodes
* Mark individual episodes as watched
* Mark entire seasons as watched
* Progress bar shows how much you've seen

For anime, the tracker also supports per-episode progress tracking with watched episode count and total episodes.

[[More about episode tracking →|Collections]]

## Recommendations (movies & TV shows)

If enabled in Settings, a recommendations section appears at the bottom with similar titles from TMDB. Tap any recommendation to view details or add it to your collection.

> 💡 Toggle recommendations on/off in **Settings → Recommendations**.

## Rename

You can give an item a custom display name without touching the cached API title. Open the overflow menu (⋮) on the detail screen and pick **Rename**. A dialog opens with the current name pre-filled and the original cached title shown below as a reference.

Useful when you want "Final Fantasy VII Remake Intergrade" to show up as "FF7R" in one collection while another collection keeps the full title.

* **Per-collection** — the same game can carry a different rename in a different collection, or no rename at all.
* **Cache stays canonical** — IGDB / TMDB / AniList / RetroAchievements resyncs keep using the original API title, so future API refreshes don't overwrite your custom name.
* **Reset to original** — press the **Reset to original** button in the dialog to drop the custom name and fall back to the API title.
* **Custom items** — the Rename action is hidden; custom items already have a full Edit dialog where you change the title directly.
* **Canvas / Board** — the card title on the collection board and the per-item canvas inherit the rename automatically.
* **Mood grids** — show the original cached title; cells reference media by external id only, with no link to a specific collection item.
* **Export / Import** — the rename is included in `.xcollx` only when "Include user data" is enabled.

## Refresh from source (since v0.30.0)

Open the overflow menu (⋮) on the detail screen and pick **Refresh from source** to re-fetch the metadata and cover from the original API — IGDB for games, TMDB for movies / TV / animation, AniList for anime and manga, VNDB for visual novels. Useful when:

* a cached cover got corrupted during a sync and now shows broken
* the source updated metadata (description, release date, ratings)
* a backup restore left stale rows you'd like to refresh

The refresh deletes the cached cover image so it re-downloads with the new URL, upserts the fresh row into the cache table, and refreshes the open detail and collection lists immediately.

* **Snackbar feedback** — *Item updated from source* on success; *Source no longer has this item* if the API returned nothing (e.g. an entry was removed from IGDB).
* **Custom items** — the entry is hidden; custom items have no external source.
* **API keys** — if a key isn't set yet (IGDB or TMDB), the refresh fails with a generic error; configure credentials in **Settings → API Keys** first.
* **Re-fetches what was synced** — re-fetches the same item you have, doesn't pull in new related media or change collection structure.

## Moving between collections

From the detail screen you can move an item to a different collection or remove it from the current one.