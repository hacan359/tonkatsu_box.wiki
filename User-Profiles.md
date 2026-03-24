# User Profiles

Multiple users can share one device — each profile has its own collections, settings, and image cache. (since v0.23.0)

## Overview

Profiles let family members or friends use the same app installation without mixing up collections. Each profile is completely isolated:

| Per profile | Shared |
|------------|--------|
| SQLite database (collections, items, canvas, tier lists) | App installation |
| Image cache (covers, posters) | API keys |
| Collection statistics | App language |

## Profile picker at startup

When you have more than one profile, a "Who's playing today?" screen appears after the splash animation. Tap your profile to continue.

* **Don't ask again** — check this box to skip the picker and always open with the current profile. You can re-enable it later in Settings → Profiles.

## Creating a profile

### From the profile picker

Tap the **+** card to create a new profile. Enter a name and pick a color.

### From Settings

1. Go to **Settings** → tap the current profile name at the top
2. Tap the **+** button in the top-right corner
3. Enter a name and pick a color
4. Tap **Create**

## Switching profiles

1. Go to **Settings** → tap the current profile name
2. Tap any other profile in the list
3. Confirm the restart

On **desktop** (Windows/Linux) — the app restarts as a new process.
On **Android** — the app reinitializes in place (no manual restart needed).

## Editing a profile

1. Go to **Settings** → tap the current profile name
2. Tap the **gear icon** (⚙) next to any profile
3. Change the name or color
4. Tap **Save**

## Deleting a profile

1. Open the edit dialog for the profile (gear icon)
2. Tap **Delete profile** (only available when you have 2+ profiles)
3. Confirm deletion

> ⚠️ Deleting a profile removes all its data — collections, items, and cached images. This cannot be undone.

## Profile indicator

A small colored circle with the first letter of your profile name appears in the navigation bar:
* **Desktop** — below the app logo in the NavigationRail
* **Mobile** — not shown (use Settings to check which profile is active)

## Migration from older versions

When you update from a version without profiles (before v0.23.0), your existing data is automatically migrated:

1. A **default profile** is created using your author name from Settings
2. Your existing database and image cache are moved into the default profile's folder
3. No data is lost — everything works exactly as before

## How it works (technical)

* Profiles are stored in `profiles.json` in the app data directory
* Each profile has its own subfolder under `profiles/{id}/`
* The database file (`tonkatsu_box.db`) and image cache (`image_cache/`) live inside each profile's folder
* Profile switching on Android uses `AppRestartScope` — a widget that recreates the entire `ProviderScope` with a fresh key, ensuring all providers (database, collections, tier lists) start clean

## Tips

* You can see how many collections and items each profile has on the Profiles screen
* The profile picker only appears when there are 2+ profiles
* If you want the picker back after disabling it, go to Settings → Profiles — it's handled from there
* Profile colors are purely cosmetic — they appear on the avatar circle and the picker cards
