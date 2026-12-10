---
last_mapped_commit: 592e61d69082ddb6584b9e0886188de91312fe5e
last_mapped_at: 2026-11-28
---
# Codebase Structure

**Analysis Date:** 2026-11-28

## Directory Layout

```
simple-sticky-notes/
├── main.ts                 # Plugin entry (StickyNotesPlugin); esbuild entry point
├── core/                   # All plugin source below the entry point
│   ├── constants/          # Default palettes and frontmatter key names
│   ├── enums/              # PinOptions, SizeOptions, Colors
│   ├── interfaces/         # IPluginSettings, workspace state, colour types
│   ├── menus/              # Colour picker and header colour menu
│   ├── services/           # Settings, frontmatter, image open, logging
│   ├── utils/              # Pure helpers and DOM helpers
│   └── views/              # StickyNoteLeaf, selection toolbar, settings tab
├── styles.css              # Handwritten plugin stylesheet (shipped)
├── manifest.json           # Obsidian plugin manifest (shipped)
├── versions.json           # Obsidian version map (shipped)
├── assets/                 # README cover image
├── docs/rules/             # Long-form engineering principles
├── rules/                  # Cursor-style rule file (graphify.mdc)
├── tests/                  # Unit scripts, Vitest e2e, Playwright visual, fixtures
├── .github/                # Release workflow, FUNDING, Copilot instructions
├── esbuild.config.mjs      # Bundle config (main.ts -> main.js)
├── version-bump.mjs        # Version bump script used by `npm version`
├── playwright.config.mjs   # Visual test config
├── vitest.config.ts        # E2E test config (happy-dom, Obsidian mock)
├── tsconfig.json           # Type checking; `core/*` path alias
└── main.js                 # GENERATED bundle, git-ignored, not in the repo
```

Generated and local-only output not described above: `node_modules/`,
`graphify-out/`, `test-results/`, `playwright-report/`, `.planning/`.

## Directory Purposes

**`core/constants/`:**
- Purpose: default palettes and the frontmatter key names.
- Contains: `defaultColorSettings.ts` (`DEFAULT_COLORS`),
  `defaultTextColorSettings.ts` (`DEFAULT_TEXT_COLORS`, `DEFAULT_TEXT_COLOR`,
  `DEFAULT_NOTE_OPACITY`, `DEFAULT_LINK_COLOR`, `DEFAULT_LINK_COLOR_HOVER`,
  `TEXT_COLOR_PROPERTY`, `OPACITY_PROPERTY`).
- Key files: `core/constants/defaultColorSettings.ts`,
  `core/constants/defaultTextColorSettings.ts`

**`core/enums/`:**
- Purpose: small TypeScript enums for settings values.
- Contains: `colorEnum.ts` (`Colors`), `pinOptionEnum.ts` (`PinOptions`),
  `sizeOptionEnum.ts` (`SizeOptions`). A local `.prettierrc` is present here.
- Key files: `core/enums/pinOptionEnum.ts`, `core/enums/sizeOptionEnum.ts`

**`core/interfaces/`:**
- Purpose: type contracts only, no runtime code except the `DEFAULT_SETTINGS`
  object in `PluginSettingsInterface.ts`.
- Contains: `PluginSettingsInterface.ts` (`IPluginSettings`, `DEFAULT_SETTINGS`,
  `DEFAULT_WIDTH`, `DEFAULT_HEIGHT`), `WorkspaceStickyNoteInterface.ts`
  (`IStickyNoteState`, `IStickyNoteBounds`), `BackgroundColorInterface.ts`
  (`IBackgroundColor`).
- Key files: `core/interfaces/PluginSettingsInterface.ts`

**`core/services/`:**
- Purpose: state and side effects that are not tied to one window.
- Contains: `SettingService.ts`, `MarkdownService.ts`, `ImageOpenService.ts`,
  `LogginService.ts` (note the double `g` in the filename).
- Key files: `core/services/SettingService.ts`, `core/services/MarkdownService.ts`

**`core/utils/`:**
- Purpose: helpers. Most are pure; `stickyChrome.ts` and `domHelpers.ts` touch
  the DOM.
- Contains: `noteAppearance.ts`, `stickyChrome.ts`, `domHelpers.ts`,
  `restoreLogic.ts`, `newNoteDefaults.ts`, `selectionFormat.ts`, `colorUtils.ts`.
- Key files: `core/utils/noteAppearance.ts`, `core/utils/stickyChrome.ts`,
  `core/utils/restoreLogic.ts`

**`core/menus/`:**
- Purpose: custom popup UI for colours.
- Contains: `NoteColorPicker.ts` (the in-note picker and palette budget logic),
  `colorMenu.ts` (`ColorMenu`, extends Obsidian `Menu`).
- Key files: `core/menus/NoteColorPicker.ts`, `core/menus/colorMenu.ts`

**`core/views/`:**
- Purpose: the classes Obsidian or the user interacts with.
- Contains: `StickyNoteLeaf.ts` (1,026 lines), `SelectionToolbar.ts`,
  `StickyNotesSettingsTab.ts`, `FolderSuggestInput.ts`.
- Key files: `core/views/StickyNoteLeaf.ts`, `core/views/StickyNotesSettingsTab.ts`

**`tests/`:**
- Purpose: all automated checks. Not part of the bundle (`tsconfig.json`
  excludes `tests/**`).
- Contains: `noteAppearance.test.mjs` and `visualUi.test.mjs` (Node scripts run
  by `npm run test:unit`); `e2e/` (10 Vitest files); `playwright/visual.spec.mjs`;
  `helpers/` (`obsidianMock.ts`, `domFixture.ts`); `fixtures/` (two HTML files);
  `artifacts/` (committed screenshots from a visual fix);
  `README.md` (the test matrix).
- Key files: `tests/helpers/obsidianMock.ts`, `tests/e2e/restore.e2e.test.ts`,
  `tests/e2e/scenarios.e2e.test.ts`

**`docs/rules/`:**
- Purpose: long form of the engineering principles that `AGENTS.md` links to.
- Contains: `engineering-principles.md`.

**`rules/`:**
- Purpose: a Cursor-style rule file for the code graph tool.
- Contains: `graphify.mdc`.

**`.github/`:**
- Purpose: release automation and contributor metadata.
- Contains: `workflows/release.yml`, `FUNDING.yml`, `copilot-instructions.md`.

## Key File Locations

**Entry Points:**
- `main.ts`: plugin class, lifecycle, commands, restore.
- `esbuild.config.mjs`: bundles `main.ts` into `main.js` (CJS, ES2018).

**Configuration:**
- `manifest.json`: id `simple-sticky-notes`, `minAppVersion` 1.5.0,
  `isDesktopOnly` true.
- `package.json`: scripts (`build`, `dev`, `test:*`), dev dependencies
  (`obsidian`, `@electron/remote`, `electron`, `esbuild` 0.17.3, `typescript`
  4.7.4, `vitest`, `@playwright/test`).
- `tsconfig.json`: `paths` `"*": ["./*"]` so that `core/...` resolves from the
  root.
- `vitest.config.ts`: `core` and `obsidian` aliases; `setupFiles` loads the
  Obsidian mock.
- `playwright.config.mjs`: serves the repo on port 4173 for visual tests.
- `.eslintrc`, `.prettierrc`, `.editorconfig`, `.markdownlint.json`: style
  configuration.
- `.gitattributes`, `.npmrc`: repository settings.

**Core Logic:**
- `core/views/StickyNoteLeaf.ts`: window lifecycle, appearance, chrome, title.
- `core/services/SettingService.ts`: `data.json` persistence.
- `core/services/MarkdownService.ts`: frontmatter appearance keys.
- `core/utils/restoreLogic.ts`: popout adoption decisions.

**Styling:**
- `styles.css`: the one stylesheet, loaded by Obsidian from the plugin folder.
  Selectors are grouped by sticky chrome, header, colour picker, selection
  toolbar and settings.

**Testing:**
- `tests/e2e/*.e2e.test.ts`: Vitest, happy-dom, Obsidian mock.
- `tests/playwright/visual.spec.mjs`: Chromium computed-style checks.
- `tests/noteAppearance.test.mjs`, `tests/visualUi.test.mjs`: Node scripts.

## Naming Conventions

**Files:**
- TypeScript source is camelCase for services, utils, constants and menus
  (`restoreLogic.ts`, `noteAppearance.ts`, `colorMenu.ts`,
  `defaultColorSettings.ts`), and PascalCase for classes (`SettingService.ts`,
  `StickyNoteLeaf.ts`, `SelectionToolbar.ts`). Menu files are mixed:
  `NoteColorPicker.ts` is PascalCase, `colorMenu.ts` is camelCase; new menus
  should follow the PascalCase class-file pattern.
- Interface files use the `Interface` suffix: `PluginSettingsInterface.ts`,
  `BackgroundColorInterface.ts`. Enum files use the `Enum` suffix:
  `pinOptionEnum.ts`.
- Test files use the `*.e2e.test.ts` suffix for Vitest and `*.test.mjs` for Node
  scripts.

**Directories:**
- Lowercase plural folders by role: `services`, `utils`, `views`, `menus`,
  `constants`, `enums`, `interfaces`, `tests/e2e`.

**Identifiers:**
- Interfaces are prefixed with `I` (`IPluginSettings`, `IStickyNoteState`,
  `IBackgroundColor`). Enum members are upper case (`PinOptions.ALWAYS`).
- Constants are `UPPER_SNAKE_CASE` (`DEFAULT_SETTINGS`, `DEFAULT_WIDTH`,
  `TEXT_COLOR_PROPERTY`).

## Where to Add New Code

**New sticky-note behaviour (per window):**
- Implementation: `core/views/StickyNoteLeaf.ts` for now. Follow the split plan
  in `AGENTS.md` section 10 (`core/views/sticky/`) before adding more than a few
  methods.
- Tests: `tests/e2e/` (a new `*.e2e.test.ts` next to the closest scenario).

**New setting:**
- Add the key to `IPluginSettings` and `DEFAULT_SETTINGS` in
  `core/interfaces/PluginSettingsInterface.ts`, then load it in
  `core/services/SettingService.ts` (`loadSettings`) and expose the control in
  `core/views/StickyNotesSettingsTab.ts`.
- Tests: `tests/e2e/restore.e2e.test.ts` or a new e2e file, plus `tests/README.md`
  if the matrix changes.

**New frontmatter key:**
- Constant: `core/constants/defaultTextColorSettings.ts` (next to
  `TEXT_COLOR_PROPERTY` and `OPACITY_PROPERTY`).
- Write path: `core/services/MarkdownService.ts` (`updateFrontmatterAsync`).
- Keep the existing key names; a rename needs a migration (`AGENTS.md`).

**New command, ribbon action or menu item:**
- Implementation: `main.ts`, inside the existing `add*` methods
  (`addStickyNoteCommand`, `addStickyNoteRibbonAction`,
  `addStickyNoteMenuOptions`).

**New service (state outside a window):**
- Implementation: `core/services/<Name>Service.ts`, a class that takes the
  plugin or the service it needs through its constructor.

**New pure helper:**
- Implementation: `core/utils/<name>.ts`, with no Obsidian or Electron import, so
  that a Node script under `tests/` can test it.

**New colour menu or popup:**
- Implementation: `core/menus/`.

**New stylesheet rules:**
- Implementation: `styles.css` (handwritten, shipped as-is).

**Utilities:**
- Shared DOM helpers: `core/utils/domHelpers.ts`.
- Shared colour helpers: `core/utils/colorUtils.ts` and
  `core/utils/noteAppearance.ts`.

## Special Directories

**`main.js`:**
- Purpose: esbuild output that Obsidian loads.
- Generated: Yes (`npm run build` or `npm run dev`).
- Committed: No (listed in `.gitignore`). Release workflow attaches it.

**`node_modules/`:**
- Purpose: npm dependencies.
- Generated: Yes (`npm ci`).
- Committed: No.

**`graphify-out/`:**
- Purpose: knowledge-graph output of the graphify tool; `.planning/config.json`
  points at `graphify-out/graph.json`.
- Generated: Yes.
- Committed: No (listed in `.gitignore`).

**`test-results/`:**
- Purpose: Playwright and test run output.
- Generated: Yes.
- Committed: No (listed in `.gitignore`). A stale copy exists in the working
  tree.

**`tests/artifacts/`:**
- Purpose: screenshots kept from a visual fix.
- Generated: No. Hand-kept screenshots from a visual fix.
- Committed: No. `git ls-files tests/artifacts` returns nothing at analysis time.

**`.planning/`:**
- Purpose: GSD planning and codebase maps (this directory).
- Generated: Yes, by GSD commands.
- Committed: Not determined by this analysis; the directory is untracked in git at analysis time.

---

*Structure analysis: 2026-11-28*
