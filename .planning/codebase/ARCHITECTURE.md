---
last_mapped_commit: 592e61d69082ddb6584b9e0886188de91312fe5e
last_mapped_at: 2026-11-28
---
<!-- refreshed: 2026-11-28 -->
# Architecture

**Analysis Date:** 2026-11-28

## System Overview

```text
┌─────────────────────────────────────────────────────────────────────┐
│                    Obsidian host (Electron, desktop)                 │
│  Workspace · MetadataCache · FileManager · Vault · Menus · Ribbon    │
└───────────────┬──────────────────────────────┬──────────────────────┘
                │ events / API calls            │ popout windows
                ▼                               ▼
┌───────────────────────────────┐   ┌───────────────────────────────────┐
│  Composition root             │   │  Sticky note view (per popout)    │
│  `main.ts` (StickyNotesPlugin)│──▶│  `core/views/StickyNoteLeaf.ts`   │
│  commands, ribbon, menus,     │   │  chrome, colors, opacity, pin,    │
│  restore, popout-close hook   │   │  selection toolbar, image clicks  │
└──────┬─────────────┬──────────┘   └──────┬──────────────┬─────────────┘
       │             │                     │              │
       ▼             ▼                     ▼              ▼
┌────────────┐ ┌────────────────┐ ┌────────────────┐ ┌──────────────────┐
│ SettingSvc │ │ MarkdownService│ │ core/utils/*   │ │ ImageOpenService │
│ data.json  │ │ frontmatter    │ │ pure + DOM     │ │ shell.openPath   │
│ `core/services/SettingService.ts` │ `core/services/MarkdownService.ts` │
└────────────┘ └────────────────┘ └────────────────┘ └──────────────────┘
       │                │
       ▼                ▼
  plugin data.json   the user's Markdown note (frontmatter keys only)
```

## Pattern Overview

**Overall:** Single-plugin, layered-by-folder Obsidian plugin. One composition
root (`main.ts`), one stateful view class per sticky window
(`StickyNoteLeaf`), and a set of services and pure helpers around it. There is
no framework and no dependency-injection container; collaborators are passed
through constructors (`settingService`, `markdownService`, `plugin`).

**Key Characteristics:**
- Composition is manual: `StickyNotesPlugin.onload()` in `main.ts` constructs
  `MarkdownService` (`addServices`) and `SettingService` (`addSettings`), then
  registers commands, ribbon, menu items and workspace listeners.
- Process-wide registry: `StickyNoteLeaf.leafsList` is a `public static`
  `Map<string, StickyNoteLeaf>` in `core/views/StickyNoteLeaf.ts` (line 52). It
  is the single source of truth for open sticky windows in the session and is
  read by `main.ts`, `SettingService.updateWorkspaceNotes` and the restore
  logic.
- Identity is a DOM attribute: each popout's `<html>` element carries a
  `note-id` attribute equal to the leaf's `title` (`sticky-note-<n>`), set by
  `markStickyWindow` in `core/utils/stickyChrome.ts`. The `window-close` hook in
  `main.ts` (`addPopoutClosedListener`) uses this attribute to remove the entry
  from the registry.
- Persistence is split in two: appearance lives in the note's own frontmatter
  (through `processFrontMatter`), and window state plus palettes live in the
  plugin's `data.json` (through `saveData`, wrapped by `SettingService`).
- Desktop-only and Electron-bound: window control uses `@electron/remote`
  `BrowserWindow` (`core/views/StickyNoteLeaf.ts`), and image opening uses
  Electron `shell` (`core/services/ImageOpenService.ts`). Both are external in
  `esbuild.config.mjs`.

## Layers

**Composition / Plugin shell:**
- Purpose: wire Obsidian events, commands and settings to the sticky-note
  lifecycle; run startup restore.
- Location: `main.ts`
- Contains: `StickyNotesPlugin` (`onload`, `onunload`, command and menu
  registration, `openStickyNotePopup`, `restoreStickyNotes`,
  `findPopoutLeafForFile`, `ensureNoteFile`).
