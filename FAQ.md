# Frequently Asked Questions (FAQ)

Common questions about DexReader.

## General Questions

### What is DexReader?

DexReader is a desktop manga reader application for MangaDex. It's built with Electron, React, and TypeScript, providing a modern interface for browsing, reading, and managing your manga collection from MangaDex.

### Is DexReader free?

Yes, DexReader is completely free and open-source under the MIT License. The source code is available on [GitHub](https://github.com/remichan97/DexReader).

### What platforms does DexReader support?

DexReader is available for:

- **Windows** (10, 11)
- **macOS** (10.13+)
- **Linux** (various distributions via AppImage, .deb)

### Is my data private?

Yes. DexReader stores all data locally on your device:

- No telemetry or tracking
- No data sent to external servers (except MangaDex API requests)
- Reading history stays on your device
- No account required beyond MangaDex access

We do write logs locally to track how the app is doing, but we don't send them to any tracking, or telemetry services. You can always choose to share these logs with us should you have any issues with the app.

### Do I need a MangaDex account?

No, Manga reading is free without a need of an MangaDex account. DexReader will not require your account to read mangas when using the app.

---

## Installation & Setup

### Why does Windows show a security warning?

DexReader builds are currently unsigned. Windows SmartScreen shows warnings for unsigned applications.

**To proceed safely:**

1. Verify download is from official GitHub Releases
2. Click "More info"
3. Click "Run anyway"

Code signing on Windows app is ridiculously expensive, so we have no choice but to leave the app unsigned and have SmartScreen warns you. But you can always take our binaries to services like VirusTotal to scan for them before installing the app on your device.

### Why won't macOS open DexReader?

macOS Gatekeeper blocks unsigned applications by default.

**To open:**

1. Right-click DexReader app
2. Select "Open"
3. Confirm you want to open it
4. It will open normally afterward

### How do I update DexReader?

There are two ways you can update the app:

Manual Update:

1. Download latest version from [GitHub Releases](https://github.com/remichan97/DexReader/releases)
2. Install over existing installation
3. Your data is preserved

Automatically update:

When you first start the app, DexReader will check for any app update and will let you know if it found one. You can then click Download to start the update, then hit Restart Now when the update is ready. This will close the app, install the update, then you'll back to reading your manga when the update is done

### Can I install on multiple devices?

Yes! Install DexReader on as many devices as you want. Use the [Import & Export](Import-and-Export) feature to transfer your library between devices.

---

## Using DexReader

### How do I download manga for offline reading?

See the [Downloads Guide](Downloads) for detailed instructions.

**Quick steps:**

1. Open manga detail page
2. Click download icon next to chapter
3. Chapter downloads for offline reading

### Can I read manga offline?

Yes! Download chapters first, then read them without an internet connection. Downloaded chapters load instantly.

### How do I organize my library?

Use collections to organize manga:

1. Create collections (e.g., "Currently Reading", "Completed")
2. Add manga to collections from the library
3. Filter library by collection

See [Library Management](Library-Management) for details.

### Can I import my library from Tachiyomi?

Yes! DexReader supports importing from Tachiyomi/Mihon:

1. Export backup from Tachiyomi
2. Import in DexReader (Settings → Data Management)
3. Only MangaDex manga will be imported

See [Import & Export](Import-and-Export) for detailed instructions.

### How do I search for manga?

Use the Browse view:

- Type title in search bar
- Apply filters (tags, content rating, status)
- Save frequent searches as presets

See [Browse & Search](Browse-and-Search) guide.

### What are search presets?

Search presets save your search configuration (query + filters) for quick reuse:

- Save unlimited presets
- Set a default preset
- Load with one click

Great for recurring searches like "Action Shounen - Ongoing".

---

## Reading Experience

### What reading modes are available?

We offer three reading modes:

1. **Single Page** - One page at a time
2. **Double Page** - Two pages side-by-side (like a book)
3. **Vertical Scroll** - Continuous scrolling

See [Reading Manga](Reading-Manga) for details on each mode.

### How do I zoom and pan?

- **Zoom:** `Ctrl +/-` or scroll wheel
- **Pan:** Click and drag when zoomed in
- **Reset:** `Ctrl 0` or double-click

### Does DexReader remember my reading position?

Yes! Your last read page is automatically saved:

- Per-chapter tracking
- Prompt to resume when reopening
- Persists across app restarts

### Can I read webtoons/long strips?

Yes! Use **Vertical Scroll Mode** for webtoons:

1. Open chapter
2. Select Vertical Scroll from mode selector
3. Scroll continuously through pages

### What keyboard shortcuts are available?

Common shortcuts:

- `→` / `Space` - Next page
- `←` / `Shift+Space` - Previous page
- `Esc` - Close reader
- `F11` - Fullscreen
- `Ctrl +/-` - Zoom

See [Reading Manga](Reading-Manga) for complete list.

---

## Security & Privacy

### How does App Lock work?

App Lock protects your library with a passphrase. When enabled, DexReader requires authentication on every launch.

**Setup:**

1. Settings → Security
2. Click "Enable App Lock"
3. Create passphrase (4-128 characters)
4. Confirm passphrase

See **[App Lock](App-Lock)** guide for detailed information.

### I forgot my App Lock passphrase. What do I do?

There is no password reset option. You must manually delete the lock file:

**Windows:** Delete `%APPDATA%\dexreader\gatekeeper.lock`  
**macOS:** Delete `~/Library/Application Support/dexreader/gatekeeper.lock`  
**Linux:** Delete `~/.config/dexreader/gatekeeper.lock`

This disables App Lock but preserves your library. See [App Lock Recovery](App-Lock#recovery) for detailed steps.

### Is App Lock secure?

App Lock provides **casual privacy protection** against nosy roommates or shared computers. It's not designed for high-security scenarios.

**What it protects:**

- Access through the DexReader app

**What it doesn't protect:**

- Downloaded files on disk (still accessible directly)
- Settings file
- Someone with access to your user data folder

For true security, use OS-level encryption (BitLocker, FileVault, LUKS).

### How many failed attempts before lockout?

There is **no permanent lockout**. Instead, DexReader uses exponential delays after each failed attempt (2s, 4s, 8s, 16s, up to 30s max).

This prevents brute-force attacks without permanently locking you out.

### Does App Lock encrypt my data?

No. App Lock only requires authentication to use the app. Your files remain unencrypted on disk.

For encryption, use your operating system's built-in tools:

- **Windows:** BitLocker
- **macOS:** FileVault  
- **Linux:** LUKS

---

## Technical Questions

### Where is my data stored?

**Default locations:**

- Windows: `%homepath%\.dexreader`
- macOS: `~/Library/Application Support/DexReader`
- Linux: `~/.config/DexReader`

**Contents:**

- `dexreader.db` - Database file
- `downloads/` - Downloaded chapters
- `cache/` - Image cache
- `settings.json` - User settings

### How much storage does DexReader use?

**Base installation:**

- ~200-300 MB (application files)

**Data storage:**

- Database: ~1-10 MB (depends on library size)
- Cache: Variable (can be cleared)
- Downloads: Depends on downloaded chapters (typically 5-20 MB per chapter)

### Can I change the download location?

Yes, in Settings → Downloads → Download Location. However, existing downloads remain in the old location.

### How do I clear the cache?

Settings → Advanced → Clear Image Cache

This removes cached manga pages to free up space. Downloaded chapters are not affected.

### Does DexReader work behind a proxy?

DexReader respects system proxy settings. Configure your OS proxy settings and DexReader will use them.

### What's the maximum library size?

There's no hard limit. Users have tested with 1000+ manga without issues. Performance depends on your device specifications.

---

## Troubleshooting

### Manga won't load / "Failed to fetch" error

**Common causes:**

- Internet connection issue
- MangaDex API temporarily down
- Chapter not available in your region

**Solutions:**

1. Check internet connection
2. Check [MangaDex Status](https://mangadex.org/status)
3. Try again later
4. Try different chapter

### Download stuck at 0%

**Possible issues:**

- Internet connectivity
- MangaDex rate limiting
- Chapter removed from MangaDex

**Solutions:**

1. Cancel and retry download
2. Check if chapter is available on MangaDex website
3. Wait a few minutes (rate limiting)
4. Check download queue (may be waiting for slot)

### App won't start / crashes on launch

**Try:**

1. Restart computer
2. Reinstall DexReader
3. Check if antivirus is blocking
4. Run as administrator (Windows)
5. Check logs in data directory

### Database error / corrupt library

**Recovery steps:**

1. Export library if possible (Settings → Data Management)
2. Close DexReader
3. Backup `library.db` file
4. Delete `library.db`
5. Restart DexReader (creates new database)
6. Import backup

See [Troubleshooting](Troubleshooting) page for more issues.

---

## Features & Development

### Will there be a mobile version?

DexReader is currently desktop-only. Mobile support is not planned in the immediate future. For mobile, consider Tachiyomi (Android) or Paperback (iOS), both support MangaDex.

### Can I sync my reading progress with [service_name]?

Not yet. Reading progress sync with [service_name] is planned for a future update.

### Will there be support for other manga sources?

DexReader is specifically designed for MangaDex. Support for other sources is not planned to keep the app focused and maintainable.

### When will [feature] be added?

We don't have a fixed timeline for adding new features, as they are added/updated/deprecated version by version, but if you'd like to suggest a feature, feel free to drop by the Issues pages, see if there's anyone with the same idea, or propose one if what you're looking for is a new thing entirely.

### Where can I request features?

Please open a [GitHub Issue](https://github.com/remichan97/DexReader/issues) and we'll take a look at them!

### Where can I report bugs?

Please open an [Issues](https://github.com/remichan97/DexReader/issues), use the provided templates to create the issue, and we'll take a look at them!

---

## Privacy & Security

### What data does DexReader collect?

None. DexReader:

- ✅ Stores data locally on your device
- ✅ Only communicates with MangaDex API
- ❌ No telemetry or analytics
- ❌ No tracking
- ❌ No data sent to third parties

### Is my reading history shared?

No. Your reading history is stored locally and never transmitted anywhere except when you explicitly export it.

### How are downloads secured?

Downloaded chapters are stored in your user data directory with standard file system permissions. They're not encrypted but are protected by your OS user account.

### Can I use a VPN?

Yes, DexReader works normally with VPNs.

---

Still have questions? Ask in [GitHub Discussions](https://github.com/remichan97/DexReader/discussions)!
