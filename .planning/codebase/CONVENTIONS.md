---
last_mapped_commit: 592e61d69082ddb6584b9e0886188de91312fe5e
last_mapped_at: 2026-11-28
---
<!-- refreshed: 2026-11-28 -->
# Coding Conventions

**Analysis Date:** 2026-11-28

Static inspection only. No lint or format command was executed. The repository
declares no lint or format script and does not list ESLint or Prettier in
`package.json`, so the formatting rules below are what the files actually do,
with the configured intent noted where it differs.

## Naming Patterns

**Files:**
- Classes and views use PascalCase file names: `main.ts`, `core/views/StickyNoteLeaf.ts`, `core/views/SelectionToolbar.ts`, `core/services/SettingService.ts`, `core/menus/NoteColorPicker.ts`.
- Pure helper modules use camelCase file names: `core/utils/noteAppearance.ts`, `core/utils/restoreLogic.ts`, `core/utils/stickyChrome.ts`, `core/utils/domHelpers.ts`.
- Constants, enums and interfaces are grouped in folders and suffixed by kind:
  - `core/constants/defaultColorSettings.ts`, `core/constants/defaultTextColorSettings.ts`
  - `core/enums/colorEnum.ts`, `core/enums/pinOptionEnum.ts`, `core/enums/sizeOptionEnum.ts`
  - `core/interfaces/PluginSettingsInterface.ts`, `core/interfaces/BackgroundColorInterface.ts`, `core/interfaces/WorkspaceStickyNoteInterface.ts`
- One exception to the service naming: `core/services/LogginService.ts` (misspelled, the exported class is `LoggingService`). Imports depend on this spelling, so renaming it is a coordinated change across `main.ts`, `core/services/*` and `core/views/StickyNoteLeaf.ts`.
- Test files: `tests/e2e/<topic>.e2e.test.ts` (Vitest), `tests/<name>.test.mjs` (Node scripts), `tests/playwright/visual.spec.mjs` (Playwright).

**Functions and methods:**
- `lowerCamelCase`. Verbs follow the lifecycle: `addStickyNoteCommand`, `addServices`, `addSettings`, `addLeafChangeListener` (registration in `main.ts`), `setupImageClickHandler`, `setupSelectionToolbar`, `setupAppearanceObserver` (setup in `core/views/StickyNoteLeaf.ts`), `refreshStickyChrome`, `initStickyNote`, `focusStickyWindow`.
- Private helpers have no underscore prefix: `private destroyAllStickyNotes()` in `main.ts`, `private toElectronColor()` in `core/views/StickyNoteLeaf.ts`.
- Static lookup on a class: `StickyNoteLeaf.findByFilePath(...)`, `StickyNoteLeaf.leafsList`.
- Pure predicates are prefixed `is`/`has`: `isPopoutLeaf`, `isStickyNoteAlreadyOpen`, `isHtmlElement`, `isLightTheme`, and the static `ImageOpenService.isImagePath`.

**Variables and fields:**
- `lowerCamelCase`. Timers and handler references are suffixed by role: `boundsSaveTimer`, `appearanceRefreshTimer`, `layoutRestoreTimer`, `imageClickHandler`, `windowFocusHandler`, `stopIntrusionWatch` (`core/views/StickyNoteLeaf.ts`, `main.ts`).
- Static fields are declared at the top of the class: `private static stickyNoteId = 0;`, `public static leafsList = new Map<...>()`.
- Module-level constants are `UPPER_SNAKE_CASE`: `DEFAULT_WIDTH`, `DEFAULT_HEIGHT` (`core/interfaces/PluginSettingsInterface.ts`), `DEFAULT_TEXT_COLOR`, `TEXT_COLOR_PROPERTY`, `OPACITY_PROPERTY` (`core/constants/defaultTextColorSettings.ts`), `PREVIEW_TEXT_SELECTORS` (`core/utils/noteAppearance.ts`), `DEFAULT_SETTINGS`, `DEFAULT_COLORS`.
- Frontmatter keys are the compatibility surface and keep their snake_case names: `text_color`, `note_opacity`, and the palette's `background_color` (see `core/interfaces/PluginSettingsInterface.ts` and `core/constants/defaultTextColorSettings.ts`).

