# enforce — make the boundaries mechanical

A rule that depends on developer memory has a half-life of months (Core Principle 6). Turn the guide's boundaries into tooling that fails CI: an import linter for the first four §A10 rules, a CI check over migrations for the fifth, `CODEOWNERS` per domain, and a pre-commit hook. Generate config the user can commit; don't just describe it.

## When to use

"Add rules so domains can't import each other" · "Set up dependency-cruiser / eslint-plugin-boundaries / import-linter" · "Make the architecture enforceable in CI" · "Add CODEOWNERS per domain."

## Read first

- **§D1 / the conventions file** — `app_logic_dir`, `sides`, `global_core`, `cross_domain_fk`, `linter` drive the generated patterns. Missing file → defaults, and say `setup` would make the config deterministic.
- **§A10** — the five rules to encode, `CODEOWNERS`, and pre-commit. This is the core text. **§L** — the linter for each language; **§L1** has the `dependency-cruiser` starting point, **§L4** the Rust check.
- **§A4, §A5.1, §A5.2, §A5.4** — the exact boundaries the rules express. **§A7** — the global-core import matrix (which global folders each domain layer may reach).
- **§S1, §L1** — in a monorepo, `exports` enforcement has real bypasses; keep the linter anyway.
- **§A5.5** — only in a sided repo (frontend + backend trees): the side-boundary rules to add.

## Flow

1. **Detect tooling & language** (conventions `linter` key first, then Setup table + lockfiles/CI config) and pick the enforcer:
   - **TypeScript/JS** → `dependency-cruiser` or `eslint-plugin-boundaries`.
   - **Python** → `import-linter` layered contracts.
   - **JVM** → ArchUnit (architecture rules as tests).
   - **Rust** → workspace crate-per-domain + a CI rule rejecting cross-domain `Cargo.toml` deps; within a single crate, a CI grep forbidding `use crate::domains::X` from outside `domains/X/`.
   - **Go** → `internal/` for the surface + a lint for cross-domain imports.
2. **Generate config encoding the five §A10 rules, in order:** (1) no cross-domain imports; (2) layer rules inside a domain (delivery ↛ infrastructure, `core/models/` imports nothing, `core/application/` may import own infra, infrastructure imports Domain only) **plus the §A7 global-core rows** — `core/models/` may reach only global `kernel/`/`types/`/`utils/`; delivery ↛ global `infrastructure/`; global `core/**` ↛ `domains/**`; (3) public-surface (delivery entry points → entry layer only; `core/` → composition root, tests and framework endpoint files such as loaders; `infrastructure/` internal except the composition root may construct adapters); (4) intra-delivery (`components/` ↛ `views/`/`layouts/`); (5) data ownership — since import linters can't see SQL, add a CI grep mapping tables to owning domains, one flagging cross-*domain* `REFERENCES` in migrations that are not on the declared-contract allowlist, and one flagging any cross-domain `ON DELETE CASCADE` whose allowlist entry does not mark the rows as having no lifecycle (§A5.2). Use the §L1 sample's shared `DELIVERY`/`APP` path lists so every rule lists the same folders and the `features/` sub-folders (§D10) are covered everywhere. **Sided repo (§A5.5):** add the side rules — `frontend/**` ↛ `backend/**` and vice versa; both may import the repo-level `core/kernel/`; the kernel imports neither side (in a monorepo, the same rules as `package.json` dependency checks). **Pattern hygiene:** `core/` exists at two scales — anchor domain-layer patterns at `^src/domains/[^/]+/core/` and global-core patterns at `^src/core/` so they never match each other (§D5, §A10). With `global_core: flat` there is no `src/core/`: name the root folders instead. After generating, confirm each rule matches at least one file — a pattern that matches nothing reports no violation.
3. **Add `CODEOWNERS`** with an entry per `domains/` directory (§A5.3) — the social analogue of the linter; makes the owning team's review mandatory.
4. **(Optional) naming check (§D8)** — a small custom ESLint rule or a regex CI check pinning the operation prefixes; or leave it to review.
5. **Add a pre-commit hook** (`lefthook` / `husky` / `pre-commit`) running the linters locally before CI.
6. **Brownfield?** Wire it report-only with a baseline first and hand the rollout to **`migrate`** (§M) — don't hard-block an existing repo on day one. **No `domains/` layout yet?** Then the no-cross-domain rule has nothing to bind to — say so plainly, encode the layer / public-surface / intra-delivery rules that *do* apply to the current structure, and recommend `map` (to find the target shape) or `migrate` (to establish domains) first. Don't silently drop the most important rule without flagging that it's pending.
7. **Run it once** and report the violation count.

## Output

The generated config file content (proposed, then written on confirmation), the `CODEOWNERS` additions, the pre-commit config, and a first-run violation summary with a recommendation: block now (clean repo) or ratchet via `migrate` (existing violations). In a monorepo, note explicitly that the linter stays even with `exports`.

## Never

- Rely on a package's `exports` map alone for boundary enforcement in a monorepo — the bypasses in §L1 (node10 resolution, `paths` aliases, test-runner aliases) defeat it.
- Hard-block a brownfield codebase from day one — baseline + ratchet (§M), or every PR fails and the team disables the rule.
- Encode the no-cross-domain rule but forget data ownership (cross-domain `FOREIGN KEY` only via the declared-contract allowlist; cross-domain `ON DELETE CASCADE` only when its entry marks the rows as having no lifecycle) — the linter can't see SQL, so the grep + allowlist is the only guard (§A5.2, §A10).
