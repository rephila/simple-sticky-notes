---
last_mapped_commit: 592e61d69082ddb6584b9e0886188de91312fe5e
last_mapped_at: 2026-11-28
---
# Codebase Concerns

**Analysis Date:** 2026-11-28

Method: static reading of the TypeScript sources, the build and CI configuration and the test files. No build, test run or Obsidian runtime session was executed for this audit. Findings marked **verified in code** follow directly from the cited lines. Findings marked **needs runtime check** depend on Obsidian/Electron event ordering that the tests do not exercise. The working tree had uncommitted changes at analysis time (`package.json`, `manifest.json`, `styles.css`, `core/utils/stickyChrome.ts`, several test files, plus untracked `.gitattributes`, `tests/artifacts/`, `tests/fixtures/sticky-note-edit.html`).

## Tech Debt

**Settings reset on reload resurrects deleted default text colors:**
- Issue: `mergeDefaultTextColors` appends every default text color whose hex is missing from the saved palette, on every load. A color the user deleted from the palette is therefore added back the next time the plugin loads.
- Files: `core/services/SettingService.ts` (lines 14-29 `mergeDefaultTextColors`, lines 95-99 call site and the `saveSettings` branch at lines 110-113)
- Impact: The palette the user edited is not stable across restarts. Deleting "Pink" in settings appears to work until Obsidian restarts. Verified in code.
- Fix approach: Run the merge only once, guarded by a settings version or a `defaultsMergedVersion` field, so that a deliberate deletion is kept. Add an e2e test that deletes a default and reloads.

**Per-note side effects on every open write to the user's notes:**
- Issue: When "Save appearance to note" (`rememberBgColors`) is on, `initStickyNote` calls `setDefaultColors`, which calls `updateBackgroundColor`, `updateTextColor` and `updateOpacity` with the file. Each one calls `persistColors`, which calls `processFrontMatter` and writes the whole frontmatter block. That is three writes per note open, even when nothing changed. `getFrontmatterAsync` also falls back to `processFrontMatter` when the metadata cache is empty (a write path used as a read path).
- Files: `core/views/StickyNoteLeaf.ts` (lines 177-181 `setDefaultColors`, 870-877 `persistColors`, 915-931, 963, 977, 991), `core/services/MarkdownService.ts` (lines 12-36 `getFrontmatterAsync`, line 25 `processFrontMatter`)
- Impact: Every restart touches the modification time of every restored note and fires three vault modify events per note. This creates churn for sync tools (Obsidian Sync, git, Dropbox) and possible conflicts when the user edits the same note. The three `void` writes are not serialized. Verified in code.
- Fix approach: Compare the target values with the current frontmatter first and skip the write when nothing differs. Persist once per note init, not once per setter. Serialize the writes through one queued promise per file.

**User-editable frontmatter keys can overwrite the user's own properties:**
- Issue: The background palette lets the user type the frontmatter property name (`bg.property`, placeholder "frontmatter key") and the value, with no validation. `persistColors` writes `[color.property]: color.value` into the note's frontmatter. A property set to `tags`, `aliases` or `title` overwrites that note property on the next color change.
- Files: `core/views/StickyNotesSettingsTab.ts` (lines 344-354 property text input, 357-369 value input), `core/views/StickyNoteLeaf.ts` (lines 870-877)
- Impact: Silent data loss in user notes. Verified in code.
- Fix approach: Restrict the property to a fixed key (`background_color`) or a prefixed namespace, reject reserved keys (`tags`, `aliases`, `title`, `cssclasses` and any key already used by the note), and validate the value against the palette.

**Silent failure when the "New sticky note folder" does not exist:**
- Issue: `ensureNoteFile` creates the note with `vault.create(notePath, "")`. The catch logs through `LoggingService.warn`, which is a no-op, and returns `null`. `openStickyNotePopup` then opens a popout with no file. The user gets a blank "NEW NOTE" window and no message.
- Files: `main.ts` (lines 329-347 `ensureNoteFile`, lines 385-430 `openStickyNotePopup`), `core/services/LogginService.ts` (lines 1-23)
- Impact: The user cannot tell why the note is not saved. Code-level; the parent folder behaviour of `vault.create` should be confirmed in a live vault.
- Fix approach: Create the folder with `vault.createFolder` when missing, or show a `Notice` and abort when the create fails. Do not open a popout without a file when the user asked for a new note.

