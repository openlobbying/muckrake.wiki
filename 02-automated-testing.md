# Plan: Automated Testing

## Goal

Build a practical automated test suite for OpenLobbying that protects the highest-risk parts of the pipeline and product surface without creating a heavy maintenance burden.

The test strategy should focus first on correctness of data extraction, canonical serving, release safety, and core API behavior.

## Why this matters

Muckrake’s architecture is strong, but the absence of visible automated tests is a major project risk.

The highest-risk failure classes are:

- parser regressions in crawlers
- bad cleanup logic causing entity drift
- NER materialization regressions
- canonical ID regressions after load or dedupe
- release build/publish failures that surface only late
- API response changes that break the frontend

## Test scope

Prioritize tests for:

- integration with comparison-time normalization already provided by `nomenklatura`/`rigour`
- crawler fixture parsing
- cleanup functions
- NER materialization
- SQL store canonical behavior
- search materialization and API behavior
- release build/publish workflow
- a few frontend contract tests where data shape matters

Do not start with broad end-to-end browser automation. That is lower value than pipeline and API protection right now.

## Proposed test layout

Add a conventional test tree under `muckrake/tests/`.

Suggested structure:

- `tests/cleanup/`
- `tests/crawlers/`
- `tests/ner/`
- `tests/dedupe/`
- `tests/load/`
- `tests/release/`
- `tests/api/`
- `tests/fixtures/`

## Testing framework

Use `pytest`.

Why:

- natural fit for fixture-heavy parser tests
- easy temp-dir and temp-db support
- low boilerplate

Add support utilities for:

- temporary data path and artifact path
- temporary Postgres test database or isolated schema
- fixture loading helpers for HTML, CSV, JSON, and pack files
- helper assertions for FtM statements and entities

## Test categories

### 1. Cleanup unit tests

Target:

- the thin graph-shaping `muckrake.cleanup` package from `01-cleanup-and-entity-extraction.md`

Examples:

- person title detection
- public body detection
- safe split vs no split cases
- structured hint extraction cases

These should be fast, deterministic, and broad.

Do not duplicate `rigour`’s stopword or token-normalization test surface in Muckrake.

### 2. Blocking and matching normalization integration tests

Target:

- the way loaded Muckrake entities interact with `nomenklatura` blocking and matching

Examples:

- stopwords do not dominate blocking tokens
- tokenization behaves sensibly for organization and person names
- shallow punctuation variation does not prevent candidate generation

These should be integration-style tests, not re-implementations of `rigour` unit tests.

### 3. Crawler fixture tests

Target:

- representative datasets, not every dataset on day one

Start with:

- ORCL
- PRCA
- Open Access meetings
- HMT meetings/hospitality/travel
- one Parliament importer

Approach:

- store fixture HTML/CSV/JSON in `tests/fixtures/`
- monkeypatch fetch helpers or resource paths
- assert the emitted statements, not just row counts

What to verify:

- expected schemata
- stable IDs where relevant
- key properties and relationships
- safe handling of unresolved text

### 4. NER tests

Target:

- `muckrake/src/muckrake/extract/ner/`

Verify:

- candidate generation idempotence
- approved-candidate lookup behavior
- replacement-plan construction
- original entity suppression when extraction applies
- reference rewriting to extracted entities

Important edge cases:

- invalid extraction JSON
- duplicate approved candidates with same fingerprint
- no candidate found

### 5. Load and canonical-serving tests

Target:

- `muckrake/src/muckrake/load.py`
- `muckrake/src/muckrake/store.py`
- resolver-aware serving behavior

Verify:

- loading replaces prior dataset statements only for selected datasets
- canonical IDs are applied as expected
- `MergedSQLView.get_entity()` assembles merged statements correctly
- search materialization includes canonicalized actors

### 6. Release tests

Target:

- `muckrake/src/muckrake/release.py`
- `muckrake/src/muckrake/runs.py`

Verify:

- release build uses latest successful dataset runs
- missing artifacts fail loudly
- release manifest is correct
- publish refuses when published DB equals working DB
- resolver state is copied before load
- published DB ends up with expected statements and search materialization

### 7. API tests

Target:

- `muckrake/src/muckrake/api/server.py`

Verify:

- `/search` filtering and pagination
- `/stats` response shape and fallback behavior
- `/profiles/{id}` and `/entities/{id}/graph`
- admin dedupe endpoints authentication and response shapes

Add regression tests whenever API behavior changes or bugs are found manually.

### 8. Frontend contract tests

Keep these narrow.

Focus on:

- route loaders that depend on API shape
- homepage stats contract
- search result contract
- profile page contract

Likely touchpoints:

- `openlobbying/src/routes/+page.ts`
- `openlobbying/src/routes/search/+page.ts`
- `openlobbying/src/routes/profile/[id]/+page.ts`
- `openlobbying/src/lib/types.ts`

## Fixture strategy

Prefer small, named fixtures over giant snapshots.

Fixture types to add:

- ORCL profile HTML and snapshot JSON
- PRCA page HTML
- Open Access CSV rows
- HMT publication table extracts
- minimal statement packs for load and release tests
- recorded search/materialized-view cases

Keep fixtures stable and documented.

## CI strategy

Phase the test suite.

### Phase 1

- run cleanup, crawler fixture, and core API tests on every PR

### Phase 2

- run release and canonical-serving tests on every PR

### Phase 3

- run slower enrichment and wider dataset tests on a scheduled basis or on demand

## Developer workflow expectations

Adopt a simple rule:

- every bug in cleanup, parsing, canonical serving, or API shape should get a regression test

This is the most important cultural change, more than the initial test count.

## Deliverables

- `pytest` test scaffold
- first fixture pack for priority datasets
- unit tests for cleanup
- integration tests for load/release/API contracts
- developer docs for running the suite locally

## Risks

- test suite becomes too slow or brittle
- fixtures become hard to update
- low-value snapshot testing replaces targeted assertions

## Mitigations

- keep fixtures small and purpose-specific
- test critical properties, not every output field
- separate fast and slow suites

## Success criteria

- parser regressions are caught before release
- release-publish safety checks are exercised automatically
- API response contracts are stable enough for the frontend to evolve safely
- developers add regression tests as part of normal bug fixing

## Suggested milestones

1. Add `pytest` config and test directories.
2. Add cleanup unit tests for graph-shaping helpers.
3. Add integration tests around blocking/matching normalization.
4. Add crawler fixture tests for meetings, PRCA, and ORCL.
5. Add load/canonical-serving tests.
6. Add release build/publish tests.
7. Add API contract tests for `/search`, `/stats`, and `/profiles/{id}`.
8. Add narrow frontend contract tests for route loaders.
