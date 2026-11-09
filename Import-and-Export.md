# Import & Export Guide

Back up your library, move it to another computer, or bring it over from Mihon/Tachiyomi.

> **Heads-up: exporting to the Tachiyomi format (`.tachibk`) is deprecated.** DexReader `1.17.0` is the **last release that can export it**, and the next release removes the exporter. Importing `.tachibk` files is **not** affected, and DexReader's own backup format (`.dexreader`) stays fully supported. If you need a Tachiyomi-format backup, [export it now](#export-to-tachiyomi-format-deprecated). See [Why is the Tachiyomi export going away?](#why-is-the-tachiyomi-export-going-away) for the background.

## Overview

Everything lives in the **Library** menu of the menu bar, and works from every view, including the Reader:

| Menu item                                           | Shortcut       | What it does                                         |
| --------------------------------------------------- | -------------- | ---------------------------------------------------- |
| **Library → Import Library → From DexReader Backup…**    | none           | Merge a `.dexreader` backup into your library        |
| **Library → Import Library → From Mihon/Tachiyomi Backup…** | none        | Import a `.tachibk` / `.proto.gz` backup             |
| **Library → Export Library → To DexReader Backup…** | `Ctrl+Shift+E` | Save your library as a `.dexreader` backup           |
| **Library → Export Library → To Tachiyomi Format (.tachibk)…** | none | Save a Tachiyomi-format backup (**deprecated**)      |

Only one import or export can run at a time. If you start a second one while the first is still open, DexReader shows a "Backup already in progress" message; finish or close the first one and try again.

> On macOS, `Ctrl` in shortcuts is `Cmd`.

## Supported Formats

| Format            | Extension                 | Import | Export                  |
| ----------------- | ------------------------- | ------ | ----------------------- |
| DexReader         | `.dexreader`              | ✅     | ✅                      |
| Tachiyomi / Mihon | `.tachibk` or `.proto.gz` | ✅     | ⚠️ Deprecated (see above) |

Both are compressed files. Neither can be opened in a text editor.

---

## DexReader Backups

### Exporting

1. Choose **Library → Export Library → To DexReader Backup…** (or press `Ctrl+Shift+E`).
2. Pick where to save the file. The suggested name is `dexreader-backup.dexreader`.
3. In the **Export DexReader Backup** window, choose what to include, then click **Export**.

| Option               | Included                                                        |
| -------------------- | --------------------------------------------------------------- |
| **Library**          | Always included: manga metadata, cover URLs, chapters, tags, authors |
| **Collections**      | Your collections and which manga belong to them                 |
| **Reading Progress** | Chapter progress and last-read timestamps                       |
| **Reader Settings**  | Per-manga reading mode and display preferences                  |

**Not included:**

- ❌ App settings (theme, language, download folder and so on). These are stored separately
- ❌ The downloaded chapter files themselves. Re-download them on the new device
- ❌ Your App Lock passphrase

### Importing

1. Choose **Library → Import Library → From DexReader Backup…**.
2. Select a `.dexreader` file.
3. The **Import DexReader Backup** window lists what the file contains. Click **Start Import**.
4. A progress window shows `Importing N of M`. You can click **Cancel Import** at any point.
5. When it finishes, a result window shows how many titles were **Imported**, **Skipped** and **Failed**, with the error details for anything that failed.

**How the import behaves.** It is always a **merge**, never a replace:

- Manga already in your library are updated, not duplicated
- Collections are merged with the ones you already have
- Your current per-manga reader settings take priority over the imported ones
- Nothing in your existing library is deleted

