# Frequently Asked Questions (FAQ)

Common questions about DexReader.

## General Questions

### What is DexReader?

DexReader is a desktop manga reader for [MangaDex](https://mangadex.org/), built with Electron, React and TypeScript. It lets you browse and search MangaDex, keep a personal library with collections, read in several modes, download chapters for offline reading and back everything up. It's an independent project, not affiliated with or endorsed by MangaDex.

### Is DexReader free?

Yes. It's free and open source under the MIT licence. The code is on [GitHub](https://github.com/remichan97/DexReader).

### What platforms does DexReader support?

- **Windows** (installer)
- **macOS** (DMG). macOS builds are produced automatically but haven't been tested as extensively as Windows and Linux
- **Linux** (AppImage and `.deb`)

### Is my data private?

Yes. DexReader stores your library, progress and history **locally** on your device:

- No telemetry, analytics or tracking
- The only network traffic is to MangaDex (and GitHub, to check for app updates)
- Nothing about your reading is sent anywhere

DexReader does write log files locally to help diagnose problems. They are never sent anywhere automatically. You can open the folder from **Help → Open Logs Folder**, choose how long they're kept in **Settings → Advanced → Logging**, and share them with us if you ask for help.

### Do I need a MangaDex account?

No. DexReader doesn't use or ask for a MangaDex account.

### Where can I see what changed in each version?

**Help → What's New…** opens the built-in release notes window, which works offline. See [What's New](Changelog-Window).

---

## Installation & Updates

### Why does Windows show a security warning?

DexReader builds are currently unsigned, and Windows SmartScreen warns about unsigned apps. Code signing for Windows is expensive, so we haven't been able to sign the app yet.

