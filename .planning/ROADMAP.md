# Roadmap: Simple Sticky Notes

## Overview

This baseline milestone makes the existing repository ready for planned work. Phase 1 verifies the documented behaviour and the codebase map; Phase 2 resolves or explicitly defers the concerns already recorded in the map. No new scope is invented.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

- [ ] **Phase 1: Baseline verification** - Confirm the documented commands and the codebase map still describe the repository.
- [ ] **Phase 2: Mapped concerns** - Resolve or explicitly defer the concerns in `.planning/codebase/CONCERNS.md`.

## Phase Details

### Phase 1: Baseline verification
**Goal**: The documented commands work and the codebase map matches the tree.
**Depends on**: Nothing (first phase)
**Requirements**: BASE-01, BASE-02, DOC-01
**Success Criteria** (what must be TRUE):
  1. Every command listed in `README.md` runs or is explicitly marked as unavailable with a reason.
  2. `.planning/codebase/` names the files and commands that exist now.
  3. `README.md` and the repository rules do not contradict each other.
**Plans**: 2 plans

Plans:
- [ ] 01-01: Run or audit the documented commands and record the result
- [ ] 01-02: Reconcile the codebase map and the repository docs with the tree

### Phase 2: Mapped concerns
**Goal**: Every mapped concern is closed with a change or deferred with a reason.
**Depends on**: Phase 1
**Requirements**: CONCERN-01, CONCERN-02, CONCERN-03
**Success Criteria** (what must be TRUE):
  1. Each mapped concern has a fix, a test, or an explicit deferral.
  2. The codebase map records the new state.
  3. The next milestone can be planned without re-reading the whole tree.
**Plans**: 3 plans

Plans:
- [ ] 02-01: Address: Settings reset on reload resurrects deleted default text colors
- [ ] 02-02: Address: Per-note side effects on every open write to the user's notes
- [ ] 02-03: Address: User-editable frontmatter keys can overwrite the user's own properties

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Baseline verification | 0/2 | Not started | - |
| 2. Mapped concerns | 0/3 | Not started | - |