- Depends on: every other layer (it is the only file that builds services).
- Used by: Obsidian (it loads `main.js`, the bundle of `main.ts`).

**Services (state and side effects outside a window):**
- Purpose: settings persistence, frontmatter read/write, image opening.
- Location: `core/services/`
- Contains: `SettingService.ts` (load, merge defaults, clamp opacity, save,
  `updateWorkspaceNotes`), `MarkdownService.ts` (`getFrontmatterAsync`,
  `updateFrontmatterAsync`), `ImageOpenService.ts` (resolve an image from an
  `<img>` or a link to an absolute path, then `shell.openPath`),
  `LogginService.ts` (`LoggingService`, no-op unless `enable()` is called;
  `main.ts` calls `disable()` at load).
- Depends on: Obsidian API, `electron` (`ImageOpenService` only), type-only
  import of `StickyNotesPlugin` from `main`.
- Used by: `main.ts`, `core/views/StickyNoteLeaf.ts`,
  `core/views/StickyNotesSettingsTab.ts`.

**Views (per-window UI and DOM behaviour):**
- Purpose: turn one Obsidian popout leaf into a sticky note.
- Location: `core/views/`
- Contains: `StickyNoteLeaf.ts` (lifecycle, window control, appearance, chrome,
  title, actions; 1,026 lines), `SelectionToolbar.ts` (floating format bar over
  the editor selection), `StickyNotesSettingsTab.ts` (Obsidian
  `PluginSettingTab`), `FolderSuggestInput.ts` (folder autocomplete for
  `newStickyNotePath`).
- Depends on: services, menus, utils, constants, enums, interfaces.
- Used by: `main.ts` (creates `StickyNoteLeaf` and the settings tab).

**Menus (custom popups):**
- Purpose: colour palette UI on a note header and the in-note colour picker.
- Location: `core/menus/`
- Contains: `NoteColorPicker.ts` (`NoteColorPicker`, palette budget helpers
  `getPaletteBudget` and `limitPaletteItems`), `colorMenu.ts` (`ColorMenu`
  extends Obsidian `Menu`).
- Depends on: interfaces and text-colour constants.
- Used by: `core/views/StickyNoteLeaf.ts` (`initColorMenus`).

**Utilities (mostly pure, some DOM):**
- Purpose: appearance computation, chrome selectors, restore decisions, text
  formatting, cascade placement.
- Location: `core/utils/`
- Contains: `noteAppearance.ts` (CSS-variable builders, colour parsing; pure),
  `stickyChrome.ts` (selectors and DOM hide/watch helpers),
  `domHelpers.ts` (typed `createStickyEl`, `isHtmlElement`),
  `restoreLogic.ts` (`findPopoutLeafForFile`, `isStickyNoteAlreadyOpen`; pure
  over arrays), `newNoteDefaults.ts` (colour rotation, cascade offset),
  `selectionFormat.ts` (Markdown wrap and heading helpers; pure),
  `colorUtils.ts`.
- Depends on: interfaces and `domHelpers`.
- Used by: views and `main.ts`.

**Data model and configuration:**
- Purpose: typed settings, workspace state and fixed palettes.
- Location: `core/interfaces/`, `core/constants/`, `core/enums/`
- Contains: `PluginSettingsInterface.ts` (`IPluginSettings`,
  `DEFAULT_SETTINGS`), `WorkspaceStickyNoteInterface.ts` (`IStickyNoteState`,
  `IStickyNoteBounds`), `BackgroundColorInterface.ts`, colour defaults in
  `constants/defaultColorSettings.ts` and `constants/defaultTextColorSettings.ts`
  (also the frontmatter key names `TEXT_COLOR_PROPERTY`, `OPACITY_PROPERTY`),
  `enums/` (`PinOptions`, `SizeOptions`, `Colors`).

## Data Flow

### Primary request path: open or create a sticky note

