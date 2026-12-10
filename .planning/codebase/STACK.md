---
last_mapped_commit: 592e61d69082ddb6584b9e0886188de91312fe5e
last_mapped_at: 2026-11-28
---
# Technology Stack

**Analysis Date:** 2026-11-28

## Languages

**Primary:**
- TypeScript 4.7.4 (devDependency) - all plugin source: `main.ts`, `core/**/*.ts`
- Strict-ish compiler settings in `tsconfig.json`: `noImplicitAny: true`, `strictNullChecks: true`, `isolatedModules: true`, `importHelpers: true`; `tests/**` and `vitest.config.ts` are excluded from `tsc`

**Secondary:**
- JavaScript (ES modules / CJS) - build and test scripts: `esbuild.config.mjs`, `version-bump.mjs`, `tests/noteAppearance.test.mjs`, `tests/visualUi.test.mjs`, `tests/playwright/visual.spec.mjs`, `playwright.config.mjs`
- CSS - `styles.css` (handwritten plugin styles, shipped in releases)
- JSON - `manifest.json`, `versions.json`, `package.json`, `tsconfig.json`

## Runtime

**Environment:**
- Obsidian desktop application (Electron-based). The plugin runs inside Obsidian's renderer; there is no standalone Node process.
- Minimum Obsidian version: `1.5.0` (`minAppVersion` in `manifest.json`, mirrored in `README.md`)
- `isDesktopOnly: true` in `manifest.json` - mobile is not supported
- Build target for the bundle: `es2018`, CommonJS output (`esbuild.config.mjs`)
- Node.js 20 is the version used by CI (`.github/workflows/release.yml`); no `engines` field is declared in `package.json`

**Package Manager:**
- npm (`package-lock.json`, `lockfileVersion: 3`)
- Lockfile: present, but its root `version` is `1.0.7` while `package.json` and `manifest.json` say `1.0.8` (lockfile drift; run `npm install` to refresh it when a version bump is next made)
- `.npmrc` sets `tag-version-prefix=""` so `npm version` tags without a `v` prefix

## Frameworks

**Core:**
- Obsidian Plugin API (`obsidian` package, provided at runtime by Obsidian; `"obsidian": "latest"` in `devDependencies`, resolved to `1.13.1` in `package-lock.json`) - plugin lifecycle, commands, menus, metadata cache, file manager. Imported in `main.ts` and `core/**`.
- Electron (`electron` `^34.2.0` in `devDependencies`, lockfile `34.2.0`) - used only for types and for `shell` (`core/services/ImageOpenService.ts`) and the `BrowserWindow` type. Not bundled; `electron` is listed in the esbuild `external` array.
- `@electron/remote` `^2.1.2` - `BrowserWindow` for popout sticky-note windows (`core/views/StickyNoteLeaf.ts`). External in the bundle.

**Testing:**
- Vitest `^2.1.9` (lockfile `2.1.9`) - e2e-style tests under `tests/e2e/**/*.test.ts`; config in `vitest.config.ts`; environment `happy-dom`; `obsidian` is aliased to `tests/helpers/obsidianMock.ts`
- happy-dom `^15.11.7` (lockfile `15.11.7`) - DOM environment for Vitest
- `@playwright/test` `^1.61.1` (lockfile `1.61.1`) - visual tests in `tests/playwright/visual.spec.mjs`; config `playwright.config.mjs`; project `chromium` (Desktop Chrome); serves the repo with `serve` on `127.0.0.1:4173`
- `serve` `^14.2.6` - static file server used by the Playwright `webServer` command (`npx serve . -p 4173`)
- Plain Node scripts: `tests/noteAppearance.test.mjs`, `tests/visualUi.test.mjs` (run by `npm run test:unit`)

**Build/Dev:**
- esbuild `0.17.3` (pinned exact) - bundles `main.ts` into `main.js` (`esbuild.config.mjs`). Dev mode: `context.watch()` with inline sourcemaps. Production mode: minified, no sourcemaps, `process.exit(0)` after rebuild.
- TypeScript `4.7.4` (pinned exact) - type checking only (`tsc -noEmit -skipLibCheck`); esbuild does the emit
- `tslib` `2.4.0` - runtime helpers for `importHelpers`
- `version-bump.mjs` - run through `npm version`; writes the new version into `manifest.json`, `package.json` and `versions.json`

**Lint and format (configuration present, tooling not installed):**
- `.eslintrc` - references `@typescript-eslint/parser` `5.29.0` (installed) and the `eslint:recommended` / `plugin:@typescript-eslint/*` presets, but neither `eslint` nor `@typescript-eslint/eslint-plugin` is in `devDependencies` and no npm script runs ESLint. Treat the linter as not wired up.
- `.prettierrc` - `printWidth 80`, `tabWidth 2`, `useTabs false`, `singleQuote`, `trailingComma none`, `arrowParens avoid`. Prettier is not in `devDependencies`.
- `.editorconfig` - `indent_style = tab`, `indent_size = 4`. This conflicts with `.prettierrc` (2 spaces). Source files such as `main.ts` use tab indentation; new TypeScript code should match the file it edits.
- `.markdownlint.json` - Markdown lint rules for the repo docs; no markdownlint package is in `devDependencies`.

