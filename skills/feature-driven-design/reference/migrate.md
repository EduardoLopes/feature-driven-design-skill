# migrate — adopt the architecture in a brownfield codebase

Move an existing, painful codebase (`controllers/`/`services/`/`models/` by technical type, or a flat tangle) toward the guide **over time, without a rewrite**. The whole game is a ratchet: enforce on new code, migrate old code opportunistically, and let a half-migrated repo be a *stable* state. Where `map` produces the target picture, `migrate` produces the sequenced adoption plan.

## When to use

"We have a legacy app — how do we adopt this without stopping feature work?" · "Where do we even start?" · "How do we roll this out across the team gradually?"

## Read first

- **§M** — the migration sequence (this is the core text; read it fully).
- **§A10** — the boundary linter you'll run in report-only mode first. **§L** — the linter and its baseline option for the project's language.
- **§A5.4** — the pilot domain's public surface.
- **§A9.1** — framework-mandated route directories stay in place; the pilot's views are mounted from them, not moved with them.
- **§D1** — the pilot's answers to the guide's open choices go into `docs/adr/0000-conventions.md` (run `setup` after the pilot, or `setup --update`); **§A11** — a deviation that needs a paragraph gets its own numbered ADR.
- **§A5.3** — why you extract the shared kernel *last*, not first.

## Flow (the §M sequence, tailored to the repo)

1. **Wire the boundary linter first, in report-only mode.** Record every existing violation as a baseline (`dependency-cruiser --ignore-known`, or ESLint baseline tooling). From day one CI fails on **new** violations only. The N pre-existing forbidden imports become a ratchet — the number may only go down. (This is what makes §A10 adoptable without blocking every PR.)
2. **Carve out one pilot domain (strangler-fig).** Pick a feature that's *actively worked on* (so the structure pays rent immediately) with relatively clean edges — not the gnarliest module. Move it into `domains/<pilot>/` with the §A5.1 layout, define its public surface, route everything through it; old code keeps calling it through that surface.
3. **Let the pilot harden the conventions.** It surfaces your team's real answers to the guide's judgment calls (ports everywhere or same-domain adapter imports? where do query keys go?). Write those answers into the **conventions file (§D1)** via `setup` — with a numbered **ADR (§A11)** for anything that needs a paragraph — before scaling out.
4. **Migrate domain by domain, highest-churn first.** Code you touch weekly benefits immediately; dormant code can stay layered indefinitely. A half-migrated codebase with a ratchet is stable — some teams sit there for a year, deliberately.
5. **Extract the shared kernel last.** Resist seeding the global `core/` from the old `utils/`/`models/` — that just rebuilds the god-module with a new name (§A5.3). Let shared concepts earn promotion out of duplicated domain code.
6. **Flip the linter to blocking, rule by rule**, as each rule's baseline reaches zero — not all at once.

The same ratchet applies to every other rule (naming §D8, error translation §A8.1): enforce on new, migrate old opportunistically.

## Output

A repo-tailored adoption plan: the baseline-linter command to run now, a **named pilot domain with the reason it's the right first pick**, the first rule to drive to zero, and the **conventions file** (`setup`) seeded from the pilot's judgment calls, plus an ADR stub for any deviation that needs reasoning. Hand-offs: **`enforce`** to actually generate the linter/CODEOWNERS config, **`map`** for the target shape of each domain, **`scaffold`/`place`** while building the pilot.

## Never

- Recommend a big-bang rewrite or a freeze-and-restructure. The ratchet is the whole point.
- Seed the global `core/` from the old `utils/`/`models/` folders (§A5.3) — that recreates the god-module.
- Flip the linter to blocking on a rule whose baseline isn't yet zero — you'll block every PR and the team will disable it.
