# simple-sticky-notes — Agent Guide

> **Purpose.** This file is the single authoritative, persistent set of
> instructions for coding agents working on **simple-sticky-notes**. It says *how*
> to work here. Project documentation says *what* the project is.
>
> **Scope.** This repository only.
>
> **What it is.** Desktop-only Obsidian plugin that opens a Markdown file in a
> floating, pinnable popout with per-note colours and opacity, and restores the
> windows on the next start.

## 1. How to use these rules

1. **Authority order.** The user's explicit current request wins. Then this
   file. Then the other project documents listed in section 11. Then the code
   itself. When two sources disagree, follow the higher one and say so — do
   not silently pick one.
2. **Code is evidence of current behaviour, not of intent.** A source file
   shows what the program does now. A Markdown file shows what somebody
   believed when they wrote it. Old statements, old test counts and old
   screenshots are snapshots, not facts.
3. **Read before you write.** Inspect the files you are about to change, the
   tests that cover them and the commits that produced them. Understand the
   existing contract before changing it.
4. **Stale documentation is a defect, not a licence.** If a document
   contradicts the implementation, record the discrepancy where the project's
   notes belong. Do not rewrite history to make the document look right, and
   do not "restore" behaviour that was deliberately removed.
5. **Ask when the intent is genuinely ambiguous.** A question costs a turn; a
   wrong assumption costs a rewrite. Do not ask about anything this file or
   the code already answers.
6. **Report what happened.** State observed results and real blockers. Never
   present planned work as done, or a guess as a measurement.
7. **This file is the index; the detail lives in `docs/rules/`.** A section that
   points to a rule file is a rule you read before working in that area, not a
   formality. The short form in this file is binding on its own; the rule file
   carries the long form. A rule that was not read is not applied.

## 2. Project at a glance

**Stack:** Node.js + TypeScript · Vitest

**Entry points:** `main.ts` (plugin `onload`/`onunload`); `main.js` is the esbuild bundle

| Path | Purpose |
| --- | --- |
| `assets/` | static assets |
| `core/` | 7 entries |
| `graphify-out/` | knowledge graph output |
| `test-results/` | test run output (generated) |
| `tests/` | Simple Sticky Notes — Test Matrix |
| *root files* | `esbuild.config.mjs`, `LICENSE`, `main.js`, `main.ts`, `manifest.json`, `package.json`, `playwright.config.mjs`, `README.md`, `styles.css`, `tsconfig.json`, `version-bump.mjs`, `versions.json`, `vitest.config.ts` |

## 3. Commands

| Purpose | Command | From |
| --- | --- | --- |
| test | `npm run test:unit && npm run test:e2e && npm run test:visual` | repo root |
| build | `tsc -noEmit -skipLibCheck && node esbuild.config.mjs production` | repo root |
| dev | `node esbuild.config.mjs` | repo root |
| test:all | `npm run build && npm run test` | repo root |
| test:e2e | `vitest run` | repo root |
| test:unit | `node tests/noteAppearance.test.mjs && node tests/visualUi.test.mjs` | repo root |
| test:visual | `playwright test` | repo root |
| version | `node version-bump.mjs && git add manifest.json versions.json` | repo root |

Every command above was read from this repository's manifests and CI configuration. Verify a script's real name and working directory before relying on it, and inspect any script before running it.

## 4. Repository and CI

| Field | Value |
| --- | --- |
| Remote | `https://github.com/rephila/simple-sticky-notes.git` |
| Branch | `main` |
| Working tree | 20 uncommitted path(s) — inspect before editing |
| Last commit | `3bcb666 2026-11-13 Split AGENTS.md into an index and docs/rules` |
| Agent instruction file | `AGENTS.md` (this file) |

**CI:** GitHub Actions. Configuration in `.github/workflows/release.yml`.

A push is not verified until that pipeline is green. Read the workflow before changing what it runs.

## 5. Engineering principles (25)

Apply these to **new or changed code**. They are decision aids, not a licence to
rewrite working code: a pre-existing violation that is unrelated to the current
task is technical debt, not a reason to refactor. Document it; do not fix it as
a side effect of unrelated work.

Each principle carries a *check* — one question that tells you whether the code
respects it. If you cannot answer the check, the code does not respect it.

### The twenty-five principles, their checks and the budgets

The ruleset of this project, the twelve core principles, the thirteen
conditional ones and the size and comprehension budgets are
[`docs/rules/engineering-principles.md`](docs/rules/engineering-principles.md).
Read that file before planning a change to existing code. The paragraphs above
still hold: the principles are decision aids, not a licence to refactor.

