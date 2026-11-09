# Architecture Overview

DexReader follows Electron's standard three-process model, with all cross-process communication forced through a single security bridge:

```
Renderer (React/Zustand)  →  Preload (contextBridge)  →  Main (Node.js/SQLite/MangaDex API)
        window.api.*               typed IpcResponse<T>           IPC handlers
```

The renderer never talks to Node.js, the filesystem, or the network directly: everything goes through `window.api.*` (and the other `globalThis.<area>.*` objects), which the preload script exposes via `contextBridge`, which in turn calls into IPC handlers registered in the main process.

## Source Roots

| Root | Role |
| --- | --- |
| `src/main/` | IPC handlers, SQLite database (Drizzle ORM), MangaDex API client, filesystem security, settings manager, native menus, services (downloads, restore points, App Lock, backups, changelog, etc.) |
| `src/preload/` | Exposes the typed `window.api.*` surface via `contextBridge`. All channels return `IpcResponse<T>`. Renderer-facing types live in `src/preload/window.types.ts`. A second, smaller preload (`changelog.ts`) serves the What's New window. |
| `src/renderer/` | React 19 UI built on Fluent 2 (`@fluentui/react-components`), React Router v7, Zustand 5 stores. Only calls the preload API, never imports from `src/main`. Two HTML entry points: the app and the changelog window. |
| `src/shared/` | A fourth source root importable from **both** main and renderer: enums, contracts/DTOs, command types, and utilities that must stay identical on both sides of the IPC boundary (including the `IpcResponse` contract). |
| `src/locales/` | Translation files, one folder per locale |

The import boundary isn't just convention: it's ESLint-enforced via a `no-restricted-imports` rule that blocks `src/preload` and `src/renderer` from importing `src/main`, and blocks `src/main` from importing `src/preload`. Anything both sides need goes in `src/shared`.

## Key Subsystems

- **[[IPC Conventions]]**: how the renderer requests data and actions from main: channel naming, `wrapIpcHandler`, the handler registry
- **[[Database]]**: SQLite via Node's built-in `node:sqlite` + Drizzle ORM, schema/migration/repository layering, corruption recovery
- **[[Filesystem Security and Image Proxy]]**: `secureFs` path-validated filesystem access, and the custom `mangadex://` / `local-manga://` protocols that serve all images (MangaDex blocks hotlinking, so the renderer never uses plain HTTPS image URLs)
- **[[State Management]]**: Zustand stores in the renderer, rehydrated from main on load; persistence lives in the Settings Manager or SQLite, not in the stores themselves
- **Settings**: `src/main/settings/settings-manager.ts`, backed by a **plain JSON** `settings.json` (via `electron-store`) in Electron's `userData` folder. It is not encrypted. Settings carry a version (currently 8) and are migrated on load
- **Native menu**: four menus (File, View, Library, Help) built per file in `src/main/menu/`. Items mostly send an IPC event for the renderer to act on, and the renderer pushes small pieces of state (incognito, offline) back so the menu can relabel itself

## Notable Services

Beyond the core CRUD paths, `src/main/services/` covers several standalone features worth knowing about when navigating the codebase:

- **App Lock / Gatekeeper** (`gatekeeper.service.ts`, `gatekeeper` IPC category): passphrase-based authentication gating access to the app. The hashed passphrase lives in its own `gatekeeper.lock` store. See [[App Lock]]
- **Restore Points** (`database-snapshot.service.ts`, `snapshot` IPC category): point-in-time backup and restore of the SQLite database and settings
- **Backups** (`services/dexreader/`, `services/mihon/`, `services/helpers/`): `.dexreader` import/export and Mihon/Tachiyomi import (plus the deprecated `.tachibk` export). Both formats are gzip-compressed protobuf, decoded with `protobufjs`. The renderer side lives in an app-level `BackupHost` component so import and export work from every view. See [[Import and Export]]
- **Download queue** (`download-queue.service.ts`): parallel chapter downloads (1 to 5 at a time, default 3)
- **App updates** (`app-update.service.ts`): `electron-updater` checks, downloads and the post-update banner
- **Changelog** (`services/changelog/`, `changelog/`, `changelog-window.ts`): see below

### The What's New window

Help → What's New opens a second, menu-less `BrowserWindow` (`src/main/changelog-window.ts`) with its **own page** (`src/renderer/changelog.html`) and **own preload** (`src/preload/changelog.ts`), which exposes only five methods and no raw `ipcRenderer`. It stays sandboxed with context isolation on, allows a single instance, blocks navigation, and opens external links through one protocol-checking helper. `CHANGELOG.md` is imported into the main bundle at build time (Vite's `?raw`), so the window works offline and always matches the installed version. See [[Changelog Window]].

## Process-Specific Rules

- **Main**: log via `mainLog`; never bypass `secureFs` for filesystem access (the only intended exception is reading or writing a backup at a path the user picked in a native dialog); never import from `src/preload`
- **Renderer**: log via `rendererLog`; shared interfaces/types/utils go in `src/renderer/src/interfaces`/`types`/`utils`, not colocated in components unless self-contained; all destructive actions (delete, reset) must trigger a native Electron confirmation dialog via IPC before proceeding; shared UI components are thin wrappers over Fluent 2 that keep their public props stable
- **Preload**: every exposed channel must return `IpcResponse<T>`; keep the runtime (`index.ts`) and its types (`window.types.ts`) in sync

For coding standards that apply across all three processes (TypeScript rules, naming, etc.), see [[Contributing]]. The repository's `docs/` folder has deeper architecture write-ups (`docs/architecture/`), and the `.ai/` folder holds living notes on patterns and current state.
