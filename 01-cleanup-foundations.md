# Plan: Cleanup Foundations

## Goal

Add a centralized cleanup and normalization layer to `muckrake/` so that repeated text-quality problems are handled consistently across crawlers, load-time NER materialization, and future enrichment stages.

This should become the shared place for messy-name handling, actor classification heuristics, and safe text splitting.

## Why this matters

The current Muckrake architecture is strong at crawl provenance, canonical serving, and release publishing, but too much messy-input logic is either absent or embedded inside individual crawlers.

The result is:

- duplicate entities caused by shallow name variation
- unresolved meeting counterparties
- inconsistent person-vs-organization decisions
- repeated dataset-specific reinvention of the same parsing logic
- harder-to-review NER results because the system lacks deterministic cleanup before or alongside AI extraction

## Current extension points

- Shared dataset runtime: `muckrake/src/muckrake/dataset.py`
- NER extraction/materialization: `muckrake/src/muckrake/extract/ner/`
- Dedupe and resolver flows: `muckrake/src/muckrake/dedupe/`
- Meeting dataset helpers already contain relevant logic and should inform the shared design, especially `muckrake/datasets/gb/meetings/common.py`

## Scope

The first version should cover deterministic cleanup only. It should not try to solve full entity resolution.

Include:

- whitespace cleanup and punctuation cleanup
- safe list splitting for semicolon/comma-delimited text
- person-vs-organization heuristics
- public-body and government-entity heuristics
- simple organization-type heuristics
- reusable name normalization helpers
- explicit "unsafe to split" and "unsafe to classify" outcomes

Do not include in the first version:

- fuzzy duplicate merging
- automatic canonical assignment
- source-specific business logic that only applies to one crawler unless it is clearly reusable
- LLM-dependent cleanup

## Proposed module layout

Add a new package under `muckrake/src/muckrake/cleanup/`.

Suggested files:

- `__init__.py`
- `text.py`
- `classify.py`
- `split.py`
- `normalize.py`
- `patterns.py`

Suggested responsibilities:

- `text.py`: whitespace, punctuation, bracket cleanup, control-character cleanup
- `classify.py`: person, organization, public body, unknown heuristics
- `split.py`: deterministic splitting of composite strings with false-positive avoidance
- `normalize.py`: weak and strong normalization helpers for matching and dedupe hints
- `patterns.py`: curated pattern inventories shared by the rest of the package

## API design

Keep the API small and deterministic.

Suggested functions:

- `clean_text(value: str | None) -> str | None`
- `normalize_actor_name(value: str, strength: Literal["weak", "strong"]) -> str`
- `classify_actor_name(value: str) -> Literal["person", "organization", "public_body", "unknown"]`
- `split_composite_names(value: str, context: str | None = None) -> list[str]`
- `is_likely_non_company_org(value: str) -> bool`
- `looks_like_public_body(value: str) -> bool`

Important behavior rules:

- if classification confidence is low, return `unknown`
- if splitting is ambiguous, return the original string unchanged
- keep deterministic functions pure and side-effect free
- avoid hidden database access in this layer

## Heuristic design principles

### Principle 1: Prefer false negatives over false positives

OpenLobbying’s pipeline is better served by leaving some text unresolved than by creating incorrect FtM entities.

### Principle 2: Separate cleanup from resolution

Cleanup should standardize text and create safer inputs. It should not silently decide canonical identity.

### Principle 3: Allow context-specific tuning without duplicating logic

Some sources need different splitting rules. Support a `context` argument or named rule sets instead of duplicating code across crawlers.

### Principle 4: Preserve original source text

Whenever cleaned text differs meaningfully from source text, retain the raw text in emitted notes or names-mentioned properties where appropriate.

## Initial rule packs

### Actor classification rules

Add curated patterns for:

- person titles: `MP`, `Rt Hon`, `Sir`, `Dame`, `Dr`, `Prof`, peerage titles
- public bodies: `Department for`, `Ministry of`, `Treasury`, `Cabinet Office`, `Council`, `NHS`, `Commission`, `Authority`, `Agency`
- organizations: legal suffixes, trade bodies, charities, institutes, associations, unions, partnerships
- organizations that are likely non-Companies-House entities: universities, councils, NHS bodies, regulators, APPGs, embassies, parliamentary bodies

### Composite splitting rules

Support common delimiters and separator phrases:

- `;`
- line breaks
- ` / ` when safe
- ` and ` only in tightly constrained contexts, not globally

Protect against false splits for patterns like:

- `T/A`, `C/O`
- `Research and Development`
- organization names with embedded conjunctions
- department names and committee names with commas

### Name normalization rules

Add two strengths:

- `weak`: whitespace, punctuation, trailing punctuation, obvious display cleanup
- `strong`: lowercase, article stripping, legal suffix simplification, simple symbol normalization

Do not over-normalize personal names in the first version.

## Adoption plan

### Phase 1: Build shared primitives

- add the new `cleanup/` package
- add unit tests for the core functions
- document the rules and non-goals

### Phase 2: Replace duplicated logic in meeting helpers

Start with `muckrake/datasets/gb/meetings/common.py`, where there is already logic for splitting counterparties and deciding whether text looks like an organization.

Refactor that code to call the shared module rather than maintain parallel heuristics.

### Phase 3: Use cleanup in selected crawlers

Adopt the shared cleanup layer in:

- `datasets/gb/meetings/open_access/crawler.py`
- `datasets/gb/meetings/hmtreasury/crawler.py`
- `datasets/gb/prca/crawler.py`
- `datasets/gb/orcl/crawler.py`
- any Parliament importers that emit free-text organizations or witness names

### Phase 4: Integrate with NER

Use cleanup helpers in `muckrake/src/muckrake/extract/ner/pipeline.py` and `materialize.py` for:

- source text normalization before fingerprinting only where backward-compatible and intentional
- deterministic pre-splitting in obvious delimiter cases
- post-extraction validation and cleanup of fragment names

Do not change fingerprint semantics lightly. If normalization alters the fingerprint key, treat that as a data migration decision.

## Deliverables

- new `muckrake.cleanup` package
- tests for classification, splitting, and normalization
- migration of meeting helpers to the shared layer
- short developer docs in Muckrake README or dedicated cleanup README

## Risks

- over-aggressive splitting creates bad entities
- over-normalization reduces source fidelity
- mixing cleanup with dedupe logic makes bugs harder to reason about

## Mitigations

- default to conservative heuristics
- add golden tests from real source strings
- preserve original source text in emitted notes where useful
- keep cleanup functions deterministic and side-effect free

## Success criteria

- fewer duplicate entities from obvious formatting differences
- fewer unresolved meeting counterparties caused by shallow text messiness
- less duplicated cleanup code in dataset crawlers
- developers have one shared place to extend cleanup behavior

## Suggested milestones

1. Create `muckrake.cleanup` package and test scaffold.
2. Move meeting splitting/classification logic into shared helpers.
3. Adopt the helpers in Open Access, HMT, PRCA, and ORCL crawlers.
4. Add NER-facing cleanup hooks where deterministic and safe.
5. Document extension rules and examples.
