# Simple Sticky Notes

## What This Is

![Sticky Notes Cover](assets/repo-cover.jpg)

## Core Value

The documented behaviour of Simple Sticky Notes keeps working while the next milestone is planned.

## Requirements

### Validated

- ✓ The commands and entry points documented in `README.md` are the current baseline.

### Active

- [ ] Baseline the documented commands and entry points.
- [ ] Triage the concerns recorded in `.planning/codebase/CONCERNS.md`.
- [ ] Keep the codebase map accurate when the code changes.

### Out of Scope

- [ ] Work not described in `README.md` or the repository rules — confirm scope with the owner before adding it.
- [ ] Rewriting unrelated working code — record technical debt instead.

## Context

- The codebase map lives in `.planning/codebase/` (analysis date 2026-11-28).
- Stack: TypeScript 4.7.4 (devDependency); Strict-ish compiler settings in `tsconfig.json`: `noImplicitAny: true`, `strictNullChecks: true`, `isolatedModules: true`, `importHelpers: true`; `tests/**` and `vitest.config.ts` are excluded from `tsc`
- This onboarding set was derived from the existing README, repository rules and codebase map. Refine it with `/gsd-discuss-phase 1` before planning the first phase.

## Constraints

- **Stack**: TypeScript 4.7.4 (devDependency); Strict-ish compiler settings in `tsconfig.json`: `noImplicitAny: true`, `strictNullChecks: true`, `isolatedModules: true`, `importHelpers: true`; `tests/**` and `vitest.config.ts` are excluded from `tsc`
- **Rules**: follow `AGENTS.md`/`CLAUDE.md` and the files under `rules/` when they exist.
- **Verification**: run the commands the repository documents; do not invent a build or test command.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Start from the existing codebase map instead of a fresh interview | The repository already documents its surfaces and concerns | — Pending |

---
*Last updated: 2026-11-28 after GSD onboarding from the existing codebase map*
