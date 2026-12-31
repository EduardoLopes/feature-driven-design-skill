---
name: feature-driven-design
description: Apply, place, scaffold, review, or restructure feature code under a Vertical Slice Architecture + Domain-Driven Design model — the same philosophy for frontend, backend, desktop, or monorepo code. Use whenever the user is deciding where a file/hook/type/adapter belongs, choosing or recording a project's code-design conventions, organizing or auditing code by feature, designing error and transaction boundaries, enforcing domain boundaries, migrating a legacy codebase, or scaling domains into monorepo packages. Triggers on "feature-driven", "vertical slice", "VSA", "DDD", "domain layer", "bounded context", "where should this go/belong", "is this following the architecture/design guide", "analyze/restructure this project against the guide", "frontend code design", or any request to organize, refactor, audit, or lay out code by feature. Not for pure visual/UI styling, copywriting, or non-structural one-line edits.
allowed-tools: Bash, Glob, Grep, Read, Edit, Write
user-invocable: true
argument-hint: "[setup · place|scaffold · review|map · migrate|enforce|errors|monorepo] [target]"
license: MIT
---

# Feature-Driven Code Design

Structure, place, review, and evolve feature code under **Vertical Slice Architecture (VSA)** + **Domain-Driven Design (DDD)** — one philosophy whether the code is a frontend, backend, desktop app, or monorepo. Give committed, justified structural decisions, not vague "it depends".

## Authoritative reference

The full guide is [guide.md](guide.md) — a single, evolving document in two parts plus appendices. **Part I — Architecture (§A1–§A11)** is the rules: the same in every project, checked by a tool where one can see them, excepted only by a numbered ADR + lint allowlist entry for one specific place (§A11). **Part II — Code Design (§D1–§D11)** is the defaults: folder names, naming, error mechanism, packaging, tests — each project decides once in its conventions file (§D1). Appendices: migration (§M), monorepo (§S), language and framework notes (§L), glossary (§G). Parts I and II are language-neutral; the specifics of a stack are in §L. The letter tells you the weight: **§A is a rule, §D is a convention default.** It is the **single source of truth** for every rule, layer definition, directory convention, error-handling mechanic, the testing pyramid, the anti-patterns, and the glossary. **Cite it by section number** (e.g. "§A5.2") when you justify a decision — that is how a reader checks your reasoning.

Don't pre-read the whole guide. Each command's reference names the exact **§ ranges** to read for that task; read those. For a one-symbol `place` you need a few sections, not the whole document.

## Setup (every invocation)

0. **Load the project's conventions.** Look for `docs/adr/0000-conventions.md` (§D1) at the target project's root. If it exists, parse its `yaml` block: its values **override the guide's defaults** for the whole task — folder names, error mechanism, ports policy, test layout, and so on — and you never re-ask them. If it's missing, defaults apply, and you say so once (and suggest `setup`). It can tighten a Part I rule (`cross_domain_fk: none`) but never loosen one; only a numbered ADR + lint allowlist can except one specific place (§A11).
1. **Read the active command's cited § ranges first** (each `reference/<command>.md` lists them). For a general, no-command invocation, read at least §A1 (the six rules), §A4 (the four layers), §A5.1–A5.2 (a domain's layers and folders, the no-cross-domain rule), and §D4 + §D8 (`core/` split, operation naming). When the task involves a specific language, framework or library, also read its §L entry.
2. **If a command was invoked, read its `reference/<command>.md` next — non-optional.** The reference owns that command's flow; skipping it drops steps the user expects.
3. **Pick the framework's terminology once** (skip when the conventions file already fixes `framework` and `app_logic_dir`). Find the `package.json` / `Cargo.toml` / `go.mod` / `pyproject.toml` nearest to the **target path** (the cwd when there is none) and fix the application-layer folder name, file extensions, and vocabulary for the whole task:

   | Dependency / signal | Framework | App-logic dir (`core/…`) | Extensions |
   |---|---|---|---|
   | `react`, `react-dom`, `next` | React | `hooks` | `.tsx` / `.ts` |
   | `vue`, `nuxt` | Vue | `composables` | `.vue` / `.ts` |
   | `svelte`, `@sveltejs/kit` | Svelte | `composables` | `.svelte` / `.svelte.ts` / `.ts` |
   | `solid-js` | Solid | `hooks` | `.tsx` / `.ts` |
   | `angular` | Angular | `services` (the one sanctioned use of that name — §D4) | `.component.ts` / `.ts` |
   | `Cargo.toml` (incl. `src-tauri/`) | Rust | `application` | `.rs` |
   | `fastify` / `express` / `@nestjs/*` | Node backend | `application` (use-cases) | `.ts` |
   | `fastapi` / `django` / `flask` | Python | `application` | `.py` |
   | `go.mod` present | Go | `application` | `.go` |
   | _(none detected)_ | Generic | `application` | — |

   Backend/native domains expose `controllers/` · `resolvers/` · `handlers/` · `ipc/` (plus `consumers/`/`jobs/` for workers) as delivery entry points instead of `views/`+`components/`+`layouts/`, and their application layer holds plain use-cases rather than UI hooks; RSC frontends additionally get `actions/` (Server Actions) alongside `views/`. Astro+React → prefer the primary UI framework. **Tauri and Electron repos are sided (§A5.5):** the webview tree (`src/`) takes its UI framework's row, and `src-tauri/` (Rust) or the Electron main process (Node backend) is a second side with its own `domains/`; they share only the repo-level `core/kernel/`. Match the host language's idiomatic file casing (§D2).

