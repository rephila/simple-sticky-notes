---
last_mapped_commit: 592e61d69082ddb6584b9e0886188de91312fe5e
last_mapped_at: 2026-11-28
---
<!-- refreshed: 2026-11-28 -->
# Testing Patterns

**Analysis Date:** 2026-11-28

Static inspection only. No test, build or coverage command was executed for
this document. Counts below come from grepping the test sources, not from a
test run. Running `npm run test:e2e` is not safe as a casual check: see
"Deploy test writes to a real vault" below.

## Test Framework

**Runners:**
- Vitest `^2.1.9`, for the `e2e` layer, with `happy-dom` as the environment.
  - Config: `vitest.config.ts`
  - Includes only `tests/e2e/**/*.test.ts`.
  - `setupFiles: ["tests/helpers/obsidianMock.ts"]`, `testTimeout: 15000`.
  - Aliases: `core` to `./core`, and `obsidian` to `tests/helpers/obsidianMock.ts`.
- Playwright `@playwright/test ^1.61.1`, for the visual layer, Chromium only.
  - Config: `playwright.config.mjs`
  - `testDir: tests/playwright`, `testMatch: **/*.spec.mjs`, `timeout: 30000`.
  - `webServer` runs `npx serve . -p 4173` and reuses an existing server.
- Plain Node scripts with `node:assert/strict`, for the unit layer.
  - `tests/noteAppearance.test.mjs`, `tests/visualUi.test.mjs`.
  - Each file defines its own `test(name, fn)` helper that runs `fn()` and prints `ok - <name>`. There is no runner, no isolation and no reporter; the first failing assertion throws and stops the script.

**Assertion libraries:**
- Vitest `expect` in `tests/e2e/*.test.ts`; Playwright `expect` in `tests/playwright/visual.spec.mjs`.
- `node:assert/strict` in the `.mjs` Node scripts.

**Run commands** (from `package.json` scripts):
```bash
npm run test:unit      # node tests/noteAppearance.test.mjs && node tests/visualUi.test.mjs
npm run test:e2e       # vitest run  (includes tests/e2e/deploy.e2e.test.ts)
npm run test:visual    # playwright test
npm test               # test:unit && test:e2e && test:visual
npm run test:all       # npm run build && npm test
npm run build          # tsc -noEmit -skipLibCheck && production esbuild bundle
```

Vitest in watch mode: not configured as a script; run `npx vitest` directly.
Coverage: not configured (see Coverage).

## Test File Organization

**Location:** all tests live under `tests/`, separate from the source. Nothing is co-located with `core/` or `main.ts`.

**Layout:**
```
tests/
├── README.md                    # test matrix (quotes counts that are out of date)
├── noteAppearance.test.mjs      # Node script, unit layer
├── visualUi.test.mjs            # Node script, unit layer (source/CSS contracts)
├── e2e/                         # Vitest + happy-dom
│   ├── chrome.e2e.test.ts
│   ├── colorPicker.e2e.test.ts
│   ├── colors.e2e.test.ts
│   ├── deploy.e2e.test.ts       # writes to D:/notes (see below)
│   ├── header.e2e.test.ts
│   ├── multiNote.e2e.test.ts
│   ├── restore.e2e.test.ts
│   ├── scenarios.e2e.test.ts
│   ├── selectionFormat.e2e.test.ts
│   ├── selectionToolbar.e2e.test.ts
│   └── .prettierrc
├── helpers/
│   ├── domFixture.ts            # createObsidianPopoutDom()
│   └── obsidianMock.ts          # stub of the "obsidian" module + createEl
├── fixtures/
│   ├── sticky-note.html         # static HTML served to Playwright, links /styles.css
│   └── sticky-note-edit.html
├── playwright/
│   └── visual.spec.mjs
└── artifacts/edit-mode-fix/     # PNG screenshots (untracked in git; not read by any test)
```

