# Architecture Overview

DexReader follows Electron's standard three-process model, with all cross-process communication forced through a single security bridge:

```
Renderer (React/Zustand)  →  Preload (contextBridge)  →  Main (Node.js/SQLite/MangaDex API)
        window.api.*               typed IpcResponse<T>           IPC handlers
```

The renderer never talks to Node.js, the filesystem, or the network directly — everything goes through `window.api.*`, which the preload script exposes via `contextBridge`, which in turn calls into IPC handlers registered in the main process.

## Source Roots

| Root | Role |
| --- | --- |
| `src/main/` | IPC handlers, SQLite database (Drizzle ORM), MangaDex API client, filesystem security, settings manager, services (downloads, snapshots, app lock, etc.) |
| `src/preload/` | Exposes the typed `window.api.*` surface via `contextBridge`. All channels return `IpcResponse<T>` (`src/preload/ipc.types.ts`). Renderer-facing types live in `src/preload/window.types.ts`. |
| `src/renderer/` | React 19 UI, React Router v7 routing, Zustand 5 stores. Only calls `window.api.*` — never imports from `src/main`. |
| `src/shared/` | A fourth source root importable from **both** main and renderer: enums, contracts/DTOs, command types, and utilities that must stay identical on both sides of the IPC boundary. |

The main↔renderer import boundary isn't just convention — it's ESLint-enforced via a `no-restricted-imports` rule that blocks `src/preload` and `src/renderer` from importing `src/main`, and blocks `src/main` from importing `src/preload`.

## Key Subsystems

- **[[IPC Conventions]]** — how the renderer requests data/actions from main: channel naming, `wrapIpcHandler`, the handler registry
- **[[Database]]** — SQLite via Node's built-in `node:sqlite` + Drizzle ORM, schema/migration/repository layering
- **[[Filesystem Security and Image Proxy]]** — `secureFs` path-validated filesystem access, and the custom `mangadex://` / `local-manga://` protocols that serve all images (MangaDex blocks hotlinking, so the renderer never uses plain HTTPS image URLs)
- **[[State Management]]** — Zustand stores in the renderer, rehydrated from main on load; persistence lives in Settings Manager (`electron-store`) or SQLite, not in the stores themselves
- **Settings** — `src/main/settings/settings-manager.ts`, backed by an encrypted `electron-store` file at `AppData/settings.json`

## Notable Services

Beyond the core CRUD paths, `src/main/services/` and the IPC handler set cover several standalone features worth knowing about when navigating the codebase:

- **App Lock / Gatekeeper** (`gatekeeper` IPC category) — passphrase-based authentication gating access to the library
- **Database Snapshot & Restore** (`src/main/services/database-snapshot.service.ts`, `snapshot`/`database-snapshots` IPC category) — point-in-time backup and restore of the SQLite database
- **Mihon/Tachiyomi Import & Export** (`mihon` IPC category) — migrates library data to/from Mihon-compatible formats
- **Download Queue** — parallel chapter downloads, separate from the simpler per-chapter `download` handler

## Process-Specific Rules

- **Main**: log via `mainLog`; never bypass `secureFs` for filesystem access; never import from `src/preload`
- **Renderer**: log via `rendererLog`; shared interfaces/types/utils go in `src/renderer/src/interfaces`/`types`/`utils`, not colocated in components unless self-contained; all destructive actions (delete, reset) must trigger a native Electron confirmation dialog via IPC before proceeding
- **Preload**: every exposed channel must return `IpcResponse<T>`; keep the runtime (`index.ts`) and its types (`ipc.types.ts`/`window.types.ts`) in sync

For coding standards that apply across all three processes (TypeScript rules, naming, etc.), see [[Contributing]].
