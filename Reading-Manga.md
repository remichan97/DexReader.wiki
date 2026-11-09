# Reading Manga Guide

Everything about DexReader's reader: modes, controls, shortcuts and settings.

## Opening a Chapter

- **From a manga's page:** click any chapter in the list, or use **Start Reading** (first chapter) or **Continue** (where you left off)
- **From History:** click a recent entry, or its **Continue** button
- **From Downloads:** click a downloaded chapter. This works offline

DexReader **resumes at the page you left off on**. A chapter you've already finished starts from the beginning. The reader opens full-window, without the sidebar.

When you open a chapter from History or Downloads, DexReader loads the series' whole chapter list, so **Previous Chapter** and **Next Chapter** work however long the series is.

---

## Reading Modes

Switch modes from the **Settings** button in the reader header, or press `M` to cycle through them.

### Single Page

One page at a time. Best for portrait pages and close-up artwork.

### Double Page

Two pages side by side, like a printed book. Options:

- **Read right-to-left (manga style):** pages are arranged right to left. Turn this off for left-to-right comics
- **Skip cover pages (show first page alone):** shows the first page by itself so later spreads pair up correctly

The page counter reflects the pairing (for example *Page 4-5/24*).

### Vertical Scroll

All pages stacked in a continuous scroll. Best for webtoons and long strips. Scroll with the mouse wheel, trackpad or scroll bar.

---

## Controls

### Moving between pages

| Action                   | Keys / mouse                                      |
| ------------------------ | ------------------------------------------------- |
| Next page                | `→`, `PageDown`, `Enter` or `Space`; click the **right 60%** of the page |
| Previous page            | `←`, `PageUp` or `Shift+Space`; click the **left 40%** of the page |
| First / last page        | `Home` / `End`                                    |
| Previous / next chapter  | `↑` / `↓`                                         |
| Show or hide the chapter list | `L`                                          |
| Back (or close the chapter list) | `Esc`                                     |

In vertical mode the mouse wheel and scroll bar move through the pages, and `Space` / `Shift+Space` move by page.

At the end of a chapter an overlay offers **Previous Chapter**, **Next Chapter** and **Back to Manga Details**.

### Zoom, fit and pan

| Action                    | Keys / mouse                              |
| ------------------------- | ----------------------------------------- |
| Zoom in / out             | `Ctrl` + `+` / `Ctrl` + `-`, or `Ctrl` + mouse wheel (zooms towards the cursor) |
| Reset zoom                | `Ctrl+0`                                  |
| Cycle fit modes           | `Z`                                       |
| Pan around a zoomed page  | Click and drag                            |

**Fit modes:** **Width** (page fills the window width), **Height** (the default; whole page height visible), **100%** (actual size) and a custom zoom level once you've zoomed manually. Use the **zoom controls** in the header to pick one, or **Reset to Default** to go back to *fit to height*.

While you're zoomed in, clicking the page no longer turns it, so dragging doesn't flip pages by accident.

### The header

The bar at the top shows the manga and chapter, a **Chapters** button (opens the chapter list on the side), **Settings** (reading mode), the **zoom controls** with the current zoom percentage, and the **page counter** (such as *5/24*). It also tells you where pages come from: *Streaming from MangaDex* or *Reading from local storage* for downloaded chapters. An **Incognito** badge appears when you've gone incognito.

---

## Reader Settings

### Per manga

Changing the reading mode (or the double-page options) in the reader applies **to that manga only**, so you can read a webtoon vertically and everything else in double page mode.

### Global defaults

**Settings → Reader** controls what every manga uses until you override it:

- **Default reading mode**, plus the double-page options (skip cover pages, right-to-left)
- **Force dark mode in reader:** always use a dark background, whatever the app theme
- **Image quality:** **High Quality** (full resolution, more bandwidth) or **Data Saver** (compressed images, less bandwidth)
- **Per-Manga Overrides:** a list of manga with their own settings. **Reset** one, or **Clear All** to return everything to the defaults

---

## Progress Tracking

Your place is saved automatically as you read, per chapter, and survives restarts. Progress feeds the bars on your Library cards and the [History](User-Guide#history) feed.

To read without leaving a trace, use **File → Go Incognito** (`Ctrl+Shift+N`). Nothing is recorded until you leave incognito.

## Offline Reading

Downloaded chapters open straight from your disk, with no waiting and no internet needed. See [Downloads](Downloads). If you open a chapter that isn't downloaded while offline, DexReader says so: *"This chapter isn't downloaded. You need to be online to read it."*

## Preloading and Memory

DexReader keeps recently read chapters ready so turning pages and chapters is quick. How much memory that uses is set under **Settings → Performance → Chapter Cache Size**: **Low** (1–2 chapters), **Normal** (3–4, recommended), **High** (5–7) or **Custom**. Raise it for smoother reading on a machine with plenty of RAM, and lower it on a modest one.

---

## Keyboard Shortcuts

### Pages and chapters

- `→` / `PageDown` / `Enter` / `Space`: next page
- `←` / `PageUp` / `Shift+Space`: previous page
- `Home` / `End`: first / last page
- `↑` / `↓`: previous / next chapter
- `L`: toggle the chapter list
- `Esc`: back, or close the chapter list

### Modes and zoom

- `M`: cycle reading modes
- `Z`: cycle fit modes
- `Ctrl+0`: reset zoom
- `Ctrl` + `+` / `-`: zoom in / out
- `Ctrl` + mouse wheel: zoom at the cursor

### Anywhere in the app

- `F11`: fullscreen
- `Ctrl+/`: show the shortcuts list

(On macOS use `Cmd` in place of `Ctrl`.)

---

## Troubleshooting

### Pages won't load or stay blank

- Check your internet connection, and that you haven't chosen **Go Offline**
- Try going back and reopening the chapter
- Check whether the chapter loads on the MangaDex website. If it doesn't, the problem is on MangaDex's side

### Loading is slow

- Switch **Settings → Reader → Image quality** to **Data Saver**
- Check your connection and close other bandwidth-heavy programs
- Download the chapter first for instant, offline reading

### Keys don't respond

Click inside the DexReader window so it has focus. In vertical mode, `Space` / `Shift+Space` move by page and the wheel scrolls.

### The page is too big or too small

Press `Ctrl+0`, or press `Z` to cycle fit modes.

### Double-page pairs look wrong

Toggle **Skip cover pages**, or **Read right-to-left**, in the reader settings. If a particular chapter still looks off, switch that manga to Single Page.

---

## Next Steps

- **[Downloads](Downloads)**: read offline
- **[Library Management](Library-Management)**: keep track of what you read
- **[User Guide](User-Guide)**: the rest of the app
