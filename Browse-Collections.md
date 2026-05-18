# Browse Online Collections

Browse and download pre-made collections directly from the app. No need to search for files manually - everything is available in one screen.

> Requires Tonkatsu Box v0.25+

## How to use

1. Go to **Settings > Import > Browse Online Collections**
2. Browse the catalog - 45+ collections across 32 platforms
3. Use filters and search to find what you need
4. Tap **Download** on any collection
5. Choose: **New collection** or **Existing collection**
6. Import runs automatically

## What's available

### Game platforms (32 platforms)

Complete game libraries and "Top 50" lists for retro and modern platforms:

| Era | Platforms |
|-----|-----------|
| 8-bit | NES, Master System, Atari 2600, Atari 7800 |
| 16-bit | SNES, Genesis, Game Boy, Game Gear, TurboGrafx, Neo Geo, Sega 32X, Sega CD |
| 32/64-bit | PS1, N64, Saturn, 3DO, Atari Jaguar |
| 6th gen | PS2, Dreamcast, GameCube, Xbox, GBA, GBC |
| 7th gen | PS3, Wii, Xbox 360, PSP |
| Modern | PS4, PS5, Switch, Xbox One, PC |

### Movies, TV Shows & Anime

* Best Anime Movies (TMDB)
* Best Anime Series (TMDB)
* Top Rated Movies (TMDB)
* Top Rated TV Shows (TMDB)

## Filters

* **Platform / Media type** - filter by a specific platform or media type (games, movies, animation, TV shows)
* **Category** - Complete Libraries, Curated Lists, Hidden Gems, Challenges
* **Search** - search by name, description, or platform

## Import target

When downloading, you choose where to import:

* **New collection** - creates a fresh collection with the downloaded data, including canvas layout, tier lists, tags, and cover images
* **Existing collection** - adds items to a collection you already have. Duplicates are updated. Tier lists and tags from the file are also imported. Canvas layout is skipped to avoid duplication.

## Collection formats

Each collection in the catalog shows its format:

* **Full (offline)** - `.xcollx` file with embedded covers and metadata. Works without API keys.
* **Light (needs API keys)** - `.xcoll` file with item IDs only. Requires IGDB/TMDB API keys to fetch covers on import.

Currently all collections in the repository are in **Full** format.

## Source repository

Collections are hosted at [tonkatsu-collections](https://github.com/hacan359/tonkatsu-collections) on GitHub. The catalog is open-source - anyone can contribute by exporting a collection from Tonkatsu Box and submitting a pull request.

## See also

* [[Import / Export|Import-Export]] - manual file import and export
* [[Collections|Collections]] - managing your collections
* [[API Keys Setup|API-Keys-Setup]] - required for light format imports
