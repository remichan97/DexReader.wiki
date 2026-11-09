# Internationalization

DexReader ships with three locales, using `i18next` / `react-i18next`:

- `en-GB`: British English (default and fallback)
- `en-US`: American English
- `vi-VN`: Vietnamese

Translation files live in `src/locales/`, one directory per locale. They are plain JSON, **imported and bundled** (each locale's `index.ts` exports its namespaces), and registered as i18next `resources` in `src/renderer/src/i18n/config.ts` for the renderer and `src/main/i18n/i18n.config.ts` for the main process (menus and native dialogs). The old file-system backend isn't used any more.

Each locale is split into namespace JSON files covering a feature area: `browse`, `changelog`, `common`, `creator`, `dialogs`, `downloads`, `errors`, `gatekeeper`, `history`, `library`, `mangaDetail`, `menu`, `reader`, `settings` and `shortcuts`. `src/locales/README.md` documents the layout and conventions.

## Display language vs content language

DexReader has two separate language settings (**Settings → Language**):

- **Display language:** the language of the interface. Changing it needs a restart
- **Content languages:** up to five preferred languages for manga chapters, in priority order (at least one is required unless "sync content language" is on). Languages are shown with bundled flags (`LanguageFlag` / `LanguageBadge`) rather than emoji, which don't render on Windows

## What is *not* translated

**Release notes.** The What's New window ([[Changelog Window]]) translates only its own labels (the `changelog` namespace). The notes come from `CHANGELOG.md` and are always in English (British English, per the project rule below).

## Source Code Language

Separately from the shipped UI locales: **British English is required throughout UI text, code comments, and documentation**, regardless of which locale namespace file is being edited or which language the end-user UI string will render in. This applies to:

- Code comments
- Commit messages and PR descriptions
- Documentation (including this wiki)
- The `en-GB` namespace files themselves (naturally)

When adding a new string, add it to all three locale namespace files (or at minimum `en-GB`, with `en-US`/`vi-VN` as follow-up translations) rather than hardcoding English text in a component. Keys must exist in every locale. The same set of keys is kept in `en-GB`, `en-US` and `vi-VN`.
