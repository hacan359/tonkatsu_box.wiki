# Discord Rich Presence

Show what you're currently viewing in your Discord status. Desktop only (Windows, Linux, macOS).

## Two modes

Discord Rich Presence works in two modes:

1. **Collection mode** (default). Shows the item you're currently viewing in the app.
2. **RetroAchievements sync**. Streams your RA activity to Discord: game name, in-game status, achievement progress.

## Collection mode

When you open an item detail card, your Discord status updates automatically. The status shows the item's own cover as the large image - the game box art, the movie poster, the manga cover - with the Tonkatsu Box logo tucked into the small corner icon. Custom items whose cover is a local file show the logo instead: Discord can only display images that live on the internet.

### Games
```
Playing Final Fantasy VII
PS1 (1997) · 45/120 · Beaten
02:15 elapsed
```
Games linked to RetroAchievements show the RA icon with achievement count and award status.

### Anime
```
Watching Attack on Titan
Episode 15 / 24
01:30 elapsed
```

### Movies
```
Watching Inception
Movie · 148 min (2010)
00:45 elapsed
```

### TV Shows
```
Watching Breaking Bad
S02E05
03:20 elapsed
```

### Manga
```
Reading One Piece
Chapter 450 / 1100
00:15 elapsed
```

### Visual Novels
```
Reading Steins;Gate
Visual Novel (2009)
02:00 elapsed
```

## RetroAchievements sync mode

When enabled, the app checks your RetroAchievements profile every 30 seconds and shows your emulator activity in Discord:

```
Kingdom Hearts (PlayStation 2)
World: Agrabah | Sora • Donald • Goofy | Dalmatians 48/99 | Normal · 12/67
```

- **Line 1**: game title and platform (fetched from RA game info)
- **Line 2**: in-game Rich Presence string from the emulator + achievement progress
- **Large image**: Tonkatsu Box logo
- **Small image**: RetroAchievements icon

When the emulator is not running, the Discord status is cleared automatically.

When RA sync is active, opening item cards in the app does **not** override the Discord status. RA always takes priority.

### How to enable RA sync

1. Add your RetroAchievements credentials in **Settings > API Keys**
2. Enable **Discord Rich Presence** in **Settings > Appearance**
3. A new toggle **Sync RetroAchievements** appears below. Turn it on.

The toggle only appears when Discord Rich Presence is on and RA credentials are set.

## How to enable

1. Open **Settings**
2. Scroll to the **Integrations** section
3. Toggle **Discord Rich Presence** on

The toggle is only visible on desktop platforms. On Android it is hidden.

## How it works

- **Collection mode**: status appears when you open an item detail card, clears when you leave
- **RA sync mode**: status updates every 30 seconds by checking your RA profile
- If Discord is not running, nothing happens - no errors
- If Discord starts after the app, it reconnects automatically
- Same item / same RA status won't send duplicate updates

## RetroAchievements integration (collection mode)

For games linked to RetroAchievements:
- Small **RA icon** appears in the corner of the status
- Achievement progress shown: `45/120`
- Award status shown: **Beaten** or **Mastered**
- Hover over the RA icon to see the award tooltip

![RA SYCN](https://github.com/user-attachments/assets/44ee0b2b-0415-4259-b067-73b4a0c301cb)

Games without RA link show no small icon.

## Status badge in top bar

When Discord Rich Presence is enabled, a small Discord icon appears in the top bar (desktop only), between the search field and the settings gear.

- **Colored** (Discord blurple). Connected.
- **Gray**. Not connected, Discord may not be running.
- **Click** disconnects or reconnects.
- **Hover** shows a tooltip with the current state and whether RA sync is on.

Handy for seeing at a glance if Discord is connected and switching it on or off without opening Settings.

## Requirements

- Discord must be running on the same computer.
- The app connects to Discord locally; no internet needed for that.
- You don't sign into Discord inside the app; it uses the already-running client.
- RA sync mode also needs RetroAchievements credentials saved in Settings.
