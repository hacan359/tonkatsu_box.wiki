# Search

The Search screen lets you find games, movies, TV shows, anime, and visual novels across multiple databases.

## Overview

Movie

<img width="951" height="536" alt="search_source" src="https://github.com/user-attachments/assets/3f349d84-14e8-45e6-b71d-e470c88bfc40" />

Games

<img width="951" height="536" alt="image" src="https://github.com/user-attachments/assets/742c7ac2-6340-48e9-b37d-df1544aaa58c" />


At the top — a search field and a **source dropdown**. Select a source, type a query, browse results.

## Source grouping (since v0.23.0)

Sources in the dropdown are grouped by provider with section headers and dividers:

* **TMDB** — Movies, TV Shows, Anime
* **IGDB** — Games
* **AniList** — Anime, Manga
* **VNDB** — Visual Novels

This makes it easy to find the right source when the list grows.

## Available sources

| Source | What you can find | Key needed? |
|--------|-------------------|-------------|
| Movies | Films from TMDB | TMDB key (or built-in) |
| TV Shows | Series from TMDB | TMDB key (or built-in) |
| Anime | Animated movies & series from TMDB | TMDB key (or built-in) |
| Games | Games from IGDB (250K+ titles, 220 platforms) | IGDB key |
| Anime | Japanese anime from AniList (episodes, studios, seasons, format) | No |
| Manga | Manga from AniList | No |
| Visual Novels | Visual novels from VNDB | No |

To browse: select a source, leave the search field empty, apply filters and sort.

## Adding to collection

1. Tap a search result
2. A detail sheet opens with description, rating, genres, and year
3. Tap **Add to Collection**
4. Select a collection (or create a new one)
5. The item is added and cached locally

<img width="951" height="536" alt="image" src="https://github.com/user-attachments/assets/c8300d79-c157-4493-b51f-8fe57d4b069c" />

<img width="951" height="536" alt="image" src="https://github.com/user-attachments/assets/ef0ebac3-f579-4d6e-84bf-aa628ddbbbf8" />

## Discover feed (since v0.22.0)

When the search field is empty, a **Discover** feed shows curated sections based on the selected tab:

* **Movies** — Top Rated Movies, Upcoming Movies
* **TV Shows** — Popular TV Shows, Top Rated TV Shows
* **Anime** — Popular Anime

Trending is available on all tabs but disabled by default. Customize visible sections via the **Customize** button. (per-tab filtering since v0.22.0)

## Tips

* **No results?** Check that you selected the right source (Games vs Movies) and that the API key is set up
* **Slow search?** IGDB and VNDB may take 1-2 seconds per query — this is normal
* **Visual novels don't need a key** — VNDB is free and open, works immediately
* **TMDB has a built-in key** — movie/TV search works even without your own key, but a personal key is recommended for heavy use
* **Trending sort** — some sources support a "Trending" sort option to see what's popular right now
