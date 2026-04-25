# Plan: Cleanup and Entity Extraction Boundaries

## Goal

Define one coherent operating model for:

- graph-shaping cleanup during crawl and extraction
- NER candidate generation and review for genuinely complex text
- comparison-time normalization during blocking, matching, and dedupe
- load and release behavior after cleanup and review decisions have already been made

The practical outcome should be a thin shared cleanup layer in `muckrake/` for graph-shaping source problems, while basic stopword handling, token normalization, and comparison-oriented name cleanup continue to live in the matching stack that already uses `nomenklatura` and `rigour`.

## Why this matters

The earlier cleanup plan was too split up and still blurred two different concerns:

- changing messy source text so the emitted graph is structurally correct
- normalizing names so matching and dedupe work better later

Those are related, but they are not the same stage and should not share one undifferentiated cleanup layer.

If OpenLobbying mixes them, the likely result is:

- duplicated normalization logic in crawl code
- accidental mutation of source values before they are materialized
- more surprising interactions between cleanup, NER, and dedupe review
- harder-to-debug fingerprint drift and matching behavior

## Architectural conclusion

The code in `rigour/`, `nomenklatura/`, and `opensanctions/` supports a narrower and clearer split.

### `rigour`

`rigour` mainly provides comparison-oriented normalization primitives.

Examples:

- `rigour.text.stopwords.normalize_text()`
- `rigour.text.stopwords.is_stopword()`
- `rigour.names.prenormalize_name()`
- `rigour.names.normalize_name()`
- `rigour.names.tokenize_name()`

These helpers are strong inputs for tokenization, blocking, and comparison. They do not decide whether one source field should become one actor, many actors, or unresolved text.

### `nomenklatura`

`nomenklatura` already applies this kind of cleanup where it belongs: in blocking and matching.

Examples:

- `nomenklatura.blocker.tokenizer.tokenize_entity()`
- `nomenklatura.matching.compat.fingerprint_name()`
- `nomenklatura.matching.name_based.names`

That means Muckrake already gets comparison-time cleanup once entities are materialized and enter resolver-aware storage.

### `opensanctions`

OpenSanctions still performs cleanup during extraction when the source text would otherwise produce the wrong graph.

Examples:

- `zavod.helpers.names.split_comma_names()`
- `zavod.extract.names.clean.clean_names()`
- `zavod.entity.Entity.unsafe_add()` preserving `original_value`

That is the right model for OpenLobbying as well: keep comparison normalization in matching, but still do narrow source-shaping cleanup before materialization when graph shape depends on it.

## Stage boundaries

### Stage 1: Crawl and import

Purpose:

- turn source records into the right FtM statements and relationships

What belongs here:

- whitespace and shallow punctuation cleanup when it changes emitted values safely
- splitting composite source fields when the source semantics clearly contain multiple actors
- extracting structured hints embedded in labels, such as company numbers
- deciding a raw value is too ambiguous to emit directly
- preserving raw or original source text when emitted values are cleaned or shortened
- routing unresolved leftovers into `namesMentioned`, notes, or similar traceable fields
- conservative actor classification only when needed to choose an emitted schema

What does not belong here:

- stopword stripping for comparison
- fuzzy matching or identity assignment
- aggressive normalization for dedupe
- a new Muckrake-local fingerprinting stack

Internal resources:

- `muckrake/src/muckrake/dataset.py`
- dataset crawlers under `muckrake/datasets/`
- shared meeting helpers such as `muckrake/datasets/gb/meetings/common.py`
- new shared `muckrake/src/muckrake/cleanup/` package

External resources:

- none required for the first version

### Stage 2: NER candidate generation and review

Purpose:

- handle text that still contains multiple actors or relationships after deterministic graph-shaping cleanup

What belongs here:

- candidate generation for genuinely complex text fragments
- cleanup-aware eligibility checks so obvious deterministic cases are excluded
- review metadata explaining why NER was invoked
- reviewer decisions about what entities are present in a text fragment

