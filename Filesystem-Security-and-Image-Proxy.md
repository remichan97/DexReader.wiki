# Filesystem Security & Image Proxy

## Filesystem Security

All filesystem operations in the main process must go through `src/main/filesystem/secure-fs.ts` (exported as `secureFs`). **Direct `fs` calls are not permitted.**

Every path is validated against a short list of **allowed roots** before any read or write:

| Root | Location |
| --- | --- |
| App data | `~/.dexreader`: the database, caches and everything below it |
| Downloads | `~/.dexreader/downloads` by default. **User-configurable** in Settings |
| Cover cache | `~/.dexreader/cache/covers` |
| Snapshots | `~/.dexreader/snapshots` (Restore Points) |
| Logs | `<userData>/logs`: Electron's per-user data folder, not under `~/.dexreader` |

`settings.json` is the exception: it lives in Electron's `userData` folder and is read and written by the Settings Manager rather than through `secureFs`.

Validation happens in `src/main/filesystem/path-validator.ts`:

1. The path is normalised, so `..` segments are resolved before judging it
2. Symlinks are resolved, and **any path that is, or sits under, a symlink or junction is refused**. A symlink is never followed, even if it points inside a root
3. The path must equal an allowed root or start with that root plus a path separator. Matching on the separator stops a sibling like `~/.dexreader-evil` slipping through on a shared prefix

Any filesystem operation initiated from the renderer goes through the `fs` IPC category, which itself calls `secureFs`. Errors reach the renderer with absolute paths scrubbed.

**The downloads folder is user-chosen**, so it's validated when picked (it must exist, be a directory, and not be on a short system-directory blocklist), validated again on save, and re-validated at startup, falling back to the default if it has disappeared. Because the chosen folder becomes an allowed root, picking a very broad folder (a whole drive) widens what the sandbox permits, and a symlinked downloads folder is refused outright.

**Intended exception:** reading or writing a **backup file** (`.dexreader`, `.tachibk`) at a path the user picked in a native open/save dialog, since that location is outside the allowed roots by definition. Nothing enforces the `secureFs` rule automatically (ESLint only restricts imports between processes), so reviewers should watch for new direct `node:fs` use.

See also `docs/architecture/filesystem-security.md` in the repository for the full write-up.

## Image Proxy

MangaDex blocks hotlinking, so the renderer never uses plain HTTPS image URLs. Instead, two custom protocols registered in the main process (`src/main/api/proxy/`) handle all image loading:

| Protocol | File | Purpose |
| --- | --- | --- |
| `mangadex://` | `image.proxy.ts` | Online images, LRU-cached, streamed from the MangaDex CDN |
| `local-manga://` | `local-image.proxy.ts` | Downloaded chapter pages, served from the local filesystem (via `secureFs`) |

Both protocols are registered as custom Electron protocol handlers at app startup, and the renderer references images by these custom URLs rather than `https://...` or raw file paths.

Additional rules the proxy enforces:

- **Domain allowlist:** `mangadex://` will only fetch from MangaDex-owned hosts (cover uploads, and the at-home CDN nodes returned for the current chapter)
- **MangaDex@Home reporting:** as MangaDex's API terms require, fetch outcomes are reported back for **chapter images** fetched through an at-home node. Cover images don't trigger reports, and reporting never holds up page loads
- Covers are also cached on disk (size-limited, adjustable under Settings → Performance → Cache Management)
- The Content Security Policy no longer carries a blanket image-domain allowance, since all images route through these protocols

## Why This Matters

These two subsystems are the project's two hard security boundaries:

- `secureFs` and `path-validator.ts` stop a compromised or buggy renderer/handler from reading or writing outside the app's sandboxed directories
- The image proxy protocols stop the renderer from making direct, hotlink-blocked, or path-traversal-prone network/filesystem requests for images

Any change that touches file I/O or image loading should go through these layers rather than adding a parallel path.