**Observability is disabled at plugin load:**
- Issue: `LoggingService.disable()` is called in `onload`, and `LoggingService.enable()` is never called. Every `info`, `warn` and `error` call is a no-op. Several failure paths only log (restore skips, popout not ready, electron window not found, color picker failure, image open failure).
- Files: `main.ts` (line 31), `core/services/LogginService.ts` (lines 1-23), call sites such as `main.ts` (lines 189-192, 364), `core/views/StickyNoteLeaf.ts` (lines 241-243, 453-456, 690-692)
- Impact: Field failures cannot be diagnosed from the user's side. There is no debug switch.
- Fix approach: Add a debug setting that calls `LoggingService.enable()`, or route user-visible failures through `Notice`.

**Dead and duplicate code:**
- Issue: `main.ts` defines `private isStickyNoteAlreadyOpen` (lines 301-306) and never calls it. `core/menus/colorMenu.ts` (`ColorMenu`) has no importers. `removeStickyChrome` in `core/utils/stickyChrome.ts` (lines 111-115) is deprecated and unused. `isDocumentLike` in `core/utils/domHelpers.ts` is unused. `scheduleStickyChromeRefresh` and `scheduleStartupAppearanceRefresh` in `core/views/StickyNoteLeaf.ts` (lines 246-264) are identical. The opacity clamp `Math.min(1, Math.max(0.3, …))` is repeated in `core/services/SettingService.ts` (line 118), `core/views/StickyNoteLeaf.ts` (lines 800, 902) and `clampOpacity`.
- Files: as listed
- Impact: Misleading surface for future work; the two schedulers can drift apart.
- Fix approach: Delete the unused members, make the two schedulers one function, and move the clamp into one exported helper.

**God class:**
- Issue: `core/views/StickyNoteLeaf.ts` is 1,026 lines and is the largest source file. It owns window creation and bounds, Electron window resolution, DOM chrome, the header title, color and opacity persistence, the image click handler, the edit mode toggle and the pin button.
- Files: `core/views/StickyNoteLeaf.ts`
- Impact: Most behaviour changes touch this file, and its timers and observers are hard to reason about. Several findings below come from this file.
- Fix approach: Split by concern: `window/StickyWindow.ts` (Electron window, bounds, pin), `view/StickyChrome.ts` (DOM and title), `appearance/NoteAppearance.ts` (colors, opacity, frontmatter persistence). Keep `StickyNoteLeaf` as the composition point.

**Deprecated Electron remote module:**
- Issue: `core/views/StickyNoteLeaf.ts` (line 12) imports `BrowserWindow` from `@electron/remote`. The remote module is deprecated in Electron and is listed as external in `esbuild.config.mjs` (line 23). The window control depends on it.
- Files: `core/views/StickyNoteLeaf.ts`, `esbuild.config.mjs` (lines 20-35), `package.json` (line 42)
- Impact: A future Obsidian/Electron update that removes or disables the remote module breaks every window operation at once.
- Fix approach: Track Obsidian's current Electron API for popout windows. Isolate the calls behind one adapter module so the migration touches one file.

## Known Bugs