**Naming:**
- Vitest files: `<topic>.e2e.test.ts` (the `e2e` infix is used even for DOM-level unit tests).
- Node scripts: `<topic>.test.mjs`.
- Playwright: `<topic>.spec.mjs`.
- `describe` names carry the layer, for example `describe("e2e: color picker", ...)`, `describe("e2e: startup restore scenarios", ...)`, `describe("e2e: full scenario matrix", ...)`.

**Counts** (static, from grep of `test(` and `it(` at line start; not run):

| Layer | Files | Test cases | `tests/README.md` claims |
|---|---|---|---|
| Node unit (`test:unit`) | 2 | 3 + 8 = 11 | 9 |
| Vitest e2e (`test:e2e`) | 10 | 51 | 39 |
| Playwright (`test:visual`) | 1 | 7 | 6 |
| Total | 13 | 69 | 51 |

`tests/README.md` and `AGENTS.md` both say not to cite the number. Run the suite for the current count.

## Test Structure

**Suite organization** (Vitest, from `tests/e2e/restore.e2e.test.ts`):
```typescript
import { describe, expect, it } from "vitest";
import {
  findPopoutLeafForFile,
  isPopoutLeaf,
  isStickyNoteAlreadyOpen,
} from "../../core/utils/restoreLogic";

describe("e2e: startup restore scenarios", () => {
  const mainRoot = "main-root";
  const leftRoot = "left-root";
  const rightRoot = "right-root";
  const popoutRoot = "popout-root";

  it("detects popout leaves vs main workspace leaves", () => {
    const popout = createLeaf({ id: "p1", root: popoutRoot });
    const main = createLeaf({ id: "m1", root: mainRoot });
    expect(isPopoutLeaf(popout, mainRoot, leftRoot, rightRoot)).toBe(true);
    expect(isPopoutLeaf(main, mainRoot, leftRoot, rightRoot)).toBe(false);
  });
});
```

**Test name convention:** a behavior sentence in lower case, starting with the subject or verb: `"marks html/body and hides tab chrome while keeping note content"`, `"adopts an existing Obsidian popout with the same file instead of duplicating"`. Follow this when adding a case.

**Patterns used:**
- Arrange/act/assert inside each `it`. No shared mutable state is set up in a `beforeEach`; there are no `beforeEach` or `afterEach` hooks in the repository.
- `beforeAll` appears only in `tests/e2e/deploy.e2e.test.ts` (file copy, see below).
- DOM tests reset the page themselves. `createObsidianPopoutDom()` in `tests/helpers/domFixture.ts` overwrites `document.body.innerHTML` and removes the `note-id` attribute and sticky classes from `document.documentElement` and `document.body`.

**Static registry is not reset between tests.** `StickyNoteLeaf.leafsList` and `StickyNoteLeaf.stickyNoteId` are process-wide statics (`core/views/StickyNoteLeaf.ts`). No test calls `leafsList.clear()` or touches the counter. A new test that instantiates `StickyNoteLeaf` inherits the entries of earlier tests in the same file. Clear the map in the test, or isolate the case.

## Source-contract checks (the "unit" and much of the "e2e" layer)

A large share of the tests do not execute plugin code. They read a source or CSS file and assert with regular expressions. Examples:

```javascript
// tests/visualUi.test.mjs
test("header keeps close on the far right and no minimize button", () => {
  const leaf = read("core/views/StickyNoteLeaf.ts");
  const css = read("styles.css");

  assert.doesNotMatch(leaf, /minimize-button/);
  assert.match(css, /\.close-button[\s\S]*order:\s*10/);
  assert.match(css, /\.close-button[\s\S]*margin-left:\s*auto/);
});
```

```typescript
// tests/e2e/scenarios.e2e.test.ts
it("open note: auto creates file, opens popout, initializes sticky view", () => {
  expect(files.main).toMatch(/ensureNoteFile/);
  expect(files.main).toMatch(/openPopoutLeaf/);
  expect(files.leaf).toMatch(/initView\(/);
});
```

