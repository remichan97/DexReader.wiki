# Release Process

> **Audience**: this page is for maintainers cutting releases. Contributors don't need to follow it.

DexReader follows [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`) with an automated, tag-triggered release pipeline in GitHub Actions. Recent releases (newest first): `v1.17.0`, `v1.16.1`, `v1.16.0`, `v1.15.0`, `v1.14.0`, `v1.13.1`. The full list, with notes, is in `CHANGELOG.md` and in the app under **Help → What's New** (see [[Changelog Window]]).

## Version Numbering

- **MAJOR** (`1.0.0` → `2.0.0`): breaking changes: data or behaviour that a normal update can't carry over, such as a format users would have to reinstall or re-import to migrate. A visual redesign, or a settings-format bump that migrates itself on first launch, is *not* a major change
- **MINOR** (`1.0.0` → `1.1.0`): new features, backward compatible
- **PATCH** (`1.0.0` → `1.0.1`): bug fixes, backward compatible

## Normal Release Workflow

1. **Bump the version** in `package.json` (and the lockfile):

   ```bash
   npm version patch   # or minor / major
   ```

2. **Update `CHANGELOG.md`**: add a new `## [X.Y.Z] - YYYY-MM-DD` section at the top ([Keep a Changelog](https://keepachangelog.com/) format, version **without** a `v` prefix). **The app reads this file as well as the release workflow**, so follow the [Changelog Format](#changelog-format) below. The release workflow extracts the notes by matching `## [X.Y.Z]` and taking everything up to the next `## [` heading, so the version in the heading must exactly match the git tag (minus `v`) or extraction fails.
3. **Commit**: the release commit's first line must be exactly `chore: vX.Y.Z release` (GitHub adds the ` (#NN)` suffix when a PR is squash-merged, and the pipeline ignores it). Merge it to `main` through a pull request.
4. **The tag is created for you.** On `main`, the `create-release-tag` job in `.github/workflows/ci.yaml` runs after CI passes. If the commit message matches `chore: v<package.json version> release`, it creates and pushes the `vX.Y.Z` tag. (You can still tag by hand with `git tag vX.Y.Z && git push origin vX.Y.Z`, which is also how a pre-release tag is made.)
5. **Pushing the tag triggers `.github/workflows/release.yaml`**, which:
   - Creates a GitHub Release with the changelog extracted from `CHANGELOG.md`
   - Builds installers for Windows, macOS (x64 + arm64) and Linux
   - Uploads the installers (`dexreader-X.Y.Z-setup.exe`, `dexreader-X.Y.Z-{x64,arm64}.dmg`, and the Linux AppImage and `.deb`)
   - Generates the `electron-updater` metadata (`latest.yml`, `latest-mac.yml`, `latest-linux.yml`)
6. **Verify**: check the Actions run, confirm all three platforms built, confirm the release has all installers, and test-install on at least one platform.

CI (`ci.yaml`) and PR checks (`pr-checks.yaml`) run lint, typecheck, the unit tests and the build on **Node 24**, the same as the release workflow. PR checks also validate the PR title and commit messages and comment the test result and coverage on the pull request. See [[Getting Started]] and [[Contributing]] for the local equivalents.

## Changelog Format

`CHANGELOG.md` has two readers: the release workflow, and the app, which bundles the file at build time and parses it for **Help → What's New** and the post-update banner. The parser is forgiving, but anything outside the format is skipped or shown as written.

- **Release heading:** `## [1.2.3] - 2026-04-03`: no `v` prefix, date as `YYYY-MM-DD`
- **Section headings:** `### Added`, `### Changed`, `### Deprecated`, `### Removed`, `### Fixed`, `### Security`, plus this project's `### Dependencies` and `### Build`. Those are the only headings the window translates; any other is shown verbatim, in English
- **Items:** `- ` bullets, with one level of nested bullets (two-space indent). A bullet with no `###` heading above it is treated as *Changed*
- **Inline text:** `**bold**`, `` `code` ``, bare `http(s)` URLs and `[text](url)` links to `http`, `https` or `mailto`. Nothing else is interpreted
- **No `## [Unreleased]` heading** in the shipped file: it would show up as a release called "Unreleased"
- Write the notes in **British English**; only the window's own labels are translated

The full rules live in `docs/RELEASE_PROCESS.md` in the repository, and the parser's test reads the real file, so a malformed entry fails CI.

## Hotfix Workflow

For a critical bug found post-release, DexReader uses **yank + hotfix** rather than deleting the bad release (GitHub tags are immutable by default anyway, and deleting erodes user trust and auto-update continuity):

1. Mark the bad release as a pre-release on GitHub and add a warning pointing to the fix
2. Branch: `git checkout -b hotfix/vX.Y.Z` from `main`
3. Fix the issue and commit (`fix: ...`)
4. Bump the patch version and update `CHANGELOG.md`. **Add ` [YANKED]` after the bad release's date** (`## [1.0.0] - 2026-04-02 [YANKED]`)
5. Merge back to `main` (`--no-ff`), push, and let the pipeline tag it (or tag manually)

The `[YANKED]` marker is what the in-app window reads: that release is shown greyed out as **Not Published**, its changes are credited to the next published release ("Includes changes from v1.0.0"), and it gets no GitHub link, since the release page is gone.

Existing users get the fix automatically via `electron-updater`; new downloads see the hotfixed version as "Latest Release" with the bad one demoted to pre-release.

## Pre-releases

Tag with a suffix to trigger a build without it being the "Latest Release":

```bash
git tag vX.Y.Z-beta.1
git push origin vX.Y.Z-beta.1
```

Then manually mark it as a pre-release on GitHub. Progression: `-alpha.N` → `-beta.N` → `-rc.N` → stable. Check how `electron-updater` treats a GitHub pre-release before relying on one to reach testers.

## Testing Builds Without Releasing

- **Pull requests**: PR checks run lint, typecheck and the unit tests (with coverage), and CI runs the production build on every push to `main`. There is no manual multi-platform build workflow; the installers are only built by the release workflow, so test an installer locally first
- **Local**: `npm run build:win` / `build:mac` / `build:linux` on the matching OS. Output in `dist/`. The build also compiles the changelog into the app and produces the second preload and page for the What's New window

## Troubleshooting

- **Changelog not extracted**: the version in `CHANGELOG.md` doesn't match the tag, or the heading format isn't exactly `## [X.Y.Z] - YYYY-MM-DD`
- **No tag was created after merging**: the commit's first line must be exactly `chore: vX.Y.Z release` and match `package.json`'s version. Otherwise push the tag by hand
- **One platform failed**: the build matrix uses `fail-fast: false`, so other platforms still complete. Rebuild the failed one manually or push a hotfix tag to retry all platforms
- **Permission errors in the workflow**: the release job needs `contents: write`, and the tagging job uses a personal access token (`PAT_TOKEN`) so the tag push can trigger the release workflow