**Closed sticky windows can reopen on the next restore pass:**
- Symptoms: A note closed by its OS window button (not the in-note Close action) is reopened by the plugin after a later layout change.
- Files: `main.ts` (lines 120-131 `addPopoutClosedListener`, lines 133-151 `addOnLayoutReadListener`, lines 157-237 `restoreStickyNotes`), `core/views/StickyNoteLeaf.ts` (lines 728-736 `closeStickyNote`, the only close path that updates settings)
- Trigger: The `window-close` handler deletes the entry from `StickyNoteLeaf.leafsList` but does not call `updateWorkspaceNotes`. The saved list in `settings.workspaceNotes` still contains the note. The next `layout-change` (debounced 750 ms) runs `restoreStickyNotes(0)`, which finds no live entry and calls `openStickyNotePopup`. The entry is removed from settings only when some other sticky note later writes the settings, because `updateWorkspaceNotes` rebuilds the list from the live map.
- Workaround: Use the in-note Close action, which is the only path that persists the removal.
- Status: Verified in code. The order of `window-close` and `layout-change` in Obsidian is a **needs runtime check**. No test covers the `window-close` path (see Test Coverage Gaps).
- Fix approach: In the `window-close` handler, call `updateWorkspaceNotes(StickyNoteLeaf.leafsList)` after the delete. Add a regression test that fires `window-close` and then `layout-change`.

**Last bounds change can be lost on quit:**
- Symptoms: The window position or size from the last 250 ms before quit is not restored.
- Files: `core/views/StickyNoteLeaf.ts` (lines 562-570 `scheduleBoundsSave`, debounced 250 ms), `main.ts` (lines 42-45 `onunload`, `void` without await)
- Trigger: Move or resize a note and quit Obsidian within the debounce window. `onunload` persists the current state without awaiting the write.
- Workaround: None; the next move corrects it.
- Status: Code-level. Whether Obsidian waits for the un-awaited promise during quit is a **needs runtime check**.
- Fix approach: Flush the pending bounds timer in `onunload` and `await` the save.

