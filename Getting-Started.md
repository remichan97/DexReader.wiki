# Getting Started with DexReader

This guide will help you install DexReader and get started reading manga from MangaDex.

## Installation

### Download

Download the latest version from the [GitHub Releases](https://github.com/remichan97/DexReader/releases) page:

- **Windows**: `dexreader-{version}-setup.exe` (NSIS installer)
- **macOS**: `dexreader-{version}.dmg` (Disk image)
- **Linux**:
  - `dexreader-{version}.AppImage` (Portable, recommended)
  - `dexreader-{version}.deb` (Debian/Ubuntu)

### Security Notices

> **⚠️ Important**: Current builds are unsigned. You may see security warnings.

**Windows Users:**

1. Windows SmartScreen may show a warning
2. Click **"More info"**
3. Click **"Run anyway"**

**macOS Users:**

1. Right-click the app
2. Select **"Open"**
3. Confirm you want to open it

**Linux Users:**

- For AppImage: Make it executable with `chmod +x dexreader-*.AppImage`
- For .deb: Install with `sudo dpkg -i dexreader-*.deb`

### Platform-Specific Notes

**macOS Testing Notice**: DexReader is primarily tested on Windows and Linux. macOS builds are generated automatically but haven't been extensively tested on real hardware. If you encounter issues, please [report them](https://github.com/remichan97/DexReader/issues).

## First Launch

### 1. The main interface

DexReader opens on the **Browse** view (you can change the startup page under **Settings → Appearance**). The sidebar switches between four main views, with **Settings** alongside:

- **Browse** (`Ctrl+1`): search and discover manga from MangaDex
- **Library** (`Ctrl+2`): your personal manga collection
- **Downloads** (`Ctrl+3`): manage offline chapters
- **History** (`Ctrl+4`): track your reading activity

### 2. Browse manga

1. Use the search bar to find manga by title
2. Click **Filters** to narrow by content rating, status, demographic, tags and more, then click **Apply Filters**
3. Click any manga card to view its details

### 3. Add to your Library

1. Open a manga's page
2. Click the heart button (**Add to Library**)
3. Find it later in your **Library** view

### 4. Start reading

1. On a manga's page, click a chapter, or **Start Reading** / **Continue**
2. The reader opens in your preferred reading mode
3. Use the arrow keys, or click the left and right sides of the page, to turn pages
4. Your progress is saved automatically, and reopening a chapter resumes where you stopped

## Quick Tour of Features

### Browse & Search

- **Search by title**, then **filter by tags** (include and exclude), content rating, status and demographic
- **Save search presets** for searches you repeat

### Library Management

- **Favourites**: everything you've bookmarked
- **Collections**: organise manga into your own groups
- **Search syntax** such as `status:ongoing` or `tag:romance`

### Reading Experience

- **Single Page**, **Double Page** and **Vertical Scroll** modes (press `M` to cycle)
- **Zoom and pan**, with fit modes (press `Z`)
- **Per-manga settings**: each manga can have its own reading mode

### Downloads

- **Download chapters** for offline reading, or a whole series with **Download All**
- **Manage storage** from Settings → Storage

### Backups

- **Library → Export Library** saves a `.dexreader` backup, and **Import Library** brings one back (or imports a Mihon/Tachiyomi backup). See [Import & Export](Import-and-Export)
- **Settings → Restore Points** snapshots your library and settings so you can roll back

### Staying up to date

- DexReader can update itself (**Settings → Advanced → Application Updates**)
- **Help → What's New…** shows the release notes for every version, offline. See [What's New](Changelog-Window)

## Building from Source

Want to run or hack on DexReader? You'll need **Node.js 24 or later** and npm.

```bash
git clone https://github.com/remichan97/DexReader.git
cd DexReader
npm install
npm run dev        # dev server with hot reload (restart Electron after main/preload changes)
```

Useful scripts:

| Script | What it does |
| --- | --- |
| `npm run dev` | Development app with hot reload for the renderer |
| `npm run typecheck` | Type-check the main/preload and renderer projects |
| `npm run lint` | ESLint |
| `npm run format` | Prettier |
| `npm run test` | Run the Vitest suite once (`test:watch` and `test:coverage` also exist) |
| `npm run build` | Typecheck plus a production build (no installer) |
| `npm run build:win` / `build:mac` / `build:linux` | Package an installer on the matching OS (output in `dist/`) |

`typecheck`, `lint` and `test` are the three quality gates that must pass before a PR. See [[Contributing]].

## Next Steps

- **[User Guide](User-Guide)**: detailed walkthrough of all features
- **[Browse & Search](Browse-and-Search)**: master search filters and presets
- **[Library Management](Library-Management)**: organise your collection
- **[Reading Manga](Reading-Manga)**: reader controls and shortcuts
- **[Import & Export](Import-and-Export)**: bring your library over from Mihon/Tachiyomi

## Need Help?

Check the **[FAQ](FAQ)** or **[Troubleshooting](Troubleshooting)** pages for common issues.