What does not belong here:

- basic delimiter splitting that crawl-time cleanup can do deterministically
- identity resolution between already materialized entities
- silent changes to fingerprint semantics

Internal resources:

- `muckrake/src/muckrake/extract/ner/pipeline.py`
- `muckrake/src/muckrake/extract/ner/storage.py`
- `muckrake/src/muckrake/extract/ner/review.py`
- `muckrake/src/muckrake/extract/ner/materialize.py`
- shared `muckrake.cleanup` helpers used as pre-checks

External resources:

- current NER model/runtime already used by Muckrake
- no new external service should be required for deterministic cleanup

### Stage 3: Load and materialization

Purpose:

- apply approved extraction-time transformations and load statements into resolver-aware storage

What belongs here:

- applying approved NER replacements
- preserving raw-source traceability through the transformed statements
- loading cleaner statement packs into SQL storage

What does not belong here:

- new broad cleanup passes
- silent name normalization that changes resolver behavior incidentally

Internal resources:

- `muckrake/src/muckrake/load.py`
- `muckrake/src/muckrake/store.py`
- `muckrake/src/muckrake/extract/ner/materialize.py`

External resources:

- none

### Stage 4: Blocking, matching, xref, and dedupe

Purpose:

- decide which materialized entities may refer to the same actor

What belongs here:

- stopword handling
- token normalization
- name fingerprinting
- blocking-token generation
- candidate matching and canonical review

What does not belong here:

- parser repairs for composite source fields
- reconstructing entities that should have been split earlier
- review of free-text extraction semantics

Internal resources:

- `muckrake/src/muckrake/dedupe/`
- `nomenklatura` matching/blocking integration points already used by Muckrake

External resources:

- `nomenklatura`
- `rigour`

### Stage 5: Release and publish

Purpose:

- publish a coherent, canonicalized graph and its derived materializations

What belongs here:

- manifesting which dataset runs and review state were included
- rebuilding search and future analytical materializations
- verifying the published graph is internally coherent

What does not belong here:

- late cleanup of source parsing problems
- ad hoc mutation of entity names to improve search or matching after the fact

Internal resources:

- `muckrake/src/muckrake/release.py`
- `muckrake/src/muckrake/runs.py`
- `muckrake/src/muckrake/api/view.py`

External resources:

- none for the cleanup layer itself

## Shared cleanup scope

The first version of `muckrake.cleanup` should be small and deterministic.

Include:

- safe composite splitting
- actor classification only for emission choices
- structured hint extraction such as company numbers from labels
- raw-text preservation helpers
- explicit `unknown` and `unsafe to split` outcomes

Do not include:

- fuzzy duplicate merging
- automatic canonical assignment
- comparison-time stopword or token normalization
- a new generic strong or weak normalization hierarchy
- LLM-dependent cleanup

## Proposed module layout

Add a thin package under `muckrake/src/muckrake/cleanup/`.

Suggested files:

- `__init__.py`
- `source.py`
- `split.py`
- `classify.py`
- `extract.py`
- `patterns.py`

Suggested responsibilities:

- `source.py`: conservative emitted-value cleanup plus raw/original preservation helpers
- `split.py`: deterministic composite splitting with false-positive avoidance
- `classify.py`: person, organization, public body, and unknown heuristics used only for emission choices
- `extract.py`: structured hint extraction such as company numbers from display text
- `patterns.py`: curated patterns shared by the rest of the package

## Rules for stage interaction

### Rule 1: Deterministic graph-shaping cleanup happens before NER

If a string can be fixed safely with deterministic rules, fix it before NER candidate generation.

Examples:

- obvious semicolon splitting
- embedded company-number extraction
- safe removal of display noise from actor labels

### Rule 2: NER is for residual complexity, not shallow parser cleanup

Use NER when deterministic cleanup still leaves one fragment containing multiple actors, roles, or relationships.

Examples:

- free-text counterparty descriptions
- one field containing names plus roles
- text where actor boundaries are contextual rather than delimiter-based

