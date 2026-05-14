# Settings

The Settings screen is organized into sections. Access it from the **Settings** tab (gear icon).

## App profiles

> Since v0.28.0 this block was renamed from «Profiles» to **«App profiles»** to distinguish it from the "Collection author" block below.

**Current profile** — shows the name of the active profile. Tap to open the Profiles management screen where you can create, edit, delete, and switch between profiles. Each profile has its own isolated database and image cache. (since v0.23.0)

[[Learn more about User Profiles →|User-Profiles]]

## Collection author

> Since v0.28.0 this block was renamed from «Profile» to **«Collection author»** for clarity.

**Author name** — the name that appears as the author on collections you create and export. Other users will see this name when they import your collection.

## Appearance

**App Language** — switch between English and Русский. Changes the entire interface immediately.

**Content Language** — the language for movie and TV show descriptions fetched from TMDB. Choose English or Русский. This does not affect the app interface — only the content from TMDB.

**Recommendations** — show or hide the "Similar titles" section on movie and TV show detail pages. When enabled, you'll see recommendations from TMDB at the bottom of each detail screen. Turn off if you prefer a cleaner detail view.

**Hide empty media type filters** (since v0.29.0) — hides media-type chevrons (Games, Movies, TV, Animation, Visual Novels, Manga, Anime, Custom) in the filter bar when there are no items of that type. Applies to the filter bar inside a collection and to the unified all-items view opened from the home tab. Off by default; a currently selected type stays visible even if its count drops to zero so you can still clear the filter.

**Rich collection view** (since v0.28.0) — personalize collections with a cover image and description instead of the default cover mosaic. When enabled, collection cards and the collection screen switch to a hero-banner layout. Cover and description are edited from each collection's long-press / right-click **Rename** dialog (the Rename dialog now also handles description and cover). [[Details →|Collections#personalized-view-since-v0280]]

**Discord Rich Presence** (desktop only) — show the currently viewed collection item in your Discord status. When enabled, opening an item detail card displays the activity in Discord:

* **Games**: "Playing Final Fantasy VII" — platform, year, and RetroAchievements progress (if linked)
* **Anime/TV**: "Watching Attack on Titan" — episode progress
* **Movies**: "Watching Inception" — runtime, year
* **Manga/VN**: "Reading One Piece" — chapter progress

The RA icon appears on games linked to RetroAchievements, showing achievement count and award status (Beaten/Mastered). Status clears when you leave the detail screen. Requires Discord desktop app to be running.

## Data Sources

**API Keys** — configure connections to external databases (IGDB, TMDB, SteamGridDB). Shows how many keys are active. Tap to open the full credentials screen.

[[Detailed API Keys guide|API Keys Setup]]

## Storage

**Image Cache** — manage offline storage for cover images.
* Toggle offline mode on/off
* Choose cache folder (desktop only)
* View cache size and image count
* Clear cache

**Database** — manage the local SQLite database.
* Export configuration — save all settings as a backup file
* Import configuration — restore settings from a backup
* Reset database — delete all data and start fresh (⚠️ irreversible)

## Backup (since v0.24.0)

**Backup All Data** — creates a single `.zip` archive with all collections (full export with user data, canvas, images, tier lists), wishlist, and app settings.

**Restore from Backup** — restores from a backup `.zip`. Shows a manifest preview with collection/item/wishlist counts and checkboxes for wishlist and settings restoration.

[[More about Backup & Restore|Import-Export]]

## Import

**Trakt Import** — import your watch history, ratings, and watchlist from Trakt.tv. [[Learn more|Trakt Import]]

**Steam Library** — import your Steam game library with IGDB matching, playtime tracking, and wishlist fallback. Requires IGDB API key and Steam Web API key. (since v0.21.0) [[Learn more|Steam-Import]]

**RetroAchievements** — import your retro game library with achievement progress, platform mapping, and IGDB matching. Requires IGDB API key and RetroAchievements username + API key. (since v0.22.0) [[Learn more|RetroAchievements-Import]]

> **Since v0.28.0** the Trakt, Steam, RetroAchievements, and Kodi tiles show their respective brand logos in the leading square instead of generic Material icons, so each integration is recognizable at a glance.

## Integrations

**Kodi Sync** — two-way sync with Kodi media library. Imports watched status, ratings, and progress for movies, TV shows, and anime from your Kodi instance. Requires Kodi JSON-RPC endpoint (host, port, credentials). (since v0.26.0) [[Learn more|Kodi-Sync]]

> **Since v0.28.0** the whole Kodi screen is fully localized (Russian): «Подключение / Синхронизация / Отладка», Host/Port/Username/Password fields, all hints and statuses. Technical Raw JSON-RPC labels (Kodi API method names) stay in English because they match Kodi's API.

## About

**Welcome Guide** — replay the Welcome Wizard to review the setup steps.

**Credits & Licenses** — attribution for data providers (TMDB, IGDB, VNDB, SteamGridDB) and open source licenses.

**Version** — current app version.

## Debug (development only)

Visible only in debug builds. Contains developer tools for testing image loading, SteamGridDB integration, and gamepad diagnostics (button mapping, raw events log with export to file).