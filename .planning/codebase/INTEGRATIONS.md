---
last_mapped_commit: 592e61d69082ddb6584b9e0886188de91312fe5e
last_mapped_at: 2026-11-28
---
# External Integrations

**Analysis Date:** 2026-11-28

## APIs & External Services

**Network APIs:**
- None. No `fetch`, `XMLHttpRequest`, `WebSocket` or HTTP client call exists in `main.ts` or `core/`. The plugin makes no outbound network requests at runtime.

**Host application API (Obsidian):**
- Obsidian Plugin API via the `obsidian` module - the only real external dependency at runtime
  - Imported in: `main.ts`, `core/menus/colorMenu.ts`, `core/services/ImageOpenService.ts`, `core/services/MarkdownService.ts`, `core/views/FolderSuggestInput.ts`, `core/views/SelectionToolbar.ts`, `core/views/StickyNoteLeaf.ts`, `core/views/StickyNotesSettingsTab.ts`
  - Used for: `Plugin` lifecycle, `addCommand`, ribbon action, `Menu`, `Notice`, `MarkdownView`, `WorkspaceLeaf`, `TFile`, `TFolder`, `FileSystemAdapter`, `normalizePath`, `AbstractInputSuggest`, `setIcon`, `setTooltip`
  - SDK: `obsidian` (`latest` in `package.json`, `1.13.1` in `package-lock.json`); types only at build time, provided by the host at runtime
  - Mock for tests: `tests/helpers/obsidianMock.ts` (aliased in `vitest.config.ts`)
  - Auth: not applicable (runs inside the signed-in Obsidian app)

**Electron host API:**
- `shell.openPath` - opens a local image file with the operating system's default application
  - File: `core/services/ImageOpenService.ts`
  - Import: `import { shell } from "electron"`; `electron` is external to the bundle
- `BrowserWindow` from `@electron/remote` - creates and manages the popout sticky-note windows: always-on-top (`setAlwaysOnTop(true, "screen-saver")`), opacity, bounds, `BrowserWindow.getAllWindows()` to find the main window by title
  - File: `core/views/StickyNoteLeaf.ts` (import at line 12; window lookup near line 523)
  - Also type reference in `core/menus/NoteColorPicker.ts` (`Electron.BrowserWindow`)
  - Auth: not applicable

## Data Storage

**Databases:**
- None. No database client, ORM or query layer is present.

**Plugin settings store:**
- Obsidian plugin data API: `this.plugin.loadData()` and `this.plugin.saveData(...)` in `core/services/SettingService.ts`
- Storage location: `data.json` inside `<vault>/.obsidian/plugins/simple-sticky-notes/`, managed by Obsidian. Not in the repository (listed in `.gitignore`).
- Holds: defaults for folder, size, pin mode, transparency, background and text colour palettes, and the list of open sticky notes with their file path, opacity and window bounds (`updateWorkspaceNotes` in `core/services/SettingService.ts`).

**Vault notes (user content):**
- Sticky notes are Markdown files in the Obsidian vault, read and written through the Obsidian `App` (`this.plugin.app`).
- Frontmatter appearance (colours, opacity, text colour) is read from `metadataCache.getFileCache(file)?.frontmatter` and written with `fileManager.processFrontMatter` in `core/services/MarkdownService.ts`. This is the only write path to user files, and it is governed by the "Save appearance to note frontmatter" setting.

**Local filesystem:**
- Accessed only through Obsidian's `FileSystemAdapter` (`core/services/ImageOpenService.ts`) to resolve absolute paths of vault images, and through `shell.openPath` to open them. No direct `fs` usage is present in the source.

**File Storage:**
- Local vault only. No cloud file storage.

**Caching:**
- None. In-memory registry only: `StickyNoteLeaf.leafsList` (static) in `core/views/StickyNoteLeaf.ts`, cleared by `destroyAllStickyNotes` in `main.ts`.

## Authentication & Identity

**Auth Provider:**
- Not applicable. The plugin has no accounts, tokens or login flow. Identity is whatever the Obsidian user session provides.

## Monitoring & Observability

**Error Tracking:**
- None. No Sentry, Bugsnag or similar SDK is present.

**Logs:**
- `core/services/LogginService.ts` exposes `info`, `warn` and `error`, but every method returns early unless `LoggingService.isEnabled` is true. `main.ts` calls `LoggingService.disable()` in `onload`, and no code path calls `LoggingService.enable()`. Effective behaviour: all plugin logging is silent.
- Failures surface to the user via Obsidian `Notice` (for example in `ImageOpenService.openAbsolutePath`) rather than through logs.

## CI/CD & Deployment

**Hosting:**
- GitHub repository `rephila/simple-sticky-notes` (`package.json` `repository` field)
- Distribution through GitHub Releases and the Obsidian Community Plugins listing (README: "after approval")

**CI Pipeline:**
- GitHub Actions, workflow `.github/workflows/release.yml`
  - Trigger: push of any tag (`tags: ["*"]`)
  - Runner: `ubuntu-latest`, Node `20` via `actions/setup-node@v4` with npm cache
  - Steps: `actions/checkout@v4` -> `npm ci` -> `npm run build` -> `actions/attest-build-provenance@v2` over `main.js`, `manifest.json`, `styles.css` -> `gh release create` (falls back to `gh release upload --clobber`)
  - Permissions granted: `contents: write`, `id-token: write`, `attestations: write`
  - Auth: the built-in `GITHUB_TOKEN` (`secrets.GITHUB_TOKEN`); no other secret is referenced
- No workflow runs the test suite. Tests are run locally with `npm test`.

**Release/version tooling:**
- `npm version` hook (`version-bump.mjs`) keeps `manifest.json`, `package.json` and `versions.json` in step.

## Environment Configuration

**Required env vars:**
- None. The source does not read environment variables, and no `.env` file exists in the repository.

**Secrets location:**
- Not applicable for runtime. The only secret-like value in the pipeline is the GitHub-provided `GITHUB_TOKEN` inside the release workflow.

**Funding links (metadata only, not runtime integrations):**
- GitHub Sponsors, Buy Me a Coffee and PayPal URLs appear in `package.json` (`funding`), `manifest.json` (`fundingUrl`), `README.md` and `.github/FUNDING.yml`. The plugin does not call them.

## Webhooks & Callbacks

**Incoming:**
- None.

**Outgoing:**
- None.

## Notes for Planners

- Any feature that adds a network call, a new storage location or a new Electron API would be a new integration. It needs a listed entry here and a degrade-with-notice path, since the plugin is desktop-only and relies on Obsidian and Electron internals that can change.
- Changes to Obsidian's popout or header DOM are not an API integration, but `README.md` notes they may break the plugin; `core/views/StickyNoteLeaf.ts` and `core/utils/stickyChrome.ts` are where that coupling lives.

---

*Integration audit: 2026-11-28*
