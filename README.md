# feature-driven-design-skill

An agent skill that structures, places, reviews and evolves feature code under
**Vertical Slice Architecture + Domain-Driven Design** — one philosophy for
frontend, backend, desktop and monorepo code. Every decision cites a section of
a single authoritative guide, so a reader can check the reasoning.

Works in Claude Code, Cursor, Codex and 70+ other agents.

## Install

Two ways in. Pick one — they install the same skill.

### Any agent: the skills CLI

```bash
# Install for this project (Claude Code, Cursor, Codex, +70 agents)
npx skills add EduardoLopes/feature-driven-design-skill

# Or globally — available in every project
npx skills add EduardoLopes/feature-driven-design-skill --global

# See what's inside before installing
npx skills add EduardoLopes/feature-driven-design-skill --list
```

Installed this way the skill is invoked as `/feature-driven-design`.

### Claude Code: the plugin

Claude Code only, but it can keep itself updated from git and its commands are
namespaced under `edur:` — so `/edur:feature-driven-design` keeps working even
when another skill on the machine claims the same name.

```bash
# Register the marketplace, then install
/plugin marketplace add EduardoLopes/feature-driven-design-skill
/plugin install edur@feature-driven-design-skill

# Pull the newest version now — or turn on auto-update once:
# /plugin → Marketplaces → feature-driven-design-skill → Enable auto-update
/plugin marketplace update feature-driven-design-skill
```

To give a whole team the skill with no setup at all, commit this to the repo's
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "feature-driven-design-skill": {
      "source": { "source": "github", "repo": "EduardoLopes/feature-driven-design-skill" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "edur@feature-driven-design-skill": true }
}
```

## Quick start

```bash
# First, on a fresh repo: decide the guide's open choices once and record them
# in docs/adr/0000-conventions.md — every later command reads that file
/feature-driven-design setup

# No argument: reads the tree and suggests 2–3 pointed next steps
/feature-driven-design

# Where does this one file / hook / type / adapter belong, and why?
/feature-driven-design place src/hooks/useBranchFilters.ts

# Audit a diff, file or folder — findings by severity, citing §+file:line
/feature-driven-design review src/domains/billing

# Whole-project current-vs-ideal report + ordered migration plan
/feature-driven-design map --path apps/web
```

The skill also fires on its own when the request is structural — "where should
this go", "is this following our architecture guide", "restructure by feature",
"set up the boundary linter" — without naming it.

## Commands

| Command | What it does |
| --- | --- |
| `setup [--path dir] [--update] [--defaults]` | Detect and ask the guide's open code-design choices once; write `docs/adr/0000-conventions.md`, which every other command reads. |
| `place [symbol/file]` | Where one file / hook / type / adapter / view belongs, and why. |
| `scaffold [domain]` | Lay out a new domain or feature module by layer, creating folders only as needed. |
| `review [diff/file/folder]` | Audit a bounded scope; findings by severity citing `§` + `file:line`; optional `--fix`. |
| `map [--path dir] [--complex] [--apply]` | Whole-project current-vs-ideal overview + migration plan; `--apply` restructures with `git mv`. |
| `migrate [--path dir]` | Brownfield adoption: ratchet, strangler-fig, pilot domain. |
| `enforce [--path dir]` | Boundary linter, migration check, CODEOWNERS and pre-commit hook for the five tool-checked architecture rules. |
| `errors [target]` | Error and transaction boundaries: expected vs unexpected, translation at the edge, outbox. |
| `monorepo [--path dir]` | Scale domains into packages: exports, tsconfig paths, phantom dependencies. |

`place` answers where ONE symbol goes. `review` judges a BOUNDED scope you hand
it. `map` takes the WHOLE project. `setup` comes first: without a conventions
file the commands apply the guide's defaults and say so.

## The model in one screen

Four layers; dependencies flow inward — `Delivery → Application → Domain ← Infrastructure`.
A domain (one bounded context) lives in `src/domains/<feature>/`:

```
src/domains/branch-management/
├── views/ components/ layouts/          # Delivery  (or controllers/ resolvers/ handlers/ ipc/ on the backend)
├── core/
│   ├── models/                          # Domain — pure rules, value objects, ports
│   └── application/ (hooks/composables) # Application — use-cases / consuming hooks
├── infrastructure/                      # Adapters — transport, wire format, error translation
└── types/  translations/  utils/  tests
```

Delivery imports domain models but runs behavior only through use-cases, and
never touches infrastructure. Six architecture rules,
the same in every project — five checked by tools rather than remembered (no
cross-domain imports; layer rules inside a domain, including which global-core
folders each layer may reach; a narrow public surface; components never import
views; each domain owns its tables) and one held by review (route files only
wire).
Everything else — folder names, naming, error mechanism, test layout — is code
design: a default each project confirms or changes once with `setup`. The full text,
rationale, testing pyramid, anti-patterns and glossary live in
[`skills/feature-driven-design/guide.md`](skills/feature-driven-design/guide.md)
— Part I, Architecture (§A1–§A11: the rules, the same in every project) and
Part II, Code Design (§D1–§D11: defaults each project decides once in its
conventions file), plus appendices (§M, §S, §L, §G). The skill reads it section by
section and cites it as `§A5.2`, `§D4.1`, …

Framework vocabulary is detected once per task (`hooks` for React, `composables`
for Vue/Svelte, `services` for Angular, `application` for backends, Rust, Go,
Python) so the same rules read naturally in any stack. The guide was developed
and tested in JavaScript/TypeScript and Rust projects and is meant for any
language; what is specific to one stack is in its Language Notes (§L).

## Repository layout

```
.claude-plugin/
  marketplace.json   # marketplace `feature-driven-design-skill`, exposing the plugin `edur`
  plugin.json        # the plugin manifest — its `version` is canonical; marketplace.json mirrors it
skills/feature-driven-design/
  SKILL.md           # the skill: mental model, rules, command routing
  guide.md           # the authoritative guide: Part I §A, Part II §D, appendices — single source of truth
  reference/         # one flow file per command
    setup.md  place.md  scaffold.md  review.md  map.md
    migrate.md  enforce.md  errors.md  monorepo.md
```

The skill registers itself as the `/feature-driven-design` slash command
(`/edur:feature-driven-design` when installed as the plugin) — there is no
separate command file.

## License

MIT © Eduardo Lopes
