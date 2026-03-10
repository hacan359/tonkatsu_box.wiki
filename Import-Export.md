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
* Author comments (personal comments are NOT exported)
* Canvas layout — items, text notes, connections, positions
* Canvas images

### What's NOT included

* Personal comments (private to you)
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

**Full import** (from .xcollx with embedded data): All items, covers, and metadata are restored from the file. No API calls needed. Works offline.

**Light import** (from .xcollx without embedded data): The file contains only IDs and basic info. The app fetches full details from the API (IGDB, TMDB, VNDB). Requires API keys and internet.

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

## File format

`.xcollx` is a ZIP archive containing JSON data and embedded images. It's an open format — you can unzip and inspect the contents. See [RCOLL_FORMAT.md](https://github.com/hacan359/tonkatsu_box/blob/main/docs/RCOLL_FORMAT.md) for the full specification.

## Tips

* Export your collections regularly as backups
* Share `.xcollx` files with friends — they can import them directly
* Pre-made collections work without any API keys