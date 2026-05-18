# MyAnimeList Import

Import your anime and manga lists from a MyAnimeList XML export. Entries are matched against AniList by MAL ID, with status, score, progress, and dates preserved. (in v0.29.0)

## What gets imported

| MAL data | Tonkatsu Box |
|----------|-------------|
| Anime / manga entries | Items matched to AniList by MAL ID |
| `my_status` | Status (Watching/Reading → In Progress, On-Hold → Planned, etc.) |
| `my_score` (1–10) | User rating |
| `my_watched_episodes` | Current episode (anime) |
| `my_read_chapters` / `my_read_volumes` | Current chapter / volume (manga) |
| `my_start_date` / `my_finish_date` | Started / Completed dates |
| `my_tags` | Saved into the user comment |
| `my_times_watched` / `my_times_read` | Saved into the user comment |
| `my_comments` | Appended to the user comment |
| Entries not found on AniList | Added to Wishlist with the MAL note |

A link back to the MyAnimeList page (`https://myanimelist.net/anime/<id>` or `/manga/<id>`) is added to every imported item's comment.

## Requirements

* **No API key needed** — the importer reads a local XML file you export from MAL.
* **Internet connection** — used to resolve MAL IDs to AniList entries.

## How to export your MAL list

1. Open [myanimelist.net/panel.php?go=export](https://myanimelist.net/panel.php?go=export) (you must be signed in).
2. Choose **Anime List** or **Manga List** and click **Export My List**.
3. MAL gives you a `.xml.gz` archive — unpack it to get the `.xml` file.
4. Repeat for the other list if you want to import both anime and manga.

## How to import

1. In Tonkatsu Box: go to **Settings → Import → MyAnimeList**
2. Add the **Anime list** XML file and/or the **Manga list** XML file (at least one is required)
3. Choose target collection:
   * **Create new collection** — creates a new collection with a name you provide
   * **Use existing collection** — pick one from the dropdown
4. Tap **Start Import**

## Import progress

During import you'll see:

* Current stage: *Reading files → Resolving anime on AniList → Resolving manga on AniList → Importing entries*
* Progress bar with current / total count
* Name of the entry being processed
* Live counters: imported, added to wishlist, updated, and (since v0.30.0) **skipped — AniList unreachable**

### Rate-limit handling (since v0.30.0)

AniList enforces a per-minute request budget (90 / min normally, 30 / min while degraded). When the importer hits 429 Too Many Requests, the affected batch waits the interval AniList asks for and retries up to three times; the progress screen shows a stage like *"AniList rate-limit reached — retrying in 47s (attempt 1/3)"* and the cumulative collection counter stays in place during the wait.

Ids that still fail after all retries land in the **skipped — AniList unreachable** bucket. Skipped entries are *not* placed in the Wishlist — they're left out of the collection entirely so a future re-import (when AniList is reachable) can pick them up cleanly.

## How matching works

For each MAL entry the importer asks AniList for the title with the matching MAL ID:

1. If AniList returns an entry → it's saved to your library and added to the chosen collection
2. If AniList has no record for that MAL ID → the entry goes to your **Wishlist** with a note containing status, score, tags, and comments

For entries with status **Completed**, episode/chapter/volume counters are filled in from AniList totals (or from the MAL XML if AniList doesn't know).

## Duplicate handling

Re-importing into the same collection has two modes, controlled by the **Overwrite existing entries** toggle on the import screen (off by default since v0.30.0).

**Off (default)** — matched entries are left fully intact: your status, rating, progress, dates, and personal comment all survive. Only **new** entries from the export are added. Useful when you keep editing values manually inside Tonkatsu Box and don't want a re-import to roll them back to the MAL state.

**On** — matched entries are merged with the MAL data via the standard rules:

* **Status** — merged via the external-status rules (never downgrades Completed or Dropped)
* **Progress** — `max(local, MAL)` for episodes/chapters/volumes
* **Rating** — MAL score wins if it's set
* **Dates** — earliest *Started*, latest *Completed*
* **User comment** — rebuilt from fresh MAL data (MAL link, tags, rewatch count, your comment)

Wishlist entries (since v0.30.0) carry a `MyAnimeList-<timestamp>` auto-tag per import run; the existing untagged unresolved entry is updated and gets the import's tag, while items already tagged manually are left untouched. Two imports back-to-back never merge into the same bucket — see the [Wishlist](Wishlist) page for filtering and bulk-removing a single import.

## Tips

* You can import only anime, only manga, or both at once
* Re-import to refresh progress and dates after watching/reading more — existing items will be updated
* If an entry didn't match on AniList, check the Wishlist — the MAL link is included so you can resolve it manually
