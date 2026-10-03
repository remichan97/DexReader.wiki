# Release Process

> **Audience**: this page is for maintainers cutting releases. Contributors don't need to follow it.

DexReader follows [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`) with an automated, tag-triggered release pipeline in GitHub Actions. Releases so far (newest first): `v1.15.0`, `v1.14.0`, `v1.13.1`, `v1.13.0`, `v1.12.1`.

## Version Numbering

- **MAJOR** (`1.0.0` → `2.0.0`) — breaking changes, major UI overhaul
- **MINOR** (`1.0.0` → `1.1.0`) — new features, backward compatible
- **PATCH** (`1.0.0` → `1.0.1`) — bug fixes, backward compatible

## Normal Release Workflow

1. **Bump the version** in `package.json`:

   ```bash
   npm version patch   # or minor / major
   ```

2. **Update `CHANGELOG.md`** — add a new `## [X.Y.Z] - YYYY-MM-DD` section at the top ([Keep a Changelog](https://keepachangelog.com/) format, version **without** a `v` prefix). The release workflow extracts the changelog by matching `## [X.Y.Z]` and taking everything up to the next `## [` heading — the version in the heading must exactly match the git tag (minus `v`), or extraction fails.
3. **Commit and tag**:

   ```bash
   git add package.json CHANGELOG.md
   git commit -m "chore: release vX.Y.Z"
   git push origin main
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

4. **Pushing the tag triggers `.github/workflows/release.yaml`**, which:
   - Creates a GitHub Release with the changelog extracted from `CHANGELOG.md`
   - Builds installers for Windows, macOS (x64 + arm64), and Linux
   - Uploads installers (`dexreader-X.Y.Z-setup.exe`, `dexreader-X.Y.Z-{x64,arm64}.dmg`, `dexreader-X.Y.Z-x64.AppImage`/`.snap`/`.deb`)
   - Generates `electron-updater` metadata (`latest.yml`, `latest-mac.yml`, `latest-linux.yml`)
5. **Verify**: check the Actions run, confirm all 3 platforms built, confirm the release has all installers, and test-install on at least one platform.

CI (`ci.yaml`) and PR checks (`pr-checks.yaml`) also run on Node 24, same as the release workflow — see [[Getting Started]] for the local equivalents of these checks.

## Hotfix Workflow

For a critical bug found post-release, DexReader uses **yank + hotfix** rather than deleting the bad release (GitHub tags are immutable by default anyway, and deleting erodes user trust and auto-update continuity):

1. Mark the bad release as a pre-release on GitHub and add a warning pointing to the fix.
2. Branch: `git checkout -b hotfix/vX.Y.Z` from `main`.
3. Fix the issue, commit (`fix: ...`).
4. Bump the patch version, update `CHANGELOG.md`.
5. Merge back to `main` (`--no-ff`), push, tag, and push the tag — same automated pipeline picks it up.

Existing users get the fix automatically via `electron-updater`; new downloads see the hotfixed version as "Latest Release" with the bad one demoted to pre-release.

## Pre-releases

Tag with a suffix to trigger a build without it being the "Latest Release":

```bash
git tag vX.Y.Z-beta.1
git push origin vX.Y.Z-beta.1
```

Then manually mark it as a pre-release on GitHub. Progression: `-alpha.N` → `-beta.N` → `-rc.N` → stable.

## Testing Builds Without Releasing

- **CI matrix build**: Actions → "Build" workflow → Run workflow → pick a branch. Builds all platforms, no tag/release created.
- **Local**: `npm run build:win` / `build:mac` / `build:linux` on the matching OS. Output in `dist/`.

## Troubleshooting

- **Changelog not extracted**: version in `CHANGELOG.md` doesn't match the tag, or the heading format isn't exactly `## [X.Y.Z] - YYYY-MM-DD`.
- **One platform failed**: the build matrix uses `fail-fast: false`, so other platforms still complete — rebuild the failed one manually or push a hotfix tag to retry all platforms.
- **Permission errors in the workflow**: the release job needs `contents: write`.
