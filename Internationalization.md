# Internationalization

DexReader ships with three locales, using `i18next` / `react-i18next`:

- `en-GB` — British English (default)
- `en-US` — American English
- `vi-VN` — Vietnamese

Translation files live in `src/locales/`, one directory per locale, loaded via `i18next-fs-backend`. Each locale is split into namespace JSON files covering a feature area: `browse`, `common`, `creator`, `dialogs`, `downloads`, `errors`, `gatekeeper`, `history`, `library`, `mangaDetail`, `menu`, `reader`, `settings`, `shortcuts`. `src/locales/README.md` and `src/locales/index.ts` document and wire up locale loading respectively.

## Source Code Language

Separately from the shipped UI locales: **British English is required throughout UI text, code comments, and documentation** — regardless of which locale namespace file is being edited or which language the end-user UI string will render in. This applies to:

- Code comments
- Commit messages and PR descriptions
- Documentation (including this wiki)
- The `en-GB` namespace files themselves (naturally)

When adding a new string, add it to all three locale namespace files (or at minimum `en-GB`, with `en-US`/`vi-VN` as follow-up translations) rather than hardcoding English text in a component.