1. Make sure you downloaded it from the official [GitHub Releases](https://github.com/remichan97/DexReader/releases)
2. Click **More info**
3. Click **Run anyway**

You can also scan the installer with a service like VirusTotal first.

### Why won't macOS open DexReader?

macOS Gatekeeper blocks unsigned apps by default. Right-click the app, choose **Open**, then confirm.

### How do I update DexReader?

DexReader can update itself. It checks on startup (you can turn that off, or switch on automatic background downloads, under **Settings → Advanced → Application Updates**), or you can check any time with **File → Check for Updates…** (`Ctrl+U`). When an update is ready, click **Restart Now** to install it. After updating, a banner offers **View Release Notes**.

You can also download the new installer from GitHub Releases and install it over the top. Your data is kept either way.

### Can I go back to an older version?

Be careful. Settings carry a version number, and a newer DexReader may upgrade them in a way an older one doesn't understand (for example `1.16.0` moved settings to version 8). **An older version treats settings from a newer one as coming from the future and resets them to defaults.** Your library is stored separately, but export a backup and note down your settings before downgrading.

### Can I install on multiple devices?

Yes. Use [Import & Export](Import-and-Export) to move your library between them.

---

## Using DexReader

### How do I download manga for offline reading?

Click the download button on a chapter, or **Download All** on the manga's page. See the [Downloads Guide](Downloads).

### Can I read offline?

Yes, for downloaded chapters. They load straight from disk. You can also choose **File → Go Offline** to keep DexReader off the network.

### How do I organise my library?

Favourite manga with the heart, create **collections** with the **Collection** button, and search with filters such as `status:ongoing`. See [Library Management](Library-Management).

### Can I import my library from Tachiyomi or Mihon?

Yes: **Library → Import Library → From Mihon/Tachiyomi Backup…**. Favourited entries from the English MangaDex source are imported, along with categories (as collections) and reading progress. MangaDex titles from other-language sources are listed afterwards so you can choose to **Add selected**. See [Import & Export](Import-and-Export).

### Is the Tachiyomi export going away?

Yes, **the export is deprecated**. DexReader `1.17.0` is the last release that can export to the Tachiyomi backup format (`.tachibk`), and the next release removes the exporter. **Importing `.tachibk` files is not affected**, and DexReader's own `.dexreader` backups remain fully supported. Mihon has announced that `0.21.x` is the last Mihon version that can restore `.tachibk` files, so if you want a Tachiyomi-format backup, export it now and restore it in Mihon `0.21.x` before updating Mihon. Support for Mihon's new format is planned once Mihon publishes it. Details are on the [Import & Export](Import-and-Export#export-to-tachiyomi-format-deprecated) page.

### What are search presets?

Presets save your Browse filters (and search text) so you can reuse them. Set one up in the **Filters** dialog and click **Save Preset**. See [Browse & Search](Browse-and-Search).

### What's the difference between a backup and a restore point?

A **backup** (`.dexreader`) is a file you choose to save and can move to another computer; importing it *merges* it into your library. A **restore point** (**Settings → Restore Points**) is a snapshot DexReader keeps itself, and restoring one *replaces* your current library and settings and restarts the app. See [Import & Export](Import-and-Export#backups-vs-restore-points).

### What is Incognito mode?

**File → Go Incognito** (`Ctrl+Shift+N`) stops DexReader recording your reading progress and history until you leave it.

---

## Reading Experience

### What reading modes are there?

**Single Page**, **Double Page** and **Vertical Scroll**. Press `M` in the reader to cycle through them. See [Reading Manga](Reading-Manga).

### How do I zoom and pan?

`Ctrl` + `+` / `-` or `Ctrl` + mouse wheel to zoom, `Ctrl+0` to reset, `Z` to cycle fit modes, and click and drag to pan once you're zoomed in.

### Does DexReader remember where I stopped?

Yes. Opening a chapter resumes at the page you left off on (a chapter you finished starts from the beginning), unless you were in Incognito.

### Can I read webtoons and long strips?

Yes. Use **Vertical Scroll**. You can set it for just that manga, and everything else keeps your default mode.

### Can I change the chapter order on a manga's page?

Yes. Newest first is the default, and you can switch to **Oldest First** per manga. DexReader remembers the choice for that manga.

### What keyboard shortcuts are there?

Press `Ctrl+/` (or **Help → Keyboard Shortcuts…**) for the list. The most useful ones are listed in the [User Guide](User-Guide#keyboard-shortcuts) and [Reading Manga](Reading-Manga#keyboard-shortcuts).

---

## Security & Privacy

### How does App Lock work?

App Lock asks for a passphrase every time DexReader starts. Turn it on under **Settings → Security → Enable App Lock** and choose a passphrase of 4 to 128 characters. There's also an option to require the passphrase to open Settings. See [App Lock](App-Lock).

### I forgot my App Lock passphrase. What do I do?

There's no reset. You can disable App Lock by deleting the `gatekeeper.lock` file from DexReader's app data folder. Your library is not affected. See [App Lock → Recovery](App-Lock#recovery).

### Is App Lock secure?

It's **casual privacy protection** (nosy housemates, a shared computer), not encryption. Downloaded files and your settings file are still readable on disk. For real protection, use your operating system's disk encryption (BitLocker, FileVault, LUKS).

### How many failed attempts are allowed?

There's no lockout. Each wrong attempt adds a longer delay (2, 4, 8, 16, then 30 seconds) before you can try again.

### How are downloads protected?

They're ordinary files in your downloads folder, protected only by your operating system account. They aren't encrypted.

---

## Technical Questions

### Where is my data stored?

- **Library, history and progress:** `dexreader.db` in a `.dexreader` folder in your home directory (for example `C:\Users\<you>\.dexreader`)
- **Downloads:** `.dexreader/downloads` there, unless you chose another folder in **Settings → Downloads**
- **Covers cache:** `.dexreader/cache/covers`
- **Restore points:** `.dexreader/snapshots`
- **Settings** (`settings.json`, plain text) and **logs:** in DexReader's per-user app data folder (open **Help → Open Logs Folder** and go up one level for the settings)

### How much storage does DexReader use?

The app itself is a few hundred MB. The database is small (a few MB), caches are adjustable under **Settings → Performance**, and downloads depend on what you save (**Settings → Storage** shows exactly how much, per manga).

### Can I change the download location?

Yes: **Settings → Downloads → Browse…**. Existing downloads stay in the old folder.

### How do I clear caches?

**Settings → Performance → Cache Management** has **Clear All Covers** and **Clean Up / Clear All Cache** for the metadata cache. Neither touches your Library or downloads.

### Does DexReader work behind a proxy?

DexReader uses your system's proxy settings. **Settings → Advanced → Network Proxy → Open Proxy Settings** takes you to them.

### What's the maximum library size?

There's no hard limit. Libraries with over a thousand manga work fine; performance depends on your machine.

---

## Troubleshooting

### Manga won't load

Check your connection (and that you haven't chosen **File → Go Offline**), check [MangaDex's status](https://status.mangadex.org/), and try again later.

### A download is stuck

It may be queued behind others. Cancel and retry it. See [Downloads → Troubleshooting](Downloads#troubleshooting).

### The app won't start, or says there's a database problem

DexReader can recover from a corrupt database itself: it offers **Back up & reset**, which moves the damaged file aside (it isn't deleted) and starts a fresh one. You can then import a backup or restore a restore point. See [Troubleshooting](Troubleshooting#database-and-startup-problems).

For anything else, see the [Troubleshooting](Troubleshooting) page.

---

## Features & Development

### Will there be a mobile version?

DexReader is desktop-only, and mobile isn't planned. For mobile, consider apps that support MangaDex such as Mihon or Paperback.

### Will other manga sources be supported?

No. DexReader is built specifically for MangaDex to keep it focused and maintainable.

### Where do I request features or report bugs?

Open a [GitHub issue](https://github.com/remichan97/DexReader/issues) using the templates (or use **Help → Report an Issue**), after checking whether someone has already raised it. For questions, use [Discussions](https://github.com/remichan97/DexReader/discussions).

---

Still have questions? Ask in [GitHub Discussions](https://github.com/remichan97/DexReader/discussions).
