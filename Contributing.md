# Contributing

## TypeScript Standards

- No `any` — use `unknown` and narrow instead
- No inline destructuring in function parameters — define an `interface` for params
- Explicit return types on all functions and methods
- `interface` for object shapes, `type` for aliases/unions/intersections
- Regular `enum`, not `const enum` — the build's `isolatedModules: true` (inherited from `@electron-toolkit/tsconfig`) transpiles each file independently, which is incompatible with `const enum`'s whole-program inlining
- Prefer `undefined` over `null`
- Prefer `globalThis` over `window`
- `async/await` over raw Promises
- Constants: `UPPER_SNAKE_CASE`; variables/functions: `camelCase`
- Avoid `!` non-null assertions and `as` casts unless unavoidable
- Assign access modifiers (`public`/`private`/`protected`) to all class members
- **British English** throughout UI text, code comments, and documentation (see [[Internationalization]])

## Formatting & Linting

- **Prettier** (`.prettierrc.yaml`): single quotes, no semicolons, 100-character line width, no trailing commas, LF line endings. Run `npm run format`.
- **ESLint** (flat config, `eslint.config.mjs`): `@electron-toolkit/eslint-config-ts` + React/hooks/refresh plugins, plus a `no-restricted-imports` rule enforcing the main/preload/renderer process boundary (see [[Architecture Overview]]). Run `npm run lint`.

## Testing

Unit tests are colocated with the code they cover (`foo.ts` + `foo.test.ts`), using Vitest across two projects (`vitest.config.ts` → `vitest/vitest.main.config.ts` and `vitest/vitest.renderer.config.ts`):

- **`main`** — Node environment, covers `src/main` + `src/preload` + `src/shared`
- **`renderer`** — happy-dom environment, covers `src/renderer`

Coverage is gated per area (statements/branches/functions/lines):

| Area | Thresholds |
| --- | --- |
| `src/main` | 70 / 70 / 65 / 70 |
| `src/preload` | 95 / 95 / 95 / 95 |
| `src/shared` | 90 / 90 / 90 / 90 |
| `src/renderer/src/stores` | 75 / 65 / 90 / 75 |

The renderer views/components tier is intentionally **ungated** — it's better suited to integration/E2E testing than unit tests.

Run `npm run test` (once) / `npm run test:watch` (watch mode) / `npm run test:coverage` (with thresholds enforced) / `npm run test:main` or `npm run test:renderer` (single project).

## Commit Convention

All commits must follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <description>
```

**Types**: `feat`, `fix`, `chore`, `refactor`, `docs`, `style`, `build`, `ci`, `perf`.

**Scopes**: `api`, `db`, `ipc`, `preload`, `filesystem`, `proxy`, `settings`, `downloads`, `backup`, `logging`, `menu`, `reader`, `browse`, `library`, `detail`, `history`, `collections`, `store`, `ui`, `router`, `i18n`, `build`, `ci`.

Pre-commit hooks (via Husky + commitlint + lint-staged) enforce the commit message format and run `typecheck` and `lint`. **Never skip hooks with `--no-verify`.**

A release commit is the one special case: its first line must be exactly `chore: vX.Y.Z release` for the pipeline to tag it (see [[Release Process]]).

### AI-authorship disclosure

Any commit where an AI coding assistant (e.g. Claude Code) authored or materially contributed to the change must include a trailer:

```
Co-Authored-By: Claude Code <noreply@anthropic.com>
```

as a footer, same as any other trailer. This is a transparency requirement for the project's history, independent of any single tool's default behaviour.

## Quality Gates Summary

Before committing/opening a PR, all three must pass (and do, again, in CI):

```bash
npm run typecheck
npm run lint
npm run test
```

See [[Getting Started]] for the script list and [[Release Process]] for what happens after a PR merges. CI runs all three on Node 24, and PR checks also comment the test result and coverage on the pull request.

## Further Reading in the Repository

- `docs/`: architecture write-ups (`docs/architecture/`), the API reference, component library and design system
- `.ai/`: living notes on current state, patterns and the technology stack
- `CLAUDE.md`: the contributor and AI-assistant guide to the codebase, mirrored by the pages of this wiki
