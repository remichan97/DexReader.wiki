# DexReader Wiki

DexReader is a modern, cross-platform manga reader for [MangaDex](https://mangadex.org/), built with Electron, React, and TypeScript. It's an independent, unofficial project — not affiliated with or endorsed by MangaDex.

**Current version**: 1.15.0 · **License**: MIT · **Platforms**: Windows, macOS, Linux

## Features

- **Browse & Search** — search MangaDex's library with advanced filters (tags, content rating, status) and save favourite searches as reusable presets
- **Library Management** — favourites, collections, and reading history, with advanced search syntax across 6 filter types (status, tag, author, artist, year, downloaded)
- **Flexible Reader** — single page, double page, and vertical scroll modes with zoom and pan
- **Offline Reading** — parallel chapter downloads for offline access
- **App Lock** — passphrase-based authentication for library privacy
- **Multi-Language Support** — British English, American English, and Vietnamese locales
- **Database Snapshot & Restore** — point-in-time backup/restore of the local library database
- **Mihon/Tachiyomi Import & Export** — migrate library data to and from Mihon-compatible formats
- **Native Backup Format** — `.dexreader` backup files for full app state

## Wiki Contents

- **[[Getting Started]]** — prerequisites, setup, dev scripts, building installers
- **[[Architecture Overview]]** — the three-process Electron model and how the pieces fit together
- **[[IPC Conventions]]** — channel naming, the handler/registry/preload pipeline, how to add a channel
- **[[Database]]** — SQLite + Drizzle ORM schema, migrations, repositories
- **[[Filesystem Security and Image Proxy]]** — `secureFs`, path validation, the `mangadex://` and `local-manga://` protocols
- **[[State Management]]** — Zustand stores in the renderer
- **[[Internationalization]]** — locale structure and the British English source-code requirement
- **[[Contributing]]** — TypeScript standards, commit convention, testing and coverage gates
- **[[Release Process]]** — versioning, tagging, and the automated release pipeline

## Project Links

- [Repository](https://github.com/remichan97/DexReader)
- [Releases](https://github.com/remichan97/DexReader/releases)
- [Issues](https://github.com/remichan97/DexReader/issues)
- [Discussions](https://github.com/remichan97/DexReader/discussions)

---

*This wiki is maintained alongside the codebase. If you spot something out of date, please open an issue or a PR against the `.wiki` repository.*
