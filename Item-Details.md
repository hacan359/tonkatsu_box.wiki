# Item Details

The detail screen shows everything about a single item in your collection — metadata, your rating, status, notes, and activity dates.

## Overview

![Screenshot_2026-03-01-18-59-35-880_com hacan359 tonkatsubox](https://github.com/user-attachments/assets/e867604b-6246-47af-8bb3-70ca99d763b0)

The screen has several sections from top to bottom:

## Cover and metadata

At the top — the cover image, title, and key information:

* **Rating** — API score (from IGDB/TMDB) and your personal rating (1-10)
* **Year** — release year
* **Genres** — from the database
* **Description** — summary/overview
* For games: **platforms**
* For TV shows: **seasons and episodes count**
* For movies: **runtime**
* For manga: **chapters and volumes** (since v0.18.0)
* For visual novels: **length, developers, platforms** (since v0.16.0)

## Tag (since v0.24.0)

If the collection has tags, a tag chip appears in the header next to the source badge and media type. Tap it to assign or change the tag. See [[Collections|Collections]] for more about tags.

## Status

<!-- ![Status selector](screenshot) -->

Tap the status chip to change it:

* Not Started → In Progress → Completed → Dropped → Planned

When you set "In Progress" — the **Started** date is automatically set to today (if not already set).
When you set "Completed" — the **Completed** date is automatically set.

## Your rating

Tap the rating section to rate from 1 to 10. Your rating is shown alongside the API rating for easy comparison.

## Comments

Two comment fields:

* **Author comment** — your notes visible when sharing the collection (e.g. "Must play!", "Best RPG of 2024")
* **Personal comment** — private notes only for you (e.g. "Stuck on chapter 5", "Need to rewatch")

## Activity dates

<!-- ![Activity dates](screenshot) -->

* **Added** — when you added the item (automatic, read-only)
* **Started** — when you started playing/watching (editable, tap to pick date)
* **Completed** — when you finished (editable, tap to pick date)
* **Last Activity** — last time you changed anything (automatic)

Tap the edit icon next to Started or Completed to change the date manually.

When both Started and Completed dates are set, a **Completion time** is displayed (e.g. "Completed in 2 weeks"). (since v0.18.0)

## Episode tracker (TV shows only)

For TV shows and anime series, an episode tracker appears:

<img width="940" height="536" alt="series_tracker" src="https://github.com/user-attachments/assets/87bd8b49-9233-40d4-bdf5-a75be54be624" />

* See all seasons and episodes
* Mark individual episodes as watched
* Mark entire seasons as watched
* Progress bar shows how much you've seen

[[More about episode tracking →|Collections]]

## Recommendations (movies & TV shows)

If enabled in Settings, a recommendations section appears at the bottom with similar titles from TMDB. Tap any recommendation to view details or add it to your collection.

> 💡 Toggle recommendations on/off in **Settings → Recommendations**.

## Moving between collections

From the detail screen you can move an item to a different collection or remove it from the current one.