**Types and interfaces:**
- Interfaces carry an `I` prefix: `IPluginSettings`, `IBackgroundColor`, `IStickyNoteState`, `IStickyNoteBounds`, `ITextColorOption`.
- Enums and enum members: PascalCase enum names, `UPPER_SNAKE` members with string values: `PinOptions.ALWAYS = "Always"`, `SizeOptions.REMEMBER_LAST = "Remember last"` (`core/enums/pinOptionEnum.ts`, `core/enums/sizeOptionEnum.ts`). `Colors` in `core/enums/colorEnum.ts` uses PascalCase members instead: `Colors.BASE = "Base"`. Treat `Colors` as the outlier.
- Local aliases for narrow shapes are declared with `type`: `type StickyNoteSubLeaf = WorkspaceLeaf & { id: string };`, `export type NoteAppearanceColors = {...}` (`core/utils/noteAppearance.ts`).
- Type-only imports use the `type` modifier inline: `import { type IBackgroundColor } from "core/interfaces/BackgroundColorInterface";`.

**CSS classes:**
- Plugin-owned classes use the `sticky-note-` prefix, kebab-case, and a component noun path: `.sticky-note-color-picker-swatch`, `.sticky-note-selection-toolbar-button`, `.sticky-note-color-picker-opacity-value` (`styles.css`).
- Obsidian's own classes are targeted, not redefined: `.app-container`, `.view-header`, `.view-actions`, `.markdown-preview-view`. The DOM helpers in `core/utils/stickyChrome.ts` and `core/utils/noteAppearance.ts` hold the selector lists.

## Code Style

**Formatting: the files disagree with each other.** Three indentation styles coexist:

| Style | Where | Evidence |
|---|---|---|
| Tabs | Almost all of `main.ts`, `core/**` (for example `core/views/StickyNoteLeaf.ts`, `core/services/SettingService.ts`), `tests/**`, `esbuild.config.mjs`, `vitest.config.ts` | Recursive count of tab-led lines in `git ls-files` |
| 2 spaces | `core/utils/colorUtils.ts` | Only file in `core/utils` with space indent |
| 4 spaces | `core/enums/pinOptionEnum.ts`, `core/enums/sizeOptionEnum.ts` | Enum bodies |

Configured intent is conflicting too:
- `.prettierrc` (root and `tests/e2e/.prettierrc`): 2 spaces, `singleQuote: true`, `printWidth: 80`, `trailingComma: "none"`, `arrowParens: "avoid"`, `semi: true`.
- `.editorconfig`: `indent_style = tab`, `indent_size = 4`, `end_of_line = lf`, `insert_final_newline = true`.
- `AGENTS.md` section 9 and 10 name the Google TypeScript Style Guide (2 spaces, 80 columns) as the house standard, and point at `.prettierrc` as the enforcer.

Practical rule for new code: match the indentation of the file you are editing (tabs in almost every file). Do not reformat a file you did not otherwise touch, as `AGENTS.md` requires. Do not add a second formatter.

**Quotes:**
- Most TypeScript files use double quotes: `core/views/StickyNoteLeaf.ts`, `main.ts`, `core/menus/NoteColorPicker.ts`, `core/views/StickyNotesSettingsTab.ts`.
- `core/utils/colorUtils.ts` and `core/constants/defaultColorSettings.ts` mix styles; `core/utils/colorUtils.ts` is single-quoted.
- Follow the file's existing quote style. The `.prettierrc` value `singleQuote: true` is not what the tree does.

**Semicolons:** used everywhere in the code reviewed.

**Trailing commas:** present in multi-line object and argument lists in `main.ts` and `core/views/StickyNoteLeaf.ts`; `.prettierrc` says `none`. Follow the surrounding file.

**Linting:**
- `.eslintrc` (root) extends `eslint:recommended`, `@typescript-eslint/recommended` and sets `@typescript-eslint/no-unused-vars` with `{ args: "none" }`, `no-prototype-builtins` off, `no-empty-function` off.
- ESLint is not declared in `package.json`; the `@typescript-eslint/parser` version is pinned to `5.29.0`. `.eslintignore` ignores `node_modules/` and `main.js`. No npm script invokes ESLint, so this config is advisory.
- `npm run build` runs `tsc -noEmit -skipLibCheck` (type checking only). It is the only static gate.

