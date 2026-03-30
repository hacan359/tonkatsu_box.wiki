# Import / Export

Tonkatsu Box uses `.xcollx` files to share collections. A single file contains all items, metadata, covers, canvas layouts, and settings.

## Exporting a collection

1. Open a collection
2. Tap the **menu** (⋮) → **Export**
3. Choose where to save the `.xcollx` file
4. Done — the file includes everything: items, covers, ratings, statuses, canvas

<img width="951" height="536" alt="export_col" src="https://github.com/user-attachments/assets/26a57a04-e711-4073-acff-f03af3ab0093" />

### What's included in the export

* All collection items with their metadata
* Cover images (embedded in the file)
* Your ratings and statuses
* Author comments
* Canvas layout — items, text notes, connections, positions
* Canvas images
* Collection tags and item-tag assignments (since v0.24.0)

### Include personal data (since v0.24.0)

When exporting, an optional **"Include personal data"** checkbox is available. When enabled, the export also includes:

* User status and dates (started, completed, last activity)
* Personal notes (user comments)
* Episode progress (current season, current episode)
* Sort order and date added

Files with personal data have a `user_data: true` flag in the header. On import, personal data is automatically restored when present. Files without the flag import as before (backward compatible).

### What's NOT included

* Wishlist items
* API keys or app settings

## Importing a collection

### From a file

1. Go to **Collections** tab
2. Tap **Import** (or menu → Import)
3. Select a `.xcollx` file
4. Choose: create a new collection or add to an existing one
5. Import runs — items are matched against the database and added

<img width="951" height="536" alt="import_col" src="https://github.com/user-attachments/assets/95865443-d3eb-46eb-bb51-a7d971c7bca5" />

### Import modes

**Full export** (`.xcollx`): All items, covers, metadata, canvas layout, and tier lists. Works offline on import. (since v0.14.0)

**Light export** (`.xcoll`): Items and metadata only, smaller file size. Requires API keys on import to fetch covers and details. (since v0.14.0)

When importing into an **existing collection**, duplicates are updated (author comment, rating) instead of skipped, and canvas/tier lists from the file are not imported to avoid duplication. (since v0.21.0)

### What happens during import

1. Collection is created (or selected)
2. Items are added with their statuses and ratings
3. Cover images are extracted and cached
4. Canvas layout is restored (if present)
5. If media data is not embedded — it's fetched from the API

## Pre-made collections

Download ready-made collections from [tonkatsu-collections](https://github.com/hacan359/tonkatsu-collections):

* **23 retro platforms** — complete game libraries with covers (Atari, NES, SNES, Genesis, PS1, N64, GBA, and more)
* **Curated "Top Rated"** lists for PS2, PS3, PS4, PS5, Xbox 360, Xbox One, Wii, Switch, PC
* **Movie and anime** collections from TMDB

Each file is 1-22 MB depending on the platform and number of games.

## Copy as Text (since v0.23.0)

In addition to file export, you can copy your collection as formatted text to the clipboard:

* **Copy as List**: Quick copy using the default template `{name} ({year})` — one click, no dialog
* **Copy as Text…**: Opens a dialog with a customizable template, token chips, sort options, and a live preview

Available tokens: `{name}`, `{year}`, `{rating}`, `{myRating}`, `{platform}`, `{status}`, `{genres}`, `{notes}`, `{type}`, `{#}`

Your custom template is saved between sessions.

[[More details in Collections|Collections]]

## File format

`.xcollx` is a ZIP archive containing JSON data and embedded images. It's an open format — you can unzip and inspect the contents. See [RCOLL_FORMAT.md](https://github.com/hacan359/tonkatsu_box/blob/main/docs/RCOLL_FORMAT.md) for the full specification.

## Full backup & restore (since v0.24.0)

Back up everything in one click: **Settings → Backup → Backup All Data**. The backup `.zip` includes:

* All collections (full export with user data, canvas, images, tier lists)
* Wishlist items
* App settings

To restore: **Settings → Backup → Restore from Backup** → select the `.zip` file. A confirmation dialog shows a manifest preview (collection count, item count, wishlist count) with checkboxes for restoring wishlist and settings. Collections are always created as new (no merge). Wishlist entries are deduplicated by text.

## Tips

* Use **Full Backup** for a complete snapshot — it's faster than exporting collections individually
* Share `.xcollx` files with friends — they can import them directly
* Pre-made collections work without any API keys

## See also

* [[Trakt Import|Trakt-Import]] — import movies and TV shows from Trakt.tv
* [[Steam Import|Steam-Import]] — import your Steam game library
* [[RetroAchievements Import|RetroAchievements-Import]] — import retro games with achievement progress