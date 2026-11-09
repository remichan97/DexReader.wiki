# Troubleshooting Guide

Solutions to common problems. If yours isn't here, see [Getting Help](#getting-help).

> **Before big troubleshooting steps**, protect your data: create a **Restore Point** (**Settings → Restore Points → Create Restore Point Now**) and export a backup (**Library → Export Library → To DexReader Backup…**).

## Contents

- [Installation](#installation-issues)
- [Connection](#connection-issues)
- [Reading](#reading-issues)
- [Downloads](#download-issues)
- [Library](#library-issues)
- [Import & export](#import--export-issues)
- [Performance](#performance-issues)
- [Database and startup problems](#database-and-startup-problems)
- [Restore Points](#restore-points)
- [Settings](#settings-issues)
- [App Lock](#app-lock-issues)
- [Updates](#update-issues)
- [Getting help](#getting-help)

---

## Installation Issues

### Windows: "Windows protected your PC"

**Cause:** the installer is unsigned, which triggers SmartScreen.

1. Click **More info**
2. Click **Run anyway**

Only download from the [official GitHub Releases](https://github.com/remichan97/DexReader/releases).

### macOS: "Cannot open because the developer cannot be verified"

**Cause:** macOS Gatekeeper blocks unsigned apps.

1. Right-click **DexReader**
2. Choose **Open**
3. Click **Open** in the dialog. Later launches work normally

If that doesn't help:

```bash
xattr -cr /Applications/DexReader.app
```

### Linux: the AppImage won't run

Make it executable and run it:

```bash
chmod +x dexreader-*.AppImage
./dexreader-*.AppImage
```

If it complains about FUSE:

```bash
# Ubuntu/Debian
sudo apt install fuse libfuse2

# Fedora
sudo dnf install fuse fuse-libs

# Arch
sudo pacman -S fuse2
```

### Linux: the `.deb` fails to install

```bash
sudo apt --fix-broken install
sudo dpkg -i dexreader-*.deb
```

---

## Connection Issues

### "Couldn't load manga" or "Failed to fetch"

1. Check your internet connection
2. Check **File** in the menu bar. If it says **Go Online**, you're in offline mode; click it
3. Check [MangaDex's status](https://status.mangadex.org/)
4. Click **Show technical details** on the error for more information
5. Try again later. MangaDex can be busy at peak times

DexReader switches to offline mode by itself when it can't reach MangaDex, and checks again regularly. While offline, Browse is unavailable, the Library shows downloaded titles only, and only downloaded chapters can be read.

### Firewall, VPN or proxy

- Allow DexReader through your firewall
- DexReader uses your **system proxy settings**. **Settings → Advanced → Network Proxy → Open Proxy Settings** opens them
- Try turning a VPN off briefly. Some networks and regions restrict MangaDex

### Slow loading or time-outs

- Switch **Settings → Reader → Image quality** to **Data Saver**
- Close other bandwidth-heavy programs, or pause downloads
- Try off-peak hours

---

## Reading Issues

### Pages won't load or are blank

1. Go back and reopen the chapter
2. Check you're online (not **Go Offline**)
3. Open the chapter on the MangaDex website. If it fails there too, it's a MangaDex problem
4. Once a chapter loads, you can download it to read it from disk next time

### "This chapter isn't downloaded. You need to be online to read it."

You're offline and the chapter isn't saved on your computer. Go online (**File → Go Online**), or read a downloaded chapter instead.

### Keyboard shortcuts don't work

Click inside the DexReader window so it has focus. See [Reading Manga](Reading-Manga#keyboard-shortcuts) for the list.

### The page is too big or too small

Press `Ctrl+0` to reset the zoom, or `Z` to cycle through the fit modes.

### Double-page pairs look wrong

Toggle **Skip cover pages** or **Read right-to-left** in the reader's settings, or use Single Page for that manga.

### Reading progress isn't saving

Check you haven't gone **Incognito** (**File → Go Incognito** toggles it; the reader shows an *Incognito* badge while it's on).

---

## Download Issues

### A download is stuck or fails

- It may be waiting in the queue. The limit is **Settings → Downloads → Maximum concurrent downloads** (default 3)
- Cancel it and queue it again, or click **Retry** / **Retry All Failed**
- Check the chapter still exists on MangaDex
- MangaDex rate-limits requests, so large queues take time. Wait a few minutes

### "Disk write error" or the disk is full

Free space: delete downloads you've finished with under **Settings → Storage**, or choose another downloads folder.

### Changing the download folder didn't work

The folder must exist, be writable and not be a protected system folder. DexReader also refuses folders that are symbolic links or junctions (or inside one), so choose a normal folder. If a saved folder is missing at startup (a drive was unplugged, say), DexReader falls back to the default folder.

### Downloaded chapters are missing

1. Click **Open Folder** in the Downloads view and check the files are there
2. Check you haven't changed the download location
3. Check your antivirus hasn't quarantined them
4. If the files are gone, remove the entries and download the chapters again

---

## Library Issues

### A manga is missing from my Library

- Check its heart is filled on its page
- Clear the Library search box and filters
- If you're offline, only downloaded titles are shown
- Check the **Include downloaded titles** toggle

### Library search isn't working

Use `filter:value`, not `filter = value`, and separate filters with spaces: `status:ongoing tag:romance author:"Oda Eiichiro"`. `status:` takes `ongoing`, `completed`, `hiatus` or `cancelled`. See [Library Management](Library-Management#searching-the-library).

### Dates in History look absurd (years like 57589)

Imports from Mihon/Tachiyomi before `1.17.0` stored dates incorrectly. `1.17.0` fixes the import **and repairs existing data automatically the first time it starts**. If you're still on an older version, update.

### Newest chapters missing on a long series

Fixed in `1.17.0`: older versions only loaded the first 100 chapters of a series. Update, and open the manga's page again. Chapters load in the background, with a progress note.

---

## Import & Export Issues

### Mihon/Tachiyomi import fails

| Message                                                              | What to do                                                  |
| -------------------------------------------------------------------- | ----------------------------------------------------------- |
| *JSON backups aren't supported. Use a .tachibk or .proto.gz backup.* | Create a normal (non-JSON) backup in Mihon/Tachiyomi        |
| *The backup file is empty.*                                          | Create the backup again                                     |
| *This file isn't a valid Tachiyomi/Mihon backup, or it is damaged.*  | Check it's the right file; copy it again                    |
| *The backup file has been moved or deleted…*                         | Keep the file in place until you've finished adding titles  |

### Titles are missing after a Mihon/Tachiyomi import

Only favourited entries from the **English MangaDex** source import automatically. Other-language MangaDex titles are listed in the result window with checkboxes: tick them and click **Add selected**. Entries from other (non-MangaDex) sources can't be imported.

### "Backup already in progress"

Only one import or export can run at a time. Finish or close the current one first.

### I can't find the Tachiyomi export

It's deprecated: `1.17.0` is the last release that can export `.tachibk`, and the next release removes the exporter. See [Import & Export](Import-and-Export#export-to-tachiyomi-format-deprecated). If you need it later, install `1.17.x` from the releases page.

### A DexReader backup didn't restore my settings

Settings aren't in `.dexreader` backups (they're stored separately). Importing merges library data into what you already have. To roll back *everything*, including settings, use a [Restore Point](#restore-points).

---

## Performance Issues

### DexReader is slow to start

- Turn off **Settings → Advanced → Automatically check for updates**
- Add DexReader to your antivirus exclusions
- Free disk space and clear caches (**Settings → Performance → Cache Management**)

### High memory use

Memory grows while reading because chapters are cached. Lower **Settings → Performance → Chapter Cache Size** to **Low**, restart DexReader, and close other heavy programs.

### The interface lags or shows visual glitches

Toggle **Settings → Advanced → Use hardware acceleration** (it takes effect after a restart) and update your graphics drivers.

---

## Database and Startup Problems

DexReader keeps your library in `dexreader.db` inside a `.dexreader` folder in your home directory.

### "DexReader couldn't open its database"

The file is probably corrupted. DexReader offers:

- **Back up & reset:** moves the broken file aside (it's renamed `*.corrupt-<timestamp>`, **not deleted**) and starts a fresh, empty database. Then restore a [Restore Point](#restore-points) or import a `.dexreader` backup
- **Quit**

If it says it *still* couldn't recover, reinstall the app, or [get help](#getting-help) with your log files.

### "DexReader couldn't update its database for this version"

This means a bug in that release, not a problem with your data: your library and history are untouched. Click **Copy diagnostic info** and report it on GitHub, use **Previous releases** to go back to the last working version (see the downgrade note below), then **Quit**.

### "Database locked"

Make sure only one DexReader is running. Check Task Manager (or Activity Monitor) for leftover processes, close them and restart.

### Downgrading

Settings carry a version, and **an older DexReader treats settings from a newer one as coming from the future and resets them to defaults.** Your library is separate, but create a backup and note your settings first.

---

## Restore Points

Restore Points are snapshots of your library database and settings, kept by DexReader in `.dexreader/snapshots`. Manage them under **Settings → Restore Points**:

- **Enable restore points**, choose the **Automatic interval** (in hours) and how many to keep
- DexReader takes one **on startup** once the interval has passed, and **Create Restore Point Now** makes one any time
- Each one is labelled *Manual* or *Automatic*
- **Restore** replaces your current library and settings with that snapshot and **restarts the app**, so anything added since is lost. You must confirm
- **Delete** a restore point you don't need

> Create a manual restore point (or export a backup) **before updating** or trying something risky. The automatic snapshot at startup can be taken after an update has already adjusted your data, so it isn't a guaranteed "before" copy.

---

## Settings Issues

### Settings aren't saving

Settings **save automatically** (there's no Save button). If a change needs a restart (display language, hardware acceleration), a banner offers **Restart Now**. If changes still don't stick, check you have write access to DexReader's app data folder and that the disk isn't full.

### Resetting settings

**Settings → Advanced → Danger Zone → Reset Settings** restores the defaults. Your library and progress are not touched, but App Lock is reset too. **Open Settings File** opens `settings.json` in your editor if you want to inspect it.

If you edited `settings.json` by hand and DexReader now won't start, delete the file (it's recreated with defaults) or fix the typo.

### Theme or accent colour isn't applying

Change it again in **Settings → Appearance** (use **Use System** to go back to the system accent), and restart DexReader if needed.

---

## App Lock Issues

### I forgot my passphrase

Delete `gatekeeper.lock` from the app data folder. See [App Lock → Recovery](App-Lock#recovery).

### I'm asked for the passphrase every time I open Settings

**Settings → Security → Require passphrase to access Settings** is switched on. Turn it off if you don't want that.

---

## Update Issues

### Update fails to install

- **Windows:** close DexReader completely, then run the installer (as administrator if needed), or temporarily pause your antivirus
- **macOS:** drag the new app into Applications and replace the old one
- **Linux:** replace the AppImage, or reinstall the `.deb`

### Update checks are noisy or failing

Check **Settings → Advanced → Application Updates**. You can switch off the automatic check and update manually from the releases page.

### What changed in this version?

**Help → What's New…**. See [What's New](Changelog-Window).

---

## Getting Help

### Find your logs

- **Help → Open Logs Folder** opens them
- **Settings → Advanced → Logging** sets how long they're kept (3, 7, 14 or 30 days), and can delete old logs or clear them all

### Reporting an issue

Use **Help → Report an Issue**, or open one on [GitHub](https://github.com/remichan97/DexReader/issues/new) and include:

- Your **DexReader version** (**Help → About DexReader…**)
- Your **operating system** and version
- What you did, what you expected, and what happened
- Screenshots and relevant **log files**

### Last resort: a complete reset

1. Export a `.dexreader` backup if you can, and copy your downloads folder somewhere safe
2. Either use **Settings → Advanced → Danger Zone → Clear All Data** (deletes the library, progress and settings, then restarts), or uninstall DexReader and delete its `.dexreader` data folder and its app data folder
3. Reinstall and import your backup

---

Ask the community in [GitHub Discussions](https://github.com/remichan97/DexReader/discussions).
