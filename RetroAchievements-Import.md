# RetroAchievements Import

Import your retro gaming library from [RetroAchievements](https://retroachievements.org/) into Tonkatsu Box. Games are matched against the IGDB database, with achievement progress and status tracking.

<img width="951" height="536" alt="image" src="https://github.com/user-attachments/assets/d87767d6-6e2f-4011-af23-3d01a335b1d8" />

## What gets imported

| RA data | Tonkatsu Box |
|---------|-------------|
| Played games | Games matched to IGDB |
| Achievement progress | Saved as author comment ("RA: 24/50 achievements (48%)") |
| Highest award (mastered/beaten) | Status "Completed" |
| Games with achievements > 0 | Status "In Progress" |
| Games with 0 achievements | Status "Planned" |
| Award date (beaten/mastered) | Saved as Completed date |
| Last activity date | Saved as Started date and Last Activity date |
| Unmatched games | Added to Wishlist (optional) |
| Console/platform | Mapped to IGDB platform (50+ consoles supported) |

## Requirements

* **IGDB API key** — needed to match RA games to the IGDB database. [[Set up IGDB|API-Keys-Setup]]
* **RetroAchievements username** — your RA profile name
* **RetroAchievements Web API key** — get one at [retroachievements.org/controlpanel.php](https://retroachievements.org/controlpanel.php)

## How to import

1. In Tonkatsu Box: go to **Settings → Import → RetroAchievements**
2. Enter your **RA Username**
3. Enter your **RA API Key**
4. (Optional) Tap **Verify Connection** to preview your profile

<img width="951" height="536" alt="image" src="https://github.com/user-attachments/assets/31b5b8a7-df40-49d4-8530-4d68fd632deb" />

5. Configure options:
   * **Add unmatched games to Wishlist** — saves games that couldn't be found in IGDB
6. Choose target collection:
   * **Create new collection** — creates "RA Games"
   * **Use existing collection** — select from dropdown
7. Tap **Start Import**

## Import progress

During import you'll see:

* Current stage (fetching RA library, matching games in IGDB)
* Progress bar with current / total count
* Name of the game being matched
* Live counters: added, updated, added to wishlist

## How matching works

For each game in your RA library:

1. The app searches IGDB by the game's title, filtered by the mapped platform (e.g., SNES → IGDB platform 19)
2. It picks the best match: exact name > substring match > first result
3. If no results with platform filter — retries without the filter
4. If found — the game is added to the collection with the correct retro platform
5. If not found — the game is saved to your **Wishlist** with console name

## Platform mapping

<img width="951" height="536" alt="image" src="https://github.com/user-attachments/assets/f5522c5d-1985-4626-b012-27333f7bab27" />


The importer maps 50+ RetroAchievements consoles to IGDB platforms, including:

NES, SNES, N64, Game Boy, GBA, Game Boy Color, Genesis/Mega Drive, Master System, Game Gear, Saturn, Dreamcast, Sega CD, 32X, PlayStation, PS2, PSP, Nintendo DS, 3DS, TurboGrafx-16, PC Engine, Neo Geo, Atari 2600/7800/Jaguar/Lynx, 3DO, ColecoVision, Virtual Boy, WonderSwan, Game & Watch, Arcade, and more.

## Duplicate handling

When importing into an existing collection:

* Games already in the collection are **updated** (not skipped):
  * Achievement comment is refreshed with the latest data
  * Status is upgraded only (In Progress → Completed), never downgraded (Completed and Dropped are preserved)
  * Activity dates (completed, last played) are updated
* Wishlist entries are deduplicated — existing unresolved items with the same name are not duplicated

## Rate limiting

* RA API: 1 request per second between paginated calls
* IGDB: 300ms between search requests
* A library of 200 games takes about 2-3 minutes

## Tips

* You can re-import to update achievement data — existing items will be updated, not duplicated
* Verify your credentials first with the **Verify Connection** button — it shows your profile with points and member date
* If IGDB connection is not set up, a warning appears at the top of the import screen
* The importer fetches both completion progress and award dates in parallel for faster loading