**The twelve core principles:** Single Responsibility, Separation of Concerns,
Low Coupling, High Cohesion, Dependency Inversion, Open/Closed, DRY, KISS,
YAGNI, Composition over Inheritance, Fail Fast, Design by Contract.

**When principles compete**, resolve the trade-off in this order:

> data safety → correctness → user-visible behaviour → compatibility →
> security → clarity → appropriate modularity → performance → convenience

Security is never traded away for convenience. Performance never justifies
data loss. Correctness outranks backwards compatibility.

## 6. Protect existing work

The repository belongs to the person using it. Assume there is unsaved,
uncommitted or unreviewable work in it at all times.

- **Inspect before editing.** Run `git status --short` and read the relevant
  diff before the first change. Note what was already modified — that is
  someone else's work in progress.
- **Never destroy.** Do not run `git reset --hard`, `git clean`, `git checkout
  -- .`, `git restore .`, `git revert` without approval, or any command that
  discards staged, unstaged, untracked or ignored files. Do not delete
  directories, replace whole modules or overwrite untracked files to make a
  task simpler.
- **Never rewrite history.** No force push, no amend of someone else's
  commit, no branch deletion, no history rewrite, without explicit approval.
- **No external side effects without permission.** Committing, pushing,
  merging, rebasing, stashing, switching branches, publishing a build,
  deploying, opening a pull request, spending money, or mutating a live
  service each require explicit approval. Never publish to a package registry
  or a store automatically.
- **Never run a destructive script blind.** Read a script before running it,
  especially a clean, reset, sync, migrate or packaging script. A script that
  deletes or recreates a directory is a data-loss risk until proven otherwise.
- **Secrets stay out of everything.** No credentials, tokens, keys, `.env`
  contents or personal data in source, logs, test fixtures, screenshots,
  build output or chat. Use placeholders in reports.
- **Real data is not a test fixture.** Use disposable workspaces, test
  accounts, fixture databases and throwaway machines for anything that
  creates, renames, deletes, replaces or resets. Do not run a destructive
  workflow against a real user project.
- **If an operation is irreversible or conflicts with unrelated uncommitted
  work**, mark that unit `BLOCKED`, say what authorisation is needed, and
  continue with the independent work.

## 7. Work unit protocol

Work **one small, related feature or defect at a time**.

1. **Inspect** — read the current state, the intended contract, the affected
   code, the related tests and the working-tree diff.
2. **Reproduce** — exercise the real thing or write a failing, focused test.
   Record the actual observed result. Do not treat a dated report as proof
   that a defect still exists.
3. **Classify** — `NOT_TESTED` · `TESTING` · `WORKING` · `BROKEN` ·
   `INCOMPLETE` · `MISSING` · `BLOCKED`.
4. **Plan** — the smallest safe change that fully solves the task, the risks
   it carries and the verification that will prove it.
5. **Implement** — real behaviour, not a mock, a no-op or a stub that fakes
   success. Focused and non-destructive; no unrelated refactors.
6. **Verify** — run the targeted analysis, test and build commands, and
   exercise the actual user flow where one exists. A green unit test is not
   UI verification.
7. **Regress** — test the neighbouring behaviour the change could have
   broken, and read the final diff.
8. **Record** — write down what was changed, the exact commands that were
   run, their real output, and what remains open. Update the project's own
   progress or audit notes where they exist.
9. **Continue** — move to the next highest-priority independent unit, unless
   a genuine approval or environment limit blocks progress.

Keep **implementation**, **automated verification** and **runtime/UI
verification** as separate statuses. A thing can be implemented and still be
unverified; saying so is the point.

## 8. Evidence and status discipline

- `IMPLEMENTED` is not `VERIFIED`. `VERIFIED` means a command was run and its
  output was seen. Never claim a check passed that was not executed.
- A successful build is not a verification. A widget existing in source is
  not a working feature. A menu that enumerates is not a command that works.
- If a tool, credential, device or environment is unavailable, the honest
  status is `BLOCKED` with the reason — not a simulated success and not
  silence.
- Never fabricate test counts, coverage numbers, build times, version numbers
  or benchmark results. Copy the real output, or report that you did not
  measure it.
- Do not claim exhaustive coverage while any discoverable relevant behaviour
  is untested or blocked.
- Distinguish clearly between: implemented, tested automatically, observed in
  the running app, and not touched.

## 9. Stack rules