1. A ribbon click, command (`open-sticky-note-view`, `create-sticky-note`) or
   file/editor menu item calls `openStickyNotePopup` or `createNewStickyNote`
   (`main.ts`, `addStickyNoteRibbonAction`, `addStickyNoteCommand`,
   `addStickyNoteMenuItem`).
2. `openStickyNotePopup` resolves the file (active file, or a new file from
   `ensureNoteFile` in the folder `newStickyNotePath`). If a live sticky already
   has that path, it focuses it (`StickyNoteLeaf.findByFilePath`).
3. If a popout already shows the file, the plugin adopts it
   (`attachStickyNoteToLeaf`). Otherwise it calls `workspace.openPopoutLeaf`
   with the saved size from `SettingService.getWindowDimensions()`, then waits
   for the DOM with `waitForPopoutReady`.
4. `new StickyNoteLeaf(...)` runs its constructor, which registers itself in
   `leafsList` and persists via `updateWorkspaceNotes`. `initStickyNote`
   (`core/views/StickyNoteLeaf.ts`, ~line 160) then:
   applies colours (`applySyncDefaultColors`, `setDefaultColors`, which may
   write frontmatter via `MarkdownService`), opens the file in the leaf, waits
   for the Markdown view, calls `initView`, resolves the Electron window
   (`resolveMainWindow`, matches by title or by `note-id`), applies saved
   bounds, and schedules chrome and appearance refreshes.

### Secondary flow: startup and layout restore

1. `onLayoutReady` in `main.ts` (`addOnLayoutReadListener`) calls
   `restoreStickyNotes(300)`, then repeats at 2 s, 5 s and 10 s. The
   `layout-change` event repeats it with a 750 ms debounce.
2. `restoreStickyNotes` returns early unless `saveWorkspace` is on and
   `workspaceNotes` is non-empty. It skips paths already live in this session,
   skips missing files, adopts an existing popout if one is found
   (`findPopoutLeafForFileWithRetry`), or reopens the note with its saved colour,
   text colour, opacity and bounds.
3. A `restoreInProgress` flag makes concurrent passes exit early.

### Secondary flow: appearance change

1. Colour, text colour or opacity changes arrive through the header menus
   (`initColorMenus`, `ColorMenu`, `NoteColorPicker`) or the settings tab.
2. `updateColor`/`updateTextColor`/`updateOpacity` in `StickyNoteLeaf` update
   the instance fields, call `applyNoteAppearance` (sets CSS variables through
   `buildNoteCssVars` in `core/utils/noteAppearance.ts`), then `persistColors`
   writes the frontmatter keys through `MarkdownService.updateFrontmatterAsync`.
3. The window bounds and state are saved to `data.json` by
   `SettingService.updateWorkspaceNotes`, which is called on most state
   transitions.

### Secondary flow: close

1. Closing the popout fires the `window-close` workspace event;
   `main.ts` deletes the entry in `leafsList` by `note-id`.
2. The in-window close button calls `closeStickyNote` (`core/views/StickyNoteLeaf.ts`),
   which removes the registry entry, persists the list and detaches the leaf.
3. "Close all" (`destroyAllStickyNotes`) detaches every leaf, clears the map and
   saves an empty list. Files are not deleted.

**State management:**
- Session state: `StickyNoteLeaf.leafsList`, `StickyNoteLeaf.lastNoteColor`,
  `StickyNoteLeaf.lastTextColor`, `StickyNoteLeaf.lastNotePinnedState`,
  `StickyNoteLeaf.stickyNoteId` (all static, `core/views/StickyNoteLeaf.ts`
  lines 51-55), plus `restoreInProgress` and `restorePass` on the plugin.
- Persisted state: `data.json` (`IPluginSettings`, including `workspaceNotes`)
  through `SettingService`; appearance in each note's frontmatter.

## Key Abstractions

