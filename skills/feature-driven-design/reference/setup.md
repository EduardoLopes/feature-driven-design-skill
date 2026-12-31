# setup — record the project's code-design conventions once

The architecture is fixed (§A2), but folder names, naming, placement and error style are choices the guide leaves open on purpose (§D1). `setup` detects what the repo already answers, asks the user only the true judgment calls — each with the guide's default marked — and writes the result to **`docs/adr/0000-conventions.md`**: a YAML decisions block every other command reads first, plus prose for the reasons. After `setup`, no command re-asks; agents and humans follow the same rules.

Aliases: `init`, `configure`, `conventions`.

## When to use

"Set up the code-design conventions for this repo" · "Which folder names / error style should we use?" · the no-argument invocation on a repo with no conventions file · after `migrate`'s pilot surfaces the team's answers (§M step 3) · `setup --update` after the guide grows new keys.

## Arguments

- **`--path <dir>`** — the project root to configure (defaults to cwd). In a monorepo, run once at the workspace root; side- or package-specific overrides go in the prose, not in a second file.
- **`--update`** — the file exists: ask only the keys missing from it (compare its `schema` to the current one in §D1), keep every existing answer, and drop retired keys (`collapsed_slices`, retired in schema 2) with a one-line note.
- **`--defaults`** — write the guide's defaults for everything not detectable, ask nothing. For CI bootstrap or a quick start; say plainly that the user should review the file.

## Read first

- **§D1** — the file's purpose, the full key list with allowed values, and the three rules (conventions override defaults, never rules; read first; detect before asking). This is the core text.
- **§A11** — a substantial deviation earns a numbered ADR linked from the conventions file.
- The sections behind each key, only as needed to phrase a question: §D4 (`app_logic_dir`), §D5 (`global_core`), §D2 (`casing`), §A5.5 (`sides`), §D4 (`ports`), §D7 (`error_mechanism`), §A8.1 (`invariant_status`), §D6 (`actor`), §A6.1 (`query_keys`), §A5.2 (`cross_domain_fk`), §D11 (`tests`), §D3 (`domain_readme`), §D8 (`find_verb`), §D9.2 (`monorepo.exports`), §L1 (`monorepo.tsconfig`, TypeScript only), §L (`linter`).

## Flow

1. **Look for an existing file.** `docs/adr/0000-conventions.md`. If present and no `--update`, show the current block and ask whether to revise or stop. If the repo has other design notes (`docs/`, a `CONTRIBUTING.md` section, a `.feature-driven-design.yaml` from an older setup), read them as *evidence* for step 2 — the conventions file is the single home for these choices; don't create or maintain a second one.
2. **Detect everything detectable** (Setup table + the repo): `framework` and `app_logic_dir` from the manifest; `casing` from a sample of existing files; `sides` from the tree (`frontend/`+`backend/`, `src/`+`src-tauri/`, `apps/*`); `linter` from `.dependency-cruiser.*`, `eslint` boundaries config, `[tool.importlinter]`, ArchUnit tests; `monorepo` from workspace files, existing `exports` maps and `composite`/`references` in tsconfigs; `error_mechanism` from a grep for `Result<`/`neverthrow`/`fp-ts` vs thrown domain errors; `tests` from where tests already sit (`language-default` when the toolchain fixes the place, e.g. Go or the JVM); `cross_domain_fk` from migrations. State each detected value with its evidence ("`hooks` — `react` in package.json").
3. **Ask the judgment calls, batched, defaults first.** Use the question tool, at most four questions per round, roughly in this order — skip any key already detected or already in the file:
   - Round 1 (shape): `global_core` · `sides` (confirm) · `tests`
   - Round 2 (dependencies): `ports` · `query_keys` (FE) or `cross_domain_fk` (BE) · `actor` · `linter` (confirm)
   - Round 3 (errors & naming): `error_mechanism` · `invariant_status` · `find_verb` · `domain_readme`
   - Round 4 (monorepo, only if one): `monorepo.exports` · `monorepo.tsconfig`
   Each option states the guide's default with "(Recommended)" and cites the section. Never present a value the guide does not offer; new options are a guide change, not a convention.
4. **Collect a one-line reason for every non-default answer.** If the reason is more than a line, offer to draft a numbered ADR (§A11) and link it.
5. **Write `docs/adr/0000-conventions.md`** in this shape (create `docs/adr/` if missing; never overwrite a non-0000 file). Omit keys that do not apply to the project — `query_keys` without a frontend, `monorepo.tsconfig` outside TypeScript:

   ````markdown
   # ADR 0000 — Project conventions (living record)

   Status: living — edited in place; history is git's. Schema: 2. Guide: feature-driven-design §D1.

   ```yaml
   schema: 2
   framework: react
   app_logic_dir: hooks
   …every key from §D1 that applies, detected or answered…
   ```

   ## Deviations from the guide defaults
   - `ports: everywhere` — we swap persistence backends per tenant; see ADR 0003.

   ## Notes
   - Composition root: `src/app.tsx`. Framework-mandated dirs: none.
   - Detected values: framework (package.json), casing (sampled 40 files), linter (.dependency-cruiser.cjs).
   ````

6. **Hand off.** If `linter` is set but no config exists → recommend `enforce` (it generates patterns from this file). If `domains/` doesn't exist → `map` or `migrate`. Print the path and a one-line summary of the non-default choices.

## Output

The detected values with evidence, the questions asked (with the chosen answers), the written file's path, and the hand-off recommendation. With `--update`: the keys added. With `--defaults`: the file plus an explicit "review these N defaulted values".

## Never

- Ask a question the repo already answers — detect first (§D1 rule 3).
- Offer an option the guide does not list, or let a convention loosen a Part I rule (§A1's six) — tightening one is fine — that is a numbered ADR plus a lint allowlist, not a convention (§D1 rule 1).
- Overwrite an existing `0000-conventions.md` without showing the diff and getting confirmation; never touch any other ADR.
- Write the file without the `schema` key — `--update` depends on it.
