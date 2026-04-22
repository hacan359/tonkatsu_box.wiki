# Steam Import

Import your Steam game library into Tonkatsu Box. Games are matched against the IGDB database, with playtime and status tracking. (since v0.21.0)

## What gets imported

| Steam data | Tonkatsu Box |
|------------|-------------|
| Owned games | Games matched to IGDB |
| Playtime | Saved as user comment ("Steam: 2.1h") |
| Last played date | Saved as Started date |
| Games with playtime > 0 | Status "In Progress" |
| Unplayed games | Status "Not Started" |
| Unmatched games | Added to Wishlist |
| DLC, soundtracks, demos | Filtered out automatically |

## Requirements

* **IGDB API key** — needed to match Steam games to the IGDB database. [[Set up IGDB|API-Keys-Setup]]
* **Steam Web API key** — get one for free at [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey)
* **Steam ID (64-bit)** — find yours at [steamidfinder.com](https://steamidfinder.com)
* **Public Steam profile** — your game library must be visible

## How to import
![steam-keys](https://github.com/user-attachments/assets/23feb407-4d89-4455-9429-ff5f793fb56d)

1. In Tonkatsu Box: go to **Settings → Import → Steam Library**
2. Enter your **Steam API Key**
3. Enter your **Steam ID (64-bit)**

![steam-keys](https://github.com/user-attachments/assets/8478f906-92d7-45f5-8784-a36257ee61da)

4. (Optional) Tick **Remember credentials** to save the API key and Steam ID locally — next time the form opens prefilled. Unchecking and starting an import wipes the saved pair.
5. Choose target collection:
   * **Create new collection** — creates "Steam Library"
   * **Use existing collection** — select from dropdown
6. Tap **Import**

## Import progress

During import you'll see:

* Current stage (fetching library, matching games)
* Progress bar with current / total count
* Name of the game being matched
* Live counters: imported, added to wishlist, updated

![steam-complete](https://github.com/user-attachments/assets/75ddbebd-fc07-4dfd-8c9f-a0d1d78c1c9d)


## How matching works

For each game in your Steam library:

1. The app searches IGDB by the game's name
2. It picks the best match: exact name > substring match > first result
3. If found — the game is added to the collection with PC platform
4. If not found — the game is saved to your **Wishlist** with a media type hint

## Duplicate handling

When importing into an existing collection:

* Games already in the collection are **updated** (not skipped):
  * Playtime comment is refreshed with the latest data
  * Started date is updated from Steam's "last played"
  * Status is upgraded only from Not Started → In Progress (never downgrades Completed or Dropped)
* Wishlist entries are deduplicated — existing unresolved items with the same name are not duplicated

## Rate limiting

IGDB has a limit of 4 requests per second. The importer automatically adds delays to stay within the limit. A library of 200 games takes about 1-2 minutes.

## Tips

* You can re-import to update playtime data — existing items will be updated, not duplicated
* Games filtered as DLC/soundtracks/demos won't appear — this is automatic based on the game name
* If IGDB connection is not set up, a warning appears at the top of the import screen
