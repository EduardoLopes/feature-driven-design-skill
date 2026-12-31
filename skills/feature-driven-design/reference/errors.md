# errors — design error & transaction boundaries

How errors flow through layers shapes every signature in the codebase; where transactions begin and end is its sibling question. Design both together: one error mechanism, translation at each boundary, a hard split between expected and unexpected failures, and one transaction per use-case.

## When to use

"How should errors flow from the SQL layer up to the HTTP response?" · "Where do transactions live?" · "Should this return a Result or throw?" · "How do we publish an event without the dual-write bug?" · designing or reviewing a feature's failure + consistency model.

## Read first

- **§D1 / the conventions file** — `error_mechanism`, `invariant_status`, `actor` are already decided if the file exists; design around them and don't re-open the choice.
- **§D7** — choose one error mechanism (exceptions / `Result` / tuples) and apply it consistently; don't mix.
- **§A8.1** — translate *expected* failures at every boundary; the outbound (infra→domain→delivery) and inbound (shape→400, invariant→422) mapping tables; cause-chaining; one translator per adapter. **§L** — the chaining idiom per language; **§L4** — Tauri command errors.
- **§A8.2** — expected vs. unexpected: unexpected failures bypass the vocabularies and meet one top-level handler.
- **§A8.3** — transactions: one use-case = one transaction, owned by the application layer; one aggregate per transaction; the transactional outbox vs. dispatch-after-commit.
- **§D6** — actor propagation and why `InsufficientPermissions` is a legitimate domain error.
- **§A9.1** — Server Actions: return expected failures across the RSC boundary, don't throw.
- **§D8.1** — the error type's name shape (`<Noun>Error` with a `kind` per expected failure).

## Flow

1. **Pick ONE mechanism** for domain errors — the recorded `error_mechanism` if the conventions file exists (§D1), otherwise the language's native one (exceptions in JS/Python/Java/C#, `Result` in Rust, tuples in Go) — and commit to it everywhere.
2. **Define the domain error vocabulary** — `BranchNotFound`, `InsufficientPermissions`, `InvariantViolation` — **expected failures only**. No per-infrastructure-failure variants (`BranchError::PoolTimedOut` is a smell — the domain has nothing to say about connection pools).
3. **Place the translators at each boundary.** Infrastructure → domain: one **factored** translator per adapter (`mapSqlError`, a base-repository wrapper, a `From<SqlxError>` impl) that maps **only the expected variants** (`RowNotFound → NotFound`, `UniqueViolation → Exists`) and passes everything else through as an opaque `Unexpected(cause)`. Domain → delivery: the delivery layer maps `BranchError` → HTTP status / IPC code / GraphQL extension. **Every translation chains the cause** (`{ cause: err }`, `#[source]`, `%w`, `raise … from err`) — a dropped cause turns every incident into archaeology.
4. **Wire the single delivery-edge handler** for unexpected failures: they propagate untranslated to **one** top-level handler that logs the full cause chain, reports to tracking, and returns a generic 500 / internal-error code. That catch-log-map is required and is *not* "handling".
5. **Inbound validation, two layers:** malformed shape fails the delivery-layer schema parse → **400** (never reaches the domain); shape-valid but invariant-breaking fails the value-object constructor → **422** (or 400 if the team doesn't distinguish — pick one). Construct value objects during DTO→domain translation so both surface at the same boundary (§D4).
6. **Transactions:** the application layer owns the transaction through a **unit of work** implemented in `infrastructure/`, behind a port in `core/` when the project's `ports` choice calls for one (§D4); the domain never imports a transaction type. **One use-case = one transaction; modify one aggregate per transaction.** For events, avoid the `save()` then `publish()` dual write: use a **transactional outbox** (write the event in the same tx; a relay publishes) or, in an in-memory monolith, dispatch only *after* commit.

## Output

The chosen mechanism + why; the domain error enum (expected variants only); where each translator sits + the boundary mapping table; the single edge-handler wiring; and the transaction/outbox design — each decision citing §A8.x. When implementing, stubs placed by layer (port in `core/` where one is used, translator + adapter in `infrastructure/`, status mapping in delivery).

## Never

- Mix error mechanisms for domain errors — some use-cases returning, others throwing (§D7).
- Add per-infrastructure-failure variants to the domain vocabulary (§A8.2).
- Drop the cause when translating (§A8.1) — chain it every time.
- Let raw infrastructure errors leak past the adapter to save typing — factor the translator instead (§A8.1).
- Pair `repository.save()` with `bus.publish()` as a dual write (§A8.3) — use the outbox or dispatch-after-commit.