**TypeScript compiler settings** (`tsconfig.json`): `noImplicitAny: true`, `strictNullChecks: true`, `isolatedModules: true`, `target: ES6`, `module: Node16`, `paths: { "*": ["./*"] }`. `strict` is not enabled, so `strictFunctionTypes` and `strictPropertyInitialization` are off. Tests and `vitest.config.ts` are excluded from the type check.

**Type escape hatches (observed):**
- `view.editor as unknown as {...}` in `core/views/SelectionToolbar.ts`.
- `(adopted as unknown as { id: string })` and `as never` in tests (`tests/e2e/restore.e2e.test.ts`).
- No `@ts-ignore`, `@ts-expect-error` or `eslint-disable` comment was found in `main.ts`, `core/` or `tests/`.

## Import Organization

**Order (as observed in `main.ts` and `core/views/StickyNoteLeaf.ts`):**
1. External packages: `obsidian`, `@electron/remote`.
2. Project modules through the `core/...` alias: `core/interfaces/...`, `core/services/...`, `core/views/...`, `core/utils/...`.
3. Type-only imports interleaved with value imports, using inline `type`.

**Path aliases:**
- `core/...` resolves for the TypeScript build through `tsconfig.json` `paths`, and for Vitest through the `core` alias in `vitest.config.ts`.
- `obsidian` is aliased to `tests/helpers/obsidianMock.ts` in Vitest.
- Relative imports are used in two places and are not wrong there:
  - Siblings in the same folder: `core/interfaces/PluginSettingsInterface.ts` imports `./BackgroundColorInterface`; `core/services/SettingService.ts` imports `./LogginService`.
  - Tests import source with `../../core/...`, and helpers with `../helpers/...`. Vitest resolves the alias, so tests may use `core/...` too; the existing tests do not.
- `core/services/SettingService.ts` imports `type StickyNotesPlugin from "main"` (a type-only back edge to the entry point).

## Error Handling

**Pattern 1: guard and return a boolean.** `MarkdownService` returns `false` on a failed frontmatter write and logs a warning (`core/services/MarkdownService.ts`):
```typescript
try {
  // processFrontMatter updates
  return true;
} catch (error) {
  LoggingService.warn("Failed to update frontmatter:", error);
  return false;
}
```

**Pattern 2: user-visible failure through `Notice`.** `core/services/ImageOpenService.ts` shows an Obsidian `Notice` and then logs:
```typescript
} catch (error) {
  new Notice("Could not open image");
  LoggingService.warn("Failed to open image", error);
  return false;
}
```

**Pattern 3: best-effort Electron/DOM calls degrade silently or with a warning.** Electron window calls and leaf activation are wrapped so a failed window call does not stop the note (`core/views/StickyNoteLeaf.ts`):
```typescript
try {
  this.markdownService.plugin.app.workspace.setActiveLeaf(this.leaf, { focus: true });
} catch (error) {
  LoggingService.warn(`Sticky note ${this.title} could not activate leaf: ${String(error)}`);
}
```
Use `String(error)` in the message, as the existing call sites do.

**Pattern 4: intentionally empty catch with a comment.** Cross-realm lookups in `core/utils/domHelpers.ts` swallow the error and fall through:
```typescript
} catch {
  /* ignore cross-realm lookup failures */
}
```
Use this form only when the fallback is the correct answer, and say why in the comment.

**Pattern 5: missing file is a skip, not an error.** `main.ts` `restoreStickyNotes` logs `Skipping restore for missing file ...` and continues. `ensureNoteFile` returns `null` after a failed `vault.create`. Plugin state loss must never delete note files (`AGENTS.md` section 10).

**Fire-and-forget promises:** the repository marks them with `void`, 53 times across `main.ts` and `core/`:
```typescript
callback: () => void this.openStickyNotePopup(),
void this.settingsService.updateWorkspaceNotes(StickyNoteLeaf.leafsList);
```
New fire-and-forget calls follow the same form. Do not drop the `void`, because a bare promise hides the rejection.

**Important: logging is disabled in production.** `core/services/LogginService.ts` gates `info`, `warn` and `error` on an `isEnabled` flag that defaults to `false`. `main.ts` calls `LoggingService.disable()` in `onload`, and no code calls `LoggingService.enable()` (verified with a repository-wide grep). Every `LoggingService.warn(...)` call therefore returns without output. Treat the warnings as intent, not as diagnostics, and check that before relying on them to debug a user report.

## Logging