## Key Dependencies

**Critical (runtime-relevant, all external to the bundle):**
- `obsidian` - the host API; every plugin feature depends on it. Pinned in the lockfile to `1.13.1` while `package.json` asks for `latest`, so a fresh `npm install` can move it.
- `electron` (types and `shell`) and `@electron/remote` (`BrowserWindow`) - popout window creation, always-on-top, opacity and bounds. Obsidian supplies both at runtime.
- `builtinModules` from `node:module` - listed as externals in `esbuild.config.mjs`; the plugin does not import Node built-ins directly from `core/`.

**Build and test infrastructure:**
- `esbuild` `0.17.3` - the only bundler; the release artifact `main.js` comes from it.
- `typescript` `4.7.4` - the only type checker run in `npm run build`.
- `vitest` `^2.1.9`, `happy-dom` `^15.11.7`, `@playwright/test` `^1.61.1` - the three test layers.
- `@types/node` `^20.17.0`, `@types/sortablejs` `^1.13.0` - type declarations. `sortablejs` itself is not a dependency; only its types are installed.
- `@typescript-eslint/parser` `5.29.0` - parser only (see lint note above).

**No runtime `dependencies`:** `package.json` has no `dependencies` section. Everything the shipped `main.js` needs is bundled from `core/` and `main.ts`, or is provided by Obsidian.

## Configuration

**Environment variables:**
- None read by the source. `grep` of `core/` and `main.ts` finds no `process.env` access. No `.env` file is present in the repository root.

**Plugin settings (runtime configuration):**
- Stored through Obsidian's plugin data API: `loadData()` / `saveData()` in `core/services/SettingService.ts`. Obsidian writes them to `data.json` in the plugin folder (`.obsidian/plugins/simple-sticky-notes/`). `data.json` is git-ignored.
- Defaults are defined in `core/interfaces/PluginSettingsInterface.ts` and `core/constants/defaultColorSettings.ts` / `core/constants/defaultTextColorSettings.ts`.
- Opacity is clamped to `0.3`–`1` in `SettingService.clampOpacity`.

**Build:**
- `esbuild.config.mjs` - entry `main.ts`, output `main.js`, format `cjs`, external list includes `obsidian`, `electron`, `@electron/remote`, the `@codemirror/*` and `@lezer/*` packages, and all Node built-ins. Banner comment is prepended to the bundle.
- `tsconfig.json` - `module: Node16`, `moduleResolution: node16`, `target: ES6`, `allowJs: true`, `paths: { "*": ["./*"] }` so imports resolve from the repo root (for example `core/services/LogginService`).
- `vitest.config.ts` - path aliases `core` and `obsidian`, happy-dom environment, 15 s test timeout.
- `playwright.config.mjs` - base URL `http://127.0.0.1:4173`, trace on first retry.
- `.gitignore` excludes `node_modules`, `main.js`, `*.map`, `data.json`, `test-results`, `playwright-report`, `graphify-out/`, `.graphify/`. `main.js` is therefore built locally and attached to releases, not committed.

**Versioning:**
- `package.json` `version` `1.0.8`, `manifest.json` `version` `1.0.8`, `versions.json` maps `1.0.8` to `minAppVersion` `1.5.0`.
- `package-lock.json` root `version` `1.0.7` (stale).

**Commands:**
- `npm run dev` - watch build (`node esbuild.config.mjs`)
- `npm run build` - `tsc -noEmit -skipLibCheck && node esbuild.config.mjs production`
- `npm test` - `test:unit` then `test:e2e` then `test:visual`
- `npm run test:unit` - `node tests/noteAppearance.test.mjs && node tests/visualUi.test.mjs`
- `npm run test:e2e` - `vitest run`
- `npm run test:visual` - `playwright test`
- `npm run test:all` - `build` then `test`
- `npm version <x.y.z>` - runs `version-bump.mjs`, then `git add manifest.json versions.json`

## Platform Requirements

**Development:**
- Node.js 20 (matches CI; no `engines` constraint declared)
- npm with the committed `package-lock.json` (`npm ci`)
- Chromium for Playwright (`npx playwright install` is required before `test:visual`; not automated by any script)
- A desktop Obsidian 1.5.0+ install to exercise the plugin for real; the Vitest suite uses a mock of the `obsidian` module

**Production:**
- Distribution: Obsidian Community Plugins (README describes the listing as pending approval) and manual install from GitHub Releases (`main.js`, `manifest.json`, `styles.css`)
- Target: Obsidian desktop on Windows, macOS and Linux (Electron renderer); `isDesktopOnly: true`
- Plugin folder: `<vault>/.obsidian/plugins/simple-sticky-notes/`

---

*Stack analysis: 2026-11-28*
