# Database

DexReader stores its library data in a local SQLite database, accessed via Node's built-in `node:sqlite` module (synchronous `DatabaseSync`) through Drizzle ORM 1.0 (`drizzle-orm/node-sqlite`). There is no native module to rebuild.

- **Connection**: `src/main/database/db-connection.ts` (WAL mode, foreign keys on)
- **Schemas**: `src/main/database/schemas/`
- **Repositories** (CRUD): `src/main/database/repositories/`: singletons, all synchronous
- **Mappers**: `src/main/database/mappers/`: Drizzle rows → shared contracts
- **Migrations**: `src/main/database/migrations/`: **auto-generated only**. Never hand-write a migration file; run `npx drizzle-kit generate <migration_name>` after changing a schema
- **Recovery**: `src/main/database/db-recovery.ts`
- **DB file**: `dexreader.db` in `~/.dexreader` (development uses `dexreader-dev.db` in the project root)

## Startup sequence

1. `databaseConnection.init()`. If the file can't be opened (typically corruption), the user is offered **Back up & reset**, which moves the database and its `-wal`/`-shm` files aside as `*.corrupt-<timestamp>` (nothing is deleted) and starts a fresh database. Declining quits the app
2. `runMigrations()`. If a migration fails, the user is shown diagnostics and a link to previous releases, and the app exits rather than retrying the same broken migration
3. A one-time backfill of `read_history` from `manga_progress`, which does nothing once `read_history` has rows

## Schema

| Table | Purpose |
| --- | --- |
| `manga` | Cached metadata *and* the library (`is_favourite`). Doubles as a cache of manga the user has looked at |
| `chapter` | Cached chapter metadata (cascades from `manga`) |
| `chapter_downloads` | Download state, path, size, quality and errors; one row per downloaded chapter, `chapter_id` unique |
| `manga_reader_overrides` | Per-manga reader settings (reading mode, double-page options) |
| `manga_progress` | Last chapter read and first/last read time per manga |
| `chapter_progress` | Page and completion per chapter |
| `read_history` | One row per chapter read per day, behind the History feed and calendar |
| `reading_statistics` | A single aggregate row, recalculated from `chapter_progress` |
| `collections` | User-created collections (unique name) |
| `collection_items` | Manga ↔ collection membership, with a position |
| `search_presets` | Saved Browse searches (name limited to 50 characters) |

`relationships.schema.ts` defines Drizzle's cross-table relations rather than a table of its own.

Things worth knowing:

- Progress tables are keyed by the MangaDex id alone, so progress can exist without a cached `manga` row
- Timestamps are stored as integer **seconds**. Importers from sources that use milliseconds must convert (the Mihon import once didn't; migration `20261028155803_fix_mihon_millisecond_timestamp` repaired the affected rows)
- Foreign keys cascade: deleting a `manga` row removes its chapters, downloads, reader overrides, read history and collection memberships. Cache cleanup deletes non-favourite, non-downloaded manga not accessed for 90 days, which also removes their calendar history

## Adding a Table

1. Define the schema in `src/main/database/schemas/` (and export it from `index.ts`)
2. Run `npx drizzle-kit generate <migration_name>` to produce the migration
3. Add a repository in `src/main/database/repositories/` for CRUD access
4. Add shared **commands** (write inputs) and **contracts** (read outputs) under `src/shared/`
5. Add an IPC handler (see [[IPC Conventions]])
6. Expose it via preload

**Data-fix migrations** (repairing rows, no schema change) are the one case where only the SQL is written by hand: generate the folder with `npx drizzle-kit generate --custom --name=<name>`, separate statements with `--> statement-breakpoint`, and keep the SQL idempotent. Migration files are unpacked from the asar in packaged builds. Foreign keys are switched off around the migrator so table rebuilds don't cascade-delete.

## Restore Points

`src/main/services/database-snapshot.service.ts` backs the **Restore Points** feature (Settings → Restore Points), exposed over the `snapshot` IPC channels. It uses SQLite's backup API to write `dexreader-<timestamp>_<manual|auto>.db` files into `~/.dexreader/snapshots`, keeps the newest N (default 5, configurable), and can create one automatically on startup once an interval has passed. Restoring replaces the live database and settings and restarts the app. This is distinct from the `.dexreader` **library backup**, which exports library data to a file you choose (see [[Import and Export]]).

## Testing

Repositories are colocated with `.test.ts` files and run against the **real schema**: `createTestDb()` opens an in-memory database and applies the production migrations. They are part of the gated coverage tier for `src/main` (see [[Contributing]]).