**Coding standard.** The house standard is the Google style guide for the
language, named in every stack section below; where Google publishes no guide
for that language, the stack section names the closest enforceable standard and
says so. Naming, layout, imports, docstrings and line length follow the named
standard for **new and changed code**, and the formatter and linter own the
mechanical half. A deviation is recorded in section 10 with its reason; a
drive-by reformat of untouched files is not a change. The full map and the
deviation policy live in this repository's `.prettierrc`, `eslint` configuration and code. The external `D:\ai_manager` ruleset is not installed; do not cite it.

### Node.js + TypeScript

**Coding standard — [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html).**
2-space indentation, 80 columns, semicolons, single quotes, `lowerCamelCase`
values and functions, `UpperCamelCase` types and classes, `CONSTANT_CASE`
module constants, `const` by default and never `var`, named exports over
default exports, no `any` in a public signature, no `_` prefix on private
members. `gts` — or the repository's own eslint + prettier configuration —
enforces the mechanical half; a deviation is recorded in section 10.

- Use the package manager the repository already uses (`package-lock.json` →
  `npm`, `pnpm-lock.yaml` → `pnpm`, `yarn.lock` → `yarn`). Never hand-edit a
  lockfile and never switch the package manager to "modernise" the project.
- `node_modules/` is never committed. `dist/`, `build/`, `out/` and coverage
  output are generated — never commit them.
- `npm install` in a workspace root can wipe a hoisted dependency tree. Check
  the root manifest for a `workspaces` field before installing at the root; when
  there is none, install inside the package directory that owns the manifest.
- TypeScript runs `strict`. Do not silence it with `any`, `as unknown as T` or
  `// @ts-ignore` to make an error go away. If a type is genuinely wrong, fix
  the type.
- Exported functions and types carry explicit input and output types. Avoid
  `any` in public signatures; prefer `unknown` plus a narrowing guard.
- Async work owns its cancellation: every `setTimeout`, `setInterval`,
  `AbortController`, event listener and child process gets disposed or aborted
  on the path that created it.
- Use the project's existing formatter and linter. Do not add a second one,
  and do not reformat files you did not otherwise touch.
- `process.exit()` bypasses pending writes and cleanup. Prefer returning from
  `main()` and setting `process.exitCode` instead.
- stdout belongs to the program's contract. If the program speaks JSON-RPC,
  MCP, or another machine protocol on stdout, log to stderr — a stray
  `console.log` corrupts the protocol stream.

## 10. Project-specific rules

### What this project is

- A desktop-only Obsidian plugin (TypeScript, AGPL-3.0) that opens a Markdown file in a floating, pinnable popout window with per-note background, text colour and opacity, and restores those windows on the next start.
- `main.ts` is the plugin entry (`onload`, commands, ribbon, menus, restore); `core/` holds views, services, menus, utils, interfaces, enums and constants. `main.js` is the esbuild bundle of `main.ts`, not a source file.
- Appearance is stored in the note's frontmatter (`background_color` by default, plus `text_color` and `note_opacity`; the background key is configurable per palette entry); open-window state and palettes live in the plugin's `data.json` through `saveData`.

### Invariants

