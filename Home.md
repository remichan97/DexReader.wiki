# DexReader Wiki

DexReader is a modern, cross-platform manga reader for [MangaDex](https://mangadex.org/), built with Electron, React, and TypeScript. It's an independent, unofficial project: not affiliated with or endorsed by MangaDex.

**Current version**: 1.17.0 · **Licence**: MIT · **Platforms**: Windows, macOS, Linux

> **What's new in 1.17.0:** a built-in **What's New** window (Help → What's New…) with the release notes for every version, a hardened Mihon/Tachiyomi import that lets you add other-language titles afterwards, newest-first chapter lists, and the **deprecation of the Tachiyomi `.tachibk` export**. 1.17.0 is the last release that can export it; the next removes it. Importing `.tachibk` files and DexReader's own `.dexreader` backups are unaffected. See [[Import and Export]] and [[Changelog Window]].

## Features

- **Browse & Search**: search MangaDex's library with filters in a dialog (tags to include and exclude, content rating, status, demographic, languages) and save searches as reusable presets
- **Library Management**: favourites, collections, and a search syntax with six filters (status, tag, author, artist, year, downloaded)
- **Flexible Reader**: single page, double page, and vertical scroll modes with zoom, fit modes and per-manga settings
- **Offline Reading**: parallel chapter downloads, plus an offline mode
- **Reading History**: a day-by-day feed with a calendar filter
- **App Lock**: passphrase-based authentication for library privacy
- **Backup & Restore**: `.dexreader` backups, Mihon/Tachiyomi import, and automatic **Restore Points** for the library and settings
- **What's New**: built-in release notes that work offline
- **Multi-Language Support**: British English, American English, and Vietnamese interface languages
- **Fluent 2 interface**: follows your light/dark theme and accent colour

## Using DexReader

- **[[Getting Started]]**: installation, first launch, and building from source
- **[[User Guide]]**: a tour of every part of the app
- **[[Browse and Search]]**: filters and presets
- **[[Library Management]]**: collections and the library search syntax
- **[[Reading Manga]]**: reader controls and shortcuts
- **[[Downloads]]**: offline reading and storage
- **[[Import and Export]]**: backups, Mihon/Tachiyomi migration, and the `.tachibk` export deprecation
- **[[Changelog Window]]**: the built-in What's New window
- **[[App Lock]]**: protecting your library with a passphrase
- **[[FAQ]]** and **[[Troubleshooting]]**

## For Contributors and Maintainers

- **[[Architecture Overview]]**: the three-process Electron model and how the pieces fit together
- **[[IPC Conventions]]**: channel naming, the handler/registry/preload pipeline, how to add a channel
- **[[Database]]**: SQLite + Drizzle ORM schema, migrations, repositories, restore points
- **[[Filesystem Security and Image Proxy]]**: `secureFs`, path validation, the `mangadex://` and `local-manga://` protocols
- **[[State Management]]**: Zustand stores in the renderer
- **[[Internationalization]]**: locale structure and the British English requirement
- **[[Contributing]]**: TypeScript standards, commit convention, testing and coverage gates
- **[[Release Process]]**: versioning, the changelog format, tagging, and the automated release pipeline

## Project Links

- [Repository](https://github.com/remichan97/DexReader)
- [Releases](https://github.com/remichan97/DexReader/releases)
- [Issues](https://github.com/remichan97/DexReader/issues)
- [Discussions](https://github.com/remichan97/DexReader/discussions)

---

*This wiki is maintained alongside the codebase. If you spot something out of date, please open an issue or a PR against the `.wiki` repository.*
