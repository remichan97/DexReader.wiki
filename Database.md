# Database

DexReader stores its library data in a local SQLite database, accessed via Node's built-in `node:sqlite` module through Drizzle ORM (`^1.0.0-beta.22`).

- **Connection**: `src/main/database/connection.ts`
- **Schemas**: `src/main/database/schemas/`
- **Repositories** (CRUD): `src/main/database/repositories/`
- **Migrations**: `src/main/database/migrations/` — **auto-generated only**. Never hand-write a migration file; run `npx drizzle-kit generate <migration_name>` after changing a schema.
- **DB file**: `AppData/dexreader.db`

## Schema

Current tables, defined in `src/main/database/schemas/`:

| Table | Purpose (inferred from name) |
| --- | --- |
| `manga` | Library entries for tracked manga |
| `chapter` | Chapter metadata per manga |
| `chapter-downloads` | Download state/location for offline chapters |
| `chapter-progress` | Per-chapter reading progress |
| `manga-progress` | Per-manga aggregate reading progress |
| `manga-reader-overrides` | Per-manga reader setting overrides (e.g. reading mode) |
| `collections` | User-defined collections |
| `collection-items` | Manga ↔ collection membership |
| `read-history` | Reading history log |
| `reading-statistics` | Aggregated reading stats |
| `search-presets` | Saved/reusable search filter presets |

There's also a `relationships.schema.ts`, which defines Drizzle's cross-table relations rather than a table of its own.

## Adding a Table

1. Define the schema in `src/main/database/schemas/`.
2. Run `npx drizzle-kit generate <migration_name>` to produce the migration.
3. Add a repository in `src/main/database/repositories/` for CRUD access.
4. Add an IPC handler (see [[IPC Conventions]]).
5. Expose it via preload.

## Database Snapshot & Restore

`src/main/services/database-snapshot.service.ts` backs a point-in-time backup/restore feature for the SQLite database, exposed over the `snapshot` / `database-snapshots` IPC channels. This is distinct from the native `.dexreader` full-app backup format — snapshots cover just the database, taken/restored from within the app.

## Testing

Repositories are colocated with `.test.ts` files and are part of the gated coverage tier for `src/main` (see [[Contributing]]).
