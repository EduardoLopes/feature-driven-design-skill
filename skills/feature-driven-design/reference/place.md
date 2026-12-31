# place — where does ONE artifact belong, and why

Answer a single placement question: a file, hook, type, adapter, view, store, query, or value object — which layer, which folder, what name. Output is a destination + a one-line justification citing the guide. Nothing more: no tree, no migration plan, no audit. If the question is really "is this whole module right?" that's `review`; if it's "lay out a new feature," that's `scaffold`.

## When to use

"Where should this `useDebounce` go?" · "Does this validation belong in the component or the use-case?" · "Is `UserId` domain or shared?" · "Where does the optimistic-update logic live?" — one symbol, one home.

## Read first

- **§D1 / the conventions file** — `docs/adr/0000-conventions.md` fixes `app_logic_dir`, `global_core`, `casing`, `query_keys`, `tests`; use its values, not the defaults. **§L** has the notes for the project's language or library.
- **§A4** — the four layers and the dependency rule (the spine of every placement).
- **§A5.1, §D3–§D4** — domain folder structure. The **table in §D4.1** answers most frontend placement questions directly.
- **§D4.1** — the server-vs-UI-state split, when the artifact is a query, mutation, options factory, or a hook; **§A6.1** if the key is invalidated by another domain.
- **§A5.3** — only if the artifact looks shared: ids/enums/event-types/query-keys → `core/kernel/`; the "same concept or two concepts sharing a name?" test.
- **§D5** — global-core homes: `core/ui/`, `core/application/` (app-wide UI state like `useTheme`; it takes the `app_logic_dir` name, so `core/hooks/` in a React project), `core/utils/`, `core/infrastructure/`; **§A7** — which of those the artifact's own layer is allowed to import.
- **§A6.3 / §A5.4** — if the artifact is glue between two domains (a saga's adapter): it lives at the composition root.
- **§A5.5** — only in a sided repo (frontend + backend trees): what may cross sides.
- **§D8 / §D8.1** — if naming is part of the question (verb, and per-layer shape).

## Flow

1. **Classify the artifact.** Pure rule / value object / entity? Use-case or consuming hook? Transport/adapter/query fn? DTO? UI component? UI state? A port (interface)?
2. **Map it to a layer** using the mental model + the §D4.1 table. Watch the common traps: a DTO is *not* a domain model (§D4); a query/mutation **function + its key/options factory** is `infrastructure/`, while the **hook that consumes it** (filters, invalidation) is `core/application/` (§D4.1); a *generated* data hook stays whole in `infrastructure/`; a business-rule state machine is `core/`, an interaction-only one is delivery (§D4.1); an adapter that calls *another domain's* use-case belongs to the composition root, not to either domain (§A6.3).
3. **Decide the scope: domain-local vs. global core.** Default to domain-local. Promote to the global `core/` only if it's genuinely the *same* concept across domains (apply the §A5.3 test) — and to `core/kernel/` only if it's a frozen contract (ids, enums, event types, query keys). When unsure, **duplicate** (§A5.2). In a sided repo (§A5.5), an artifact needed by both frontend and backend goes to the repo-level `core/kernel/` only if it's a pure contract or genuinely isomorphic pure logic — otherwise one copy per side.
4. **Name the exact folder + file** using the host language's casing (§D2), the §D8 verb for an operation, and the §D8.1 per-layer shape (`deleteBranch` use-case vs `useDeleteBranch` hook vs `SqlBranchRepository` adapter).
5. **Flag any boundary risk** the placement would create (e.g. "putting this in the global `core/` makes two domains depend on it — that's a cross-domain coupling unless it's a frozen contract").

## Output

One destination path, one sentence of rationale citing the section, and (only if relevant) a one-line "watch out". Example:

> `src/core/hooks/use-debounce.ts` — it's app-wide, framework-bound UI logic with no domain knowledge, so it's a global-core hook, not domain code (§D4.1 UI-state split; §D5 `application/`, named `hooks/` in this React project).

No directory tree, no migration plan.

## Never

- Return a full tree or a migration plan — that's `map`.
- Recommend promotion to the global `core/` without applying the §A5.3 "is this actually one concept?" test — most aren't.
- Place a query/mutation **fn** in `core/application/` or its **consuming hook** in `infrastructure/` — that seam is the point (§D4.1).
- Let delivery code import the global `core/infrastructure/` (§A7) — a component that needs the HTTP client needs a use-case.
