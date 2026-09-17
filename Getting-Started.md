# Getting Started

## Installation

1. Grab the latest build for your platform from [Releases](https://github.com/hacan359/tonkatsu_box/releases/latest)
   * **Windows**: portable `.zip`. Unpack it anywhere and run the `.exe`, no installer needed
   * **Linux**: `.tar.gz` (experimental). Unpack and run the binary
   * **macOS**: `.dmg` (experimental). The build is unsigned, so the first launch shows a Gatekeeper warning - right-click the app and choose **Open** to get past it. No VGMaps browser or screenshot capture here, same as Linux
   * **Android**: `.apk`
2. Install and launch the app

### Android: three ways to install

The Windows and Linux builds are simple downloads. On Android you have a choice:

* **Direct APK** - download the `.apk` from Releases and open it. The first time, Android asks you to allow installs from your browser or file manager. Allow it once.
* **RuStore** - install from [RuStore](https://www.rustore.ru/catalog/app/com.hacan359.tonkatsubox). Updates arrive through the store, same as any other app.
* **Obtainium** - if you want updates straight from GitHub without a store, use [Obtainium](https://github.com/ImranR98/Obtainium). Tap **Add App**, paste `https://github.com/hacan359/tonkatsu_box` into the source field, and tap **Add**. Obtainium watches Releases and installs each new version for you. Android still shows its install prompt to confirm, so there's no fully silent update without root.

## Welcome Wizard

The first time you open the app, a 6-step wizard will guide you through setup.

<img width="951" height="536" alt="WIZARD" src="https://github.com/user-attachments/assets/829c6557-ffcd-4a23-a68a-1db9801becfb" />

**Step 1 - Welcome**: Overview of the app and its features. Just read and tap **Next**.

**Step 2 - Your Name**: Enter your name - it will appear as the author on collections you create and share.

**Step 3 - Language**: Choose the app interface language (English, Русский, 中文, Español, Português (Brasil) or Français). The wizard switches language instantly.

**Step 4 - API Keys**: Enter your IGDB credentials to search games. You can skip this and do it later in Settings. [[Detailed API Keys guide|API Keys Setup]]

**Step 5 - How It Works**: Quick tour of collections, search, and boards.

**Step 6 - Ready!**: Choose to go to Settings or start exploring right away.

> 💡 You can replay the Welcome Wizard anytime from **Settings → Welcome Guide**.

## First steps after setup

### 1. Search for something

Go to the **Search** tab. Pick what you are looking for in the first segment of the filter bar (Movies, TV Shows, Games, Anime, Manga, Visual Novels, Books) and type a title. Every provider of that type answers at once; the **Sources** row underneath lets you switch individual ones off.

<img width="951" height="536" alt="search screen" src="https://github.com/user-attachments/assets/76e94bcd-8862-4593-92b8-bad3824de8f2" />

### 2. Add to a collection

Tap any search result → tap **Add to Collection** → select an existing collection or create a new one.

<img width="951" height="536" alt="add item" src="https://github.com/user-attachments/assets/89d039b0-0ac3-4ae5-a39e-501ee2a032a0" />

### 3. Browse your collection

Switch to the **Collections** tab. Open your collection. You'll see a grid of items with cover art.

<img width="951" height="536" alt="collection" src="https://github.com/user-attachments/assets/e76cb9ab-43df-43ae-9f01-62d510fe017c" />

### 4. Rate and track

Tap any item to open its details. Set a status (playing, completed, dropped...), rate it 1-10, and add personal notes.

<img width="951" height="536" alt="detail" src="https://github.com/user-attachments/assets/3516ded8-18bb-40a3-84fb-166f7a2b3466" />

## What works without API keys?

You can use most of the app without setting up any API keys:

* ✅ Create collections and organize items
* ✅ Import pre-made collections (.xcollx files)
* ✅ Rate, track, and annotate items
* ✅ Canvas boards
* ✅ Wishlist
* ✅ Export and share collections
* ✅ Search visual novels, anime, manga, books and music (VNDB, AniList, Kitsu, MangaDex, MangaBaka, OpenLibrary, Fantlab, MusicBrainz - no key needed)
* ✅ Search podcasts and track their episodes (Podcast Index ships with a built-in key pair)
* ✅ Pick a theme in **Settings → Appearance → Theme** (Dark or Sakura)

API keys are needed to **search** for games (IGDB) and movies or TV shows (TMDB, TheTVDB - both ship with a built-in key). [[Set up API keys|API Keys Setup]]

## Quick start with pre-made collections

Don't want to set up API keys? Download ready-made collections with thousands of games:

1. Go to [tonkatsu-collections](https://github.com/hacan359/tonkatsu-collections)
2. Download any `.xcollx` file (e.g. `snes-full-library.xcollx`)
3. In the app: **Collections** → **Import** → select the file
4. Done - browse the full library with covers

Available: 23 retro platforms, 25,000+ games. Plus movie and anime collections.

## Keyboard shortcuts (desktop)

On desktop (Windows, Linux, macOS) you can navigate the app entirely with keyboard:

**Global shortcuts** (work everywhere):

| Shortcut | Action |
|----------|--------|
| Ctrl+1..6 | Switch to tab 1-6 |
| Ctrl+Tab / Ctrl+Shift+Tab | Next / previous tab |
| Escape / Alt+Left | Go back |
| Ctrl+F | Focus search |
| F5 | Refresh current screen |
| F1 | Show keyboard shortcuts for the current screen |

**Screen-specific shortcuts:**

* **Home**: Ctrl+N (create collection), Ctrl+I (import), Ctrl+Shift+V (toggle view), Delete/F2 (on focused card)
* **Collection**: Ctrl+N/E/I, Ctrl+B (toggle board), Ctrl+Shift+V (toggle view), Delete/Ctrl+M/F2 (on focused item)
* **Item Detail**: Alt+0..5 (set rating), Ctrl+B (board toggle), Ctrl+L (lock), Ctrl+M (move)
* **Tier Lists**: Ctrl+N (create), Delete/F2 (on focused card)
* **Wishlist**: Ctrl+N (add), Ctrl+H (toggle resolved), Ctrl+Shift+D (clear resolved)

> 💡 Press **F1** on any screen to see a cheat sheet of all available shortcuts.

## Gamepad support

Tonkatsu Box supports gamepad navigation on Windows, Linux, macOS, and Android (great for handhelds like Odin 2 or Steam Deck).

**Button mapping:**

| Button | Action |
|--------|--------|
| LB / RB | Switch main tabs |
| LT / RT | Switch filters / sub-tabs |
| D-pad | Navigate content |
| A | Confirm / open |
| B | Back (same as Escape) |
| Y | Context menu (same as right-click) |

Focus automatically moves to the first content item when switching tabs. Focusable items show a visual border in gamepad mode.

## What's next?

* [[Set up API keys|API Keys Setup]] for full search access
* [[Learn about Collections|Collections]] - create, organize, sort
* [[Import from Trakt.tv|Trakt Import]] if you have watch history
* [[Explore Canvas boards|Canvas Board]] for visual organization