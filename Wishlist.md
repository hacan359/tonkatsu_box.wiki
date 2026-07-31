# Wishlist

The Wishlist is a quick-add list for things you want to play, watch, or read - even before adding them to a collection.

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

When adding a wishlist item, you can tag it with a media type. This helps you filter and organize later. It's optional - you can leave it unset.

## Resolving items

When you've found and added the item to a collection (or decided you don't want it anymore):

1. Tap the item in the wishlist
2. Mark it as **Resolved**
3. Resolved items move to the bottom of the list (grayed out)

You can unresolve items if you change your mind.

Every card also carries three inline buttons - resolve/unresolve, edit and delete - so the common actions are one tap away without opening the menu.

## Clearing resolved items

To clean up: tap **Clear Resolved** to remove all resolved items at once.

## Tags and bulk actions (since v0.30.0)

Each entry has an optional **tag**. Two buttons at the top of the list:

* **Left** picks the current tag: "All", "Untagged", or any named tag. Each option shows how many entries are active and how many total.
* **Right** acts on what's currently visible (after tag filter and search): apply tag, remove tag, or delete. Handy for cleaning up after a list import.

When a specific tag is selected, its menu also offers Rename and "Delete the tag with all its entries".

### Auto-tags from imports

When a list import from MyAnimeList, AniList, Steam, RetroAchievements, Trakt, Simkl, Kinorium, IGDB or Hardcover can't find some titles, they go to the wishlist with an automatic tag like *"MyAnimeList, 2026-05-18 14:32"*. Each import gets its own tag; two imports never merge into one. Any such tag can be wiped with one tap from its menu.

If an entry was already in the wishlist without a tag, the next import gives it the import's tag. Tags you set by hand are never touched.

## Search inside notes (since v0.30.0)

Search also looks inside the note field, not just the title. Handy when you only remember what you wrote in the comment: platform, year, who recommended it.

## Use cases

* **Quick capture**: heard about a game in a podcast? Add it to Wishlist in 2 seconds, search for it later
* **Import fallback**: when importing from Trakt or Steam, items that can't be matched automatically are saved to your Wishlist so nothing is lost (and each batch is tagged so you can review or remove it as a group)
* **Shopping list**: tag items as "Game" and use the wishlist as a buying guide during sales