**Window title is pinned to the first value computed for each note:**
- Symptoms: The OS window title and `document.title` do not follow later changes to the note's file (after a rename, or after navigation inside the popout). The in-header title does update.
- Files: `core/views/StickyNoteLeaf.ts` (lines 600-638 `refreshNoteTitle`)
- Trigger: `titleObserver` is created once, and its callback closes over the `expectedTitle` of the first call. Each later call sets `document.title` to the new value, the observer sees a mismatch with the old value and restores it. Note that `closeStickyNote` is the only place the observer is disconnected.
- Workaround: Reopen the note.
- Status: Verified in code (the closure captures the first call's `expectedTitle`). Runtime appearance is a **needs runtime check**.
- Fix approach: Store the expected title on `this` and read `this.expectedTitle` in the observer callback. Create the observer once, and update the stored value on each call.

**Bold and italic toggle strips the wrong markers:**
- Symptoms: Selecting text that already contains formatting at both ends, for example `**a** **b**`, and clicking Bold removes the outer `**` markers and leaves `a** **b`. The same happens for italic on bold text (`**bold**` → `*bold*`).
- Files: `core/utils/selectionFormat.ts` (lines 1-13 `toggleWrapSelection`), `core/views/SelectionToolbar.ts` (lines 273-278, 305-318)
- Trigger: A selection that starts and ends with the marker, but where the markers belong to separate spans.
- Workaround: Undo and format manually.
- Status: Verified in code by reading; the selection tests in `tests/e2e/selectionFormat.e2e.test.ts` do not include this case.
- Fix approach: Only unwrap when the selection is exactly one marked span (check that the inner text contains no unmatched marker), or always wrap and provide a separate unwrap command.

**Image click can open any vault file through the OS handler:**
- Symptoms: Clicking an image in preview can open a non-image file with the default application.
- Files: `core/services/ImageOpenService.ts` (lines 46-60 `openAbsolutePath` calls `shell.openPath`, lines 62-86 `resolveAbsolutePath`, lines 88-112 `resolveLinkPath`, lines 114-128 `parseAppUrl`), `core/views/StickyNoteLeaf.ts` (lines 419-429 preview branch with no extension check, lines 431-443 editor branch with `isImagePath`)
- Trigger: Click an `<img>` inside a sticky note's preview. The path comes from the embed `src`, from an `app://` source, or from the alt text, resolved against the vault. The preview path does not call `ImageOpenService.isImagePath`; only the editor double-click path does.
- Workaround: None in the plugin.
- Status: Verified in code. Exploitability depends on which `src` values Obsidian emits for non-image embeds, which is a **needs runtime check**. The risk is higher for vaults that come from untrusted sources.
- Fix approach: Apply the same `isImagePath` allowlist to every branch, and refuse executable extensions outright. Consider revealing the file in the folder instead of `shell.openPath`.

**Saved window bounds are restored without a visibility check:**
- Symptoms: A note saved on a monitor that is no longer connected reopens off-screen.
- Files: `core/views/StickyNoteLeaf.ts` (lines 463-465 `setBounds(savedBounds)`), `main.ts` (lines 223-231)
- Trigger: Disconnect or change the monitor layout between sessions.
- Workaround: Move the window with the keyboard or the taskbar.
- Status: Code-level.
- Fix approach: Check the saved rectangle against `screen.getAllDisplays()` and fall back to the default position when no display overlaps it.

**Settings writes are not serialized:**
- Symptoms: Under rapid changes, the file on disk may hold an older snapshot.
- Files: `core/services/SettingService.ts` (lines 47-54 `updateSettings`, lines 121-123 `saveSettings`), `core/views/StickyNotesSettingsTab.ts` (lines 340, 351, 367, 446 call `updateSettings({})` on each keystroke)
- Trigger: Several `updateSettings` calls in quick succession, for example the workspace update from a bounds move and a palette edit. Each call starts an independent `saveData`, and their completion order is not guaranteed.
- Workaround: None needed in normal use; the in-memory state is correct.
- Status: Code-level. Whether Obsidian's `saveData` serializes the object at call time or at write time is a **needs runtime check**.
- Fix approach: Queue saves through one promise chain and write the latest state each time.

## Security Considerations

**Shell execution from note-derived paths:**
- Risk: See "Image click can open any vault file through the OS handler" above. `shell.openPath` runs the default handler for whatever file the path points to.
- Files: `core/services/ImageOpenService.ts` (line 2 imports `shell` from `electron`, line 48 calls `openPath`)
- Current mitigation: Paths are limited to vault files or `app://` sources; the editor branch checks the image extension.
- Recommendations: Apply the image-extension allowlist to all branches and refuse executables.

**Frontmatter writes driven by settings text:**
- Risk: Arbitrary user-typed keys are written into note frontmatter (data loss, see Tech Debt).
- Files: `core/views/StickyNoteLeaf.ts` (lines 870-877), `core/views/StickyNotesSettingsTab.ts` (lines 344-369)
- Current mitigation: None beyond the frontmatter key placeholder.
- Recommendations: Fixed key names and a reserved-key list.

**Script injection into other windows:**
- Risk: `resolveMainWindow` runs `executeJavaScript` in every Electron window with the note's title inserted into the script.
- Files: `core/views/StickyNoteLeaf.ts` (lines 523-547)
- Current mitigation: The title is inserted through `JSON.stringify`, and the title is generated by the plugin (`sticky-note-N`), so user text does not reach the script.
- Recommendations: Keep the value generated; it is acceptable as is. Prefer a direct reference to the window created by the plugin over a scan of all windows.

**Dependency and CI supply chain:**
- Risk: `obsidian` is declared as `"latest"` (`package.json` line 50), so a fresh resolution without the lockfile changes the API surface. The release workflow uses floating tags (`actions/checkout@v4`, `actions/setup-node@v4`, `actions/attest-build-provenance@v2`, `.github/workflows/release.yml` lines 18, 22, 32). The release job holds `contents: write` and `id-token: write`.
- Files: `package.json`, `.github/workflows/release.yml`
- Current mitigation: `package-lock.json` is committed and `npm ci` is used in CI, which pins the resolved version.
- Recommendations: Pin `obsidian` to a version. Pin the actions to full commit SHAs.

## Performance Bottlenecks

**Full-document work on every editor keystroke:**
- Problem: The intrusion guard observes the whole popout `body` with `childList` and `subtree`, and on each mutation it runs about 40 selector queries and style writes across the document. The appearance observer observes the preview or editor root and, after each mutation batch, calls `applyNoteAppearance`, which runs `clearStaleInlineTextColors` over 24 selectors.
- Files: `core/utils/stickyChrome.ts` (lines 97-109 `watchStickyIntrusions`, lines 40-95 selector lists), `core/views/StickyNoteLeaf.ts` (lines 321-348 `setupAppearanceObserver`, `scheduleAppearanceRefresh`), `core/utils/noteAppearance.ts` (lines 14-39, 152-161)
- Cause: Observers run on every CodeMirror line update, and the handlers re-query the whole document each time.
- Improvement path: Scope the intrusion guard to the Obsidian chrome roots, debounce it like the appearance observer, and skip work when the computed values are unchanged. Measure with the Performance panel on a long note before and after.

**Timer fan-out per note:**
- Problem: Each `initStickyNote` schedules nine `refreshStickyChrome` + `applyNoteAppearance` passes up to 15 s after open (`core/views/StickyNoteLeaf.ts` lines 246-264), plus `hideInlineTitleOnly` timers (lines 662-677). None of these timers is cancelled on close.
- Files: `core/views/StickyNoteLeaf.ts`
- Cause: Startup timing is handled by fixed delays instead of readiness events.
- Improvement path: Replace the delay list with the view's `layout-ready` / `active-leaf-change` events and one cancellable timer per note.

**Restore re-runs on every layout change:**
- Problem: `layout-change` triggers `restoreStickyNotes(0)` after a 750 ms debounce. Each run walks the saved list and, for each note that is not live, calls `findPopoutLeafForFileWithRetry` (up to 6 or 12 polls of 150 ms). Fixed timers at 0, 2 s, 5 s and 10 s also run it.
- Files: `main.ts` (lines 133-151, 157-237)
- Cause: The restore is retried instead of being driven by a completion event.
- Improvement path: Run the restore once per layout ready, and treat `layout-change` only as a trigger to re-check notes that failed.

**Settings writes on every keystroke and every bounds event:**
- Problem: `updateWorkspaceNotes` rebuilds and writes the whole settings object on each move/resize (debounced 250 ms), each color change, and each palette keystroke.
- Files: `core/services/SettingService.ts` (lines 63-75), `core/views/StickyNotesSettingsTab.ts` (lines 340, 351, 367, 446)
- Improvement path: Debounce the palette text inputs, and write the workspace list only when it changes.

## Fragile Areas

**Timing-based startup and DOM readiness:**
- Files: `core/views/StickyNoteLeaf.ts` (lines 159-205 `initStickyNote`, lines 211-244 `waitForStickyDom`, `waitForMarkdownView`, lines 524-547), `main.ts` (lines 349-365 `waitForPopoutReady`, lines 171-232)
- Why fragile: Readiness is inferred by polling 50 ms intervals against Obsidian's DOM class names (`.app-container`, `.view-header`, `.cm-editor`, `.markdown-preview-view`). An Obsidian update that renames any of these degrades silently, because the failure path only logs.
- Safe modification: Change one readiness check at a time, and verify in a real popout. Keep the selectors in one constants module.
- Test coverage: Tests use happy-dom fixtures, not Obsidian's DOM.

**Cross-realm type checks are inconsistent:**
- Files: `core/utils/domHelpers.ts` (lines 43-59 `isHtmlElement`, with a comment that popouts have another Document constructor), but `instanceof MarkdownView` is used in `main.ts` (line 250), `core/views/StickyNoteLeaf.ts` (lines 229, 275, 375, 518, 589, 679, 721, 1014) and `core/views/SelectionToolbar.ts` (line 214).
- Why fragile: The helper exists because `instanceof` is unreliable across popout windows, but most call sites do not use it. Behaviour may differ between the main window and popouts.
- Safe modification: Use a duck-typed `isMarkdownView` helper (for example checking `getViewType() === "markdown"`) in one place.

**Shared module-level mutable state:**
- Files: `core/views/StickyNoteLeaf.ts` (lines 51-55: `stickyNoteId`, `leafsList`, `lastNotePinnedState`, `lastNoteColor`, `lastTextColor`)
- Why fragile: The ID counter restarts at 0 when the plugin is reloaded while popouts are still open, so a new note can get the same `sticky-note-0` title and `note-id` as an open popout that the new session does not know about. The lookups in `resolveMainWindow` and `findPopoutLeafForFile` depend on these IDs.
- Safe modification: Keep the ID creation in one function, and check for collisions with existing `note-id` attributes before using a new one.

**Active-file fallback can attach the wrong file:**
- Files: `core/views/StickyNoteLeaf.ts` (lines 588-596 `getCurrentFile`)
- Why fragile: When the sticky leaf has no file yet, `getCurrentFile` falls back to the globally active `MarkdownView`, which can be a note in the main window. `activeFile` then points to that note, and `persistColors` (lines 870-877) writes the sticky's colors into it.
- Safe modification: Only use the view's own `file`; do not fall back to the workspace-wide active view.

**CSS hiding depends on inline styles and observer order:**
- Files: `styles.css` (1,186 lines, no `!important`), `core/utils/stickyChrome.ts` (inline `display: none` on each hidden element, line 81)
- Why fragile: Chrome hiding depends on inline styles and class toggles on Obsidian's elements, which Obsidian can re-render. The guard re-applies them on mutation, so the result depends on observer ordering.
- Safe modification: Change the hiding rules in CSS first and keep the inline fallback as is.

## Scaling Limits

**Number of open sticky notes:**
- Current capacity: No limit in code. Each note creates one popout window, one `MutationObserver` on the appearance root, one intrusion guard on the popout body, one `SelectionToolbar` with four document listeners, and nine timers at open.
- Limit: Not measured. Observer work scales with the number of open notes and with each note's document size.
- Scaling path: Consolidate the intrusion guard into one shared observer for all sticky documents, and remove the per-note timer fan-out (see Performance Bottlenecks).

**Size of the settings file:**
- Current capacity: `workspaceNotes` holds one entry per open note, and the whole settings object is rewritten on each change.
- Limit: Not measured.
- Scaling path: Move the workspace list to its own file, or write only the changed entry.

## Dependencies at Risk

**`@electron/remote`:**
- Risk: Deprecated Electron module, used for `BrowserWindow` in `core/views/StickyNoteLeaf.ts` (line 12). It is a `devDependency` (`package.json` line 42) and is external to the bundle, so Obsidian must provide it at runtime.
- Impact: Window control fails at runtime if Obsidian stops exposing it.
- Migration plan: Isolate the window calls behind one adapter (see Tech Debt).

**`obsidian` declared as `latest`:**
- Risk: `package.json` line 50 uses `"latest"`. The lockfile keeps CI stable, but any `npm install` without the lockfile or any update picks up an API change silently.
- Impact: Build or type breakage on dependency refresh.
- Migration plan: Pin to the minimum API version the plugin needs (`minAppVersion` is `1.5.0`).

**TypeScript 4.7.4 and esbuild 0.17.3:**
- Risk: Old toolchain versions (`package.json` lines 47-48). `structuredClone` is used in `core/interfaces/PluginSettingsInterface.ts` and `core/views/StickyNotesSettingsTab.ts`, and the `tsconfig.json` `lib` list is ES5/ES6/ES7 plus DOM.
- Impact: Newer language features will fail to compile, and the type check depends on the DOM lib providing `structuredClone`.
- Migration plan: Upgrade the toolchain in its own change and run `npm run build` before and after.

## Missing Critical Features

**No undo for destructive palette actions:**
- Problem: Removing a background or text color (`core/views/StickyNotesSettingsTab.ts` lines 381-390, 460-477) and "Reset to defaults" (lines 298-309, 393-406) apply at once and cannot be undone.
- Blocks: Recovering a palette the user removed by mistake, other than by re-adding colors by hand.

**No way to clear a note's persisted appearance:**
- Problem: Turning off "Save appearance to note" stops future writes but leaves the `background_color`, `text_color` and `note_opacity` keys in each note's frontmatter (`core/views/StickyNotesSettingsTab.ts` lines 252-260).
- Blocks: Removing the plugin's keys from notes without editing them by hand.

## Test Coverage Gaps

**OS-level window close:**
- What's not tested: The `window-close` handler and the restore that follows it (`main.ts` lines 120-131, 157-237). The tests cover the in-note Close action (`tests/e2e/scenarios.e2e.test.ts` line 40 only checks the source text for `window-close`).
- Files: `main.ts`, `tests/e2e/restore.e2e.test.ts`
- Risk: The resurrection bug described under Known Bugs is not caught.
- Priority: High

**Plugin reload and palette merge:**
- What's not tested: `mergeDefaultTextColors` on reload after a user deletion (`core/services/SettingService.ts` lines 14-29, 95-113).
- Files: `core/services/SettingService.ts`
- Risk: Deleted colors return silently.
- Priority: High

**Frontmatter writes:**
- What's not tested: The number of writes per note open, and whether a write happens when the values are unchanged. No test checks that a note's file is untouched when only opened.
- Files: `core/views/StickyNoteLeaf.ts` (lines 870-877), `core/services/MarkdownService.ts`
- Risk: Silent file churn and sync conflicts (see Tech Debt).
- Priority: High

**Image open:**
- What's not tested: The preview path of `ImageOpenService` with a non-image target, and alt-text resolution.
- Files: `core/services/ImageOpenService.ts`, `core/views/StickyNoteLeaf.ts` (lines 419-429)
- Risk: The shell-open path is unchecked (see Security Considerations).
- Priority: High

**Real Obsidian and Electron runtime:**
- What's not tested: Nothing runs inside Obsidian. `tests/README.md` states that the Electron runtime is not launched in CI. The unit tests use happy-dom with `tests/helpers/obsidianMock.ts`. The visual tests load `tests/fixtures/sticky-note.html` and `tests/fixtures/sticky-note-edit.html`, which mirror the output rather than the live plugin.
- Files: `tests/helpers/obsidianMock.ts`, `tests/playwright/visual.spec.mjs`, `tests/fixtures/`
- Risk: A green run does not show that a sticky window opens, restores or pins in Obsidian. Failures in window management, bounds and frontmatter are only found by manual use.
- Priority: High

**Selection formatting edge cases:**
- What's not tested: Selections that contain their own markers at both ends (see Known Bugs).
- Files: `core/utils/selectionFormat.ts`, `tests/e2e/selectionFormat.e2e.test.ts`
- Risk: Wrong text written to the note.
- Priority: Medium

**Build and type check coverage:**
- What's not tested: `tsconfig.json` excludes `tests/**` (lines 27-30), so the test code is not type-checked by `npm run build`. No ESLint script exists, and `.eslintrc` is present without `eslint` in `package.json`, so lint is not run anywhere.
- Files: `tsconfig.json`, `.eslintrc`, `package.json`
- Risk: Type errors in tests and lint violations are not reported.
- Priority: Low

## Other Items

- `core/views/StickyNoteLeaf.ts` is 1,026 lines (see God class above); `main.ts` line 42 `onunload` is not awaited.
- `main.ts` line 136-139 uses three fixed restore delays; see Performance Bottlenecks.
- `core/services/SettingService.ts` line 78 `getWindowDimensions` does not validate the parsed values, and `core/views/StickyNotesSettingsTab.ts` line 206 accepts `0x0`, which opens a zero-size window before `setMinimumSize` takes effect (`core/views/StickyNoteLeaf.ts` lines 466-471).
- `core/utils/noteAppearance.ts` lines 152-161 removes every inline `color` inside preview text elements, including colors the user wrote in the note as inline HTML, so they do not show in the sticky view.
- `tests/artifacts/` is untracked and not ignored by `.gitignore`, so the screenshots in it can be committed by accident.
- Typo in the `onunload` log message: "Stiky Notes" (`main.ts` line 43).

---

*Concerns audit: 2026-11-28*