Files that rely on this pattern (static grep of `readFileSync`):
- `tests/visualUi.test.mjs` (8 cases, reads `styles.css` and sources)
- `tests/noteAppearance.test.mjs` (3 cases, reads sources)
- `tests/e2e/scenarios.e2e.test.ts` (10 cases, reads `main.ts`, `StickyNoteLeaf.ts`, `ImageOpenService.ts`, `SelectionToolbar.ts`, `PluginSettingsInterface.ts`)
- `tests/e2e/header.e2e.test.ts` (5 reads in 5 cases)
- `tests/e2e/chrome.e2e.test.ts`, `tests/e2e/colorPicker.e2e.test.ts`, `tests/e2e/restore.e2e.test.ts` (2 reads each)

**Implication:** a regex can pass while the behavior is broken, and it fails on harmless renames. Treat these as guards against regressions of a known string, not as proof of behavior. When adding coverage for runtime behavior, write a DOM or Playwright test that exercises the code, not a new `toMatch` on a source file.

`main.ts` is never imported by any test. Its lifecycle (`onload`, restore passes, `destroyAllStickyNotes`) is checked only by regex in `tests/e2e/scenarios.e2e.test.ts` and by manual acceptance (see `tests/README.md` "Limits").

## Mocking

**Framework:** Vitest's `vi`, used in one place (`tests/e2e/colorPicker.e2e.test.ts`):
```typescript
vi.spyOn(anchor, "getBoundingClientRect").mockReturnValue({ /* ... */ });
```

**Obsidian module stub:** `tests/helpers/obsidianMock.ts` replaces the `obsidian` package for Vitest (alias in `vitest.config.ts`, and it is also the `setupFiles` entry).
- Exports a `Menu` class with a no-op `addItem` (calls the callback with a fake item whose setters return chainable no-ops), `setIcon` and `setTooltip` no-ops.
- Installs a `createEl` function on `globalThis` and on `HTMLElement.prototype`, matching Obsidian's DOM helper.
- Extend this file when a source module imports a new `obsidian` symbol. Do not mock `obsidian` per test.

**Fake leaves and workspaces:** built by hand per test, cast to `never` so that they satisfy `WorkspaceLeaf` (`createLeaf` in `tests/e2e/restore.e2e.test.ts`):
```typescript
function createLeaf({ id, root, filePath, noteId = null }: MockLeaf) {
  return {
    id,
    getRoot: () => root,
    getContainer: () => ({ win: { activeDocument: { documentElement: {
      getAttribute: (name: string) => (name === "note-id" ? noteId : null),
    } } } }),
    view: { file: filePath ? { path: filePath } : undefined },
  } as never;
}
```
Pure helpers in `core/utils/restoreLogic.ts` take accessor callbacks for exactly this reason. Continue to pass accessors instead of importing Obsidian.

**Electron:** `@electron/remote` (`BrowserWindow`) is not mocked anywhere in `tests/`. Code paths that call `this.mainWindow` (for example `focusStickyWindow`, `setOpacity`, `setBackgroundColor` in `core/views/StickyNoteLeaf.ts`) are not executed by any test. Mock the window object if a test must reach them.

**What to mock:**
- The Obsidian module (through the shared stub).
- The popout DOM (through `createObsidianPopoutDom()` in `tests/helpers/domFixture.ts`).
- Leaves and workspace roots (as plain objects passed to pure helpers).
- Timers: none are faked. Tests that need time use real `await` or do not wait.

**What not to mock:**
- Pure helpers in `core/utils/` and `core/constants/`: import and call them directly (`tests/e2e/colors.e2e.test.ts`, `tests/e2e/multiNote.e2e.test.ts`).
- Real DOM behavior in happy-dom: `NoteColorPicker` and `SelectionToolbar` run against the real `document`.

