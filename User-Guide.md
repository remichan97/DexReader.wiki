# User Guide

A tour of everything in DexReader. Each section links to a detailed guide where there is one.

## Table of Contents

1. [Navigation](#navigation)
2. [The Menu Bar](#the-menu-bar)
3. [Browse](#browse)
4. [Manga Detail Page](#manga-detail-page)
5. [Library](#library)
6. [Downloads](#downloads)
7. [History](#history)
8. [Reader](#reader)
9. [Incognito and Offline Modes](#incognito-and-offline-modes)
10. [Settings](#settings)
11. [Updates and Release Notes](#updates-and-release-notes)
12. [Keyboard Shortcuts](#keyboard-shortcuts)

---

## Navigation

The sidebar on the left switches between the four main views, with **Settings** (the gear) alongside:

| View          | Shortcut | What it's for                                          |
| ------------- | -------- | ------------------------------------------------------ |
| **Browse**    | `Ctrl+1` | Search and discover manga on MangaDex                  |
| **Library**   | `Ctrl+2` | Your favourites and collections                        |
| **Downloads** | `Ctrl+3` | Chapters saved for offline reading                     |
| **History**   | `Ctrl+4` | What you've read, by day                               |
| **Settings**  | `Ctrl+,` | Everything configurable                                |

(On macOS use `Cmd` instead of `Ctrl`.)

Under **Settings → Appearance** you can choose:

- **Sidebar display:** *Full* (icons with labels), *Compact* (icons only) or *Auto-Hide* (expands when you hover)
- **Startup page:** which view opens when DexReader launches: Browse (default), Library or Downloads
- **Theme** (System Default, Light, Dark) and an **accent colour**

The **Back** button on a manga's page returns you to the view that opened it (Library, Downloads, a creator page or Browse).

---

## The Menu Bar

DexReader uses the native menu bar, with four menus:

| Menu        | Items                                                                                                                                  |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **File**    | Check for Updates… (`Ctrl+U`), Settings… (`Ctrl+,`), Go Incognito (`Ctrl+Shift+N`), Go Offline (`Ctrl+Shift+O`), Exit                  |
| **View**    | Browse Manga, My Library, Downloads, Reading History (`Ctrl+1`–`4`), Toggle Fullscreen (`F11`), Reload (`Ctrl+R`)                      |
| **Library** | Import Library and Export Library, for backups. See [Import & Export](Import-and-Export)                                              |
| **Help**    | Documentation (`F1`, opens this wiki), **What's New…**, Keyboard Shortcuts… (`Ctrl+/`), Report an Issue, Open Logs Folder, About       |

---

## Browse

Search MangaDex's catalogue by title, narrow it with filters, and save the combinations you use often as **presets**.

- Type in the search bar; results load as you type, and more load as you scroll
- Click **Filters** to open the filter dialog: content rating, publication status, demographic, sort order, tags (include and exclude), languages and more
- Filters only take effect when you click **Apply Filters**
- **Save Preset** stores your current filters; load one from the preset dropdown

Browse needs an internet connection. See **[Browse & Search](Browse-and-Search)** for the full guide.

---

## Manga Detail Page

Click any manga card to open its page:

- **Cover and details:** title, author and artist, status, year, content rating, demographic and length. Click an **author or artist** name to see all of their works, and click a **tag** to search Browse by it
- **Start Reading / Continue:** opens the first chapter, or resumes where you left off
- **Heart button (Add to Library / In Library):** adds or removes the manga from your Library
- **Download All:** queues every chapter for offline reading (see [Downloads](Downloads))
- **Description, alternative titles and external links** (AniList, MyAnimeList, MangaUpdates and others). External links ask before opening your browser
- **Chapter list:**
  - Pick the **chapter language** from the dropdown (shown with flags)
  - **Newest first** is the default, so the latest chapter is at the top. Switch to **Oldest First** and DexReader remembers that choice *for that manga*. Start Reading, Continue and Download All always work in reading order
  - Series with more than 100 chapters load in the background (*"Loading older chapters… 100 of 450"*). Start Reading and Download All become available once the whole list is in
  - Each chapter has a download button, which shows its status (queued or downloading, downloaded, failed)

---

## Library

Your favourites, organised into collections and searchable with a filter syntax such as `status:ongoing author:Oda`.

- Add a manga with the heart button on its page or on its card
- Use the **Collection** button to create collections; they appear as tabs, with an **All** tab first
- Search by title, author or artist, or with filters (`status:`, `tag:`, `author:`, `artist:`, `year:`, `downloaded:`)
- A toggle decides whether titles you've only downloaded (not favourited) are shown

See **[Library Management](Library-Management)** for details.

---

## Downloads

The Downloads view shows everything you've downloaded, grouped by manga.

- Search, filter by status (All, Active, Completed, Failed) and sort (Most Recent, Largest, Smallest, A–Z, Z–A)
- **Open Folder**, **Hide Completed**, **Cancel All Queued** and **Retry All Failed** are at the top
- Click a chapter to read it, even offline

Download settings (location, quality, how many at once) are under **Settings → Downloads**. See **[Downloads](Downloads)**.

---

## History

A day-by-day feed of your reading.

- A header summarises **Manga Read, Chapters, Pages and Minutes**
- Entries are grouped under date headings (*Today*, *Yesterday*, then dates)
- Open the **calendar** from the header to filter the feed down to one day
- Search your history, jump back into a chapter with **Continue**, or remove an entry
- Nothing is recorded while you're in [Incognito](#incognito-and-offline-modes)

---

## Reader

Three reading modes (**Single Page**, **Double Page** and **Vertical Scroll**), zoom and fit controls, per-manga settings and automatic progress saving. See **[Reading Manga](Reading-Manga)** for the controls and shortcuts.

---

## Incognito and Offline Modes

Both are in the **File** menu.

**Go Incognito** (`Ctrl+Shift+N`) turns off progress tracking. Nothing you read is saved to your progress or History until you choose **Leave Incognito**. A status bar and an *Incognito* badge in the Reader remind you.

**Go Offline** (`Ctrl+Shift+O`) makes DexReader behave as if there's no internet, which is handy to avoid network use. DexReader also switches to offline mode on its own when MangaDex can't be reached. While offline:

- Browse and search are unavailable
- Your Library shows **downloaded titles only**
- You can read **downloaded chapters**; streaming a chapter that isn't downloaded isn't possible
- Choose **Go Online** to come back

---

## Settings

One scrolling page, with a **Jump to section** menu in the header. **Changes save automatically**. If a change needs a restart (display language, hardware acceleration), a banner offers **Restart Now** or **Maybe Later**.

| Section            | What you can do                                                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Appearance**     | Theme, startup page, sidebar display, accent colour                                                                                  |
| **Language**       | Display language (English UK, English US, Tiếng Việt), preferred **content languages** for chapters (up to 5, in priority order)      |
| **Reader**         | Default reading mode, double-page options, force dark mode in the reader, image quality, per-manga overrides                         |
| **Downloads**      | Download location, confirmation behaviour, quality, concurrent downloads                                                             |
| **Performance**    | Chapter cache size (how much memory is used to preload chapters), cover and metadata cache management                               |
| **Storage**        | A chart of what DexReader uses on disk, and per-manga download sizes you can delete                                                  |
| **Restore Points** | Automatic and manual database snapshots you can roll back to                                                                         |
| **Security**       | [App Lock](App-Lock): passphrase on startup, optionally also for Settings                                                            |
| **Advanced**       | App updates, hardware acceleration, proxy shortcut, log retention, and the **Danger Zone** (open `settings.json`, reset settings, clear all data) |

Destructive actions (deleting downloads, resetting settings, clearing data) always ask for confirmation first.

---

## Updates and Release Notes

- DexReader can **check for updates on startup** and **download them in the background**. Both are in **Settings → Advanced → Application Updates**, together with **Check for Updates Now**. You can also use **File → Check for Updates…** (`Ctrl+U`)
- When an update is ready, choose **Restart Now** to install it, or **Maybe Later**
- After updating, a welcome banner offers **View Release Notes**, which opens the **[What's New](Changelog-Window)** window. You can open it any time from **Help → What's New…**

---

## Keyboard Shortcuts

| Action                           | Shortcut                 |
| -------------------------------- | ------------------------ |
| Browse / Library / Downloads / History | `Ctrl+1` / `2` / `3` / `4` |
| Settings                         | `Ctrl+,`                 |
| Focus the search bar             | `Ctrl+F`                 |
| Check for updates                | `Ctrl+U`                 |
| Go Incognito / Leave Incognito   | `Ctrl+Shift+N`           |
| Go Offline / Go Online           | `Ctrl+Shift+O`           |
| Export a DexReader backup        | `Ctrl+Shift+E`           |
| Toggle fullscreen                | `F11`                    |
| Reload                           | `Ctrl+R`                 |
| Open this wiki                   | `F1`                     |
| Show the shortcuts list          | `Ctrl+/`                 |

Reader shortcuts are in **[Reading Manga](Reading-Manga#keyboard-shortcuts)**.

---

## Next Steps

- **[Browse & Search](Browse-and-Search)**: filters and presets
- **[Library Management](Library-Management)**: collections and search syntax
- **[Reading Manga](Reading-Manga)**: reader controls
- **[Downloads](Downloads)**: offline reading
- **[App Lock](App-Lock)**: privacy protection
- **[Import & Export](Import-and-Export)**: backups and migration
