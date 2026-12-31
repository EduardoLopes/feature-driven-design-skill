# scaffold — lay out a new domain / feature module

Stand up a new bounded context (`src/domains/<feature>/`) with exactly the folders it needs and nothing it doesn't — the delivery surface, the `core/` brain it has earned, the infrastructure adapters, the public surface, and the composition-root wiring. Start with the **minimum slice** and add each further piece when the feature needs it (§D4).

## When to use

"Set up a new `billing` domain" · "Start the checkout feature" · "Create the module for branch management" · any greenfield feature or a clean home for behavior that doesn't have one yet.

## Read first

- **§D1 / the conventions file** — folder names (`app_logic_dir`, `global_core`), `casing`, `tests`, `domain_readme`, `ports`: scaffold with the recorded choices. No file → guide defaults, and recommend `setup` after.
- **§A5.1 + §D3** — the domain's layers and folder map (delivery / core / infrastructure / types / translations / utils / tests / optional `README`); create folders **only when needed**.
- **§D4** — what goes inside `core/` (models vs application), ports & adapters, the minimum slice and what triggers each further piece; **§D4.1** for a frontend domain's server-state split.
- **§A5.4 / §D9.2** — the public surface: in a single-package project, **no domain-level barrel** — consumers import directly and a linter guards the boundary; in a monorepo, `exports` (single entry or subpaths).
- **§A9 / §A9.1** — the composition root mounts the domain's delivery entry points and injects its adapters; the route file wires, it does not compute; framework-mandated route dirs stay where they are.
- **§A5.3 / §D10** — confirm this is *one* bounded context, not two wearing one name.
- **§D2, §D8, §D8.1** — file casing, operation-verb naming, and per-layer name shapes.
- **§A6.3** — only if this is a multi-domain *process*: a saga/workflow is its own peer domain, and its bridging adapters live at the composition root.
- **§A5.5** — only in a sided repo (frontend + backend trees): the domain scaffolds inside one side's tree.

## Flow

1. **Confirm the boundary.** Is this one bounded context, or are there two concepts hiding here (§A5.3)? If it could plausibly own two different models or be owned by two teams, propose peer domains instead (§D10 Approach 1). Ask once if genuinely unsure.
2. **Detect the framework** (conventions file first, then the Setup table) → fix the delivery folders (`views/`+`components/`+`layouts/` FE, plus `actions/` in RSC apps, or `controllers/`/`resolvers/`/`handlers/`/`ipc/` BE/native) and the app-logic folder name (`hooks`/`composables`/`application`). In a sided repo (§A5.5), also detect the **side**: the new domain lives inside `frontend/domains/` or `backend/domains/` (never a mixed FE+BE domain folder); if the feature spans both sides, scaffold two domains — one per side — sharing only contracts via the repo-level `core/kernel/`.
3. **Start minimal.** A simple slice is two files: a delivery entry point and one application function that may use the db/http client directly — no `core/models/`, no port, no repository class. Add those **only when the feature has real rules to protect** — don't stamp empty ceremony folders. Never collapse further to a handler that does its own data access; it breaks §A4 rule 1, and a small slice does not justify an exception (§D4, §A11).
4. **Stub the spine** when warranted: one use-case in the application layer; the **adapter** it calls in `infrastructure/`; and a **port** in `core/` (e.g. `BranchRepository`) when `ports: everywhere` is recorded or the slice needs a test double or a second implementation (§D4). Respect the layer rules as you wire (domain imports nothing; application may import its own infra).
5. **Declare the public surface (§A5.4)** and **show the composition-root wiring (§A9)** — construct the adapter, inject it into the use-case, mount the delivery entry point. No business rules in the route file.
6. **Write the files** (when asked to apply) and add the short domain **`README.md`** from §D3: the domain's purpose, its invariants, and its public surface. Then verify with the project's typecheck/build.

## Output

A proposed directory tree (one-line note per folder explaining why it exists), the declared public surface, and a wiring snippet for the composition root. When applying: the created files + a verification step. Keep the tree honest to step 3 — show only the folders the feature actually needs.

## Never

- Nest `domains/` inside `domains/` — use peer domains or internal `features/` (§D10).
- Create `core/models/`, ports or repository classes for a trivial CRUD slice that has no invariants — the minimum slice is a delivery entry point and one application function (§D4).
- Add a domain-level `index.ts` barrel in a single-package project (§D9.1).
- Put any business rule in the route/composition-root file (§A9).
