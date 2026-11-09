# IPC Conventions

All renderer ↔ main communication goes through Electron IPC, wrapped in a consistent pattern so every channel behaves the same way.

## Channel Naming

Request channels are named `<category>:<action>` in kebab-case, for example `library:toggle-favourite`, `fs:read-file`, `snapshot:restore`, `gatekeeper:unlock`.

There are roughly **116 request/response channels** across about 23 categories: `app`, `app-update`, `changelog`, `collections`, `dexreader`, `download`, `fs`, `gatekeeper`, `history`, `library`, `log`, `mangadex`, `mihon`, `ms-settings`, `progress`, `reader`, `search-presets`, `security`, `settings`, `shell`, `snapshot`, `storage` and `theme`. A few older channels have no prefix (`get-theme`, `show-dialog`, `show-confirm-dialog`), and some use camelCase actions (`gatekeeper:getRequireForSettings`); follow the kebab-case convention for new channels. These counts and names will drift as features are added: treat this list as a snapshot, not a contract. `src/main/ipc/registry.ts` is the source of truth.

## Message Kinds

| Kind | Direction | Mechanism | Returns |
| --- | --- | --- | --- |
| **Request / response** | renderer → main | `ipcRenderer.invoke` + `wrapIpcHandler` | `IpcResponse<T>` |
| **Fire and forget** | renderer → main | `ipcRenderer.send` / `ipcMain.on` | nothing (e.g. `update-menu-state`) |
| **Push event** | main → renderer | `webContents.send`, listened to in the preload | an unsubscribe function (e.g. menu clicks like `import-library`) |

## The Pipeline

1. **Handler**: `src/main/ipc/handlers/<category>.handler.ts` implements the logic for one category and registers its channels, each wrapped in `wrapIpcHandler` (`src/main/ipc/wrap-handler.ts`). `wrapIpcHandler` standardises error handling and response shaping, and is the only place `ipcMain.handle` is called for application channels. Handlers validate their arguments (typed `unknown`, then narrowed)
2. **Registry**: `src/main/ipc/registry.ts` imports each handler file's `registerXHandlers` function and calls it from a single entry point at app startup
3. **Preload**: `src/preload/index.ts` exposes the matching method on `window.api` / `globalThis.<area>` via `contextBridge.exposeInMainWorld`; `src/preload/window.types.ts` declares its signature for the renderer. The two files must be kept in sync
4. **Renderer**: components and stores call the bridge and get back a typed `IpcResponse<T>`

The preload holds no logic. It forwards arguments and returns what main returns.

## Adding a New Channel

1. Add the handler function to an existing `src/main/ipc/handlers/<category>.handler.ts`, or create a new one if it's a new category
2. Wrap it with `wrapIpcHandler` and register the channel string (`<category>:<action>`)
3. Register the handler file's registration function in `src/main/ipc/registry.ts` (if it's a new file)
4. Expose the method in `src/preload/index.ts`, and add its type to `src/preload/window.types.ts`
5. Call it from the renderer through the bridge, never via raw `ipcRenderer`

Every handler should have a colocated `<category>.handler.test.ts`: this layer is part of the gated `src/main` coverage tier (see [[Contributing]]).

## Response Shape

Every request/response channel resolves to an `IpcResponse<T>`: it never rejects and never throws into the renderer.

```typescript
interface IpcResponse<T = unknown> {
  success: boolean
  data?: T
  error?: ISerializeError
}
```

`IpcResponse` and its `ISerializeError` are defined in `src/shared/contracts/ipc/ipc-response.contract.ts` so main can use them without importing from the preload; `src/preload/ipc.types.ts` re-exports them for the renderer. Check `success` before using `data`. Outside development builds, internal exception details and stack traces are not sent to the renderer, and absolute file paths are scrubbed from error messages. Errors that need to be recognised on the other side extend `IpcError` and carry a `code` (the Mihon import's `MIHON_BACKUP_*` errors are an example).

## The Changelog Window's Preload

The What's New window is a separate, sandboxed window with its **own** preload (`src/preload/changelog.ts`) exposing a single `changelog` object with five methods and no raw `ipcRenderer`, so that page can reach only those channels. The window can't open itself; the main window does that through `appUpdate.openChangelog`. See [[Changelog Window]] and [[Architecture Overview]].