## Fixtures and Factories

**DOM fixture:** `tests/helpers/domFixture.ts` exports `createObsidianPopoutDom(): Document`. It writes a markup skeleton that mirrors an Obsidian popout (`.app-container`, `.workspace`, `.workspace-tabs`, `.view-header`, `.view-actions`, `.markdown-preview-view` with a table). Tests `mark` or `hide` chrome on that DOM and assert the result.

**Static HTML fixtures:** `tests/fixtures/sticky-note.html` and `tests/fixtures/sticky-note-edit.html`. `sticky-note.html` links the real `/styles.css`, so the Playwright visual test exercises the shipped stylesheet against this markup, not against the plugin runtime.

**Test data:** inline literals. Note paths follow the pattern `notes/Azure.md`. The table in both fixtures contains Turkish column headers (`Kaynak`, `Durum`). This is test data, but it is a Turkish string in a development artifact, which the repository rule treats as a defect to correct in its own change.

**Location:** `tests/fixtures/` (static HTML), `tests/helpers/` (shared code). There is no factory library.

## Visual tests (Playwright)

`tests/playwright/visual.spec.mjs` opens `/tests/fixtures/sticky-note.html` through the `serve` web server and asserts computed styles with `getComputedStyle`:

```javascript
test("applies note text color to table cells and keeps links blue", async ({ page }) => {
  await page.goto("/tests/fixtures/sticky-note.html");
  const tdColor = await page.locator("td").first().evaluate((el) =>
    getComputedStyle(el).color,
  );
  expect(tdColor).toBe("rgb(180, 35, 24)");
});
```

- Only Chromium is configured (`playwright.config.mjs`, project `chromium`).
- `trace: "on-first-retry"`. No retries are configured.
- The spec checks colors, action order, chrome removal and centering. It does not take screenshots and does not compare them against the `tests/artifacts/` PNGs, which are untracked.

## Deploy test writes to a real vault

`tests/e2e/deploy.e2e.test.ts` runs as part of `npm run test:e2e` (Vitest picks up every `tests/e2e/**/*.test.ts`):

```typescript
const VAULT_PLUGIN = "D:/notes/.obsidian/plugins/simple-sticky-notes";

beforeAll(() => {
  for (const file of artifacts) {
    copyFileSync(join(root, file), join(VAULT_PLUGIN, file));
  }
});
```

- It overwrites `main.js`, `manifest.json` and `styles.css` in a hard-coded absolute path on one machine.
- It fails on any machine without that directory, and `copyFileSync` throws in `beforeAll`.
- It changes state outside the repository, which conflicts with the safety rules for working on a real user's data. A test should not copy into a user's vault.
- It also needs `main.js` to exist, which is gitignored and produced only by `npm run build`.

Before changing this file, decide the intent (a local deploy step, or a parity check). The safe change is to move the copy into an explicit deploy script that is not part of `test:e2e`, or to make the vault path an environment variable and skip the test when it is unset. Do not run `npm run test:e2e` on a machine where the vault path is a real user vault until this is changed.

## Coverage

**Requirements:** none enforced. No coverage provider is in `package.json` (`@vitest/coverage-*` is absent) and no coverage script or threshold exists in `vitest.config.ts`.

**View coverage:** not available as configured. To measure it, add `@vitest/coverage-v8` and a `--coverage` run as a separate change; do not add it silently.

