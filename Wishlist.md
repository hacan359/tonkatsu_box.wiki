# Wishlist

The Wishlist is a quick-add list for things you want to play, watch, or read — even before adding them to a collection.

## Overview

<img width="951" height="536" alt="wishlist" src="https://github.com/user-attachments/assets/e590d1d5-d8ac-41b8-a56b-1d7a9e9300c7" />

Unlike collections (which require finding and adding items from a database), the Wishlist is a simple text list. Just type a name and optionally tag it with a media type.

## Adding items

<img width="951" height="536" alt="add_wishlist" src="https://github.com/user-attachments/assets/483ad48d-7390-48dc-9504-6a9c01ddcaf2" />

1. Go to the **Wishlist** tab
2. Tap **+ Add**
3. Type the title (e.g. "Elden Ring", "Dune Part 3")
4. Optionally select a media type hint (Game, Movie, TV Show, etc.)
5. Optionally add a note

## Media type hint

When adding a wishlist item, you can tag it with a media type. This helps you filter and organize later. It's optional — you can leave it unset.

## Resolving items

When you've found and added the item to a collection (or decided you don't want it anymore):

1. Tap the item in the wishlist
2. Mark it as **Resolved**
3. Resolved items move to the bottom of the list (grayed out)

You can unresolve items if you change your mind.

## Clearing resolved items

To clean up: tap **Clear Resolved** to remove all resolved items at once.

## Tags and bulk actions (since v0.30.0)

The wishlist groups entries by an optional **tag**, surfaced in a filter bar at the top of the screen:

* **Tag filter** — left chevron picks "All", "Untagged", or any named tag. Each option shows a per-bucket count (active / total).
* **Tag actions** — when a specific tag is selected, the same dropdown exposes **Rename tag** and **Delete tag and all entries** (with confirmation).
* **Bulk actions** — right chevron acts on the currently visible subset (after tag filter and search): **Apply tag**, **Remove tag**, or **Delete** all visible entries. Useful for cleaning up after an import.

### Auto-tags from imports

Every importer that may dump unmatched titles into the Wishlist — MyAnimeList, Steam, RetroAchievements, Trakt — stamps each new wishlist row with a unique tag of shape `<source>-<timestamp>` (rendered as e.g. *"MyAnimeList — 2026-05-18 14:32"*). Two imports back-to-back never merge into the same bucket, so you can review or wipe each batch independently — one click on "Delete tag and all entries" in the filter menu removes everything that import added.

If an entry already existed in the wishlist with no tag, the next import will retro-stamp its own tag onto it; manually-set tags are never overwritten.

## Search inside notes (since v0.30.0)

The wishlist search matches the **note** field in addition to the title. Find an entry by what you wrote about it — "recommended by", platform name, year — and combine with the visible-bulk-actions trigger above for one-flow find-and-tag or find-and-delete.

## Use cases

* **Quick capture**: heard about a game in a podcast? Add it to Wishlist in 2 seconds, search for it later
* **Import fallback**: when importing from Trakt or Steam, items that can't be matched automatically are saved to your Wishlist so nothing is lost (and each batch is tagged so you can review or remove it as a group)
* **Shopping list**: tag items as "Game" and use the wishlist as a buying guide during sales