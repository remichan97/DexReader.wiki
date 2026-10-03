# State Management

The renderer uses Zustand 5 for client-side state, in `src/renderer/src/stores/`.

## Stores

| Store | Covers |
| --- | --- |
| `appStore` | App-level/global UI state |
| `collectionsStore` | User collections |
| `connectivityStore` | Online/offline + MangaDex reachability state |
| `historyStore` | Reading history |
| `libraryStore` | The user's manga library |
| `progressStore` | Reading progress tracking |
| `searchPresetsStore` | Saved search filter presets |
| `searchStore` | Browse/search UI state |
| `sidebarStore` | Sidebar/navigation UI state |
| `toastStore` | Toast notifications |

Shared store types live in `src/renderer/src/stores/types.ts`, with a barrel export in `src/renderer/src/stores/index.ts`.

## Persistence Model

Stores are **ephemeral** — they hold in-memory UI state and are rehydrated from the main process on load, not persisted directly by Zustand (no `persist` middleware). Durable state lives in one of two places, both reached via IPC:

- **Settings Manager** (`electron-store`, encrypted) → `AppData/settings.json` — for app settings/preferences
- **SQLite via IPC** — for library data, progress, history, collections, etc. (see [[Database]])

On app load, stores call `window.api.*` to pull their initial state from main, then update it in response to further IPC calls or user actions. This keeps the renderer free of any direct filesystem/database access, consistent with the [[Architecture Overview|three-process model]].

## Testing

All 10 stores have colocated `.test.ts` files, and `src/renderer/src/stores` is one of the coverage-gated areas in `vitest.config.ts` (see [[Contributing]]).
