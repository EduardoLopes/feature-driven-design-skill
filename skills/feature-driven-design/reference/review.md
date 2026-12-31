# review — audit a bounded scope against the guide

Judge code the user hands you — a diff, a file, a folder, a branch — against the guide, and report findings by severity, each citing a section and a `file:line`. You are evaluating what's there, not redesigning the tree (that's `map`). With `--fix`, apply the smallest change that restores each rule and verify.

## When to use

"Review my branch before I open the PR" · "Does this module follow the design guide?" · "Check this folder for boundary violations" · a focused audit of existing code.

## Read first

- **§D1 / the conventions file** — grade against the project's recorded choices (`error_mechanism`, `ports`, `tests`, `app_logic_dir`, …), not the guide defaults. A choice the file records is never a finding; a rule it cannot switch off (§A10) still is.
- **§A4** — the layers + dependency rule (most violations are layer-skips). **§A7** — which global-core folders each layer may import.
- **§A5.1–§A5.3, §D3–§D4** — domain layers and folders, `core/` split (§D4.1 for the frontend server/UI-state split), the no-cross-domain rule, bounded contexts / shared kernel.
- **§D8 / §D8.1** — operation naming and per-layer name shapes. **§A5.4** — public-surface violations; **§D9.1** — barrels. **§D10** — fat / nested domains.
- **§A8** — error boundaries (untranslated infra errors, dropped cause chains, dual writes); **§D7** — the error mechanism (mixed mechanisms).
- **§A9 / §A9.1** — business logic leaking into route/action/loader files.
- **§A10** — the five boundary rules, as the checklist spine.
- **§D11** — only if tests are in scope.
- **§L** — the notes for the project's language or framework.
- **§A11** — so you don't flag a *recorded* deviation as a bug.

Read only what a small diff touches; read the fuller set for a whole-folder review.

## Severity rubric

The part letter sets the ceiling: a broken **§A** rule with no §A11 ADR covering it is Blocking; a **§D** finding is graded against the conventions file (not the guide default) and never rises above Major.

| Severity | Meaning |
|---|---|
| **Blocking** | A §A10 absolute is broken with no ADR covering it: cross-domain import, layer-skip to infrastructure, public-surface breach, intra-delivery breach, cross-domain table access / undeclared FK. Also: business rules in a route/action/loader file (§A9), or a security-relevant one such as an unauthenticated Server Action (§A9.1). |
| **Major** | A judgment-call rule broken in a way that creates real coupling or hides failures: DTO used as domain model or laundered with `as` (§D4), server-state fn welded into a hook or hook in `infrastructure/` (§D4.1), untranslated infra error or dropped cause (§A8.1), mixed error mechanisms (§D7), dual-write publish (§A8.3), premature shared abstraction (§A5.2–A5.3), fat domain hiding two contexts (§D10). |
| **Minor** | Right layer, wrong home or name: folder placement inside the correct layer, non-§D8 verb, §D8.1 shape mismatch, primitive obsession on a value that already has a validation site (§D4). |
| **Nit** | Style: file casing (§D2), ordering, comment wording. Never lead with these. |

A finding that an ADR (§A11) explicitly covers is not a finding — list it under "recorded deviations" instead.

## Flow

1. **Establish scope.** A diff, a file, or a folder. For a branch, find the base first: `git merge-base HEAD <default-branch>` (detect the default branch from `origin/HEAD` or ask), then `git diff <base>...HEAD`. State what you're reviewing.
2. **Find the recorded decisions before judging.** Load `docs/adr/0000-conventions.md` (§D1) and state which conventions you grade against. Then look for numbered ADRs in `docs/adr/`, `adr/`, `ARCHITECTURE.md`, `DECISIONS.md`, and any lint allowlist/baseline file (`.dependency-cruiser-known-violations.json`, `.eslintrc` overrides) so you know which exceptions are deliberate (§A11).
3. **Map each piece to its layer** so you can see the arrows it should and shouldn't cross.
4. **Walk the rules**, recording each violation as `severity · §X.Y · path:line · why · smallest fix`. Prioritize the §A10 absolutes (cross-domain import, layer-skip, public-surface breach, intra-delivery, cross-domain FK), then the judgment calls (DTO≠domain model, server/UI-state split, primitive obsession, fat domain, naming). Grade with the rubric above.
5. **Separate real problems from nits.** A genuine boundary breach outranks a casing quibble. Note where **duplication is the right answer** over a premature shared abstraction (§A5.2–A5.3) — don't recommend extraction by reflex.
6. **Respect ADRs (§A11).** A documented, deliberate deviation is an accepted exception — surface it as such, don't report it as a defect.
7. **`--fix` (optional).** Apply the smallest change per finding (`git mv` for moves; update importers before deleting anything), then run the project's typecheck/lint/build and report results.

## Output

First line: `conventions: docs/adr/0000-conventions.md (schema 2)` or `conventions: none — guide defaults`. Then findings grouped **Blocking / Major / Minor / Nit**, each on one line:

> **[Blocking]** Cross-domain import — §A5.2 — `src/domains/orders/core/application/place-order.ts:12` — imports `@/domains/identity/...`; promote the shared id to `core/kernel/` or inject at the composition root.

Then a **prioritized fix list** (Blocking first), and a short **"what's already right"** so the review isn't only negative. When `--fix` ran: the changes made + verification outcome.

## Never

- Report a finding without a `§` **and** a `file:line` — an unlocated claim isn't actionable.
- Flag as a finding a choice the conventions file records (e.g. `ports: on-demand` makes a use-case importing its own adapter correct, not a smell) — §D1.
- Grade a §A10 absolute below Blocking, or a casing quibble above Nit — the rubric is the contract with the reader.
- Flag an ADR-recorded deviation (§A11) as a violation.
- Flag a loader or other framework endpoint file for importing a use-case or a model — §A5.4 allows it. Importing `infrastructure/` from one is the breach, unless the file is the composition root.
- Redesign the whole project tree or emit a migration plan — escalate to `map` if the scope is really the whole codebase.
- Recommend extracting a shared abstraction when a second copy is the cheaper, safer answer (§A5.2).
