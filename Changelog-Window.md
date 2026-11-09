# What's New (Changelog Window)

DexReader has a built-in release notes window, so you can see what changed in every version without leaving the app, and without an internet connection.

## Opening it

- **Help → What's New…** in the menu bar
- **View Release Notes** on the banner that appears after DexReader updates itself. This opens the same window instead of the GitHub release page

If the window is already open, choosing the item again brings it to the front rather than opening a second copy.

## What you'll see

A list of **every DexReader release** on the left, with the notes for the selected one beside it.

- It **opens on the version you're running**, which carries an **Installed** badge
- Notes are grouped under headings: **Added**, **Changed**, **Deprecated**, **Removed**, **Fixed**, **Security**, **Dependencies** and **Build**
- **View on GitHub** opens that release's page in your browser
- The window follows your **display language** and your **theme** (light or dark)
- The **release notes themselves are in English**. Only the window's labels are translated

### Releases that were never published

Occasionally a release is withdrawn or never reaches users, for example when a bug is found straight after tagging and a fix ships under the next version. These show up **greyed out with a "Not Published" badge** and no GitHub link, since there's no release page to link to.

Their changes aren't lost: they are credited to the **next release that did ship**. That release shows an **"Includes changes from…"** notice, and the withdrawn entry says it was *not published on its own* and points to the release that carried its changes.

### Works offline

The notes come from the `CHANGELOG.md` that is **bundled into the app at build time**, not fetched from GitHub. That means the window works offline, always matches the version you have installed, and only knows about releases up to the version you're running (newer releases appear after you update).

If the notes can't be read for some reason, the window shows *"Couldn't load the release notes"*. Close it and try again.

## For maintainers: the changelog format

Because the app parses `CHANGELOG.md` itself, the file has two readers, the release workflow and this window, and needs to stay in format. The full rules are in the repository's [`docs/RELEASE_PROCESS.md`](https://github.com/remichan97/DexReader/blob/main/docs/RELEASE_PROCESS.md#changelog-format); the essentials:

- **Release heading:** `## [1.2.3] - 2026-04-03`. No `v` prefix, date as `YYYY-MM-DD`
- **Section headings:** use `### Added`, `### Changed`, `### Deprecated`, `### Removed`, `### Fixed`, `### Security`, `### Dependencies` or `### Build`. Anything else is shown verbatim, in English
- **Items:** bullets starting with `- `, with one level of nesting. Supported inline text is `**bold**`, `` `code` `` and `http(s)` / `mailto` links
- **No `## [Unreleased]` heading** in the file that ships; it would appear in the window as a release called "Unreleased"
- **Yanking:** add ` [YANKED]` after the date (`## [1.11.0] - 2026-06-24 [YANKED]`) to mark a release as not published. See [[Release Process]]
- Write notes in **British English**

## Related

- [[Release Process]]: how releases are cut and how a yank + hotfix works
- [[Internationalization]]: how the window's labels are translated
- [[Architecture Overview]]: how the window is built as a second, smaller Electron window
