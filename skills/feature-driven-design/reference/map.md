# map — whole-project current-vs-ideal + migration plan

Take an entire project (or `--path`), produce a structural overview of where it is today versus the ideal feature-driven shape, and a concrete, ordered migration plan to get there. With `--apply`, execute the plan safely. This is the project-scale command — for a single symbol use `place`, for a bounded diff/folder use `review`.

## Arguments

- **`--path <dir>`** — directory to analyze (e.g. `apps/web/src`, `packages/dashboard/src`). Defaults to `src/` under the cwd.
- **`--complex`** — treat all domains as complex: force the DDD split inside `core/` (`core/models/` + `core/<app-logic dir>/`), per-domain infrastructure subfolders, value objects in models, and active fat-domain decomposition (§D10). Without it, a simple slice keeps the §D4 minimum — delivery + one application function, no `core/models/`, no ports. An existing handler that does its own data access is a finding to fix (move the I/O into a use-case), not a shape to keep.
- **`--apply`** — actually perform the restructuring (create dirs, `git mv`, update imports). Without it, the command is report-only.

## Read first

- **§D1 / the conventions file** — the proposed structure uses the recorded `app_logic_dir`, `global_core`, `sides`, `tests`, `monorepo` choices. If the file is missing, apply defaults **and make "run `setup`" the first item of the migration plan**.
- **§A1** — don't over-architect: a five-screen CRUD app shouldn't be forced into the full structure.
- **§A1, §A4, §A5.1–§A5.5** — the target shape's rules; **§D3–§D4** — its folder layout and `core/` split (§D4.1 for frontend server-state placement; §A7 for what each layer may import from the global core).
- **§D10** — fat / nested domains. **§D5** — global folders. **§A9 / §A9.1** — routing as composition root; framework-mandated route directories stay put.
- **§A10** — the boundary rules to detect against. **§M** — if you recommend a phased ratchet, hand the deep version to `migrate`.

## Flow

### 0 — Resolve the target
Confirm the `--path` (or default `src/`) actually exists before anything else. If it doesn't, **don't fabricate a tree** — detect the real source root (`src/`, `app/`, `apps/*/src`, `packages/*/src`), name what you found, and confirm with the user; if nothing looks like a source root, ask for the path. A report invented for a path that isn't there is worse than no report.

### 1 — Detect the framework
Find the nearest `package.json` / `Cargo.toml` / `go.mod` / `pyproject.toml` (relative to the path) and resolve the framework, the app-logic folder name, file extensions, and report terminology via the **SKILL.md Setup table** (the single authoritative copy). Multiple frameworks (e.g. Astro + React) → prefer the primary UI framework.

### 2 — Analyze the current structure
Map the directory tree. Identify feature/domain dirs (even if named `features/`/`modules/`), component dirs, hooks/composables, **hand-written vs generated** API clients (Orval, OpenAPI Generator, GraphQL Codegen, tRPC, RTK Query), utils/services, route definitions (config- or file-based — note which directories the framework *mandates*, e.g. Next.js `app/`, SvelteKit `src/routes/`, Nuxt `pages/`; §A9.1), stores, types, assets, and test locations. Detect the guide's anti-patterns: domain-level barrel files (§D9.1), **cross-domain imports**, stateful logic in `utils/`, horizontal layering instead of feature slices, business logic in components, single-feature global components, fat route files, ephemeral UI state in a global store, primitive obsession, fat domains, and **nested `domains/`**.

### 3 — Produce the 7-part report
- **3.1 Context** — detected framework, app-logic naming, target path, and the conventions source (`docs/adr/0000-conventions.md` schema N, or "none — defaults").
- **3.2 Current Structure Overview** — the existing tree (abbreviated for large projects; top one or two levels).
- **3.3 Identified Domains** — the business features found; for each, where its code currently lives (possibly scattered) and what pieces it has. If the project is horizontally layered, infer domains from routes/page components/logical groupings.
- **3.4 Anti-Patterns Found** — each with file path(s), why it's a problem, and the violated §.
- **3.5 Proposed Structure** — the ideal tree (box-drawing characters), applying §A5.1–§A5.3 (domain layers) laid out per §D3–§D4, §D5 (globals), §A9 (routing), §D10 (fat domains). `--complex` enforces the `core/` DDD split + value objects. Framework-mandated route directories stay exactly where they are and appear in the tree as the entry layer that imports domain `views/`/`actions/` (§A9.1, §L3) — never propose moving them into `domains/`. Show the dependency flow `delivery → core/<app-logic dir>/ → core/models/`, `core/<app-logic dir>/ → infrastructure/`, and `infrastructure/ → core/models/` (ports).
- **3.6 Migration Plan** — a numbered, concrete sequence tagged **Create / Move (from → to) / Rename / Split / Delete / Update-imports**, ordered to minimize breakage (create dirs first, move files, update imports last).
- **3.7 Reminders** — a short checklist of the guide's key rules for the team.

### 4 — Implement (only with `--apply`)
**Show the full plan and get explicit confirmation before any change.** Then: create directories → `git mv` files (preserve history; framework-mandated route directories are never moved — §A9.1) → update imports everywhere (search old paths, replace) → remove flagged barrels (keep a monorepo package's single entry point) → add the §D3 `README` per new domain. Safety: never delete a file other code imports before updating importers; run the project's typecheck/build after; **on any failure, stop and report** rather than pressing on.

## Output

The 7-part report (report-only), or — with `--apply` — the confirmed plan plus the executed moves and verification result. Recommend the natural follow-ups: **`enforce`** to lock the new boundaries with a linter, **`migrate`** if the project is large and wants a gradual ratchet instead of a big move.

## Never

- Move or delete anything without showing the plan and getting explicit confirmation.
- Delete a file that's still imported before its importers are updated.
- Force the full layered split onto simple CRUD domains unless `--complex` is set (§A1, §D4).
- Propose moving a framework-mandated route directory (`app/`, `pages/`, `src/routes/`) into `domains/` (§A9.1).
