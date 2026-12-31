# A Practical Guide to Feature-Driven Software Design

This guide organizes software by feature, using **Vertical Slice Architecture (VSA)** and **Domain-Driven Design (DDD)**. It covers frontends, backends, desktop apps and monorepos. The Glossary (§G) defines the terms.

It was developed and tested in JavaScript/TypeScript and Rust projects, but it is meant for any language. Parts I and II describe roles and boundaries, not syntax: read names such as `core/models/` as roles, and spell them the way your language does. Anything specific to one language, framework or library is in the Language Notes (§L).

**The two parts carry different weight:**

- **Part I, Architecture (§A)** is rules. They are the same in every project. One specific place may be excepted with a record (§A11); the rule itself does not move.
- **Part II, Code Design (§D)** is defaults. Each project confirms or changes them once and records the answers in its conventions file (§D1), where people and tools read them.

A citation tells you its weight: **§A is a rule, §D is a default.** The appendices (§M, §S, §L, §G) are supporting material.

## Table of Contents

**Part I — Architecture**

- [A1. When This Guide Applies](#a1-when-this-guide-applies), and the six rules
- [A2. Architecture vs. Code Design](#a2-architecture-vs-code-design)
- [A3. Core Principles](#a3-core-principles)
- [A4. Architectural Layers](#a4-architectural-layers)
- [A5. Domains: Feature Modules as Bounded Contexts](#a5-domains-feature-modules-as-bounded-contexts)
- [A6. Inter-Domain Communication](#a6-inter-domain-communication)
- [A7. The Global Core Boundary](#a7-the-global-core-boundary)
- [A8. Errors and Transactions Across Layer Boundaries](#a8-errors-and-transactions-across-layer-boundaries)
- [A9. Routing as a Composition Root](#a9-routing-as-a-composition-root)
- [A10. Enforcing the Architecture Mechanically](#a10-enforcing-the-architecture-mechanically)
- [A11. Exceptions to the Architecture](#a11-exceptions-to-the-architecture)

**Part II — Code Design**

- [D1. Project Conventions](#d1-project-conventions)
- [D2. General Conventions](#d2-general-conventions)
- [D3. Domain Folder Layout](#d3-domain-folder-layout)
- [D4. Inside `core/`: Application, Domain, and DTOs](#d4-inside-core-application-domain-and-dtos)
- [D5. Global Core Layout](#d5-global-core-layout)
- [D6. Cross-Cutting Concerns](#d6-cross-cutting-concerns)
- [D7. Error Mechanism and Status Codes](#d7-error-mechanism-and-status-codes)
- [D8. Operation Naming Conventions](#d8-operation-naming-conventions)
- [D9. Packaging the Public API](#d9-packaging-the-public-api)
- [D10. Managing Complex "Fat" Domains](#d10-managing-complex-fat-domains)
- [D11. Testing](#d11-testing)

**Appendices**

- [M. Migrating an Existing Codebase](#m-migrating-an-existing-codebase)
- [S. Scaling to a Monorepo](#s-scaling-to-a-monorepo)
- [L. Language and Framework Notes](#l-language-and-framework-notes)
- [G. Glossary](#g-glossary)

# Part I — Architecture

## A1. When This Guide Applies

Use this architecture when several of these are true:

- The application has several business workflows with real rules, not just forms over a database.
- Two or more developers or teams work in the same codebase.
- The code will live longer than a quarter.
- You need boundaries that a tool enforces, not only agreements.

For a small CRUD panel, a prototype or a script, use a flat `src/`. **Adopt architecture in response to real complexity, not imagined complexity**; §M covers adopting it later. Two habits pay off even in a small app: consistent operation names (§D8) and no business rules in route files (§A9).

Once a project adopts the guide, Part I applies as a whole.

> **The architecture in six rules**
>
> 1. **No cross-domain imports.** Feature code lives in `src/domains/<feature>/`, and a domain never imports another domain. Shared contracts go up to the global core, or domains coordinate through the composition root, the cache or events. Where one repo has a frontend and a backend, they never import each other either (§A5.2, §A5.5, §A6).
> 2. **Layer rules.** Inside a domain, dependencies flow **Delivery → Application → Domain ← Infrastructure**. The domain layer imports nothing from the other layers, and delivery never imports infrastructure. The application layer may import its own domain's infrastructure (§A4, §A7).
> 3. **Public surface.** Code outside a domain imports only its public surface, and who may import what is fixed (§A5.4).
> 4. **Intra-delivery.** Components never import views or layouts, and only views import layouts (§A5.1).
> 5. **Data ownership.** Each domain owns its tables and migrations. Other domains reference its rows by id and never read its tables (§A5.2).
> 6. **The entry layer wires, it does not compute.** Route, action, loader and consumer files contain no business rules (§A9).
>
> An import linter holds rules 1–4, a CI check over migrations holds rule 5, and review holds rule 6 (§A10).

## A2. Architecture vs. Code Design

**Test:** if violating a decision would break a guarantee that another domain, team or layer relies on, it is architecture. If two projects could choose differently and both stay sound, it is code design.

| | Architecture (Part I) | Code design (Part II) |
| :---- | :---- | :---- |
| Examples | domain isolation, layer direction, public surface, data ownership | folder names, error mechanism, ports policy, operation names, test layout |
| Who decides | this guide | the project, once |
| Where it is recorded | here, and in the linter config (§A10) | the conventions file (§D1) |
| Departing from it | an ADR plus an allowlist entry, for one specific place (§A11) | a different value in the conventions file |

Some rules in Part I leave a detail to the project, such as where shared cache keys live (§A6.1). Those sections name the options, and the choice is recorded like any other convention.

**A convention may tighten an architectural rule, never loosen it.** A project may ban cross-domain foreign keys everywhere. It may not allow cross-domain imports.

## A3. Core Principles

1. **High cohesion.** All the code of a feature lives together.
2. **Low coupling.** Domains do not import each other. They communicate through declared contracts.
3. **One dependency direction.** Dependencies point toward the domain layer (§A4).
4. **Tool-agnostic.** The rules do not depend on a language or framework.
5. **Separate concerns.** Delivery, application, domain and infrastructure each have one job.
6. **Mechanical enforcement.** Whatever a tool can check, a tool should check (§A10).

VSA and DDD can pull in different directions: VSA accepts duplication to keep slices independent, and DDD wants one precise vocabulary. When a concept seems to span two slices, it is usually two concepts sharing a name (§A5.3).

## A4. Architectural Layers

- **Delivery** talks to the outside world: UI, HTTP controllers, resolvers, IPC handlers, queue consumers, commands. Also called the presentation layer.
- **Application** holds the use-cases, such as "reset the user's password". It orchestrates the domain and calls infrastructure.
- **Domain** holds business rules, entities, value objects, domain events and *ports*. It has no I/O and no framework imports.
- **Infrastructure** implements access to databases, HTTP services, the filesystem and message brokers.

**The dependency rule:**

1. **Delivery → Application.** Delivery runs behavior only through use-cases. It may also import domain models: types to render, constructors to build input, error types to translate. It never imports infrastructure and never runs a business rule itself.
2. **Application → Domain, and its own domain's Infrastructure.** Calling its own adapters directly is allowed. Whether it does so directly or through ports is the project's choice (`ports`, §D4).
3. **Infrastructure → Domain.** It implements the domain's ports and translates external data into domain models.
4. **Domain → nothing.** Ports are domain artifacts and live in `core/models/` or `core/ports/`.

```
Delivery ──▶ Application ──▶ Domain ◀── Infrastructure
                  └──────── own adapters ────▲
```

§A7 extends these rules to the global core.

## A5. Domains: Feature Modules as Bounded Contexts

Each directory in `src/domains/` holds one feature, such as `billing/` or `branch-management/`, and implements one *bounded context*: a boundary inside which each term has one meaning.

### A5.1. A Domain's Layers and Their Folders

Create a folder only when the feature needs it. The names below are the ones this guide uses. The roles and import rules are fixed.

| Layer | Folders | Notes |
| :---- | :---- | :---- |
| Delivery, **entry points** | `views/`, `actions/` (UI) · `controllers/`, `resolvers/` (server) · `handlers/`, `ipc/` (desktop) · `consumers/`, `jobs/` (workers) | The only delivery code importable from outside the domain, and only by the entry layer (§A5.4) |
| Delivery, internal | `components/`, `layouts/` | `components/` never imports `views/` or `layouts/`. Only `views/` imports `layouts/` |
| Application | `core/application/`, or the name chosen in §D4 | Use-cases, and the UI bindings that consume adapters |
| Domain | `core/models/`, optionally `core/ports/` | Rules, value objects, domain errors, ports |
| Infrastructure | `infrastructure/` | Split by external system once it grows: `repositories/`, `api/`, `queries/`, `migrations/` |

Every entry point does the same work whatever triggers it, be it a request, a message, a timer or a form: establish the actor, validate the payload, call a use-case, translate the result.

### A5.2. No Cross-Domain Imports, and Each Domain Owns Its Data

**A domain never imports from another domain**, whether the target is public, internal, a model or a helper. "It is only a type" is not a reason. The only way around this is a recorded exception for one specific place (§A11).

```
domains/orders  imports  domains/identity/core/models/user   ✗
domains/orders  imports  core/kernel/ids                     ✓
```

When two domains need the same thing:

- **Duplicate by default.** A second copy of a small function is cheap. A wrong shared abstraction collects flags and special cases until nobody can change it.
- **Promote only one stable concept.** If you can name it precisely and it means the same in both domains (§A5.3), a contract goes to the global `core/kernel/` and a pure helper goes to `core/utils/`.
- **Do not promote a business rule.** If two domains need the same rule, either it is two rules that look alike, or it belongs to a third domain they both reach through §A6.

**Data follows the same boundary.** Each domain owns its tables or collections and the migrations for them. Other domains reach that data through the owner's operations or events, never by reading or writing its tables.

**Foreign keys.** Across domains, store the other row's id and nothing else. Whether the database also enforces it depends on the topology (`cross_domain_fk`):

- **One database, one deploy:** a cross-domain `FOREIGN KEY` is allowed as a declared contract. The domain that holds the reference declares it, the owner agrees, it defaults to `RESTRICT`, and it is listed in the allowlist that CI reads (§A10).
- **`ON DELETE CASCADE`** across domains deletes another domain's rows without running its logic. Allow it only for rows with no lifecycle of their own, such as join tables, and mark that in the allowlist entry. Otherwise, react to the owner's delete event.
- **Separate schemas or separate deploys:** no cross-domain foreign keys. The allowlist is the list of what to remove before you split.

Inside one domain, use foreign keys and cascades freely.

### A5.3. Bounded Contexts, Shared Kernels, and Anti-Corruption Layers

`User` in `identity/` is about credentials and sessions. `User` in `billing/` is about payment methods. Merging them produces a class that serves neither. In order of preference:

1. **Separate models.** Each domain has its own `User`. They share an id and nothing else.
2. **Shared kernel.** A small, stable set of contracts used by several domains: ids, enums, event types, cache keys, wire schemas. A change needs agreement from every consumer (§A7).
3. **Anti-corruption layer.** When another model is awkward or unstable, translate it at the boundary, in the consumer's `infrastructure/`. If the other model belongs to a sibling domain, the translation lives at the composition root (§A6.3).

If the global core grows faster than the domains, the boundaries are wrong.

**Each domain has one owning team.** A team may own several domains. If two teams would own one, split it (§D10).

### A5.4. The Domain's Public Surface

Two terms:

- **Entry layer:** every file that receives an external trigger and hands it to a domain, such as route files, the main file and worker entry files.
- **Composition root:** the entry-layer files that construct adapters and inject them.

| Path in a domain | Importable from outside by |
| :---- | :---- |
| Delivery entry points (§A5.1) | the entry layer |
| `core/models/`, `core/application/` | the composition root, tests, and framework endpoint files (below) |
| `infrastructure/` | the composition root only |
| Everything else | nobody (internal to the domain) |

**Framework endpoint files.** Some frameworks place loaders, server functions or API endpoints inside their own route directories. Those files are delivery code: they may import use-cases and models, but not `infrastructure/`, unless they are also the composition root.

Other domains are never on this list (§A5.2). How the surface is expressed, by direct imports, package exports or module visibility, is code design (§D9).

### A5.5. Frontend and Backend in One Repo (Sided Trees)

A *side* is a separately deployed artifact with its own runtime. When a repo has more than one, **each side gets its own complete tree: its own `domains/`, global core and composition root. Sides never import each other.** They meet over the wire and through a repo-level `core/kernel/`.

```
src/
├── frontend/
│   ├── domains/billing/     # views, components, core, infrastructure
│   ├── core/                # the frontend's own global core
│   └── <composition root>
├── backend/
│   ├── domains/billing/     # controllers, core, infrastructure
│   ├── core/                # the backend's own global core
│   └── <composition root>
└── core/kernel/             # the only code both sides import
```

**Names.** Use `frontend/` and `backend/`. With more than two sides, name each by its context: `desktop/`, `mobile/`, `admin/`, `worker/`. Record them in `sides` (§D1). In a monorepo, sides become packages (§S).

**One context, two implementations.** The two `billing` domains are the same bounded context on each end of a wire. Each side translates the wire format into its own models.

**What the repo-level kernel may hold:**

- wire types and validation schemas;
- ids, enums, error codes, event names;
- pure rules that both sides must evaluate identically, such as password strength checked in the form and again on the server.

All of it is pure and runs on either side. Contracts shared only by domains of one side stay in that side's own `core/kernel/`.

**Why the split is strict.** Code reachable from a client can ship to users, so one careless import can leak secrets or server-only code. The sides also differ in runtime, dependencies and release cadence.

**When not to split.** If a full-stack framework owns the client/server seam inside a single deploy, keep one tree (§A9.1).

## A6. Inter-Domain Communication

Domains meet through something above them, never directly:

1. **Composition root.** It implements one domain's port by calling another domain's use-case (§A6.3).
2. **URL state (frontend).** Pass context through route parameters.
3. **Cache invalidation (frontend default).** One domain marks a cache entry stale, and whoever subscribes to it refetches.
4. **Domain events (backend default).** One domain publishes a typed event, and others react. An event bus or broker carries it. §A8.3 covers publishing safely.

An event type used only inside its domain stays there. Once another domain consumes it, the type moves to `core/kernel/`.

### A6.1. Who owns the queryKey?

To invalidate another domain's cache entry, a domain must be able to name its key without importing that domain and without copying a string. A key used by one domain stays next to its adapter. A key used by more than one domain follows the project's choice (`query_keys`):

- **`kernel` (default):** the key factory moves to `core/kernel/query-keys/<domain>`. Only keys move; the functions that fetch stay in `infrastructure/`. If you invalidate by prefix, the prefix is part of the contract too.
- **`root-injection`:** the mutation accepts a callback, and the composition root connects it to the other domain's invalidation.

### A6.2. Event buses on the frontend

**Do not use an event bus between domains in one frontend runtime.** On a backend it crosses a process or deploy boundary that prevents a direct call. In a single frontend there is no such boundary, so it only hides who caused what.

Use cache invalidation for server data, the URL for addressable state, a common parent for coordination, and a shared store only for app-wide UI state (§D4.1).

An event bus is fine for telemetry, notifications, communication between windows or micro-frontends, and plugins unknown at build time.

### A6.3. Cross-domain workflows (sagas)

"Order placed → reserve inventory → charge payment → ship" is business logic that spans domains, so it can live neither in one of them nor in the composition root. **Make the workflow its own peer domain**, such as `order-fulfillment/`:

- It subscribes to other domains' events through the bus.
- It defines ports for the commands it issues, such as `ReserveInventory`.
- The **composition root** implements those ports by calling the other domains' use-cases. These bridging adapters live beside it, for example in `wiring/`, and only translate.
- Its model is the state of the process: current step, retries, what was compensated.

For a two-step chain, domains may simply react to each other's events (*choreography*). Use a workflow domain (*orchestration*) once there is compensation, a timeout or a third participant.

### A6.4. Cross-domain reads and reporting

From cheapest to most expensive:

1. **Inside one domain, reads may skip repositories.** A query adapter in `infrastructure/queries/` returns read-shaped data. It is still called through the application layer or injected by the composition root.
2. **Compose at the entry layer.** A page or an aggregating endpoint combines the results of several domains' use-cases, wired by the composition root. This reads live data and suits most screens.
3. **A reporting domain.** For deep or frequent joins, a peer domain builds its own read model from other domains' events. It lags behind the writes, so do not use it where users must see their own change at once.

## A7. The Global Core Boundary

Code that belongs to no single domain lives in the global core, `src/core/` (layout in §D5).

1. **The global core never imports from `domains/`.**
2. **The kernel holds contracts only:** types, constants, schemas, key factories, and pure rules both sides must evaluate identically (§A5.5). No I/O, no state, no orchestration, and no rule that a single domain could own. Test: would every consumer have to agree to a change? If not, it belongs in a domain.
3. **Each layer reaches only the global folders in its row:**

| Domain layer | May import from the global core |
| :---- | :---- |
| Domain (`core/models/`) | `kernel/`, `types/`, `utils/` |
| Application | the above, plus global `application/` and `infrastructure/` |
| Infrastructure | `kernel/`, `types/`, `utils/`, `infrastructure/` |
| Delivery | `kernel/`, `types/`, `utils/`, `application/`, `ui/`, `layouts/`, `styles/`, `assets/` |

Anything not listed is forbidden. In particular, delivery never imports the global `infrastructure/`.

Inside the global core, `kernel/`, `types/` and `utils/` import only each other. `infrastructure/` may import those three. `application/` may also import `infrastructure/`. `ui/` and `layouts/` may import anything in the global core except `infrastructure/`.

## A8. Errors and Transactions Across Layer Boundaries

*What* crosses a boundary is architecture and is defined here. *How* an error is expressed, by exceptions, results or tuples, is code design (§D7).

### A8.1. Translate Expected Failures at Every Layer Boundary

```
Infrastructure            →  Domain                →  Delivery
row not found             →  Branch: not found     →  404
unique constraint broken  →  Branch: exists        →  409
```

- **The adapter** turns expected infrastructure outcomes into the domain's vocabulary. Write one translator per adapter, not one per method. It maps only the expected cases and lets the rest through (§A8.2).
- **Delivery** turns domain errors into status codes, IPC codes or messages.
- **The domain** never sees an infrastructure error type and never carries transport details.

**Keep the cause.** Every translation attaches the original error, using the language's own mechanism (§L), so the log shows the full chain.

Input is checked in two steps:

| Input | Fails at | HTTP status |
| :---- | :---- | :---- |
| Wrong shape or type | schema parse, in delivery | 400 |
| Right shape, invalid value | domain constructor | 422, or 400 if the project does not distinguish (`invariant_status`) |

### A8.2. Distinguish Expected vs. Unexpected Failures

- **Expected failures** mean something to the business: "branch already exists", "insufficient balance". They are part of the domain's vocabulary, and callers handle them.
- **Unexpected failures** are bugs and outages: a lost connection, a broken assertion. Do not translate them into domain errors and do not recover from them. They travel unchanged to **one handler at the delivery edge**, which logs the full chain, reports it and returns a generic error.

A domain error named after an infrastructure failure, such as "pool timed out", puts infrastructure into the domain's vocabulary. Code that logs an error and carries on has treated an unexpected failure as an expected one.

### A8.3. Transactions and Consistency Boundaries

- **The application layer owns the transaction.** One use-case is one transaction. The transaction type never appears in the domain layer. Whether the *unit of work* sits behind a port follows the project's `ports` choice.
- **Change one aggregate per transaction.** If a use-case must change two atomically, either they are one aggregate, or the second change can follow an event. A transaction never spans domains.
- **Do not save and then publish.** A crash between the two loses the event. Write the event to an *outbox* table in the same transaction and let a relay publish it. Inside one process, publishing after the commit is acceptable when losing an event on a crash is tolerable.

Clients have no transactions: a mutation is atomic at the API, and the UI reflects the outcome through its cache.

## A9. Routing as a Composition Root

**The entry layer wires; it does not compute.** The composition root constructs adapters, injects them into use-cases and hands those to delivery. The other route files only mount entry points (§A5.4).

```
config     = parseConfig(environment)              // validated once, at startup
db         = createPool(config)
branches   = SqlBranchRepository(db)               // only the root constructs adapters
delete     = makeDeleteBranch(branches)            // use-case with its dependencies
router.on("DELETE /branches/:name", branchController(delete))

if branch.isProtected and not actor.isAdmin …      // ✗ a business rule: belongs in the use-case
```

- **Workers and schedulers** have their own composition root. It binds queues and schedules to `consumers/` and `jobs/`.
- **Feature flags** that switch a whole feature are evaluated here. When a flag changes behavior inside a use-case, the domain defines a port for it, and an adapter in that domain's `infrastructure/` wraps the vendor client.

### A9.1. Modern Frontends: Many Composition Roots, Not One

File-based routing and server rendering spread the entry layer across many files. The rules stay the same:

- **Framework route directories stay where the framework puts them.** They are the entry layer. Do not move them into `domains/`; keep them thin.
- **A server function called by the UI is a public endpoint.** Anyone can call it with any payload. Inside it: authenticate and authorize the actor, validate the payload, call a use-case, and return expected failures as values the client can read. Middleware and layouts are not a sufficient guard.
- **Loaders are delivery code.** They call use-cases and compose results.

§L3 has the details per framework.

## A10. Enforcing the Architecture Mechanically

Rules that depend on memory erode. Make violations fail CI.

1. **No cross-domain imports** (§A5.2), and no imports between sides (§A5.5).
2. **Layer rules** inside a domain (§A4) and toward the global core (§A7).
3. **Public surface** (§A5.4).
4. **Intra-delivery rules** (§A5.1).
5. **Data ownership** (§A5.2). Import linters cannot see SQL, so use a CI check over the migrations. It fails on a table touched by a domain that does not own it, on a cross-domain foreign key missing from the allowlist, and on a cross-domain cascade whose entry does not mark the rows as having no lifecycle.

An import linter covers 1–4. §L lists one per language, and §L1 has a sample configuration. Sub-feature folders (§D10) follow the same rules, so the patterns must match them too.

**Anchor the patterns.** Folder names such as `core/`, `infrastructure/` and `application/` exist both inside each domain and in the global core. Anchor every pattern to its full path, or the rules of one get applied to the other. With `global_core: flat` there is no `src/core/`, so the global patterns name the root folders. In a sided repo, each side needs its own set of patterns. A pattern that matches no file reports no violation.

Also add:

- **Ownership:** a `CODEOWNERS` entry per domain, so the owning team reviews every change to it.
- **Pre-commit hooks** that run the same checks locally.
- **Naming checks** (§D8), if review does not catch them.

An allowlist entry is either a declared foreign key (§A5.2) or an exception that points to its ADR (§A11). For an existing codebase, start in report-only mode (§M).

## A11. Exceptions to the Architecture

Sometimes one place cannot follow a rule: a legacy module, a vendor widget that fetches its own data, an import the framework forces. Record it as an **Architecture Decision Record (ADR)** in `docs/adr/`, one numbered file per decision:

- **Context:** what makes the rule a poor fit here.
- **Decision:** what you do instead.
- **Consequences:** which guarantee you give up, and how you compensate.

Rules for exceptions:

1. **Name the scope.** An exception covers specific files or one import, and comes with an allowlist entry that points to the ADR. Each is incomplete without the other.
2. **An exception is not a policy.** "Domains may import each other" is a different architecture, not an exception.
3. **Convenience is not a reason.** A small feature does not justify delivery reading the database; the compliant version costs a few lines (§D4).
4. **Do not rewrite an accepted ADR.** Supersede it with a new one.

A different code-design choice is not an exception. It goes in the conventions file (§D1).

# Part II — Code Design

Each section gives a **default** and the sound alternatives, and names the conventions key where one exists. Where your language has a strong convention of its own, prefer it. Choose once for the whole project, and write it down.

## D1. Project Conventions

Undecided choices get decided again in every file. Record them once in **`docs/adr/0000-conventions.md`**, the only ADR that is edited in place. It has two parts.

**1. A decisions block** that people and tools read:

```yaml
schema: 2                     # changes when keys are added or retired
framework: generic            # detected, e.g. react | vue | svelte | solid | angular | node | python | go | rust | generic
app_logic_dir: application    # §D4: application | use-cases | hooks | composables | services
global_core: nested           # §D5: nested (src/core/*) | flat (src/*)
casing: kebab-case            # §D2: kebab-case | snake_case | PascalCase
sides: none                   # §A5.5: none | [frontend, backend] | [desktop, admin, …]
ports: on-demand              # §D4: on-demand | everywhere
error_mechanism: exceptions   # §D7: exceptions | result | tuples
invariant_status: 422         # §A8.1: 422 | 400
actor: explicit               # §D6: explicit | async-local | request-scope | auth-context
query_keys: kernel            # §A6.1: kernel | root-injection
cross_domain_fk: allowlist    # §A5.2: allowlist | none
tests: domain-root            # §D11: domain-root | per-layer | language-default
find_verb: true               # §D8
domain_readme: true           # §D3
monorepo:                     # omit in a single-package project
  exports: subpaths           # §D9.2: subpaths | single-entry
  tsconfig: source            # §L1, TypeScript only: source | compiled
linter: dependency-cruiser    # §L: the boundary linter for the language
```

Omit keys that do not apply to the project.

**2. Prose** for the rest: one line of reasoning per non-default value, and facts such as where the composition root is.

Three rules:

- **Conventions override defaults, never rules** (§A2).
- **Read it first.** Reviews, scaffolds and linter configs follow this file. If it is missing, the defaults apply; say so.
- **Detect before asking.** Most values are visible in the repo. Ask only about real judgment calls.

## D2. General Conventions

- **File and directory names** follow the language's own style (`casing`). The examples here use `kebab-case`; translate them.
- **Src root** is where application source starts: `src/`, or your language's equivalent, such as the main package or module. `domains/` and the global core live there.
- **Project root** is the directory with the project's manifest.

## D3. Domain Folder Layout

§A5.1 fixes the roles. This is the default layout around them:

```
src/domains/branch-management/
├── views/                        # delivery: entry points
│   └── branch-list-view
├── components/                   # delivery: internal
│   └── branch-row
├── core/
│   ├── models/                   # domain
│   │   ├── branch                #   entity
│   │   ├── branch-name           #   value object
│   │   └── branch-error          #   error vocabulary
│   └── application/              # application
│       ├── active-branches-view  #   reads: filters, UI-shaped state
│       └── delete-branch         #   use-case
├── infrastructure/               # adapters
│   ├── api/branches              #   request + cache key
│   └── mutations/delete-branch
├── types/                        # domain-specific types
├── translations/                 # the feature's text
├── utils/                        # pure helpers used only here
├── tests                         # location per §D11
└── README                        # purpose, invariants, public surface
```

On a backend, `controllers/` replaces `views/` and `components/`, and `infrastructure/` holds repositories. The rest is the same.

The README is a few lines, recommended for any domain with real rules (`domain_readme`).

## D4. Inside `core/`: Application, Domain, and DTOs

**Start with two parts: a delivery entry point and one application function.** The function may use the database or HTTP client from the global core directly:

```
// controllers/get-status        delivery: parse, call, respond
getStatus(request) = respond(readStatus())

// core/application/read-status  application
readStatus() = { version: db.query("select version from meta") }
```

This is the minimum slice. Do not go below it: a handler that reads the database itself breaks §A4. Add each further piece when the feature needs it: `core/models/` when there are rules to protect, an adapter in `infrastructure/` when access to an external system needs translating or is reused, and a port as the `ports` choice says (below).

**Domain (`core/models/`):**

- **Value objects.** Avoid *primitive obsession*: give ids, money, emails and names their own immutable types, with constructors that reject invalid values.
- **Aggregates.** Objects that must change together sit under one root, such as `Order` and its lines. Repositories load and save the root.
- **DTOs are not domain models.** Request bodies, database rows and IPC payloads belong to the layer that receives them, delivery or infrastructure, and so do the functions that translate them. Translate for real; never cast one shape into the other.
- **Validate once per question.** The schema parse proves the shape. The constructor proves the meaning.

```
dto  = parseSchema(body)                         // shape → 400
user = User(UserId(dto.id), Email(dto.email))    // meaning → invariant_status
```

A database row or an upstream response with the wrong shape is an unexpected failure (§A8.2), not a 400.

**Application folder name (`app_logic_dir`).** Default: `application/`. Use `hooks/` or `composables/` when a UI framework's reactivity shapes this layer. Avoid `services/`, which means something different in every codebase, unless the framework defines the term, as Angular does.

**Ports (`ports`).** A port is an interface owned by the domain; an adapter implements it.

- **`on-demand` (default):** use-cases call their own adapters directly. Add a port when you need a test double, a second implementation or a cross-domain command (§A6.3).
- **`everywhere`:** use-cases depend only on ports. More files, uniform testing.

### D4.1. Frontend State Management

**Server state** splits across two layers, whatever the library:

- **Adapter (`infrastructure/`):** the request and its cache key. It knows the wire format and translates errors.
- **Consumer (`core/application/`):** the hook, composable, store or service that subscribes, filters, invalidates and applies optimistic updates. Caching policy is coordination, not transport.

The adapter stays free of UI framework code, so it can be tested and reused for prefetching or server rendering. **Generated clients are the exception:** keep the whole generated bundle in `infrastructure/`, including any framework bindings, and never edit it.

**UI state** goes where it is used:

| Artifact | Home |
| :---- | :---- |
| Query or mutation function, and its cache key | `infrastructure/` |
| Cache key used by another domain | per `query_keys` (§A6.1) |
| Hook or composable that consumes an adapter | `core/application/` |
| Generated client bundle | `infrastructure/` |
| State of one feature's UI (open modal, selected tab) | delivery |
| App-wide UI state (theme, sidebar) | global `core/application/` |
| Reusable UI components | global `core/ui/` |
| State machine with business rules | `core/models/`, or `core/application/` if it orchestrates |
| State machine for interaction only | delivery |

Do not copy server data into a global store. Another domain's data comes from the query cache.

## D5. Global Core Layout

The global core lives in `src/core/` (`global_core: nested`), or directly under `src/` (`flat`). It is called `core` and not `shared` because "used in two places" is not enough to belong there: entry is earned (§A5.2).

| Folder | Holds |
| :---- | :---- |
| `kernel/` | contracts between domains: ids, enums, event types, cache keys, wire schemas (§A7) |
| `types/` | general-purpose types that are not a contract between domains |
| `utils/` | pure, stateless helpers |
| `infrastructure/` | base clients, connection pools, logger, typed configuration |
| `application/` | app-wide stateful logic, such as theme or debounce; named as in `app_logic_dir`, except for server code, which keeps `application/` (§L3) |
| `ui/` | design system: primitives and composed patterns |
| `layouts/` | app shell, authentication layout |
| `styles/`, `assets/` | global styles and tokens, images, fonts |

Create each folder when you need it. Files that tooling requires elsewhere, such as a public directory, stay where the tooling expects them.

- **Configuration.** Parse and validate the environment once, at startup, and fail if it is invalid. Domains use the typed configuration and never read the environment.
- **Generated code** is never edited. Generated *contracts* (types, schemas) go to `kernel/` when several domains or both sides use them, otherwise to the domain's `infrastructure/`. Generated *clients* go to the domain's `infrastructure/`, or to the global one when several domains use them.

`core/`, `infrastructure/` and `application/` exist both globally and inside each domain. The path tells them apart; in prose, say "global core" or "domain core".

## D6. Cross-Cutting Concerns

Keep logging, tracing and metrics out of `core/models/`. Put them in middleware at the delivery edge, or call the global logger from the application layer.

**Authorization has two halves:**

1. **General guards** ("must be logged in") belong in delivery middleware. They are a first check, not the only one (§A9.1).
2. **Rules that need data** ("only the owner may delete a protected branch") are business logic. They live in the application or domain layer and fail with a domain error.

**Passing the actor (`actor`).** Use-cases need to know who is acting. Choose one strategy for authorization:

| Strategy | How | Suits |
| :---- | :---- | :---- |
| `explicit` (backend default) | the actor is the use-case's first argument | most backends: visible and easy to test |
| `async-local` | context attached to the request or task | deep call stacks; learn when your runtime loses it (§L) |
| `request-scope` | injected by a per-request DI container | projects that already use such a container |
| `auth-context` (frontend default) | a provider near the root of the UI tree | frontends |

Do not mix strategies for authorization. Async-local context for log correlation next to an explicit actor is fine, because that is a separate concern.

## D7. Error Mechanism and Status Codes

Use the mechanism your language already has: exceptions, a result type or error values (`error_mechanism`). Do not import a foreign one.

**Use one mechanism for domain errors.** Unexpected failures may still travel as exceptions or panics in a codebase that returns errors, because they bypass the domain vocabulary (§A8.2). A boundary that cannot carry an error, such as a server function called by the UI, returns expected failures as values in any codebase (§A9.1).

`invariant_status` sets whether an invalid value answers 422 or 400 (§A8.1).

## D8. Operation Naming Conventions

A reader should know what an operation does from its first word:

| Verb | Meaning | Example |
| :---- | :---- | :---- |
| `get` | one resource; fails if missing | `getBranch` |
| `find` | one resource, or nothing | `findBranchByName` |
| `list` | a collection | `listBranches` |
| `create` | a new resource | `createBranch` |
| `add` | put into a collection | `addCommit` |
| `update` | change a value | `updateAuthor` |
| `delete` | destroy | `deleteBranch` |
| `remove` | take out of a collection, without destroying | `removeTag` |
| `clear` | empty a collection | `clearStash` |
| `toggle` | flip a boolean | `toggleProtection` |
| `bulk` + verb | many at once | `bulkDeleteBranches` |

- **Do not add synonyms** such as `fetch`, `load`, `retrieve` or `query`.
- **Business actions use the business's word:** `placeOrder`, `resetPassword`, `reserveInventory`.
- With `find_verb: false`, the project drops `find`, and `get` documents what it does when nothing is found.
- Casing follows the language: `delete_branch`, `DeleteBranch`.

### D8.1. Naming by layer

| Artifact | Shape | Example |
| :---- | :---- | :---- |
| Use-case | verb + noun; `make…` for a factory that injects dependencies | `deleteBranch`, `makeDeleteBranch` |
| UI consumer | the framework's prefix + name | `useDeleteBranch`, `useActiveBranchesView` |
| Adapter function | verb + noun | `listBranches` |
| Cache keys | noun + `Keys` | `branchKeys` |
| Port | noun + `Repository`, or the capability | `BranchRepository`, `ReserveInventory` |
| Adapter type | technology + port | `SqlBranchRepository` |
| Domain event | noun + past verb + `Event` | `BranchDeletedEvent` |
| Domain error | noun + `Error`, one variant per expected failure | `BranchError`: not found, exists |

A use-case and an adapter function may share a name, because the path tells them apart. If the team prefers a suffix on one side, use it everywhere.

## D9. Packaging the Public API

§A5.4 fixes who may import what. This section is about how the surface is expressed.

### D9.1. Single-package projects

**Default: import directly from the file or module that owns the symbol, and let the linter hold the boundary.** Do not add a file per domain that re-exports everything. It hides what is public, invites circular imports and, in some toolchains, slows builds and tests.

If the compiler checks visibility in your language, use that for the surface. It usually cannot express "visible to the root but not to sibling domains", so the check for cross-domain imports is still needed (§L).

### D9.2. Monorepos

When a domain is a package, its declared exports are the surface. Choose one style for the workspace (`monorepo.exports`):

- **`subpaths` (default):** one entry per role, such as `models`, `application`, `views`. Clear, and consumers load only what they use.
- **`single-entry`:** one entry for the whole package. Simple while the public API is small.

The composition root also needs the adapters, so export them as well and let the linter restrict who imports them.

Packages do not stop one domain from depending on another. CI must reject that dependency in the manifests. Domain packages depend only on global-core packages (§S2).

### D9.3. Per-language notes

See §L.

## D10. Managing Complex "Fat" Domains

Never nest `domains/` inside a domain. When one grows too large:

1. **Split it into peer domains (default).** `branch-selection/` and `branch-deletion/` sit side by side. A fat domain is usually two or three contexts in one.
2. **Use internal `features/`** when the workflows really share one model and one data store:

```
src/domains/branch-management/
├── features/
│   ├── selection/        # delivery and application only
│   │   ├── components/
│   │   └── application/
│   └── deletion/
├── core/models/          # one model, shared
└── infrastructure/       # one data store, shared
```

If the parts could have different models or different owners, choose the first. The layer rules apply inside `features/` too, so extend the lint patterns to match it (§A10).

## D11. Testing

| Test | Covers | How |
| :---- | :---- | :---- |
| Unit | models and value objects | no mocks; needing one means the code has a dependency it should not have |
| Application | use-cases | replace ports with in-memory doubles; with no port, use the real adapter or add a port |
| Integration | adapters | a real or close-to-real system, such as a database in a container |
| Contract | messages between separately deployed systems | one shared artifact that both sides verify |
| End-to-end | the composed system | from the outside, few in number |

- **Mock ports, not libraries.** Do not mock pure functions, value objects or code you do not own.
- **Contract tests need one shared artifact.** Two separate suites drift apart while both stay green. Inside one codebase, a kernel type checked by the compiler is enough.
- **Property-based tests** suit value objects. **Snapshot tests** suit stable serialized output only.

**Location (`tests`).** Choose one per project:

- **`domain-root` (default):** one test folder per domain.
- **`per-layer`:** a test folder inside each layer folder.
- **`language-default`:** wherever the language's toolchain expects them. Choose this when it has a fixed convention.

End-to-end tests span domains and live at the project root.

# Appendices

## M. Migrating an Existing Codebase

Do not rewrite. Work in this order:

1. **Turn on the boundary linter in report-only mode.** Record today's violations as a baseline. CI fails only on new ones, and the count may only go down.
2. **Move one pilot domain.** Pick a feature under active work with fairly clean edges. Give it the §A5.1 layers and a public surface, and have old code call it through that surface.
3. **Write down what the pilot taught you** in the conventions file (§D1).
4. **Continue domain by domain, most-changed first.** Code nobody touches can stay as it is. A half-migrated codebase with a baseline is stable.
5. **Build the global core last.** Do not fill it from the old `utils/` and `models/`; let shared concepts earn their place (§A5.2).
6. **Make each rule blocking** once its baseline reaches zero.

Apply the same approach to naming and error translation: enforce them on new code, and fix old code when you touch it.

## S. Scaling to a Monorepo

A domain becomes a package, and an application becomes a composition root:

```
apps/
├── frontend/              # one composition root per side
└── backend/
packages/
├── domains/
│   ├── frontend/billing/  # a domain package belongs to one side
│   └── backend/billing/
└── kernel/                # importable by both sides
```

With one side, use `packages/domains/<domain>/`. An app contains wiring and routing only, and is the only package that imports a domain's `infrastructure/`.

### S1. Benefits of Package Isolation

- **Boundaries checked by the resolver or compiler.** This helps, but it has bypasses and does not stop domain-to-domain dependencies. Keep the linter (§A10).
- **Build and test caching** per package.
- **Independent releases**, where you need them.

### S2. Extracting the Global Core

Each global folder with its own consumers becomes a package: `core/kernel/` → `kernel`, `core/ui/` → `ui-kit`, `core/infrastructure/` → `infrastructure`, or one package per concern. Keep the kernel as small as it was.

### S3. Practical Decisions That Bite

- **When not to extract.** A folder used in one place, or one that is merely big, stays a folder. Extract for real reuse, an independent release or enforced isolation.
- **Internal packages** are private and unversioned, and resolve from the workspace, never from a public registry. **Published packages** need versioning and a changelog.
- **Circular dependencies** between packages: check for them in CI from the first day.
- **Undeclared dependencies:** each package declares what it imports, and a tool verifies it.
- **Consume source or build output**, not a mix (§L1 for TypeScript).

## L. Language and Framework Notes

How the rules land in specific tools. JavaScript/TypeScript and Rust have been tested in real projects. The others apply the same rules but have had less use. Nothing here adds a rule.

| Language | Boundary linter | Keeping the cause (§A8.1) | Domain errors (§D7) |
| :---- | :---- | :---- | :---- |
| JavaScript/TypeScript | `dependency-cruiser` or `eslint-plugin-boundaries` | `new BranchError('NotFound', { cause })` | exceptions, or a result type |
| Rust | compiler visibility + CI check (§L4) | `#[source]` / `#[from]` with `thiserror` | `Result` |
| Go | `internal/` + an import lint | `fmt.Errorf("load branch: %w", err)` | error values |
| Python | `import-linter` contracts | `raise BranchError(...) from err` | exceptions |
| JVM | ArchUnit | the exception's `cause` | exceptions |

### L1. JavaScript and TypeScript

**Boundary linter.** A `dependency-cruiser` starting point for the main layer rules. Adapt the folder names, and check that each rule matches files in your tree:

```js
// One set of rules per source tree.
const boundaries = (src, core = `${src}core/`) => {
  const D = `${src}domains/[^/]+/`;
  const F = `${D}features/[^/]+/`;             // sub-feature folders, §D10
  const delivery = 'views|components|layouts|actions|controllers|resolvers|handlers|ipc|consumers|jobs';
  const app      = 'application|use-cases|hooks|composables|services';

  const DELIVERY = [`${D}(${delivery})/`, `${F}(${delivery})/`];
  const APP      = [`${D}core/(${app})/`, `${F}(${app})/`];
  const INFRA    = `${D}infrastructure/`;
  const global   = (folders) => `${core}(${folders})/`;
  const rule = (name, from, to) => ({ name, severity: 'error', from: { path: from }, to: { path: to } });

  return [
    { name: 'no-cross-domain', severity: 'error',
      from: { path: `${src}domains/([^/]+)/` },
      to:   { path: `${src}domains/`, pathNot: `${src}domains/$1/` } },
    rule('models-stay-pure', `${D}core/(models|ports)/`,
      [INFRA, ...APP, ...DELIVERY, global('application|infrastructure|ui|layouts|styles|assets')]),
    rule('application-never-imports-delivery', APP,
      [...DELIVERY, global('ui|layouts|styles|assets')]),
    rule('delivery-never-imports-infrastructure', DELIVERY,
      [INFRA, global('infrastructure')]),
    rule('infrastructure-imports-domain-only', INFRA,
      [...APP, ...DELIVERY, global('application|ui|layouts|styles|assets')]),
    rule('global-core-never-imports-domains',
      global('kernel|types|utils|infrastructure|application|ui|layouts|styles|assets'), `${src}domains/`),
  ];
};

// Single tree, global_core: nested
module.exports = { forbidden: boundaries('^src/') };

// global_core: flat (§D5): the global folders sit at the src root
//   forbidden: boundaries('^src/', '^src/')

// Sided repo (§A5.5): one set per side, plus the side rules
//   forbidden: [
//     ...boundaries('^src/frontend/'),
//     ...boundaries('^src/backend/'),
//     { name: 'sides-never-import-each-other', severity: 'error',
//       from: { path: '^src/(frontend|backend)/' },
//       to:   { path: '^src/(frontend|backend)/', pathNot: '^src/$1/' } },
//     { name: 'repo-kernel-imports-no-side', severity: 'error',
//       from: { path: '^src/core/' }, to: { path: '^src/(frontend|backend)/' } },
//   ]
```

Add the public-surface and intra-delivery rules for your entry files. For a baseline (§M), use `--ignore-known`.

**Barrel files.** An `index.ts` that re-exports a domain makes dev servers and test runners load everything it reaches. Production bundlers drop the excess only when the modules have no side effects.

**Path aliases** such as `@/domains/*` keep direct imports readable.

**Schemas.** zod, valibot or JSON Schema for the shape check. Do not hide a mismatch with `as`.

**Actor in `AsyncLocalStorage`.** It survives `await`. It can be lost in callback APIs, in event emitters registered outside the context and in hand-written queues; wrap those with `AsyncResource.bind`.

**Monorepo:**

- `exports` hides internals only under `moduleResolution` `node16`, `nodenext` or `bundler`. `paths` aliases and test-runner aliases bypass it.
- Subpath exports point at a file per role, for example `"./models": "./src/core/models/index.ts"`. That small entry file is fine.
- `monorepo.tsconfig: source`: `exports` point at `src/`, the consuming app compiles everything, and there is no `composite`. `compiled`: packages build to `dist/`, `exports` include `types`, and project references with `composite: true` drive the build. Mixing them causes "works in the editor, fails in CI".
- Mark internal packages `"private": true` and depend on them with `workspace:*`. A plain version range can resolve to a public package with the same name (dependency confusion).
- pnpm's strict layout or Yarn PnP blocks undeclared dependencies. With npm, use `knip`, `depcheck` or a `dependency-cruiser` rule.

### L2. Server-state libraries

The §D4.1 split in common libraries:

| | Adapter (`infrastructure/`) | Consumer (`core/application/`) | Invalidate |
| :---- | :---- | :---- | :---- |
| TanStack Query | `queryOptions()` factory | `useQuery`, `useMutation` | `invalidateQueries`, `setQueryData` |
| SWR | key + fetcher | `useSWR` | `mutate` |
| Apollo | document + variables | `useQuery` | `refetchQueries`, `cache.evict` |
| RTK Query | the API slice with its generated hooks | a hook that wraps the generated one | tags |

- Name a TanStack factory `<verbNoun>QueryOptions`. Declare keys `as const`, so prefix matching is type-safe.
- Clients generated by orval, kubb, hey-api or tRPC follow the generated-code rule (§D4.1).

### L3. UI and full-stack frameworks

- **Application folder (`app_logic_dir`):** React and Solid use `hooks/`. Vue and Svelte use `composables/`. Angular uses `services/`, its own term for injectable application logic. Server code, and UI code that does not depend on a framework's reactivity, keeps `application/`.
- **Route directories that stay in place:** Next.js `app/`, Nuxt `pages/`, SvelteKit `src/routes/`, Remix `app/routes/`, Astro `src/pages/`, TanStack Router `src/routes/`. They import `views/` and `actions/`; their loaders and endpoints may import use-cases (§A5.4).
- **Next.js, Nuxt, SvelteKit and Remix** own the client/server seam, so keep one tree. Split into sides only when a separate backend service exists (§A5.5).
- **Next.js Server Actions** are public POST endpoints. Middleware (`proxy` from version 16) and layouts do not protect them: authorize inside the action or its use-case. In production, React replaces thrown messages with a generic one, so return expected failures.

### L4. Rust and Tauri

- **Visibility** (`pub`, `pub(crate)`) shapes the surface but cannot keep sibling domains apart in one crate: `pub(crate)` items are visible to all of them. Add a CI check that rejects `use crate::domains::x` outside `domains/x/`, or use one crate per domain and reject cross-domain entries in `Cargo.toml`.
- A `pub use` at a module root is visibility, not a barrel.
- **Error translation:** one `From<SqlxError>` per adapter, mapping only the expected variants and wrapping the rest as unexpected.
- **`tokio::task_local`** is not inherited by a spawned task. Capture the value and scope it again.
- **Tauri is a sided repo** (§A5.5). The webview and `src-tauri/` each have their own `domains/`.
- **Tauri commands** are delivery, in `ipc/`. Their error must implement `Serialize`: define a separate error type there, with a `From` for the domain error. Do not derive `Serialize` on the domain error.
- **Wiring** happens in `lib.rs` with `app.manage(...)`; handlers receive `State<T>`.
- **Blocking work** goes to `spawn_blocking`. A synchronous command runs on the main thread, and an async one can starve the runtime.
- **One crate per domain with Tauri:** `generate_handler!` must see the generated command items, so re-export the command module.

### L5. Go

`internal/` and capitalization shape the surface; sibling domains still need an import lint. Tests sit beside the code in `_test.go` files (`tests: language-default`).

### L6. Python

Declare layers and independent domains in `import-linter`. Avoid mass re-exports in `__init__.py`. `contextvars` are copied into asyncio tasks, but threads need explicit propagation.

### L7. JVM and .NET

Architecture rules run as ordinary tests, with ArchUnit on the JVM. DI containers offer request-scoped beans or services, which suit `actor: request-scope`. Test source trees are separate by convention (`tests: language-default`).

## G. Glossary

- **Actor:** who is performing the operation: a user, a service or the system (§D6).
- **Adapter:** the concrete implementation of access to an external system (§A4).
- **ADR (Architecture Decision Record):** a short note with the context, decision and consequences of one choice (§A11). Number 0000 is the conventions file (§D1).
- **Aggregate:** objects that must change together, reached through one root. The unit of consistency (§D4, §A8.3).
- **Anti-corruption layer:** a translation that keeps a foreign model out of yours (§A5.3).
- **Barrel file:** a file that only re-exports other files (§D9.1).
- **Bounded context:** a boundary inside which each term has one meaning. Each `domains/` directory is one (§A5).
- **Choreography / orchestration:** domains reacting to each other's events, versus one domain that owns the process (§A6.3).
- **Composition root:** the entry files that construct adapters and inject them (§A5.4, §A9).
- **Contract test:** a test where both sides of a message verify the same artifact (§D11).
- **Conventions file:** `docs/adr/0000-conventions.md`, the project's answers to Part II (§D1).
- **Dependency injection:** passing a dependency in instead of creating it inside.
- **Domain:** in DDD, the problem space. In this guide, usually the directory that implements one bounded context.
- **Domain event:** a typed record that something happened, such as `BranchDeletedEvent` (§A6).
- **DTO (Data Transfer Object):** the shape of data at a boundary, with no behavior (§D4).
- **Entry layer:** the files that receive external triggers and hand them to a domain (§A5.4).
- **Entry point (delivery):** the delivery folders the entry layer may import (§A5.1).
- **Global core:** `src/core/`, the application's foundation (§A7, §D5).
- **Outbox:** a table where events are written in the same transaction as the state change (§A8.3).
- **Port:** an interface owned by the domain and implemented by an adapter (§D4).
- **Primitive obsession:** using plain strings and numbers for concepts that deserve a type (§D4).
- **Public surface:** what may be imported from outside a domain, and by whom (§A5.4).
- **Repository:** an adapter that loads and saves aggregates (§D4).
- **Saga:** a workflow across domains with its own state and compensation (§A6.3).
- **Shared kernel:** the small set of contracts several domains agree on, in `core/kernel/` (§A5.3, §A7).
- **Side:** a separately deployed part of one repo, such as the frontend (§A5.5).
- **Unit of work:** one transaction, opened and closed by the application layer (§A8.3).
- **Use-case:** one action a user or system performs, end to end (§A4).
- **Value object:** an immutable type defined by its value, valid by construction (§D4).
- **Vertical slice:** all the code of one feature, kept together (§A3).
- **View:** a UI entry point that a route renders directly (§A5.1).