**`StickyNoteLeaf`:**
- Purpose: one sticky window and its lifecycle.
- Examples: `core/views/StickyNoteLeaf.ts`
- Pattern: stateful class with a static registry (`leafsList`). It wraps an
  Obsidian `WorkspaceLeaf` (`leaf`), its `MarkdownView` (`view`), the Electron
  `BrowserWindow` (`mainWindow`) and its `Document` (`document`).

**`SettingService`:**
- Purpose: the only writer of `data.json`; merges defaults, clamps
  `defaultOpacity` to 0.3–1, appends missing default text colours
  (`mergeDefaultTextColors`).
- Examples: `core/services/SettingService.ts`
- Pattern: getter `settings` returns a `Readonly` snapshot; `updateSettings`
  does a shallow merge and saves.

**`MarkdownService`:**
- Purpose: frontmatter access for sticky appearance keys only.
- Examples: `core/services/MarkdownService.ts`
- Pattern: thin wrapper over `app.fileManager.processFrontMatter`, which
  preserves the rest of the frontmatter and the note body.

**Pure restore and appearance helpers:**
- Purpose: keep decisions testable without Obsidian or Electron.
- Examples: `core/utils/restoreLogic.ts` (`findPopoutLeafForFile`),
  `core/utils/noteAppearance.ts` (`buildNoteCssVars`, `parseHexColor`),
  `core/utils/newNoteDefaults.ts` (`getDefaultColorForNewNote`,
  `getCascadeOffset`).
- Pattern: functions take plain values or Obsidian structural callbacks
  (`getFilePath`, `getNoteId`) so tests can pass fakes. The e2e tests use
  `tests/helpers/obsidianMock.ts` and `tests/helpers/domFixture.ts`.

**Palette model:**
- Purpose: background and text colours shared by settings and note menus.
- Examples: `core/interfaces/BackgroundColorInterface.ts` (`IBackgroundColor`
  with `lightColor`, `isDefault`, and a per-entry frontmatter key),
  `core/constants/defaultColorSettings.ts`, `core/constants/defaultTextColorSettings.ts`.

## Entry Points

**Plugin bundle:**
- Location: `main.ts` (source) → `main.js` (esbuild output, git-ignored, not in
  the repository).
- Triggers: Obsidian loads `main.js`, the bundle named by the `main` field of
  `package.json`; `manifest.json` carries the plugin id, version and
  `minAppVersion`.
- Responsibilities: `onload` (service and settings setup, commands, listeners),
  `onunload` (saves workspace notes without awaiting it).

**Build entry:**
- Location: `esbuild.config.mjs` (`entryPoints: ["main.ts"]`, `format: "cjs"`,
  `target: "es2018"`, externals include `obsidian` and `electron`).
- Triggers: `npm run build` (typecheck plus production bundle) and `npm run dev`.

**Settings UI:**
- Location: `core/views/StickyNotesSettingsTab.ts`, registered in `main.ts` by
  `addSettingTab` inside `addSettings`.

**Release artifacts:**
- Location: `.github/workflows/release.yml`, triggered by a tag push. It runs
  `npm ci && npm run build` and attaches `main.js`, `manifest.json` and
  `styles.css`.

## Architectural Constraints

- **Threading:** single-threaded Electron renderer. Asynchronous waits are
  implemented with `window.setTimeout` polling loops (`waitForPopoutReady`,
  `waitForStickyDom`, `waitForMarkdownView`, `resolveMainWindow`), not events.
- **Global state:** `StickyNoteLeaf.leafsList`, `lastNoteColor`,
  `lastTextColor`, `lastNotePinnedState`, `stickyNoteId` in
  `core/views/StickyNoteLeaf.ts`. `LoggingService.isEnabled` in
  `core/services/LogginService.ts` is also static.
- **Circular imports:** type-only cycles exist. `core/services/SettingService.ts`
  imports `StickyNotesPlugin` from `main` and `StickyNoteLeaf` from
  `core/views/StickyNoteLeaf`. `core/services/MarkdownService.ts` and
  `core/services/ImageOpenService.ts` import `main` as a type. `main.ts` imports
  `SettingService` and `StickyNoteLeaf`, so the runtime graph appears acyclic (no tool in the
  repository verifies it) and the cycles exist at the type level. The `StickyNoteLeaf` file also imports
  `SelectionToolbar`, which imports `StickyNoteLeaf` as a type.
