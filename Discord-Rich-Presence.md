# Discord Rich Presence (0.26.0)

Show what you're currently viewing in your Discord status. Desktop only (Windows, Linux, macOS).

## How it looks

When you open an item detail card, your Discord status updates automatically:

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

## How to enable

1. Open **Settings**
2. Scroll to **Appearance** section
3. Toggle **Discord Rich Presence** on

The toggle is only visible on desktop platforms. On Android it is hidden.

## How it works

- Status appears when you open an item detail card
- Status clears when you leave the detail screen
- If Discord is not running, nothing happens — no errors
- If Discord starts after the app, it reconnects automatically on the next card open
- Same item won't send duplicate updates

## RetroAchievements integration

For games linked to RetroAchievements:
- Small **RA icon** appears in the corner of the status
- Achievement progress shown: `45/120`
- Award status shown: **Beaten** or **Mastered**
- Hover over the RA icon to see the award tooltip

![RA SYCN](https://github.com/user-attachments/assets/44ee0b2b-0415-4259-b067-73b4a0c301cb)

Games without RA link show no small icon.

## Requirements

- Discord desktop app must be running on the same computer
- Works via local IPC pipe — no internet needed for the connection itself
- No Discord account setup required in the app — it uses the locally running Discord client
