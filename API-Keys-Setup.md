# API Keys Setup

Tonkatsu Box uses free APIs to fetch game and movie data. All keys are free and take a few minutes to set up.

## IGDB - for games (recommended)

IGDB is powered by Twitch (Amazon), so you need a Twitch developer account.

### Step by step

1. Go to [dev.twitch.tv/console](https://dev.twitch.tv/console) and log in (or create a free Twitch account)


2. Click **Register Your Application**
3. Fill in the form:
   * **Name**: anything (e.g. "my-tonkatsu")
   * **OAuth Redirect URLs**: `http://localhost`
   * **Category**: Application Integration
4. Click **Create**
5. Open your new app → copy **Client ID**
6. Click **New Secret** → copy **Client Secret**

<!-- ![Twitch app credentials](screenshot) -->

7. In Tonkatsu Box: go to **Settings → API Keys**
8. Paste **Client ID** and **Client Secret** into the IGDB section
9. Tap **Verify Connection**

<!-- ![App credentials screen](screenshot) -->

✅ Done! You now have access to 250,000+ games across 220 platforms.

### Troubleshooting

* **"Connection error"**: Double-check that you copied both Client ID and Client Secret correctly, without extra spaces
* **"Not connected"**: Your token may have expired - tap Verify Connection again to refresh it
* **Twitch asks for 2FA**: You may need to enable Two-Factor Authentication on your Twitch account before creating developer apps

## TMDB - for movies, TV shows & anime (recommended)

1. Go to [themoviedb.org](https://www.themoviedb.org/) and create a free account
2. Go to **Settings → API** in your TMDB profile
3. Click **Request an API Key** → choose **Developer**
4. Fill in the form (any info works - personal use is fine)
5. Copy the **API Key (v3 auth)**
6. In Tonkatsu Box: **Settings → API Keys → TMDB section** → paste the key

<!-- ![TMDB key setup](screenshot) -->

✅ Done! You now have access to movies, TV shows, and anime search.

> 💡 The app comes with a built-in TMDB key for basic use. Your own key is recommended if you search a lot.

### Content language

After setting up TMDB, you can choose the language for movie/show descriptions:

**Settings → Content Language** → English or Русский

This controls the language of titles, descriptions, and genres from TMDB.

## TheTVDB - a second source for movies & TV shows (optional)

TheTVDB answers alongside TMDB in movie and TV search, and its series bring their own seasons and episodes to the episode tracker.

1. Go to [thetvdb.com](https://thetvdb.com/) and create a free account
2. Open [thetvdb.com/api-information](https://thetvdb.com/api-information) and request a **v4** API key
3. Copy the key
4. In Tonkatsu Box: **Settings → API Keys → TheTVDB API (Movies & TV)** → paste the key → **Test**

The Test button performs a real sign-in, so an invalid key is reported immediately. A **Reset** action puts the built-in key back.

### Notes

* TheTVDB publishes no user rating, only a popularity score - its titles carry no rating badge.
* Genre and year filters apply in **browse** mode. TheTVDB's search endpoint takes no filters, so with a query typed in they do not narrow the result.
* Without a key the two TheTVDB chips start switched off instead of failing every request.
* Movies are multi-source now: the same film can come from TMDB and from TheTVDB and they are tracked as separate entries. After upgrading to 0.42 movie covers are re-downloaded once, because the cover cache is namespaced per provider.

## SteamGridDB - for game artwork on boards (optional)

1. Go to [steamgriddb.com](https://www.steamgriddb.com/) and create a free account
2. Go to **Preferences → API**
3. Copy your **API Key**
4. In Tonkatsu Box: **Settings → API Keys → SteamGridDB section** → paste

✅ Done! You can now browse and add high-quality game artwork to your canvas boards.

> 💡 The app comes with a built-in SteamGridDB key. Your own key is optional.

## ScreenScraper - for extended game media (optional)

ScreenScraper provides extra game media that IGDB doesn't have: original box art (front and back), 3D box renders, wheel/marquee artwork, title screens, in-game screenshots, fan art, and mix renders. It covers 52 retro and modern platforms (NES through PS4, Saturn, Dreamcast, arcade, handhelds, etc.).

The app ships with built-in **developer credentials** so the integration works out of the box, but you must add a free **user account** to actually hit the API.

### Step by step

1. Go to [screenscraper.fr](https://www.screenscraper.fr/) and click **Inscription** (top right) to create a free account
2. Confirm your email
3. In Tonkatsu Box: **Settings → API Keys → ScreenScraper section**
4. Enter your **ssid** (your screenscraper.fr username) and **sspassword**
5. Tap **Check Quota** to verify - you should see your account level, daily quota and per-minute limit

✅ Done! Open any game detail screen on a supported platform - a media gallery appears with extra artwork.

### Notes

- Free members get 20,000 requests per day, more than enough for normal browsing. Results are saved on disk for 30 days, so opening the same game again does not hit the network.
- If a game is not found, that result is also saved so the app does not keep retrying.
- If you see nothing on a game's detail screen, the platform may not be in the [supported list](https://github.com/hacan359/tonkatsu_box/blob/main/lib/shared/constants/screenscraper_systemes.dart), or the game name doesn't match any ScreenScraper entry.

## Comic Vine - for comics & graphic novels (optional)

Comic Vine adds a **Comics** source to the books search tab: a large catalog of comic and graphic-novel series (volumes) with publishers, start years, issue counts, covers, creators, and characters.

There is no built-in key, so the Comics source stays empty until you add your own free key.

### Step by step

1. Go to [comicvine.gamespot.com](https://comicvine.gamespot.com/) and create a free account (**Sign Up**, top right). Comic Vine is part of the GameSpot network, so an existing GameSpot/Fandom login works too
2. While logged in, open the API page: [comicvine.gamespot.com/api](https://comicvine.gamespot.com/api/)
3. Your personal **API key** is shown at the top of that page - copy it

<!-- ![Comic Vine API key page](screenshot) -->

4. In Tonkatsu Box: **Settings → API Keys → ComicVine section** → paste the key
5. Tap **Test** to verify - you should see "ComicVine API key is valid"

✅ Done! Open **Search → Books** and the Comics source now returns results.

### Notes

- The free key is rate-limited to **200 requests per hour**. Normal browsing stays well under it.
- Comic Vine data is for **non-commercial use** only.
- Comics appear inside the **Books** search tab alongside OpenLibrary and Fantlab, not as a separate tab.

## Hardcover - for books (optional)

Hardcover adds a book source to the Books search tab, and it lets you import a Hardcover library into a collection. It needs a free personal access key.

### Step by step

1. Go to [hardcover.app](https://hardcover.app/) and log in (or create a free account)
2. Open your **account settings**
3. Copy your **personal access key**
4. In Tonkatsu Box: **Settings → API Keys → Hardcover section** → paste the key
5. Tap **Test** to verify - you should see "Hardcover API token is valid"

✅ Done! Open **Search → Books** and the Hardcover source now returns results. You can also import a library from **Settings → Import → Hardcover**.

### Notes

- The access key is valid for one year and renews each year, so you replace it once a year.
- See [[Hardcover Import]] for how the library import and the edition picker work.

## Podcast Index - for podcasts (optional)

Podcast Index is the podcast catalog behind the Audio tab: podcast search, trending lists and the episode feed each podcast is saved with. Release builds ship with a built-in key pair, so podcasts work out of the box; a personal pair keeps your usage separate.

### Step by step

1. Go to [api.podcastindex.org](https://api.podcastindex.org/) and sign up
2. Copy the **API key** and the **API secret** from the account page
3. In Tonkatsu Box: **Settings → API Keys → Podcast Index API** → paste both
4. Tap **Test** to verify - you should see "Podcast Index keys are valid"

The welcome wizard asks for the same pair on first launch.

### Notes

- Podcast Index signs every request with the current time, so a system clock that drifts by minutes gets the pair rejected. Check the clock before the keys.
- The pair travels with a settings dump and with a full backup.
- On the self-hosted web build the server signs the requests, so the browser never sees the secret.

## No key needed

These sources work without any API key:

| Source | What it provides |
|--------|-----------------|
| **VNDB** | Visual novels - search, browse by tags, ratings |
| **AniList** | Anime and manga - search, browse by genre/format, progress |
| **Kitsu** | Anime and manga - search, browse, per-episode data for the tracker |
| **MangaBaka** | Manga, manhwa, manhua, light novels - search and browse |
| **MangaDex** | Manga - search, browse, localized titles, chapter counts |
| **TVmaze** | TV shows - title search, seasons, episodes, release calendar |
| **OpenLibrary** | Books - search by title or author, covers, descriptions |
| **Fantlab** | Books - search, editions with their own covers, similar titles |
| **MusicBrainz** | Music - albums, artists, editions and track lists, covers from the Cover Art Archive |
| **Pre-made collections** | .xcollx files with full libraries - fully offline |

> The **Steam**, **RetroAchievements** and **Simkl** importers also need a key or a sign-in, but you do that on their own import screens, not here. See [[Steam Import]], [[RetroAchievements Import]] and [[Simkl Import]].

## Summary

| Source | What for | Key required? | Time to set up |
|--------|----------|--------------|----------------|
| IGDB | Games (250K+ titles) | Yes (free Twitch token) | ~2 min |
| TMDB | Movies, TV, Anime | Yes (free) or use built-in | ~3 min |
| TheTVDB | Movies, TV (second source, own episodes) | Free v4 key or use built-in | ~2 min |
| SteamGridDB | Game artwork for boards | Optional (has built-in) | ~1 min |
| ScreenScraper | Extra game media (52 platforms) | Free account on screenscraper.fr | ~2 min |
| Comic Vine | Comics & graphic novels | Free key (no built-in) | ~2 min |
| Hardcover | Books (search + library import) | Free access key (no built-in) | ~2 min |
| Podcast Index | Podcasts (search + episode feeds) | Free key/secret pair or use built-in | ~2 min |
| VNDB | Visual novels | No | - |
| AniList / Kitsu | Anime, manga | No | - |
| MangaBaka / MangaDex | Manga | No | - |
| TVmaze | TV shows | No | - |
| OpenLibrary / Fantlab | Books | No | - |
| MusicBrainz | Music albums | No | - |
| Simkl | Import movies, TV shows and anime | No - sign in with a code on the import screen | ~1 min |
