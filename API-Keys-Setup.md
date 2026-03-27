<html>
<body>
<p>Tonkatsu Box uses free APIs to fetch game and movie data. All keys are free and take a few minutes to set up.</p>
<h2>IGDB — for games (recommended)</h2>
<p>IGDB is powered by Twitch (Amazon), so you need a Twitch developer account.</p>
<h3>Step by step</h3>
<ol>
<li>Go to <a href="https://dev.twitch.tv/console">dev.twitch.tv/console</a> and log in (or create a free Twitch account)</li>
</ol>

<ol start="2">
<li>Click <strong>Register Your Application</strong></li>
<li>Fill in the form:
<ul>
<li><strong>Name</strong>: anything (e.g. "my-tonkatsu")</li>
<li><strong>OAuth Redirect URLs</strong>: <code>http://localhost</code></li>
<li><strong>Category</strong>: Application Integration</li>
</ul>
</li>
<li>Click <strong>Create</strong></li>
<li>Open your new app → copy <strong>Client ID</strong></li>
<li>Click <strong>New Secret</strong> → copy <strong>Client Secret</strong></li>
</ol>

<ol start="7">
<li>In Tonkatsu Box: go to <strong>Settings → API Keys</strong></li>
<li>Paste <strong>Client ID</strong> and <strong>Client Secret</strong> into the IGDB section</li>
<li>Tap <strong>Verify Connection</strong></li>
</ol>
<img width="951" height="536" alt="igdb setting" src="https://github.com/user-attachments/assets/206e4d90-4596-4389-a16d-a49fbe74e366" />

<p>✅ Done! You now have access to 250,000+ games across 220 platforms.</p>
<h3>Automatic token refresh (since v0.22.0)</h3>
<p>IGDB tokens expire periodically. The app automatically refreshes expired tokens using your Client Secret — no manual action needed. If you see "Connected" status on app startup, the token is already valid.</p>

<h3>Troubleshooting</h3>
<ul>
<li><strong>"Connection error"</strong>: Double-check that you copied both Client ID and Client Secret correctly, without extra spaces</li>
<li><strong>"Not connected"</strong>: Your token may have expired — tap Verify Connection again to refresh it</li>
<li><strong>Twitch asks for 2FA</strong>: You may need to enable Two-Factor Authentication on your Twitch account before creating developer apps</li>
</ul>
<h2>TMDB — for movies, TV shows &amp; anime (recommended)</h2>
<ol>
<li>Go to <a href="https://www.themoviedb.org/">themoviedb.org</a> and create a free account</li>
<li>Go to <strong>Settings → API</strong> in your TMDB profile</li>
<li>Click <strong>Request an API Key</strong> → choose <strong>Developer</strong></li>
<li>Fill in the form (any info works — personal use is fine)</li>
<li>Copy the <strong>API Key (v3 auth)</strong></li>
<li>In Tonkatsu Box: <strong>Settings → API Keys → TMDB section</strong> → paste the key</li>
</ol>
<p>✅ Done! You now have access to movies, TV shows, and anime search.</p>
<blockquote>
<p>💡 The app comes with a built-in TMDB key for basic use. Your own key is recommended if you search a lot.</p>
</blockquote>
<h3>Content language</h3>
<p>After setting up TMDB, you can choose the language for movie/show descriptions:</p>
<p><strong>Settings → Content Language</strong> → English or Русский</p>
<p>This controls the language of titles, descriptions, and genres from TMDB.</p>
<h2>SteamGridDB — for game artwork on boards (optional)</h2>
<ol>
<li>Go to <a href="https://www.steamgriddb.com/">steamgriddb.com</a> and create a free account</li>
<li>Go to <strong>Preferences → API</strong></li>
<li>Copy your <strong>API Key</strong></li>
<li>In Tonkatsu Box: <strong>Settings → API Keys → SteamGridDB section</strong> → paste</li>
</ol>
<p>✅ Done! You can now browse and add high-quality game artwork to your canvas boards.</p>
<blockquote>
<p>💡 The app comes with a built-in SteamGridDB key. Your own key is optional.</p>
</blockquote>
<h2>No key needed</h2>
<p>These sources work without any API key:</p>

Source | What it provides
-- | --
VNDB | Visual novels — search, browse by tags, ratings
Pre-made collections | .xcollx files with full libraries — fully offline

</body></html><!--EndFragment-->
</body>
</html># API Keys Setup

Tonkatsu Box uses free APIs to fetch game and movie data. All keys are free and take a few minutes to set up.

## IGDB — for games (recommended)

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
* **"Not connected"**: Your token may have expired — tap Verify Connection again to refresh it
* **Twitch asks for 2FA**: You may need to enable Two-Factor Authentication on your Twitch account before creating developer apps

## TMDB — for movies, TV shows & anime (recommended)

1. Go to [themoviedb.org](https://www.themoviedb.org/) and create a free account
2. Go to **Settings → API** in your TMDB profile
3. Click **Request an API Key** → choose **Developer**
4. Fill in the form (any info works — personal use is fine)
5. Copy the **API Key (v3 auth)**
6. In Tonkatsu Box: **Settings → API Keys → TMDB section** → paste the key

<!-- ![TMDB key setup](screenshot) -->

✅ Done! You now have access to movies, TV shows, and anime search.

> 💡 The app comes with a built-in TMDB key for basic use. Your own key is recommended if you search a lot.

### Content language

After setting up TMDB, you can choose the language for movie/show descriptions:

**Settings → Content Language** → English or Русский

This controls the language of titles, descriptions, and genres from TMDB.

## SteamGridDB — for game artwork on boards (optional)

1. Go to [steamgriddb.com](https://www.steamgriddb.com/) and create a free account
2. Go to **Preferences → API**
3. Copy your **API Key**
4. In Tonkatsu Box: **Settings → API Keys → SteamGridDB section** → paste

✅ Done! You can now browse and add high-quality game artwork to your canvas boards.

> 💡 The app comes with a built-in SteamGridDB key. Your own key is optional.

## No key needed

These sources work without any API key:

| Source | What it provides |
|--------|-----------------|
| **VNDB** | Visual novels — search, browse by tags, ratings |
| **AniList** | Manga — search, browse by genre/format, reading progress (since v0.18.0) |
| **Pre-made collections** | .xcollx files with full libraries — fully offline |

## Summary

| Source | What for | Key required? | Time to set up |
|--------|----------|--------------|----------------|
| IGDB | Games (250K+ titles) | Yes (free Twitch token) | ~2 min |
| TMDB | Movies, TV, Anime | Yes (free) or use built-in | ~3 min |
| SteamGridDB | Game artwork for boards | Optional (has built-in) | ~1 min |
| VNDB | Visual novels | No | — |
| AniList | Manga (since v0.18.0) | No | — |