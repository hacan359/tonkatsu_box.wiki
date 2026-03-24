The Settings screen is organized into sections. Access it from the **Settings** tab (gear icon).

## Profiles

**Current profile** — shows the name of the active profile. Tap to open the Profiles management screen where you can create, edit, delete, and switch between profiles. Each profile has its own isolated database and image cache. (since v0.23.0)

[[Learn more about User Profiles →|User-Profiles]]

## Profile

**Author name** — the name that appears as the author on collections you create and export. Other users will see this name when they import your collection.

## Appearance

**App Language** — switch between English and Русский. Changes the entire interface immediately.

**Content Language** — the language for movie and TV show descriptions fetched from TMDB. Choose English or Русский. This does not affect the app interface — only the content from TMDB.

**Recommendations** — show or hide the "Similar titles" section on movie and TV show detail pages. When enabled, you'll see recommendations from TMDB at the bottom of each detail screen. Turn off if you prefer a cleaner detail view.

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

## Import

**Trakt Import** — import your watch history, ratings, and watchlist from Trakt.tv. [[Learn more|Trakt Import]]

**Steam Library** — import your Steam game library with IGDB matching, playtime tracking, and wishlist fallback. Requires IGDB API key and Steam Web API key. (since v0.21.0) [[Learn more|Steam-Import]]

## About

**Welcome Guide** — replay the Welcome Wizard to review the setup steps.

**Credits & Licenses** — attribution for data providers (TMDB, IGDB, VNDB, SteamGridDB) and open source licenses.

**Version** — current app version.

## Debug (development only)

Visible only in debug builds. Contains developer tools for testing image loading, SteamGridDB integration, and gamepad support.