### Rule 3: Dedupe review is for identity, not extraction

NER review asks: what entities are present in this text?

Dedupe review asks: are these materialized entities the same actor?

Those review flows should stay separate.

### Rule 4: Fingerprint behavior must remain explicit

Current NER approval lookup depends on raw-text fingerprinting by property name. Do not silently switch to cleanup-normalized fingerprints. If that ever changes, treat it as an explicit migration.

## Dataset priorities

Start where the codebase already shows graph-shaping pressure:

- `datasets/gb/meetings/open_access/`
- `datasets/gb/meetings/hmtreasury/`
- `datasets/gb/prca/`
- `datasets/gb/orcl/`
- high-value Parliament and FIRS imports with semi-structured actor text

The first target should be to replace duplicated meeting-helper heuristics with shared helpers, not to refactor every crawler at once.

## Workflow model

Recommended operator workflow:

1. crawl datasets
2. run cleanup-aware NER extraction where relevant
3. review NER candidates
4. load data
5. run xref and dedupe review
6. build and publish release

This preserves Muckrake's current strengths:

- immutable crawl artifacts remain the source of raw extracted statements
- review decisions remain explicit state, not hidden side effects
- the published database still serves canonicalized entities separately from the working pipeline database

## Observability

Add cleanup and extraction counters so behavior stays visible.

Suggested crawl-time counters:

- `graph_shape_names_cleaned`
- `graph_shape_values_split`
- `graph_shape_values_unresolved`
- `graph_shape_public_bodies_detected`
- `graph_shape_metadata_extracted`

Suggested NER counters:

- `ner_candidates_generated`
- `ner_candidates_skipped_by_cleanup`
- `ner_candidates_with_unresolved_leftovers`

Where practical, store them through existing dataset and run stats paths.

## Testing plan

Add tests across the stage boundaries, not just inside individual helpers.

Unit tests:

- safe split vs no split cases
- person and public-body classification
- structured hint extraction
- raw-text preservation behavior

Integration tests:

- cleaned text that should no longer generate NER candidates
- complex text that should still generate NER candidates
- approved NER candidates that reduce downstream dedupe noise
- no unintended fingerprint drift from cleanup-only refactors
- loaded entities still participate correctly in resolver and canonical serving flows

Do not recreate `rigour`'s unit-test surface inside Muckrake.

## Deliverables

- one documented operating model for cleanup, NER, dedupe, and release boundaries
- new `muckrake.cleanup` package
- migration of meeting-helper logic onto shared cleanup primitives
- cleanup-aware NER eligibility checks and review metadata
- tests covering cleanup, NER, load, and dedupe boundaries
- docs that make internal and external dependencies at each stage explicit

## Risks

- over-aggressive splitting creates bad entities
- cleanup and matching responsibilities drift back together
- NER becomes too conservative and misses useful candidates
- raw-text traceability is weakened by cleanup refactors

## Mitigations

- prefer false negatives over false positives in graph-shaping cleanup
- keep cleanup helpers pure, deterministic, and side-effect free
- preserve original source text whenever emitted values change materially
- treat fingerprint changes as explicit migrations
- roll out crawler adoption dataset by dataset behind fixtures and regression tests

## Success criteria

- fewer bad entities caused by composite or semi-structured source fields
- fewer low-value NER candidates caused by shallow formatting issues
- less duplicated cleanup logic in dataset crawlers
- no accidental second normalization stack for matching and dedupe
- clearer reviewer expectations across cleanup, NER, and dedupe workflows

## Suggested milestones

1. Create `muckrake.cleanup` and its test scaffold.
2. Move meeting splitting and classification logic onto shared helpers.
3. Add cleanup-aware eligibility checks to NER extraction.
4. Adopt shared helpers in Open Access, HMT, PRCA, ORCL, and selected Parliament imports.
5. Add stage-boundary regression tests across cleanup, NER, load, and dedupe.
6. Document operator workflow and release expectations.
