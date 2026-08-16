# Personalization

A hub with three views built from your own library: your library in numbers, a word cloud of what you collect, and recommendations of what to watch next. It opens from the round logo button in the middle of the navigation bar (bottom bar on phones, side rail on desktop). A pill at the top switches between **Statistics**, **Genre cloud** and **Recommendations**, and it opens on Statistics.

## Statistics

Counters, per-type breakdowns, a month-by-month ribbon, platforms, formats, tags and a shareable summary card - all computed from the local library, for all time or for one year. [[Full description →|Statistics]]

## Genre cloud

The cloud lays out every genre, platform and release decade found across all your collections. The more often a value appears in your library, the bigger the word. Colors follow the media type the value comes from most, so a glance tells you whether "RPG" is mostly your games or your anime.

Two chip rows control what you see:

* **Genres / Platforms / Decades** - pick which facet the cloud shows.
* **Media type chips** - narrow the cloud to games, movies, anime and so on.

Each row is a single fixed-height line that runs to the screen edges and scrolls rather than wrapping - so an extra media type never steals another line from the cloud itself. Swipe it on mobile; on desktop use the hover arrows, the wheel, or click-drag.

The cloud can be dragged and zoomed with the mouse wheel or a pinch. A recenter button restores the default view if you get lost.

> Filter to Decades and you get an instant picture of which eras your library leans toward - handy for spotting that you own three hundred 90s games and almost nothing from the 2010s.

**Save as image** exports the cloud as a PNG poster through the normal Save dialog.

The cloud takes a moment to lay out when you open it; a progress indicator shows while the words find their places.

## Recommendations

The third tab suggests titles based on what you have completed, rated and marked as favorite. Suggestions arrive in rows titled "Because you liked ..." with the titles that drove the row and its defining genres shown as chips, so you can see why each group was picked.

Three taste domains run side by side, each with its own rows:

* **Movies and TV shows** - one shared genre vocabulary, learned from your completed TMDB titles. This is the only domain that needs a key.
* **Anime** - learned from your completed AniList titles.
* **Manga** - per source, so MangaBaka, MangaDex and AniList each contribute their own rows.

The domains hit unrelated backends and run concurrently; a domain with nothing to learn from simply contributes no rows. Anime and manga recommendations are keyless.

* Tap a card to open its details, the same sheet Search uses.
* Select one or more collections in the chips row at the top and a tap adds the pick straight into all of them, no dialog.
* Cards already in your library show dimmed with a check mark.
* **Refresh** builds a fresh set of suggestions.

Only the movie/TV rows need a TMDB key (Settings → API Keys); without one the anime and manga rows still work. With an empty library the tab stays empty: complete and rate a few titles first, that is the data the suggestions learn from.

> The rows lead with the highest-rated picks, so if you only skim the first card of each row you still get the best of each group.