**Known untested areas** (from reading the sources against the test imports):
- `main.ts` lifecycle: `onload`, `restoreStickyNotes` passes, `destroyAllStickyNotes`, `onunload`. Covered only by regex.
- `core/views/StickyNoteLeaf.ts` (1,026 lines): window creation, `focusStickyWindow`, bounds persistence, `setOpacity`, `setBackgroundColor`. Not exercised with a real or mocked `BrowserWindow`.
- `core/services/ImageOpenService.ts`: `openAbsolutePath` calls `shell.openPath` and is not covered. `AGENTS.md` records that `isImagePath` is not applied at that boundary; no test guards it. Add a test before changing that boundary.
- `core/services/SettingService.ts`: `loadSettings` merge, `clampOpacity`, `mergeDefaultTextColors` (the last one is exported and is a pure function that could be tested directly).
- `core/services/MarkdownService.ts`: frontmatter write path, the `false` return.
- `core/views/StickyNotesSettingsTab.ts`: no test.
- Real Obsidian and Electron runtime: never launched (`tests/README.md` "Limits").

## Test Types

**Unit tests (Node scripts, `test:unit`):** source and CSS contract checks, plus one pure function test (`deriveCodeBackground` in `tests/noteAppearance.test.mjs`). They run in milliseconds and need no build. Run them first.

**Integration tests (Vitest `e2e`, `test:e2e`):**
- DOM and class-level tests in happy-dom against real modules in `core/` (`NoteColorPicker`, `SelectionToolbar`, `markStickyWindow`, `findPopoutLeafForFile`).
- Scenario tests that are regex checks over source (see above).
- The deploy test (see above).

**Visual tests (Playwright, `test:visual`):** computed styles of a static fixture with the real `styles.css`. Not a runtime test of the plugin.

**E2E tests:** not used in the sense of launching Obsidian. The Vitest directory is named `e2e` but it is a DOM-level layer. `tests/README.md` says so under "Limits". Keep that in mind when a plan asks for "e2e coverage".

## Common Patterns

**Async testing:** the Vitest files use `async` tests only where needed. `tests/playwright/visual.spec.mjs` uses `async ({ page })` with `await expect(...)` (Playwright auto-waits). There are no fake timers and no `vi.useFakeTimers`; a test that depends on a `setTimeout` must await the real delay or be restructured around the pure helper.

**Error testing:** the repository has few explicit error-path tests. The pattern to follow is to build an input that the pure helper rejects and assert the returned `null`/`false`/unchanged value, as `findPopoutLeafForFile` returns `null` for unknown paths and the registered match as the fallback (`tests/e2e/restore.e2e.test.ts`).

**DOM assertion pattern:**
```typescript
document.body.innerHTML = `<button class="color-button">palette</button>`;
const anchor = document.querySelector(".color-button") as HTMLElement;
picker.toggle(anchor);
expect(document.querySelector(".sticky-note-color-picker")).not.toBeNull();
```

**Source contract pattern:** `readFileSync(join(process.cwd(), "<path>"), "utf8")` then `expect(text).toMatch(/.../)`. Use `process.cwd()` (Vitest) or `dirname(fileURLToPath(import.meta.url))` (Node scripts) as the root.

## Adding a test (checklist)

1. Put a pure helper in `core/utils/` if the logic has no Obsidian dependency, and test it directly in `tests/e2e/<topic>.e2e.test.ts` with `describe("e2e: <topic>")`.
2. For a view or service, use `createObsidianPopoutDom()` and call the real class with the Obsidian stub, not a regex.
3. A file with no test in its scope gets a new focused test file, not a rerun of the whole suite.
4. Run the affected file with `npx vitest run tests/e2e/<file>` or `node tests/<file>.mjs`. Do not run `test:e2e` while `deploy.e2e.test.ts` still writes to `D:/notes`; exclude it explicitly if needed (for example a separate Vitest config that omits the file), and say so in the report.
5. Run `npm run build` before claiming the change is complete: it is the only type check (`tests/**` is excluded from `tsconfig.json`, so test files are not type checked by any script).

**Known gaps in the gate:**
- The release workflow (`.github/workflows/release.yml`) runs `npm ci && npm run build` only. A green release is not a tested release.
- Test files are not type checked: `tsconfig.json` excludes `tests/**`, and no script runs `tsc` on them.

---

*Testing analysis: 2026-11-28*
