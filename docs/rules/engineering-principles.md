# Engineering principles (25)

> Moved out of `AGENTS.md` on 2026-11-13, unchanged. `AGENTS.md` keeps the index
> and the invariant rules; this file carries the detail of one topic. Read it
> when its rule applies.

## Core engineering principles

1. **Single Responsibility (SRP).** Every function, class, service, module and
   file has one focused reason to change. Do not mix UI, persistence,
   calculations, network access and business rules in the same unit.
   *Check:* Name the single reason this unit would change. If you need "and",
   split it.

2. **Separation of Concerns.** Keep presentation, orchestration/state, domain
   rules, data access, platform integration and external APIs in separate
   layers. A layer may call the layer below it; it may not reach around it.
   *Check:* Can you name each layer and say what it must not know about?

3. **Low Coupling.** Modules interact through narrow, explicit boundaries.
   Replacing a payment, auth, storage or provider adapter must not require
   rewriting the screens that use it.
   *Check:* If you swap one dependency, how many other files change?

4. **High Cohesion.** Closely related logic and state live together in the
   module responsible for them. Avoid grab-bag utility files that collect
   unrelated helpers.
   *Check:* Could this function move to another module without breaking it?

5. **Dependency Inversion.** High-level rules depend on stable interfaces at
   real substitution and test boundaries. Do not invent an interface purely for
   style — an interface with a single implementation and no test seam is noise.
   *Check:* Does each interface have at least two real uses, or a test seam?

6. **Open/Closed.** Established extension points absorb new capabilities
   without repeated edits to stable core behaviour. Do not build a speculative
   plugin system for a requirement that does not exist yet.
   *Check:* Can a new variant be added without editing the core?

7. **DRY.** Centralise genuinely identical rules, validation and contracts.
   Coincidentally similar code in different domains stays separate — merging it
   creates a shared module that both sides then have to fight with.
   *Check:* Is this duplication of *rules*, or only of *shape*?

8. **KISS.** The smallest readable, correctly tested solution beats generic
   machinery. Prefer a plain function over a framework unless the framework is
   already in the project's dependency set.
   *Check:* Could a newcomer understand this in one reading?

9. **YAGNI.** Implement current requirements and existing expected behaviour.
   No speculative options, flags, abstractions or "future-proof" layers.
   *Check:* Is there a concrete requirement behind this code today?

10. **Composition over Inheritance.** Prefer small collaborators, injected
    services and composed widgets over deep hierarchies. Use inheritance only
    when it genuinely clarifies the domain.
    *Check:* Would composition express this without a base class?

11. **Fail Fast.** Reject invalid states, inputs and configurations early, at
    the boundary that can name the problem. Surface actionable, localised
    errors. Never swallow a failure, never fake success.
    *Check:* Does an invalid input produce a specific message, not silence?

12. **Design by Contract.** Make inputs, outputs, nullability, pre- and
    postconditions, error semantics, async cancellation and ownership explicit
    at every module boundary. Protect the contract with a real test.
    *Check:* Could a caller use this without reading its implementation?

13. **Explicit State Management.** One authoritative owner per state concern.
    Model loading, empty, success, failure and cancellation explicitly.
    Prevent stale UI and duplicated state.
    *Check:* Can you point at the single place this state lives?

14. **Cancellation & Resource Lifecycle.** Close streams, subscriptions,
    controllers, listeners, transactions, sockets and device/plugin handles
    correctly. Cancel outdated requests when a newer one supersedes them.
    *Check:* Who disposes this resource, and on which path?

15. **Idempotency & Retry Safety.** Retries, syncs, imports, payments, webhooks
    and agent actions must not duplicate records, double-debit, or undo earlier
    work. Identify and test the safe retry boundary.
    *Check:* What happens if this runs twice with the same input?

## Security, quality and operability principles

16. **Security by Default.** Least privilege, validated input at every trust
    boundary, parameterised queries, safe defaults, secrets only in the
    environment. No secret in the repository, logs, fixtures, build output or
    generated artifacts.
    *Check:* Where does every secret in this feature come from, and who can
    read it?

17. **Privacy & Data Minimization.** Collect the minimum personal data needed,
    keep it only as long as needed, and never place personal data in logs,
    telemetry, error messages, screenshots or test fixtures. Consent is
    explicit and revocable.
    *Check:* Would you be comfortable if this exact data appeared in a bug
    report?

18. **Test Pyramid & Regression Discipline.** Unit tests for logic, integration
    tests for contracts and adapters, end-to-end tests for the few critical
    user flows. New behaviour ships with a test. A bug fix ships with a test
    that failed before the fix.
    *Check:* Which layer does this test belong to, and does it fail without the
    fix?

