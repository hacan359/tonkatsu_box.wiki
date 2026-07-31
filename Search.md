# Search

The Search screen lets you find games, movies, TV shows, anime, visual novels, manga, and books across multiple databases.

## Overview

Movie

<img width="951" height="536" alt="search_source" src="https://github.com/user-attachments/assets/3f349d84-14e8-45e6-b71d-e470c88bfc40" />

Games

<img width="951" height="536" alt="image" src="https://github.com/user-attachments/assets/742c7ac2-6340-48e9-b37d-df1544aaa58c" />


At the top - a search field and a **source dropdown**. Select a source, type a query, browse results.

## Source grouping

Sources in the dropdown are grouped with section headers and dividers:

* **TMDB** - Movies, TV Shows, Anime
* **TVmaze** - TV Shows
* **IGDB** - Games
* **AniList** - Anime, Manga
* **Kitsu** - Anime, Manga
* **MangaBaka** - Manga, manhwa, manhua, light novels
* **MangaDex** - Manga
* **VNDB** - Visual Novels
* **Books** - OpenLibrary, Fantlab, Google Books, Hardcover, ComicVine

This makes it easy to find the right source when the list grows.

## Available sources

| Source | What you can find | Key needed? |
|--------|-------------------|-------------|
| Movies | Films from TMDB | TMDB key (or built-in) |
| TV Shows | Series from TMDB | TMDB key (or built-in) |
| Anime | Animated movies & series from TMDB | TMDB key (or built-in) |
| Games | Games from IGDB (250K+ titles, 220 platforms) | IGDB key |
| TV Shows (TVmaze) | Series from TVmaze, with seasons and episodes | No |
| Anime | Japanese anime from AniList (episodes, studios, seasons, format) | No |
| Anime (Kitsu) | Japanese anime from Kitsu, with per-episode data | No |
| Manga (AniList) | Manga from AniList | No |
| Manga (Kitsu) | Manga from Kitsu | No |
| Manga (MangaBaka) | Manga, manhwa, manhua, and light novels from MangaBaka | No |
| Manga (MangaDex) | Manga from MangaDex, with localized titles and chapter counts | No |
| Visual Novels | Visual novels from VNDB | No |
| Books (OpenLibrary) | Books from Open Library | No |
| Books (Fantlab) | Books from Fantlab, with editions and similar titles | No |
| Books (Google Books) | Books from Google Books | Google key (or built-in) |
| Books (Hardcover) | Books from Hardcover, graphic novels included | Hardcover token |
| Comics (ComicVine) | Comic volumes and issues from ComicVine | ComicVine key |

To browse: select a source, leave the search field empty, apply filters and sort.

## Filters

Filters are chip rows above the results. Most are multi-select popovers - tap to open, pick one or several values, apply. A value of "Any" clears the filter. Filters work both during text search and in empty-query browse mode.

### Movies / TV / Anime (TMDB)