**Framework:** `LoggingService` (`core/services/LogginService.ts`) with static `info`, `warn`, `error`. It is a switch-gated no-op (see above). There are 24 call sites in `main.ts` and `core/`.

**Message style:**
- Prefix with the subject: `Sticky note ${this.title} could not ...`, `Skipping restore for missing file ${path}`, `Unable to create sticky note file at ${notePath}`.
- Include the error as `String(error)` in the interpolated text, or pass the raw `error` as the second argument.

**`console`:** not used in plugin code. `console.log` appears only in the Node test scripts (`tests/noteAppearance.test.mjs`, `tests/visualUi.test.mjs`), where it prints `ok - <name>`.

## Comments

**When to comment (observed):**
- Explain a platform workaround, not the code path. Example in `core/views/StickyNoteLeaf.ts`: "Windows sometimes drops always-on-top z-order until it is re-applied."
- Explain a compatibility constraint: `/** Persist background, text color, and opacity in each note's frontmatter. (Key kept for backward compatibility with older installs.) */` (`core/interfaces/PluginSettingsInterface.ts`).
- Explain a non-obvious invariant or default: `/** Default transparency for new sticky notes (0.3–1). */`.
- Explain a restore rule: `// Registered in this session = already ours (don't require Electron window yet).` (`main.ts`).

**JSDoc:**
- Used on exported interface fields and on small exported helpers: `/** Append any default text colors missing from a saved palette (by hex). */` in `core/services/SettingService.ts`.
- Not used on most methods. Do not add JSDoc to every method; add it where the rule is not visible from the signature.

## Function Design

**Size:** long methods are common in the view layer. `StickyNoteLeaf` is 1,026 lines, `StickyNotesSettingsTab.ts` is 511, `main.ts` is 431 (`AGENTS.md` lists `StickyNoteLeaf.ts` as over the 1,000-line ceiling and names a split plan). Do not add a new responsibility to `core/views/StickyNoteLeaf.ts`; add a helper in `core/utils/` or a service in `core/services/`.

**Parameters:**
- Long positional parameter lists are used for restore and attach paths: `attachStickyNoteToLeaf(popoutLeaf, file, explicitColor, resize, explicitTextColor, explicitOpacity, savedBounds, isStartupRestore)` (`main.ts`) and `openStickyNotePopup` with the same shape. Keep new parameters at the end and default them (`= null`, `= false`), matching the existing signatures.
- Pure helpers take explicit dependencies rather than reading the plugin. `findPopoutLeafForFile` in `core/utils/restoreLogic.ts` takes the leaf list, the root splits and accessor callbacks, so it can be tested in Vitest without Obsidian. Follow this shape for new logic.

**Return values:** `Promise<T | null>` for lookups that can miss (`ensureNoteFile`, `findPopoutLeafForFileWithRetry`). `boolean` for "did the write succeed". `undefined` for lookups that are optional and used with `?.`.

**Null handling:** `?.` and `??` are used throughout (`leaf.getContainer()?.doc.documentElement.getAttribute("note-id")`, `savedNote.textColor ?? null`).

## Module Design

**Exports:**
- Named exports for everything except the plugin class: `export default class StickyNotesPlugin extends Plugin` in `main.ts` is the one default export, required by Obsidian's loader. `AGENTS.md` asks for named exports; this is a justified deviation.
- Enums and constants are exported individually; there is no barrel file. `core/` has no `index.ts`.

**Static state:** `StickyNoteLeaf` keeps a process-wide static registry (`leafsList`, `stickyNoteId`, `lastNoteColor`). The new code must not duplicate that registry (`AGENTS.md` section 10).

**Frontmatter writes:** always through `app.fileManager.processFrontMatter`, touching only the plugin's own keys (`core/services/MarkdownService.ts`). Never serialize the note body.

## Comments on Existing Debt

- `core/services/LogginService.ts`: misspelled file name, and logging is off (see Error Handling).
- `core/views/StickyNoteLeaf.ts`: 1,026 lines; split plan in `AGENTS.md`.
- `tests/fixtures/sticky-note.html` and `tests/helpers/domFixture.ts` contain Turkish table headers (`Kaynak`, `Durum`). The repository rule is that development artifacts are in English, so correct these in their own change. This is test data that mimics a real vault, not product UI text.
- Mixed indentation and quote style across files (see Code Style). Fix it per file when a file is touched.

---

*Convention analysis: 2026-11-28*