- A sticky note is the user's Markdown file in the vault. Never replace, truncate or re-serialize its body. Appearance goes through `processFrontMatter` and touches only the plugin's own keys (`text_color`, `note_opacity`, and the palette entry's configured background key), never the rest of the frontmatter.
- `main.js` is generated by `esbuild.config.mjs`; never hand-edit it. `styles.css` and `manifest.json` are shipped but handwritten. Source changes go in `main.ts`/`core/`.
- Losing plugin state must never lose a note. `workspaceNotes` is a restore hint: a missing file is skipped, a stale path is not deleted, and "close all" detaches windows without touching files.
- The frontmatter keys are a compatibility surface. A rename needs a migration that reads the old key; an existing vault must keep its colours after an update.
- Opening an image may only open a path that is an image inside the vault. `ImageOpenService.openAbsolutePath` currently calls `shell.openPath` on any path resolved from an `app://` URL; `isImagePath` exists but is not applied at that boundary. Fix the boundary, do not widen it.
- No network, no telemetry, no account: the plugin reads and writes the vault and its own `data.json`. A new dependency or remote call needs a stated reason.
- The plugin is desktop-only (`isDesktopOnly: true`) and relies on Obsidian popout DOM and Electron/`@electron/remote`. A missing API must degrade with a notice, not crash the plugin or Obsidian.

### Layout and commands

- A view is `core/views/`; a service `core/services/`; a pure helper `core/utils/`; a menu `core/menus/`; constants, enums and interfaces in their own folders. Imports use the `core/...` alias, never a long relative path.
- `npm run dev` (watch bundle), `npm run build` (`tsc -noEmit -skipLibCheck` + production bundle), `npm test` (unit + Vitest + Playwright), or the layers separately: `test:unit`, `test:e2e`, `test:visual`.
- Tests: `tests/e2e/*.test.ts` (Vitest + `happy-dom` + the Obsidian mock), `tests/playwright/visual.spec.mjs`, and the two Node scripts under `tests/`.

### Known traps

- `manifest.json` and `README.md` agree on Obsidian `1.5.0+`; the manifest is
  what Obsidian enforces, so keep both in step.
- `main.ts` `onunload()` calls `updateWorkspaceNotes` without awaiting it, so the save races Obsidian's shutdown; `destroyAllStickyNotes` clears `leafsList` and saves the empty list as its defined behaviour. Do not "fix" either by deleting note files.
- The release workflow runs `npm ci && npm run build` on a tag; it never runs the tests, so a green release is not a tested release.
- `tests/README.md` quotes 51 checks; that is a snapshot, not a guarantee. Run the suite instead of citing the number.

### Split plan

`core/views/StickyNoteLeaf.ts` (1,026) mixes four responsibilities. Split it into `core/views/sticky/StickyNoteWindow.ts` (BrowserWindow creation, focus, bounds, opacity, cascade), `core/views/sticky/StickyNoteAppearance.ts` (colours, text colour, opacity, CSS vars, frontmatter persistence), and `core/views/sticky/StickyNoteChrome.ts` (header/title, buttons, menus, inline title). `StickyNoteLeaf` keeps the lifecycle, `leafsList` and composition. Order: window first (self-contained Electron calls), then appearance, then chrome. Do not duplicate the static registry in any of the new files.

### Coding standard enforcement

- **repository root** — the [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html) — 2-space indent, 80 columns.
  The repository's own `.prettierrc` stays authoritative and is the configuration that enforces the standard.
- **core/enums/** — the [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html) — 2-space indent, 80 columns.
  The repository's own `.prettierrc` stays authoritative and is the configuration that enforces the standard.
- **tests/e2e/** — the [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html) — 2-space indent, 80 columns.
  The repository's own `.prettierrc` stays authoritative and is the configuration that enforces the standard.
- **repository root** — the [Google Markdown Style Guide](https://google.github.io/styleguide/docguide.html) — 80 columns.
  The repository's own `.markdownlint.json` stays authoritative and is the configuration that enforces the standard.

- **The standard governs new and changed code.** The existing tree is not reformatted in one sweep; that would bury the real change under noise. A file you touch becomes standard-conforming when you touch it.
- **A deviation is a decision, not an accident.** If the repository must differ from the standard — a generated file, a vendored tree, a third-party layout — say which, where and why, here.
### Size debt (last measured snapshot)

- **1 file(s) over the 1000-line ceiling.** Split by concern before extending any of them; the largest:
  - `core/views/StickyNoteLeaf.ts` — 1,026 lines
- Counts are a point-in-time snapshot. Re-measure with the project's own tooling before relying on a line count; no external size report is installed.

## 11. Documentation, memory and agent context

**Project documents at the repository root:** `README.md`.

The rules live here and in `docs/rules/`; the rest of the repository
has no documentation folder.

**Cursor rules:** `.cursor/rules/graphify.mdc`.

**Other agent contexts present:** `.github/copilot-instructions.md`.

**Where work is recorded.** Progress notes, audit results and decisions belong in the project's own documents, not in a chat transcript. If the repository has no such file yet, create one before the first change so the next session can resume without re-deriving the context. Update the same commit that changes the behaviour.

**Detail rules:** `docs/rules/` carries the long form of the rules this file
summarises — the twenty-five principles, the check of each and the size and
comprehension budgets. Read that file before planning a change to existing
code; the short form in this file is binding on its own.

## 12. Communication

- Keep reports concise and in the user's language. Lead with the outcome, then
  the evidence, then what is still open.
- Report results faithfully: what succeeded, what failed, what was skipped and
  what remains unverified. Do not pad with progress that did not happen.
- State the blocker and the specific decision or authorisation needed to
  clear it, rather than asking a vague question.
- Use the project's existing naming for files, branches, commits and status
  words. Do not invent a parallel vocabulary.

---

*This file is the single authoritative agent instruction file for
simple-sticky-notes. If another assistant-specific file (such as `CLAUDE.md` or
`GEMINI.md`) exists in this repository, it may only add assistant-specific
notes and point back here — it must never restate or fork these rules. When a
rule needs to change, change it here.*