- **Import alias:** `core/...` paths resolve through `tsconfig.json` `paths`
  (`"*": ["./*"]`) and `vitest.config.ts` `resolve.alias`. Relative paths are
  used only inside `core/` for sibling files.
- **Obsidian internals:** `StickyNoteLeaf` relies on DOM classes and
  `note-id`, and `core/utils/stickyChrome.ts` lists the Obsidian chrome selectors
  to hide. A change in Obsidian's popout DOM breaks the chrome without a type
  error (`README.md`, Limitations, says the same).
- **Size:** `core/views/StickyNoteLeaf.ts` is 1,026 lines and is the single view
  class that mixes window control, appearance, chrome, title and actions. The
  split plan is in `AGENTS.md` section 10.

## Anti-Patterns

### Fire-and-forget persistence on shutdown

**What happens:** `onunload` in `main.ts` calls
`void this.settingService.updateWorkspaceNotes(StickyNoteLeaf.leafsList)`
without awaiting it. Most writes in `StickyNoteLeaf` also use `void`.
**Why it's wrong:** the save races Obsidian's shutdown, so the last window
state can be lost.
**Do this instead:** keep the existing behaviour (AGENTS.md records it as a
known trap), and add an awaited flush only with a test. Do not delete note files
on unload.

### Path to `shell.openPath` without the image check

**What happens:** `ImageOpenService` (`core/services/ImageOpenService.ts`)
resolves any `app://` URL or vault link to an absolute path and passes it to
`shell.openPath`. The helper `isImagePath` (line 140) is defined, and a grep of
the file finds no call to it.
**Why it's wrong:** a click on a link can open any non-image file that the
resolver returns, with the OS default handler.
**Do this instead:** call `isImagePath` before `openAbsolutePath` and reject
other extensions, as `AGENTS.md` section 10 requires. Fix the boundary; do not
widen it.

### God view class

**What happens:** `StickyNoteLeaf` holds window control (`focusStickyWindow`,
`resolveMainWindow`, bounds), appearance (`applyNoteAppearance`,
`persistColors`), chrome (`addActions`, `refreshStickyChrome`), title
(`refreshNoteTitle`) and selection and image handling in one class.
**Why it's wrong:** any change touches the whole lifecycle, and the 1,026-line
file is over the project ceiling.
**Do this instead:** follow the split plan in `AGENTS.md` (window, appearance,
chrome under `core/views/sticky/`), keeping the static registry in one place.

## Error Handling

**Strategy:** defensive and silent. Failures are logged through `LoggingService`
(a no-op at runtime, since `main.ts` calls `disable()`) and surfaced as an
Obsidian `Notice` only in image-open failures (`ImageOpenService`).

**Patterns:**
- `try/catch` around optional Obsidian and Electron calls, with a fallback
  return (`ensureNoteFile` returns `null`; `resolveMainWindow` skips destroyed
  windows; `setActiveLeaf` failure is caught in `focusStickyWindow`).
- Polling with a bounded attempt count, then a warning and continue
  (`waitForPopoutReady`, `resolveMainWindow`), not a thrown error.
- A missing file during restore is skipped, not deleted (`restoreStickyNotes`).

## Cross-Cutting Concerns

**Logging:** `core/services/LogginService.ts` (`LoggingService`), disabled at
plugin load. There is no log file.

**Validation:** settings are merged with defaults on load and opacity is clamped
(`SettingService.clampOpacity`). Hex colour strings are parsed in
`core/utils/noteAppearance.ts` (`parseHexColor`, returns `null` on bad input).

**Authentication:** not applicable. The plugin has no network access, account or
telemetry (`AGENTS.md`, section 10).

---

*Architecture analysis: 2026-11-28*