19. **Accessibility & Inclusive UI.** Semantic elements, keyboard operability,
    visible focus, sufficient contrast, text scaling without clipping, screen
    reader labels, reduced-motion support, and correct behaviour for every
    supported locale including RTL.
    *Check:* Can this screen be completed with a keyboard alone and with 200%
    text?

20. **Performance & Resource Budgets.** Measure before optimising. Know the
    budget (response time, memory, bundle size, query count) and keep the check
    in CI. Optimise the measured bottleneck, not the imagined one.
    *Check:* What is the budget for this path, and where is it enforced?

21. **Observability & Diagnosability.** Structured logs with enough context to
    locate a failure, stable error semantics, no silent catch blocks, and a
    correlation identifier across a request's lifetime. If an operator cannot
    tell what happened, it did not happen.
    *Check:* Given only the logs, can you explain this failure?

22. **Dependency & Supply-Chain Hygiene.** Pin and review every new
    dependency; justify it, check its licence, and keep it updated. Never add
    a second formatter, linter or test runner to a repository that already has
    one. Never commit build output, logs or downloaded binaries.
    *Check:* Does this project already have a tool that does this job?

23. **Documentation as Code.** Documentation lives next to the code it
    describes and is updated in the same change as the behaviour. A rule that
    contradicts the implementation is a defect in the rule. Prefer diagrams and
    runnable examples over prose that drifts.
    *Check:* Would this document still be true after today's change?

24. **Compatibility & Migration Safety.** Schema, API, config and on-disk data
    evolve with a migration path that is backward compatible or explicitly
    versioned. Migrations are reversible or safely repeatable. Deprecations have
    an announced end, not a silent break.
    *Check:* Does this change break an existing user, an existing record or an
    existing client?

25. **Modularity & Comprehension Budgets.** A file, a function and a module are
    read in one pass by a person and by an agent. Keep a handwritten source
    file under 400 lines and never above 1000; keep a function under 50 lines,
    nesting at most 3 levels, cyclomatic complexity at most 10 and cognitive
    complexity at most 15. One file owns one public concept and its name says
    which. Generated, vendored and data files are exempt and are marked as such.
    *Check:* Can this unit be read end to end without scrolling past a thousand
    lines — and does its name still describe everything in it?

## Size and comprehension budgets

| Unit | Target | Review band | Hard ceiling |
| --- | ---: | ---: | ---: |
| Handwritten source file | 400 lines | 401–600 | 1000 lines |
| Function or method | 30 lines | 31–50 | 50 lines |
| Nesting depth | 2 | 3 | more than 3 |
| Cyclomatic complexity | 8 | 9–10 | more than 10 |
| Cognitive complexity | 10 | 11–15 | more than 15 |

- **Why the ceiling exists.** A file of about a thousand lines is 10–15k
  tokens. A person can no longer hold it, and an agent can no longer hold it
  together with the rest of the task; accuracy drops and edits land in the
  wrong place. The ceiling is where that failure becomes predictable, not a
  preference about style.
- **Split by responsibility, never by line count.** A file is split along a
  seam that already exists: one class per file, one handler per operation, one
  step per function, one concern per module. `part1.ts` / `part2.ts`, a split
  at line 500, or a file that still exports six unrelated things is not a
  split — it is the same file with two names.
- **The hierarchy is the split line.** Directory → module → file → type →
  function. A directory lists its modules; a file lists its types; a type
  lists its methods. When a file exports more than one public concept, that is
  the seam. When a function needs a section comment to explain its second
  half, that is the seam.
- **Keep the seams stable.** The public API stays the same across a split
  where it can; the tests move with the code they test; the split is its own
  work unit with the tests run before and after. Do not reformat, rename or
  "improve" anything else in the same change.
- **Never** leave a `part1`/`part2` pair, split a coherent data table, or push
  the problem into a `utils` file that everything imports.
- **Reading a file that is already over the ceiling.** Map it before you read
  it: list its symbols (`grep -n '^class \|^def \|^function \|^export \|^func '`),
  read the slice the task needs, and do not try to hold the whole file in the
  same pass as the rest of the work. If the unit touches the file, the split is
  part of that unit.
- **Exempt:** generated files (`*.g.dart`, `*.gen.*`, `*_pb2.py`,
  `*.designer.cs`), vendored or upstream code, migrations and data tables. The
  generator owns their size; the exemption is written down, not assumed.
- **Debt is measured, not estimated.** Measure the file with the project's own
  tooling; no external size report is installed here. A file over the ceiling
  is split as part of the next work unit that would otherwise extend it, and a
  new file is never born over the ceiling.

The basis is not invented here: Parnas on information hiding, Ousterhout's
*deep modules*, the Google style guides on short functions, McCabe's
cyclomatic complexity and SonarSource's cognitive complexity. The numbers above
are this machine's choice; the direction is theirs.
