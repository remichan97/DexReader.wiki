# IPC Conventions

All renderer ↔ main communication goes through Electron IPC, wrapped in a consistent pattern so every channel behaves the same way.

## Channel Naming

Channels are named `<category>:<action>` — e.g. `library:add`, `fs:read`, `gatekeeper:unlock`.

As of the current codebase, there are **110 channels across 21 categories**: `app`, `app-update`, `collections`, `dexreader`, `download`, `fs`, `gatekeeper`, `history`, `library`, `log`, `mangadex`, `mihon`, `ms-settings`, `progress`, `reader`, `search-presets`, `settings`, `shell`, `snapshot`, `storage`, `theme`. These counts and names will drift as features are added — treat this list as a snapshot, not a contract; `src/main/ipc/registry.ts` is the source of truth.

## The Pipeline

1. **Handler** — `src/main/ipc/handlers/<category>.handler.ts` implements the logic for one category and registers its channels with `ipcMain.handle`, each wrapped in `wrapIpcHandler` (`src/main/ipc/wrap-handler.ts`). `wrapIpcHandler` standardises error handling and response shaping so every handler returns an `IpcResponse<T>` without repeating boilerplate.
2. **Registry** — `src/main/ipc/registry.ts` imports each handler file's `registerXHandlers` function and calls it from a single `registerAllHandlers` entry point invoked at app startup.
3. **Preload** — `src/preload/index.ts` exposes the corresponding method on `window.api` via `contextBridge.exposeInMainWorld`, and `src/preload/index.d.ts`-equivalent types (currently living in `src/preload/window.types.ts` and `src/preload/ipc.types.ts`) declare its signature for the renderer.
4. **Renderer** — components/stores call `window.api.<method>()` and get back a typed `IpcResponse<T>`.

## Adding a New Channel

1. Add the handler function to an existing `src/main/ipc/handlers/<category>.handler.ts`, or create a new one if it's a new category.
2. Wrap it with `wrapIpcHandler` and register the channel string (`<category>:<action>`).
3. Register the handler file's registration function in `src/main/ipc/registry.ts` (if it's a new file).
4. Expose the method on `window.api` in `src/preload/index.ts`, and add its type to `src/preload/window.types.ts` / `src/preload/ipc.types.ts`.
5. Call it from the renderer via `window.api.<method>()` — never via raw `ipcRenderer`.

Every handler should have a colocated `<category>.handler.test.ts` — this layer is part of the gated `src/main` coverage tier (see [[Contributing]]).

## Response Shape

Every channel returns `IpcResponse<T>` (`src/preload/ipc.types.ts`) rather than throwing across the IPC boundary or returning bare values — this lets the renderer handle success/error uniformly instead of wrapping every call in try/catch.
