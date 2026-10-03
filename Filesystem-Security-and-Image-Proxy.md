# Filesystem Security & Image Proxy

## Filesystem Security

All filesystem operations in the main process must go through `src/main/filesystem/secure-fs.ts` (exported as `secureFs`). **Direct `fs` calls are not permitted.**

Paths are validated against two allowed roots before any read/write:

- the app's AppData directory
- the user's Downloads directory

Validation happens in `src/main/filesystem/path-validator.ts`, which checks every path against those roots to prevent directory traversal attacks (`../../etc/passwd`-style escapes). Any filesystem operation initiated from the renderer goes through the `fs` IPC category, which itself calls into `secureFs` — never raw Node `fs`.

## Image Proxy

MangaDex blocks hotlinking, so the renderer never uses plain HTTPS image URLs. Instead, two custom protocols registered in the main process (`src/main/api/proxy/`) handle all image loading:

| Protocol | File | Purpose |
| --- | --- | --- |
| `mangadex://` | `image.proxy.ts` | Online images, LRU-cached, streamed from the MangaDex CDN |
| `local-manga://` | `local-image.proxy.ts` | Downloaded chapter pages, served from the local filesystem (via `secureFs`) |

Both protocols are registered as custom Electron protocol handlers at app startup, and the renderer references images by these custom URLs rather than `https://...` or raw file paths.

## Why This Matters

These two subsystems are the project's two hard security boundaries:

- `secureFs` + `path-validator.ts` stop a compromised or buggy renderer/handler from reading or writing outside the app's sandboxed directories.
- The image proxy protocols stop the renderer from making direct, hotlink-blocked, or path-traversal-prone network/filesystem requests for images.

Any change that touches file I/O or image loading should go through these layers rather than adding a parallel path.
