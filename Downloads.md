# Downloads Guide

Download chapters from MangaDex to read offline, with no internet needed.

## Overview

Downloaded chapters are saved to a folder on your computer and read straight from disk, so they load instantly and keep working when you're offline. Downloads run in a queue in the background, so you can keep browsing while they finish.

---

## Downloading Chapters

### One chapter

1. Open the manga's page
2. Click the **download button** on the chapter's row
3. Depending on your [confirmation setting](#download-confirmation), a dialog may ask which **quality** to use

### Several chapters or a whole series

Click **Download All** on the manga's page. A confirmation dialog shows how many chapters are about to be queued. On a long series, Download All becomes available once the whole chapter list has finished loading (*"Download all is available once every chapter has loaded"*). Downloads follow reading order.

Choose the **chapter language** in the chapter list first if you want a particular translation.

### Download status on a chapter

The download button on each chapter shows its state in colour:

| State                   | Colour |
| ----------------------- | ------ |
| Queued or downloading   | Accent colour |
| Downloaded              | Green  |
| Failed                  | Red    |

Downloading needs an internet connection. While you're offline, Download All is disabled (*"You are offline. Please go online to download"*).

---

## The Downloads View

Open **Downloads** (`Ctrl+3`). Everything is **grouped by manga**; click a group to expand it.

**At the top:**

- A summary of how many downloads are **Active**, **Queued**, **Completed** and **Failed**
- **Search** your downloads
- **Filter by status:** All Status, Active, Completed, Failed
- **Sort by:** Most Recent, Largest First, Smallest First, A–Z, Z–A
- **Open Folder:** opens your downloads folder in the file manager
- **Hide Completed:** hides finished downloads from the list. **The files stay on disk** and remain readable
- **Cancel All Queued** and **Retry All Failed** (the latter waits until current downloads have finished)

**On each chapter:**

- Click it to **read** it
- **Cancel** an active or queued download
- **Retry** or **Remove** a failed one. *Remove* just clears it from the list
- **Remove** a completed one: you're asked whether to **Hide from View (Keep Files for Offline Reading)** or **Delete Forever (Cannot be Undone)**, and deleting asks one final time because it can't be undone

Each group shows a **chapter count** and badges for **active** and **failed** chapters.

> There is no pause button or manual queue reordering. Downloads run in the order they were queued, and cancelling removes one from the queue.

---

## Download Settings

**Settings → Downloads:**

### Location

Where chapters are saved. The default is `.dexreader/downloads` inside your home folder. Click **Browse…** to pick another folder, which must exist and not be a protected system folder. **Existing downloads stay in the old location**, so move them yourself if you want them in the new one.

> Choose a specific folder, not a whole drive: DexReader is only allowed to touch files inside its data folders and your chosen downloads folder, so picking something very broad widens that. Avoid a folder that is (or sits inside) a symbolic link or junction; DexReader refuses to use those.

### Download confirmation

When should DexReader ask before downloading?

- **Always:** asks which quality before every download
- **Batch Only:** asks only when downloading several chapters at once
- **Never:** starts immediately, using your default quality

### Download quality

The default quality for downloads (and the one preselected in the confirmation dialog):

- **High Quality:** original images. Best fidelity, larger files
- **Data Saver:** compressed images. Smaller files and faster downloads

### Concurrent downloads

How many chapters download at the same time, **from 1 to 5** (default **3**). Higher is faster but uses more bandwidth. Choose 1 or 2 on a slow connection.

---

## Managing Storage

**Settings → Storage** shows a chart of how much disk space DexReader uses compared with other apps and free space, followed by a list of **downloaded manga with their sizes**. Sort by **Storage (Largest First)**, **Storage (Smallest First)** or title, tick the manga you no longer need, and click **Delete Selected**. You're shown what will be removed and how much space you'll regain, and must confirm.

You can also delete a manga's downloads from its own page, or choose to delete them when you [remove it from your Library](Library-Management#removing-a-manga).

---

## Reading Downloaded Chapters

Open a downloaded chapter from the manga's page, the Downloads view or History. The reader notes *"Reading from local storage"*. In your [Library](Library-Management), the **Include downloaded titles** toggle decides whether downloaded-only titles appear, and `downloaded:yes` finds titles with downloads.

---

## Troubleshooting

### A download fails

Common causes: you lost your connection, MangaDex is unavailable, the chapter was removed from MangaDex, or the disk is full. Click **Retry** (or **Retry All Failed**), check [MangaDex's status](https://status.mangadex.org/), and free some space under **Settings → Storage** if needed.

### A download seems stuck

- It may simply be *queued* behind other downloads (the limit is the **concurrent downloads** setting)
- MangaDex limits how fast requests can be made, so large queues take a while
- Cancel it and queue it again

### Downloads fail after changing the folder

The folder may be on a drive that's unplugged, unwritable, or a symbolic link or junction. Pick a normal folder you can write to. If a saved folder disappears, DexReader falls back to the default location the next time it starts.

### Downloaded chapters have gone missing

Check **Open Folder** in the Downloads view to confirm the files are there, that you haven't changed the download location, and that an antivirus program hasn't quarantined them. If the files are gone, remove the entries and download the chapters again.

---

## Next Steps

- **[Reading Manga](Reading-Manga)**: read your downloaded chapters
- **[Library Management](Library-Management)**: organise downloaded titles
- **[User Guide](User-Guide)**: explore the rest of the app