* **Genre** - multi-select (Action + Thriller → titles that match any selected genre)
* **Year** - individual years from the current year down to **1980**, plus decade buckets for **1970s** and **1960s**. The popover is searchable because the list is long
* **Min rating** - Any / 6+ / 7+ / 8+ / 9+ (uses TMDB's 1-10 scale, sent as `vote_average.gte`)
* **Min votes** - Any / 100 / 500 / 1000 / 5000. Pair with Min rating to filter out "10/10 with one vote" noise. Previously this auto-applied only on the "Top rated" sort and was not user-adjustable
* **Original language** - dropdown of the 10 most common languages (en, ja, ko, zh, fr, es, de, ru, it, pt). Useful for anime (ja), K-drama (ko), C-drama (zh)

### Games (IGDB)

* **Genre** - multi-select (OR match)
* **Platform** - multi-select across IGDB's 220 platforms
* **Year** - same wide list (1980-current + 1970s/1960s)
* **Min rating** - Any / 6+ / 7+ / 8+ / 9+ on the familiar 1-10 scale (converted to IGDB's native 0-100 under the hood)
* **Game mode** - Single player / Multiplayer / Co-operative / Split screen / MMO / Battle Royale (multi-select)

### Anime (AniList)

* **Genre** - multi-select
* **Status** - Releasing / Finished / Not yet released / Cancelled / Hiatus
* **Format** - TV / Movie / OVA / ONA / Special / TV Short / Music
* **Year** - filters by the anime's start date, which works reliably for all titles including older and cancelled ones

### Manga (AniList)

* **Genre** - multi-select
* **Format** - Manga / Novel / One-shot (AniList's own `MediaFormat` enum; manhwa/manhua are tracked separately by country of origin and aren't exposed as format values)
* **Status** - Publishing / Finished / Not yet published / Cancelled / Hiatus
* **Year** - filters by publication start date

### Anime / Manga (Kitsu)

Kitsu is keyless, searchable by title, and it also browses with an empty query:

* **Subtype** - TV / Movie / OVA / ONA / Special for anime; manga / novel / one-shot and the rest for manga
* **Status** - the title's release status
* **Sort** - Relevance / Popular / Top rated / Newest

A Kitsu anime card uses the provider's wide art as the card backdrop.

### Manga (MangaDex)

* **Genre** - multi-select
* **Tag** - the provider's own tag list
* **Status** - ongoing / completed / hiatus / cancelled
* **Demographic** - shounen / shoujo / seinen / josei
* **Content rating** - safe / suggestive / erotica / pornographic
* **Sort** - relevance, popularity, latest upload and so on

### TV Shows (TVmaze)

Title search only, no filters and no browse mode. Films are not in the TVmaze catalog.

### Manga (MangaBaka)

MangaBaka is an open catalog of manga, manhwa, manhua, and light novels. No anime here. All its filters are single-pick dropdowns:

* **Type** - manga, manhwa, manhua, light novel, and so on
* **Genre** - picked from a fixed list
* **Tag** - the full tag list (around 2,700 entries) loads the first time you open the picker. There's a Refresh button right inside it if you want the latest catalog
* **Status** - the title's release status
* **Content rating** - Safe / Suggestive / Explicit

### Visual Novels (VNDB)

* **Tags** - VNDB's native tagging (content, style, setting)

### Books (OpenLibrary / Fantlab)

Books come from two providers, both free and keyless:

* **OpenLibrary** - type a title or author and search. Wide English-language catalog.
* **Fantlab** - filter by **work type** (novel, novella, short story, cycle, and so on). A Fantlab book has a choice of editions, each with its own cover, and a "Similar books" row on its detail page. See [[Item Details]].

## Adding to collection

1. Tap a search result
2. A detail sheet opens with description, rating, genres, and year
3. Tap **Add to Collection**
4. Select a collection (or create a new one)
5. The item is added and saved locally

### Adding to several collections at once

Under the filter bar sits a row of collection chips. Select one or more and tapping a result drops it straight into every selected collection - no dialog per result, just one message with the outcome. A counter pinned at the left edge of the row shows how many collections are selected and clears the selection on tap.

With no chips selected, tapping works as before and opens the detail sheet.

> Stocking up a fresh "JRPG backlog" collection? Select its chip once and tap through the search results one after another.

Opening Search from a collection's own add button pre-selects that collection's chip. Games ask for the platform once and reuse the answer for every selected collection.

### What game cards show

Game cards carry a small clock badge with the average time to beat, in hours. The number comes with the search results and is not saved anywhere - it's a hint for choosing, visible only here.

Manga and anime cards caption their specific format (Manhwa, OVA, Light Novel, ...) instead of the generic type name.

<img width="951" height="536" alt="image" src="https://github.com/user-attachments/assets/c8300d79-c157-4493-b51f-8fe57d4b069c" />

<img width="951" height="536" alt="image" src="https://github.com/user-attachments/assets/ef0ebac3-f579-4d6e-84bf-aa628ddbbbf8" />

## Discover feed

When the search field is empty, a **Discover** feed shows curated sections based on the selected tab:

* **Movies** - Top Rated Movies, Upcoming Movies
* **TV Shows** - Popular TV Shows, Top Rated TV Shows
* **Anime** - Popular Anime

Trending is available on all tabs but disabled by default. Customize visible sections via the **Customize** button.

## Tips

* **No results?** Check that you selected the right source (Games vs Movies) and that the API key is set up
* **Slow search?** IGDB and VNDB may take 1-2 seconds per query - this is normal
* **Visual novels don't need a key** - VNDB is free and open, works immediately
* **Keyless alternatives** - TVmaze for TV shows, Kitsu for anime and manga, MangaDex for manga, OpenLibrary and Fantlab for books: all work with no setup at all
* **TMDB has a built-in key** - movie/TV search works even without your own key, but a personal key is recommended for heavy use
* **Trending sort** - some sources support a "Trending" sort option to see what's popular right now
