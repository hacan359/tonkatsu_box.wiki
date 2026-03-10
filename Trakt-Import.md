<html>
<body>
<p>Import your watch history, ratings, and watchlist from <a href="https://trakt.tv/">Trakt.tv</a> into Tonkatsu Box.</p>
<h2>What gets imported</h2>

Trakt data | Tonkatsu Box
-- | --
Watched movies | Movies with status "Completed"
Watched shows | TV Shows with status "Completed" or "In Progress"
Ratings (1-10) | User rating
Watchlist | Items with status "Planned"
Episode progress | Individual watched episodes tracked
Animated content | Auto-detected as Anime


<h2>How to export from Trakt</h2>
<ol>
<li>Go to <a href="https://trakt.tv/">trakt.tv</a> and log in</li>
<li>Go to <strong>Settings</strong> → scroll down to <strong>Export</strong></li>
<li>Click <strong>Export</strong> → download the ZIP file</li>
<li>Save it to your device</li>
</ol>
<h2>How to import</h2>
<ol>
<li>In Tonkatsu Box: go to <strong>Settings → Import → Trakt Import</strong></li>
<li>Tap <strong>Select file</strong> and choose the downloaded <code>.zip</code></li>
</ol>

<img width="951" height="569" alt="trakt" src="https://github.com/user-attachments/assets/2d59920b-cfbd-4343-861a-857181bbccc4" />

<ol start="3">
<li>
<p>Configure import options:</p>
<ul>
<li><strong>Import watched</strong> — your watch history (movies and shows)</li>
<li><strong>Import ratings</strong> — your 1-10 ratings</li>
<li><strong>Import watchlist</strong> — your "want to watch" list</li>
<li><strong>Create new collection</strong> or add to an existing one</li>
</ul>
</li>
<li>
<p>Tap <strong>Import</strong></p>
</li>
<li>
<p>The app processes the file, matches items against TMDB, and adds them to your collection</p>
</li>
</ol>
<img width="951" height="569" alt="trakt" src="https://github.com/user-attachments/assets/2d59920b-cfbd-4343-861a-857181bbccc4" />
<h2>Import progress</h2>
<p>During import you'll see:</p>
<ul>
<li>Current stage (reading file, fetching data, adding items)</li>
<li>Progress bar</li>
<li>Items imported / skipped / added to wishlist</li>
</ul>
<h2>Anime detection</h2>
<p>The importer automatically detects animated content. Movies and shows tagged with the Animation genre in TMDB are categorized as Anime in Tonkatsu Box.</p>
<h2>What if items are not found?</h2>
<p>If a movie or show from your Trakt history can't be matched in TMDB, it's saved to your <strong>Wishlist</strong> with the title and media type — so nothing is lost. You can search and add it manually later.</p>
<h2>Requirements</h2>
<ul>
<li>A TMDB API key (or use the built-in key) — needed to fetch movie/show details</li>
<li>The Trakt export ZIP file</li>
</ul>
<blockquote>
<p>💡 No Trakt API key is needed — the import works directly from the exported ZIP file.</p>
</blockquote>
<h2>Tips</h2>
<ul>
<li>Large libraries (1000+ items) may take a few minutes to import — the app needs to fetch details from TMDB for each item</li>
<li>You can re-import — duplicates are detected and skipped</li>
<li>Episode progress is preserved — if you watched seasons 1-3 of a show, the tracker will reflect that</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Trakt Import

Import your watch history, ratings, and watchlist from [Trakt.tv](https://trakt.tv/) into Tonkatsu Box.

## What gets imported

| Trakt data | Tonkatsu Box |
|------------|-------------|
| Watched movies | Movies with status "Completed" |
| Watched shows | TV Shows with status "Completed" or "In Progress" |
| Ratings (1-10) | User rating |
| Watchlist | Items with status "Planned" |
| Episode progress | Individual watched episodes tracked |
| Animated content | Auto-detected as Anime |

## How to export from Trakt

1. Go to [trakt.tv](https://trakt.tv/) and log in
2. Go to **Settings** → scroll down to **Export**
3. Click **Export** → download the ZIP file
4. Save it to your device

## How to import

1. In Tonkatsu Box: go to **Settings → Import → Trakt Import**
2. Tap **Select file** and choose the downloaded `.zip`

<!-- ![Trakt import screen](screenshot) -->

3. Configure import options:
   * **Import watched** — your watch history (movies and shows)
   * **Import ratings** — your 1-10 ratings
   * **Import watchlist** — your "want to watch" list
   * **Create new collection** or add to an existing one

4. Tap **Import**
5. The app processes the file, matches items against TMDB, and adds them to your collection

<!-- ![Trakt import progress](screenshot) -->

## Import progress

During import you'll see:
* Current stage (reading file, fetching data, adding items)
* Progress bar
* Items imported / skipped / added to wishlist

## Anime detection

The importer automatically detects animated content. Movies and shows tagged with the Animation genre in TMDB are categorized as Anime in Tonkatsu Box.

## What if items are not found?

If a movie or show from your Trakt history can't be matched in TMDB, it's saved to your **Wishlist** with the title and media type — so nothing is lost. You can search and add it manually later.

## Requirements

* A TMDB API key (or use the built-in key) — needed to fetch movie/show details
* The Trakt export ZIP file

> 💡 No Trakt API key is needed — the import works directly from the exported ZIP file.

## Tips

* Large libraries (1000+ items) may take a few minutes to import — the app needs to fetch details from TMDB for each item
* You can re-import — duplicates are detected and skipped
* Episode progress is preserved — if you watched seasons 1-3 of a show, the tracker will reflect that