## The mental model (always loaded)

Four layers; dependencies flow inward — **`Delivery ──▶ Application ──▶ Domain ◀── Infrastructure`**:

- **Delivery** — UI components, controllers, resolvers, IPC/route handlers, Server Actions. Holds UI state only ("is this modal open?"). Imports Application + Domain *models* (types, value-object constructors, error classes) but runs behavior only through use-cases; **never** Infrastructure directly — not the domain's, not the global `core/infrastructure/` (§A7). ("Presentation" = the same layer.)
- **Application** (`core/application/`, or `core/hooks/` · `core/composables/`) — use-cases that orchestrate the domain and reach Infrastructure. The cache-invalidation policy and the hooks that *consume* adapters live here. May import its **own** domain's Infrastructure.
- **Domain** (`core/models/`, optionally a dedicated `core/ports/`) — pure rules, entities, value objects, domain events, and the **ports** it defines. No I/O, no framework imports — imports nothing from the other layers.
- **Infrastructure** (`infrastructure/`) — concrete adapters implementing the domain's ports: DB/HTTP/IPC clients, the hand-written query/mutation functions + their key/options factories, error translation (ACL). Depends on Domain only.

A domain (one bounded context) lives in `src/domains/<feature>/`, with folders created **only as needed**:

```
src/domains/branch-management/
├── views/ components/ layouts/        # Delivery (FE; + actions/ in RSC apps)  ·  or controllers/ resolvers/ handlers/ ipc/ consumers/ jobs/ (BE/native)
├── core/
│   ├── models/                        # Domain — pure rules, value objects, ports
│   └── application/ (hooks/composables) # Application — use-cases / consuming hooks
├── infrastructure/                    # Adapters — transport, wire format, error translation
└── types/  translations/  utils/  tests (location per `tests`, §D11)
```

Globals live in the **global `core/`** at the src root (`core/ui/`, `core/utils/`, `core/infrastructure/`, and `core/kernel/` — the frozen contract surface; layout §D5, rules §A7). Which global folders each domain layer may import is a matrix (§A7): `core/models/` reaches only `kernel/`/`types/`/`utils/`; delivery never reaches global `infrastructure/`. Adapters that bridge two domains (a saga's port over another domain's use-case) are written at the composition root, never in either domain (§A6.3). A repo hosting **both a frontend and a backend** splits into *sided trees* — `src/frontend/` + `src/backend/` (context names like `desktop/`/`admin/` when there are more sides), each a complete tree; sides never import each other and share only pure contracts via the repo-level `core/kernel/` (§A5.5).

## Rules that matter most (full text + rationale in guide.md)

