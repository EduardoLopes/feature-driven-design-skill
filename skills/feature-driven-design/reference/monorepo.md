# monorepo — scale domains into packages

When a workspace (Turborepo, Nx, pnpm/yarn workspaces, Cargo workspaces) is warranted, the guide's concepts map to physical packages: a domain → a package, the global folders → their own packages. The structure is the easy part; the day-two operational decisions are what bite. Don't package by reflex — extract for genuine independent reuse, an independent release cadence, or resolver-enforced isolation (§S3).

## When to use

"Split our domains into packages" · "Move to Turborepo/Nx" · "Should `core/ui` be its own package?" · "How do we set up tsconfig / exports across the workspace?" · scaling an app that has outgrown a single `src/`.

## Read first

- **§D1 / the conventions file** — `monorepo.exports`, `monorepo.tsconfig`, `sides`: pick once, record via `setup --update` if not yet there.
- **§S1** — what package isolation gives you, and **§L1** — its bypasses in TypeScript (node10, `paths` aliases, test aliases); keep the §A10 linter anyway.
- **§S2** — the global core → packages (`core/ui` → `@org/ui-kit`, `core/infrastructure` → `@org/infrastructure`, `core/kernel` → `@org/kernel`).
- **§A5.5** — repos with both a frontend and a backend: sides map first (one app package per side, side-scoped domain packages, kernel as a package).
- **§S3** — when *not* to extract, internal vs. published packages, circular and undeclared dependencies. **§L1** — the TypeScript side: tsconfig source vs. compiled, `workspace:*`, undeclared-dependency tools. For another language, apply §S3 with that ecosystem's own tools.
- **§D9.2** — the monorepo public-surface choice (single entry vs. subpath exports). **§A10** — the boundary linter that must survive the move. **§A6.3** — bridging adapters between domain packages live in the app package, never in a domain package.

## Flow

1. **Confirm packaging is warranted** (§S3). Independent reuse, independent release, or resolver isolation — not "the folder is big" and not code used in one place. If none apply, a folder is fine.
2. **Map the layout:** domains → `packages/domains/<x>`; the global core → its packages (§S2); deployable apps (composition roots) → `apps/<name>/` — wiring only, the only packages that may depend on every domain (§A9, §S). Domain packages depend on the global-core packages (`@org/kernel`, `@org/ui-kit`, …), **never on each other**. When the repo has both a frontend and a backend (§A5.5): one app package per side (`apps/frontend`, `apps/backend` — context names allowed for more sides), domain packages are **side-scoped** (a package belongs to one side; no cross-side package deps), and `@org/kernel` is the only package both sides may depend on.
3. **Pick ONE public-surface style workspace-wide (§D9.2):** single entry (`exports: { ".": … }`, small barrel) or explicit subpath exports (`"./models"`, `"./application"`, better tree-shaking). Don't mix styles. Either way the app package needs the adapters to wire them, so export them too and let the linter restrict who imports them.
4. **Pick ONE tsconfig strategy — the halves don't mix (§L1, TypeScript only):** *source packages* (`exports` → `src/`, no `composite`, bundler compiles, incrementality from task caching) **or** *compiled packages* (build to `dist/`, `exports` → built artifacts + `types`, project references + `composite: true`). Mixing them is the "works in the editor, fails in CI" bug.
5. **Internal vs. publishable:** mark internal packages `"private": true` with an `@internal/*` naming convention; depend via **`workspace:*`** (not a bare `"0.0.0"` semver range — that can resolve from the public registry under modern pnpm, a dependency-confusion vector). Publishable packages get real semver + changelogs + stricter API discipline.
6. **Keep enforcement (§A10 + §S3):** the boundary linter stays (resolver bypasses, §L1); add circular-package-dep checks (dependency-cruiser / Turbo task graph) and phantom-dependency enforcement (pnpm strict layout / Yarn PnP, or `depcheck`/`knip`). Hoist eslint/prettier/TS to the root; keep runtime deps local.
7. **Wire the task graph** (Turborepo/Nx) for build + test caching and a per-package typecheck task.

## Output

The proposed package layout, the chosen public-surface and tsconfig strategies **with the reason**, the key `package.json`/`tsconfig` snippets, and the enforcement carry-over. Cross-link **`enforce`** for the boundary-linter config itself.

## Never

- Mix the two tsconfig halves (project references pointing at raw-`src/` packages, or bundlers consuming `dist/`-only packages without builds in the graph) — §L1.
- Use a bare semver range for an internal package — use `workspace:*` (§L1).
- Package a folder used in exactly one place, or extract just because it's big (§S3).
- Drop the §A10 linter assuming `exports` enforces the boundary — it doesn't, fully (§S1).