Want a clean slate before importing? Use **Settings → Advanced → Danger Zone → Clear All Data** first (this erases everything, so export a backup beforehand), or roll back with a [Restore Point](Troubleshooting#restore-points).

After an import, the Library, collections, reading progress and History refresh automatically.

---

## Mihon / Tachiyomi Import

DexReader reads backups made by Tachiyomi, Mihon and forks that use the same format.

### Making the backup

Create a backup from the backup settings of Tachiyomi/Mihon (the exact menu names vary by app version), and copy the resulting file to your computer.

### Importing it

1. Choose **Library → Import Library → From Mihon/Tachiyomi Backup…**.
2. Select the backup (`.tachibk` or `.proto.gz`).
3. Wait for the import to finish and read the result window.

### What gets imported

- ✅ Your **favourited** entries from the **English MangaDex** source
- ✅ **Categories**, which become DexReader collections
- ✅ **Reading progress and history**, including read dates
- ❌ Tracking data (AniList, MyAnimeList and so on)
- ❌ Anything else Mihon stores that DexReader has no use for (extension lists, preferences and so on). It is ignored, so extra data from newer Mihon versions can't make an import fail

Both compressed and uncompressed backups are accepted. **JSON backups are not supported.**

### Titles from other languages and other sources

- **MangaDex titles from other-language sources** (for example a Spanish or Portuguese MangaDex source) are left out of the main import. The result window lists them with a checkbox each. Tick the ones you want and click **Add selected**. DexReader reads the same backup file again, so **keep the file where it is until you've finished**.
- **Entries from other sources** (non-MangaDex) can't be imported. The result window shows how many were ignored.

### If the import can't read the file

DexReader tells you what's wrong rather than showing a generic error:

| Message                                                              | Meaning / what to do                                                  |
| -------------------------------------------------------------------- | --------------------------------------------------------------------- |
| *JSON backups aren't supported. Use a .tachibk or .proto.gz backup.* | You picked a JSON export. Create a normal backup in Mihon/Tachiyomi   |
| *The backup file is empty.*                                          | The file has no content. Create the backup again                      |
| *This file isn't a valid Tachiyomi/Mihon backup, or it is damaged.*  | Wrong file, or it was corrupted in transfer. Copy it again            |
| *The backup file has been moved or deleted. Import it again from the menu.* | The file went missing while you were adding other-language titles |

### Dates look wrong (very distant years in History)

Versions before `1.17.0` misread Mihon's timestamps, so some imported chapters showed dates tens of thousands of years in the future (such as `57589-10-12` in History). This is fixed in `1.17.0`, and dates stored by earlier imports are **repaired automatically the first time `1.17.0` starts**. There is nothing to do.

---

## Export to Tachiyomi Format (deprecated)

> **Deprecated.** `1.17.0` is the last release that can export to `.tachibk`; the next release removes the exporter. After that, only importing `.tachibk` files remains. If you need this export later, install DexReader `1.17.x` from the [releases page](https://github.com/remichan97/DexReader/releases).

1. Choose **Library → Export Library → To Tachiyomi Format (.tachibk)…**.
2. Read the notice and click **Proceed…**. It repeats the deprecation and what is exported.
3. Pick where to save the `.tachibk` file.

**Included:** manga metadata and covers, collections (as categories), reading progress and history, chapter metadata. Every entry is written under the English MangaDex source.

**Not included:** DexReader app settings (themes, preferences), downloaded files.

### Why is the Tachiyomi export going away?

Mihon has announced that version `0.21.x` is the **last version that can restore Tachiyomi-format (`.tachibk`) backups**, and it is moving to a new backup format that hasn't been published yet. Other Tachiyomi forks may keep using the old format.

What that means for you:

- **If you want to restore a DexReader export in Mihon:** export it now with `1.17.0`, **restore it in Mihon `0.21.x` first**, and only then update Mihon. Later Mihon versions can't restore the file
- **Importing into DexReader is not changing.** DexReader keeps reading `.tachibk` files from Tachiyomi, Mihon `0.21.x` and the forks that still use the format
- **Support for Mihon's new format is planned** once Mihon publishes it
- **DexReader backups (`.dexreader`) are unaffected**

---

## Moving Between Devices

### Tachiyomi/Mihon → DexReader

1. Create a backup in Tachiyomi/Mihon and copy it to your computer
2. In DexReader: **Library → Import Library → From Mihon/Tachiyomi Backup…**
3. Check the result window, and add any other-language titles you want
4. Verify the Library, collections and History, then re-download chapters you want offline

### DexReader → DexReader

1. On the old installation: **Library → Export Library → To DexReader Backup…**, ticking everything you want to keep
2. Copy the `.dexreader` file across
3. On the new installation: **Library → Import Library → From DexReader Backup…**
4. Re-apply your settings (they're not in the backup) and re-download chapters

### DexReader → Tachiyomi/Mihon

Use the [deprecated export](#export-to-tachiyomi-format-deprecated) while it's still available, and restore the file in Mihon `0.21.x` (or another fork that still reads `.tachibk`).

---

## Backups vs Restore Points

They protect against different things:

|                  | DexReader backup (`.dexreader`)             | Restore Point                                          |
| ---------------- | ------------------------------------------- | ------------------------------------------------------ |
| **Where**        | A file you choose                           | Stored by DexReader (`~/.dexreader/snapshots`)         |
| **Contains**     | What you tick in the export window          | Your whole library database *and* settings             |
| **Restoring**    | Merges into the current library             | **Replaces** current data and restarts the app         |
| **Good for**     | Moving to another device, keeping a copy elsewhere | Rolling back after a mistake or a bad update     |
| **Managed from** | The Library menu                            | **Settings → Restore Points**                          |

Both are worth having. Restore Points live on the same disk as the app, so they don't help if the disk fails; a `.dexreader` file on an external drive or cloud storage does.

## Best Practices

- Export a `.dexreader` backup **before updating** DexReader and before big library changes
- Keep a few dated copies rather than overwriting one file. The default name has no date, so rename them (for example `dexreader-backup-2026-11-09.dexreader`)
- Store at least one copy off the machine (external drive or cloud storage)
- Test a backup occasionally by importing it on another installation

## Privacy

A backup contains the titles in your library, reading progress, timestamps and collection names, so treat it as personal data. It does **not** contain MangaDex credentials (DexReader doesn't use any), your App Lock passphrase, downloaded chapter files, or app settings.

---

## Next Steps

- **[Library Management](Library-Management)**: organise your imported library
- **[Downloads](Downloads)**: re-download chapters after a migration
- **[Troubleshooting](Troubleshooting)**: import problems and recovery
- **[What's New](Changelog-Window)**: see what each release changed
