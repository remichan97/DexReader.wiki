# State Management

The renderer uses Zustand 5 for client-side state, in `src/renderer/src/stores/`.

## Stores

| Store | Covers |
| --- | --- |
| `appStore` | Effective theme, system theme, theme mode, accent colour, fullscreen |
| `sidebarStore` | Sidebar display mode (`full`, `compact`, `auto-hide`) |
| `toastStore` | Active toasts and their auto-dismiss timers |
| `connectivityStore` | Online, offline-by-choice or no-internet status (30-second polling); pushes `isOffline` to the menu |
| `libraryStore` | The user's favourite manga |
| `collectionsStore` | Collections and membership changes |
| `searchPresetsStore` | Saved Browse search presets |
| `searchStore` | Browse query, filters, results and pagination |
| `progressStore` | Reading progress, statistics and the incognito flag |
| `historyStore` | Reading history calendar and event feed (imported directly by `HistoryView`) |

Shared store types live in `src/renderer/src/stores/types.ts`, with a barrel export in `src/renderer/src/stores/index.ts`.

## Persistence Model

Stores are **ephemeral**: they hold in-memory UI state and are rehydrated from the main process on load, not persisted directly by Zustand (no `persist` middleware). Durable state lives in one of two places, both reached via IPC:

- **Settings Manager** (`electron-store`) → `settings.json` (plain JSON in Electron's `userData` folder): for app settings and preferences
- **SQLite via IPC**: for library data, progress, history, collections and presets (see [[Database]])

On app load, stores call the preload bridge to pull their initial state from main, then update it in response to further IPC calls or user actions. This keeps the renderer free of any direct filesystem or database access, consistent with the [[Architecture Overview|three-process model]].

### `localStorage` outside the stores

A few **small per-device view preferences** are kept in the renderer's `localStorage` directly, not in a store: for example the Library's "include downloaded titles" toggle and the per-manga chapter sort order (newest or oldest first, remembered per manga). They aren't part of your backups or Restore Points. Anything that must be shared with the main process or survive a reset belongs in settings or SQLite instead.

## Conventions

- **Select narrowly.** Subscribe to the slice you need so unrelated changes don't re-render the component
- **IPC-backed stores follow one shape**: a `loading` flag, an `error`, and async actions that call the bridge, check `result.success`, set the state, and log failures with `rendererLog`. After a write, the action usually reloads from the database rather than patching local state, so the database stays the source of truth
- **Timers and in-flight data live outside the state** (module-level maps), so they never trigger re-renders
- **Maps and Sets are replaced, not mutated**

## App-level owners

Some flows must work from every view, so a single component owns them instead of each view. `BackupHost` is mounted once in `App.tsx` and owns the import/export hooks and dialogs (with a module-level lock so only one backup operation runs at a time), which is why **Library → Import/Export** works even in the Reader.

## Testing

All 10 stores have colocated `.test.ts` files, and `src/renderer/src/stores` is one of the coverage-gated areas in `vitest.config.ts` (see [[Contributing]]).