**The architecture — six rules (§A1). Not negotiable; the same in every project.** An import linter holds rules 1–4, a CI check over migrations holds rule 5, and review holds rule 6 (§A10) — don't trust memory. The only way around one is a per-place exception: a numbered ADR + lint allowlist entry (§A11) — never a convention, never a project-wide switch.
1. **No cross-domain imports** — `domains/A/` ↛ `domains/B/`, public path or not; share *upward* via the global `@/core/` (frozen contracts in `core/kernel/`, pure helpers in `core/utils/`) or coordinate through the composition root / the cache / events. Sides (`frontend/` ↔ `backend/`) never import each other either (§A5.2, §A5.5, §A6). The single most important rule.
2. **Layer rules** — **Delivery → Application → Domain ← Infrastructure**, with only as many layers as the feature needs: Delivery ↛ Infrastructure (domain's or global); `core/models/` imports nothing; `core/application/` may import Domain + its own Infrastructure; Infrastructure imports Domain only (§A4, §A7). The minimum slice is delivery + one application function (which may use the db/http client directly); a handler doing its own data access is not a simplification: a small slice never justifies an exception for it (§D4, §A11).
3. **Public surface** — delivery entry points are public to the entry layer only; `core/` to the composition root, tests, and framework endpoint files such as loaders; `infrastructure/` internal except the composition root may construct adapters from it (§A5.4). Framework-mandated route directories (`app/`, `pages/`, `src/routes/`) are the entry layer and stay where the framework puts them (§A9.1, §L3).
4. **Intra-delivery** — `components/` ↛ `views/`/`layouts/`; `layouts/` importable only by `views/` (§A5.1).
5. **Data ownership** — each domain owns its tables + migrations; reference other domains by stable id. Cross-domain `FOREIGN KEY` only as a **declared, recorded contract** in the shared-DB phase (on the allowlist, `RESTRICT` by default; `CASCADE` only onto lifecycle-free rows, marked as such) — **never across schema/deploy boundaries** (§A5.2).
6. **The entry layer wires, it does not compute** — route, action, loader, and consumer files construct, connect, and translate; no business rules (§A9).

**Three high-frequency code-design calls (Part II defaults — the conventions file may choose otherwise):**
- **DTO ≠ domain model (§D4).** Translate wire/DB/generated shapes into domain types at the boundary; wrap ids, money, emails in value objects (avoid Primitive Obsession). Don't launder a mismatch with `as`.
- **Server vs UI state (§D4.1).** The query/mutation fn + its key/options factory live in `infrastructure/`; the hook that consumes it (filters, invalidation, UI-shaped state) lives in `core/application/`. **Generated** data hooks stay whole in `infrastructure/`; a key another domain must invalidate moves to `core/kernel/query-keys/` (§A6.1).
- **Duplicate before abstracting (§A5.2–A5.3).** A wrong shared abstraction costs more than a second copy. Most "shared" concepts are two concepts sharing a name — prefer separate models per bounded context; promote to `core/kernel/` only frozen contracts (ids, enums, event types, query keys).

## Operation naming (§D8)

| Prefix | Intent | Example |
|---|---|---|
| `get` | one resource (errors if missing) | `getBranch` |
| `list` | a collection | `listBranches` |
| `create` | new resource | `createBranch` |
| `add` | append to a collection | `addCommit` |
| `update` | replace/assign | `updateAuthor` |
| `delete` | destroy permanently | `deleteBranch` |
| `remove` | take out of a collection | `removeTag` |
| `clear` | empty a collection | `clearStash` |
| `toggle` | flip a boolean | `toggleProtection` |
| `bulk` | operate on many | `bulkDeleteBranches` |
| `find` | lookup that may return nothing | `findBranchByName` |

`get` fails when the resource is missing, `find` returns nothing (`find_verb: false` drops it). Business actions use the business's own word (`placeOrder`, `resetPassword`). **Don't invent `fetch` / `query` / `retrieve` / `load`** — they overlap `get`/`list` and create ambiguity. Per-layer shapes — use-case `deleteBranch`, hook `useDeleteBranch`, factory `listBranchesQueryOptions`, adapter class `SqlBranchRepository`, event `BranchDeletedEvent`, error `BranchError` — are in §D8.1.

## Commands

| Command | Category | Description | Reference |
|---|---|---|---|
| `setup [--path dir] [--update] [--defaults]` | Configure | Detect + ask the guide's open choices once; write `docs/adr/0000-conventions.md` that every other command reads (§D1) | [reference/setup.md](reference/setup.md) |
| `place [symbol/file]` | Locate | Where does one file / hook / type / adapter / view belong, and why | [reference/place.md](reference/place.md) |
| `scaffold [domain]` | Build | Lay out a new domain / feature module by layer | [reference/scaffold.md](reference/scaffold.md) |
| `review [diff/file/folder]` | Evaluate | Audit existing code; findings by severity citing §+file:line; optional `--fix` | [reference/review.md](reference/review.md) |
| `map [--path dir] [--complex] [--apply]` | Evaluate | Whole-project current-vs-ideal report + migration plan; `--apply` restructures | [reference/map.md](reference/map.md) |
| `migrate [--path dir]` | Adopt | Brownfield adoption: ratchet, strangler-fig, pilot (§M) | [reference/migrate.md](reference/migrate.md) |
| `enforce [--path dir]` | Adopt | Boundary linter + CODEOWNERS + pre-commit (§A10) | [reference/enforce.md](reference/enforce.md) |
| `errors [target]` | Design | Error + transaction boundaries; expected vs unexpected; outbox (§A8) | [reference/errors.md](reference/errors.md) |
| `monorepo [--path dir]` | Scale | Scale domains into packages; exports + tsconfig + phantom deps (§S) | [reference/monorepo.md](reference/monorepo.md) |

**`setup` comes first on a fresh repo** — it turns the guide's open choices into `docs/adr/0000-conventions.md`, which every other command then reads (Setup step 0). Without it, commands apply the guide's defaults and say so.

**`place` vs `review` vs `map`** — the three are easy to confuse: **`place`** answers where ONE symbol goes (no tree, no plan). **`review`** judges a BOUNDED scope you hand it (a diff, file, or folder) and reports findings by severity. **`map`** takes the WHOLE project and produces an ideal-structure overview + ordered migration plan, optionally applying it.

## Routing rules

1. **No argument** → the user is asking "what should I do?". Don't dump a static menu: run a quick `ls` + `git status` read and lead with **2–3 pointed picks**, then the full command table grouped by category. Signals → picks: no `docs/adr/0000-conventions.md` → `setup` first (it makes every later command deterministic); a real `src/` with no `domains/` → `map`; a dirty tree scoped to one folder → `review` those files; no boundary-linter config present → `enforce` (after a `map`); a legacy `controllers/`+`services/`+`models/` layout → `migrate`. **Never auto-run a command** — the pick is a suggestion the user confirms.
2. **First word matches a command** (or an alias: `init`/`configure`/`conventions` → `setup`) → load its reference and follow it. Everything after the command name is the target/flags.
3. **First word doesn't match but the intent clearly maps to one** ("where does this hook go?" → `place`; "review my branch" → `review`; "show the ideal structure / restructure the project" → `map`; "set up the boundary linter" → `enforce`; "adopt this on our legacy app" → `migrate`; "design the error handling" → `errors`; "split into packages" → `monorepo`; "start a new X feature/domain" → `scaffold`; "which conventions should we use / decide the folder names / record our choices" → `setup`; "should the backend be separate from the frontend?" / "where does code both sides use go?" → general application of §A5.5 (+§A5.2–A5.3)) → load that reference and proceed. If two could fit, ask once which.
4. **No clear command match** → general application: do Setup, then apply the mental model + the rules core to the user's request, citing § as you go.

## Output discipline

- **Proportionate.** A one-symbol `place` is a path + a one-line rationale; a `map` or a new-module `scaffold` or a folder `review` earns a thorough treatment. Don't pad a small answer to look thorough, or compress a structural one to look efficient.
- **Cite and locate.** Reviews and maps cite `§X.Y` + `file:line` for every finding. Implementation changes carry a one-line rationale per non-obvious placement.
- **Respect history and safety.** Use `git mv` for moves; never delete a file other code imports before updating the importers; verify with the project's typecheck/lint/build after structural changes.
- **Honor recorded decisions.** The conventions file (§D1) decides the open choices; a documented ADR (§A11) that departs from a rule is an accepted exception, not a bug — note it, don't "fix" it. Reviews and maps state which conventions they graded against ("conventions: `docs/adr/0000-conventions.md`, schema 2" or "conventions: none — guide defaults").
