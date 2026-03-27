<html>
<body>
<p>The Search screen lets you find games, movies, TV shows, anime, and visual novels across multiple databases.</p>
<h2>Overview</h2>
<img width="951" height="536" alt="search_source" src="https://github.com/user-attachments/assets/3f349d84-14e8-45e6-b71d-e470c88bfc40" />

<p>At the top — a search field and a <strong>source dropdown</strong>. Select a source, type a query, browse results.</p>
<h2>Source grouping (since v0.23.0)</h2>
<p>Sources in the dropdown are grouped by provider with section headers and dividers:</p>
<ul>
<li><strong>TMDB</strong> — Movies, TV Shows, Anime</li>
<li><strong>IGDB</strong> — Games</li>
<li><strong>AniList</strong> — Manga (Anime coming soon)</li>
<li><strong>VNDB</strong> — Visual Novels</li>
</ul>
<p>This makes it easy to find the right source when the list grows.</p>
<h2>Available sources</h2>

Source | What you can find | Key needed?
-- | -- | --
Movies | Films from TMDB | TMDB key (or built-in)
TV Shows | Series from TMDB | TMDB key (or built-in)
Anime | Animated movies & series from TMDB | TMDB key (or built-in)
Games | Games from IGDB (250K+ titles, 220 platforms) | IGDB key
Visual Novels | Visual novels from VNDB | No
Manga | Manga from AniList | No


<p>To browse: select a source, leave the search field empty, apply filters and sort.</p>
<h2>Adding to collection</h2>
<ol>
<li>Tap a search result</li>
<li>A detail sheet opens with description, rating, genres, and year</li>
<li>Tap <strong>Add to Collection</strong></li>
<li>Select a collection (or create a new one)</li>
<li>The item is added and cached locally</li>
</ol>
<img width="951" height="536" alt="add item" src="https://github.com/user-attachments/assets/36a12451-4d99-4ad9-a3bb-33bc5ed47f41" />

<h2>Discover feed (since v0.22.0)</h2>
<p>When the search field is empty, a <strong>Discover</strong> feed shows curated sections based on the selected tab:</p>
<ul>
<li><strong>Movies</strong> — Top Rated Movies, Upcoming Movies</li>
<li><strong>TV Shows</strong> — Popular TV Shows, Top Rated TV Shows</li>
<li><strong>Anime</strong> — Popular Anime</li>
</ul>
<p>Trending is available on all tabs but disabled by default. Customize visible sections via the <strong>Customize</strong> button. (per-tab filtering since v0.22.0)</p>

<h2>Tips</h2>
<ul>
<li><strong>No results?</strong> Check that you selected the right source (Games vs Movies) and that the API key is set up</li>
<li><strong>Slow search?</strong> IGDB and VNDB may take 1-2 seconds per query — this is normal</li>
<li><strong>Visual novels don't need a key</strong> — VNDB is free and open, works immediately</li>
<li><strong>TMDB has a built-in key</strong> — movie/TV search works even without your own key, but a personal key is recommended for heavy use</li>
<li><strong>Trending sort</strong> — some sources support a "Trending" sort option to see what's popular right now</li>
</ul></body></html><!--EndFragment-->
</body>
</html>