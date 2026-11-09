# Library Management Guide

Organise your favourites, group them into collections and find them again with a search syntax.

## Overview

Your **Library** (`Ctrl+2`) is the home for every manga you've favourited. It's stored locally, works offline for anything you've downloaded, and can be backed up from the **Library** menu (see [Import & Export](Import-and-Export)).

---

## Adding Manga

- **From a manga's page:** click the heart button (it reads **Add to Library**, then **In Library** once added)
- **From a card:** hover over any manga card in Browse or the Library and click the heart in the overlay
- **From a backup:** import a DexReader or Mihon/Tachiyomi backup. See [Import & Export](Import-and-Export)

A filled heart means the manga is in your Library.

## The Library Grid

Each card shows the cover, title, status and a **progress bar with chapters read out of the total** (for example *"12 / 48 chapters"*). Small badges show whether a title is downloaded and available offline.

Hover over a card to reveal its actions:

- **Heart:** remove it from your Library (or add it back)
- **Collection button:** add it to a collection. It appears once the manga is in your Library *and* you have at least one collection

### Removing a manga

Removing a manga asks you to confirm first:

- **With no downloads:** *Remove* or *Cancel*
- **With downloaded chapters,** you choose between:
  - **Remove from library (keep downloads):** the manga leaves your Library, and its downloaded chapters remain readable from the Downloads view
  - **Remove everything:** removes the manga *and* deletes its downloaded files, with one more *"Are you absolutely certain?"* confirmation, because deleting files can't be undone

---

## Collections

Collections group your manga however you like. A manga can be in several collections at once.

### Creating a collection

1. Click the **Collection** button in the Library header
2. Enter a **Collection Name** (required) and, optionally, a description
3. Click **Create**

Collections appear as **tabs** above the grid, after the **All** tab.

### Adding manga to a collection

Hover over a favourited manga's card and click the collection button, then choose one or more collections in the dialog. You can also create a new collection from that dialog.

### Editing or deleting a collection

Each collection tab has a **"more"** button (it appears when you hover over the tab, or focus it with the keyboard) with **Edit Collection** and **Delete Collection**. Deleting asks for confirmation. It removes the collection only, never the manga in it.

### Ideas

- By state: *Currently Reading*, *Want to Read*, *Completed*, *On Hold*
- By genre: *Isekai*, *Romance*, *Slice of Life*
- By occasion: *Weekly Reads*, *Re-read Later*

---

## Searching the Library

Type in the search bar at the top of the Library. Plain text matches **title, author and artist**. Add filters of the form `filter:value` (the same kind of syntax you may know from GitHub or Discord search):

| Filter        | What it matches                                 | Example               |
| ------------- | ----------------------------------------------- | --------------------- |
| `status:`     | Publication status: `ongoing`, `completed`, `hiatus` or `cancelled` | `status:ongoing` |
| `tag:`        | A tag the manga has (partial match)             | `tag:romance`         |
| `author:`     | Author name (partial match)                     | `author:Oda`          |
| `artist:`     | Artist name (partial match)                     | `artist:Inoue`        |
| `year:`       | Publication year, optionally `>` or `<`         | `year:2024`, `year:>2020`, `year:<2019` |
| `downloaded:` | Whether you have downloaded chapters            | `downloaded:yes` or `downloaded:no` |

Good to know:

- **Combine them freely**, with free text too: `one piece status:ongoing author:Oda`
- **Use quotes for values with spaces:** `author:"Koyoharu Gotouge"`
- Matching is **case-insensitive**
- `year:` takes a four-digit year, optionally with `>` or `<`. There are no year ranges, and only one `year:` filter applies per search
- `status:` is the *publication* status of the series. DexReader doesn't track a personal "reading / plan to read" status; use [collections](#collections) for that
- An unknown filter name is treated as plain text
- Active filters are listed beneath the search bar, and the **search syntax help** button shows examples

### Include Downloaded Titles

A toggle decides whether titles you've **downloaded but not favourited** appear in the Library:

- **On:** your favourites *plus* downloaded titles. Downloaded-only titles are marked *"Downloaded (not in library)"*
- **Off:** favourites only

DexReader remembers your choice.

### While offline

When you're offline (by choice or because there's no internet), the Library shows **downloaded titles only**, since those are the only ones you can read. The empty state *"No downloaded manga. Go online to download manga for offline reading."* means nothing is downloaded yet.

---

## Reading Progress

Progress is saved automatically as you read and shown on each card. Your reading activity is listed day by day in **History** (`Ctrl+4`). Both are paused while you're in [Incognito](User-Guide#incognito-and-offline-modes).

---

## Backups

Export and import your whole Library from the **Library** menu. It takes a minute and is the best insurance against a lost disk or a mistake. See **[Import & Export](Import-and-Export)**.

---

## Troubleshooting

### A manga isn't in my Library

- Check its heart is filled on its page
- Clear the search box and any filters. Active filters are listed under the search bar
- If you're offline, only downloaded titles are shown
- Check the **Include downloaded titles** toggle isn't hiding what you expect

### My search finds nothing

- Check the syntax: `status:ongoing`, not `status = ongoing` or `status: ongoing`
- Separate filters with spaces, not commas
- Use `status:` values from the list above (`reading` or `plan-to-read` aren't statuses)

---

## Next Steps

- **[Browse & Search](Browse-and-Search)**: find more manga
- **[Reading Manga](Reading-Manga)**: open a chapter
- **[Downloads](Downloads)**: read offline
- **[Import & Export](Import-and-Export)**: back up or transfer your Library
