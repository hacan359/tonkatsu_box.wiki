# Collections

Collections are the core of Tonkatsu Box - lists of items (games, movies, shows, etc.) that you organize, rate, and track.

## Collections screen

<!-- ![Collections list](screenshot) -->

The Collections tab shows all your collections as visual cards. Each card shows the name, item count, and a preview of covers.

## Creating a collection

1. Go to **Collections** tab
2. Tap **+ New Collection**
3. Enter a name (e.g. "SNES RPGs", "2025 Watchlist", "Studio Ghibli")
4. Done - the collection is ready, start adding items

## Adding items

### From Search

1. Go to **Search** tab
2. Find a game, movie, or show
3. Tap the result → tap **Add to Collection**
4. Select which collection (or create a new one)

<!-- ![Adding from search](screenshot) -->

### Same game on multiple platforms

You can add the same game to a collection multiple times with different platforms. For example, add *Final Fantasy VI* for both SNES and GBA.

When selecting a platform, already-added platforms are marked with a ✓ checkmark. Adding the same game on the same platform is blocked (duplicate), but different platforms are allowed.

On the Canvas board, each platform version appears as a separate card.

### From pre-made collection files

1. Download a `.xcollx` file from [tonkatsu-collections](https://github.com/hacan359/tonkatsu-collections)
2. In the app: **Collections** → **Import** → select the file
3. The entire library imports with covers and metadata

[[More about Import/Export|Import-Export]]

## Collection views

### Grid view

<!-- ![Grid view](screenshot) -->

The default view. Items displayed as a visual grid with cover art. Tap any item to open its details.

### List view

A vertical list with larger tiles showing the cover, title, subtitle, ratings, description, and comments. Best for browsing with more detail per item.

### Table view

<!-- ![Table view](screenshot) -->

A spreadsheet-like view with compact rows and sortable columns: name, media type, platform, status, rating, and release year. Click any column header to sort ascending or descending. Ideal for large collections where you need to quickly filter and compare items at a glance.

### Switching views

Use the view toggle button in the collection toolbar to cycle between views: **Grid** → **List** → **Table** → **Grid**. The icon changes to show which view comes next.

### Board view (Canvas)

<!-- ![Board view](screenshot) -->

A free-form canvas where you drag posters, add text notes, images, and draw connections between items. Great for franchise maps, "if you liked X try Y" boards, or visual backlogs.

[[Learn more about Canvas|Canvas Board]]

## Item status

Each item in a collection has a status:

| Status | Meaning |
|--------|---------|
| Not Started | Haven't touched it yet |
| In Progress | Currently playing / watching / reading |
| Completed | Finished |
| Dropped | Gave up |
| Planned | Want to play / watch later |

Change status by tapping an item → status selector at the top of the detail screen.

## Rating

Rate any item from 1 to 10. Your personal rating is stored separately from the API rating (IGDB, TMDB). You can sort by either.

## Sorting and filtering

Tap the sort/filter icons in the collection toolbar:

**Sort by:**
* Manual (drag-and-drop order)
* Name (A-Z / Z-A)
* Your rating (highest / lowest) - ranks by your own rating only; unrated items go last
* API rating (IGDB or TMDB score)
* Date added
* Status
* Favorite (favorites first)
* Activity (recently touched first; items you never touched rank by the date they were added)

The direction label spells out what you'll get ("Newest first", "A-Z") instead of a generic ascending/descending. Editing a rating or status right on a card re-sorts the list immediately.

**Filter by:**
* Media type (Games, Movies, TV Shows, Animation, Visual Novels, Manga, Books)
* Subcategories - selecting the Games chip reveals platform chips underneath; Manga and Anime reveal format chips (Manhwa, OVA, Light Novel, ...). Chips are built from what's actually present in the collection.

> Want the platform and format chips visible without selecting a media type first? Turn on **Settings → Always show subcategories**.

**The search field** (top bar) inside a collection and on the All Items screen matches against:

* Title name
* Tag name
* **Personal notes and author review** - you can find titles by what you wrote about them

Case-insensitive.

## Right-click context menu

On desktop, right-clicking items and collections shows a context menu - no need to find the ⋮ button:

* **On collection cards** (Home screen): Open, Rename, Delete
* **On collection items** (Grid, List, Table views): Move to Collection, Copy to Collection, Remove - and a bottom strip with all five statuses. Tap a segment to change status without leaving the menu (labels adapt to media type: *Playing* for games, *Watching* for movies & TV).
* **On empty area of the Collections screen**: New Collection, Import Collection, Toggle view
* **On a card in All Items**: Move / Copy / Remove + the same inline status switcher

On mobile, use long-press for the same actions.

> **Terminology:** the Russian wording «элемент» was replaced with «тайтл» in stats, tooltips, and dialogs (EN remains "item"). On the canvas «элемент» is kept because there it refers to board primitives (text/sticker/image), not collection items.

## Bulk actions

Select multiple items and act on them in one go - works in every view (Grid, List, Table, manual-reorder) inside a collection **and** on the All Items home screen.

**Entering selection mode:**

* **Desktop** - hover any card, a check-circle fades in at the top-left corner; click it to select. Once at least one item is selected, the circles stay visible on every card, and plain left-click toggles selection instead of opening the detail screen.
* **Mobile** - long-press any card to enter selection mode and select it; further taps toggle other items.
* **Table view** also has a checkbox column. The header checkbox toggles select-all for the currently visible rows (respects table column filters); each row has its own checkbox.

**The bulk action bar** appears above the list as soon as the selection is non-empty. From it you can:

* **Move** selected items to another collection
* **Copy** selected items to another collection
* **Change status** for the whole selection (Not Started / Playing / Completed / Dropped / Planned - labels adapt to media type)
* **Export as PNG** - render the selected covers into one poster image to save or share
* **Remove** selected items from the collection (with confirmation showing the count)
* **Move to top / Move to bottom** - visible only when the collection is set to manual (custom) sort; the selected group keeps its relative order in the new position

When more items are visible than you've selected, a **Select all visible** link appears next to the count, picking every item the current filters show.

Press the **×** button on the left side of the bar to clear selection.

On the All Items home screen the bar operates across collections - each item's source collection is invalidated independently, so stats and counters everywhere stay consistent.

> **Heads-up about long-press on mobile:** long-press now enters selection mode instead of opening the per-item context menu. Move / Copy / Remove / Change status remain available - select the item with long-press, then use the bulk bar.

## Quick reorder: Move to top / Move to bottom

When the collection is set to manual (custom) sort, the right-click (or long-press) menu of a single row now also has **Move to top** and **Move to bottom**. One click jumps the item to the beginning or end of the list without dragging through the whole collection. The entries are hidden in other sort modes, where they would have no visible effect.

## Copy as Text

Copy your collection as a text list to the clipboard for sharing on forums, Reddit, or social media.

**Quick copy**: Menu (⋮) → **Copy as List** - copies all items using the default template `{name} ({year})`.

**Custom template**: Menu (⋮) → **Copy as Text…** - opens a dialog where you can:

* Edit the template using tokens: `{name}`, `{year}`, `{rating}`, `{myRating}`, `{platform}`, `{status}`, `{genres}`, `{notes}`, `{type}`, `{#}`
* Insert tokens by tapping chips below the text field
* Choose sort order (current, name, rating, year, date added)
* See a live preview of the first 5 items
* Your template is saved for next time

Example template: `{#}. {name} ({year}) - ★{rating} - {platform}`
Produces: `1. Elden Ring (2022) - ★9.5 - PS5`

Empty tokens are automatically cleaned up with their surrounding separators.

## Editing a collection
<img width="951" height="536" alt="long_tap_collection" src="https://github.com/user-attachments/assets/8a71af9f-e4d2-4dec-9e15-b45851b95ccc" />

* **Rename / edit** (the dialog also handles description and cover image): long-press (or right-click) the collection → Rename - opens a dialog where you can change the name, add a description, and pick a cover image (see *Personalized view* below)
* **Delete**: long-press → Delete (items are not deleted, they become uncategorized)

## Personalized view

Give each collection its own cover image and one-line description. Toggle **Settings → Appearance → Rich collection view** to enable.

When on:

* **Collection cards on the Home screen** switch from the 3+3 cover mosaic to a full-bleed hero image, with the name, description, and stats overlaid in the bottom-left corner. Collections without a custom cover use one of a few bundled default banners (assigned automatically).
* **The collection screen** gets a large hero banner at the top (image on the right, title and description on the left) that scrolls along with the grid.

Pick a cover via long-press / right-click on a collection → **Rename** (the dialog also handles description and cover) → **Choose image**. Recommended dimensions: **2560×1080 (21:9)**. Place the main subject on the **right side** - the left is covered by the title, and the bottom fades into the background. Use **Remove image** to fall back to the bundled default.

Covers are stored locally and included in full `.xcollx` exports, so they travel with the collection.

## Status filter on All Items

The "All Items" screen on the Home tab has a status filter dropdown chip. Filter your items by:

* **In Progress** (default) - what you're currently playing / watching
* **Planned** - your backlog
* **Not Started** - items with no activity yet
* **Completed** - finished items
* **Dropped** - items you gave up on

Your selection persists between sessions.

Right after the status filter sits a **favorites** toggle - flip it to see only the items you marked with the heart. It also remembers its state, separately for each profile.

## Sort in collection picker

When adding an item to a collection (from Search or item detail), the collection picker dialog has a sort toggle in the header. Cycle through: **A-Z**, **Z-A**, **date ascending**, **date descending**. The initial sort follows your home screen sort setting.

## Collection tags

Organize items within a collection into sections using custom tags. Tags act as visual groups - each item belongs to at most one tag (or none).

### Managing tags

1. Open a collection → menu (⋮) → **Manage Tags**
2. Enter a tag name (e.g. "RPG", "Favorites", "Backlog") and tap **+**
3. Rename or delete tags from the same dialog

### Assigning tags

There are two ways to assign a tag to an item:

* **From the poster card** - tap the tag badge in the bottom-right corner of any card → select a tag from the popup
* **From the detail screen** - tap the tag chip in the header (next to the source badge and media type)

### How it looks

When tags exist, items are automatically grouped into sections with divider headers showing the tag name and item count - similar to how the "All Items" screen groups by collection. Items without a tag appear in a separate section at the bottom.

### Export / Import

Tags are included in full exports (`.xcollx`). On import, tags are recreated and items are reassigned by tag name.

## Custom items

You can manually create items that aren't in any database. Open a collection → menu (⋮) → **Add Custom Item**.

Fill in the details:
* **Title** and optional alternate title
* **Cover image** - from file or URL (2:3 aspect ratio recommended)
* **Year**, **genres** (searchable multi-select)
* **Description** and **rating**
* **Display type** - style the item as a game, movie, TV show, etc. (affects colors and icons)
* **Platform** (custom games) or **format** (custom manga / anime) - picked from the same lists real items use
* **Progress totals** - how many episodes, chapters, pages or parts the item has, so you can track progress on it later (see [[Item Details|Item-Details]])

Custom items work like any other item - they appear on canvas, in tier lists, and in exports. In the filter bar a custom item counts both under **Custom** and under the type it is displayed as, and its platform or format shows up in the subcategory chips.

## Table view column filtering

In table view, clicking the **Status**, **Type**, or **Rating** column header cycles through values that exist in your collection instead of just toggling sort direction. Only values present in the current collection are shown. The filter resets automatically when items change.

The table also has a **Favorite** column: the heart in each row toggles the flag, and clicking the column header cycles the filter - everything, favorites only, non-favorites only.

## Uncategorized items

Items that are not in any collection appear in the "All Items" screen on the Home tab. You can move them to a collection at any time from the item detail screen.

The Uncategorized bucket is being phased out. It is read-only now: it can't be picked as a destination when moving or adding items, its card carries a red "will be removed" warning, and the add button is hidden inside it. Move anything still living there into a normal collection - a banner on All Items reminds you until it's empty.