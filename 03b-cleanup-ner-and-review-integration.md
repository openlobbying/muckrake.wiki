# Plan: Cleanup, NER, and Review Integration

## Goal

Define how deterministic cleanup, NER candidate generation, NER review, and dedupe review should work together in Muckrake so the overall workflow becomes more coherent as OpenLobbying adds more cleanup and enrichment logic.

This plan exists to prevent three separate systems from drifting apart:

- deterministic cleanup during crawl and materialization
- NER extraction and review for composite text
- dedupe and canonical review for entity identity

## Why this matters

Muckrake already has multiple review-oriented subsystems:

- NER extraction writes `ner_candidates` for later approval or rejection
- approved NER candidates alter load-time materialization
- dedupe review and admin locking support entity-identity judgement workflows

These are strong building blocks, but today they are still largely independent. As cleanup becomes richer, OpenLobbying needs a clear operating model for which problems belong to which stage.

Without that, the likely failure modes are:

- using NER for problems that deterministic cleanup should solve first
- cluttering dedupe review with shallow text issues
- introducing cleanup that changes NER behavior in surprising ways
- inconsistent reviewer expectations across review interfaces

## Current state

### Deterministic cleanup

Mostly dataset-local today, especially in meeting helpers and some crawler-specific parsing.

### NER extraction

- runs over normalized statement packs, not raw source files
- only targets selected `name` fields in the current prototype
- fingerprints source text and stores extraction candidates in `ner_candidates`
- skips short or non-complex text

Relevant code:

- `muckrake/src/muckrake/extract/ner/pipeline.py`
- `muckrake/src/muckrake/extract/ner/storage.py`
- `muckrake/src/muckrake/extract/ner/review.py`
- `muckrake/src/muckrake/extract/ner/materialize.py`

### Dedupe review

- works after statements are loaded and entities are materialized
- operates on resolver candidates, not text fragments
- already has locking and admin-oriented review flows

Relevant code:

- `muckrake/src/muckrake/dedupe/dedupe.py`
- `muckrake/src/muckrake/dedupe/review.py`
- admin endpoints in `muckrake/src/muckrake/api/server.py`

## Desired operating model

### Rule 1: Deterministic cleanup goes first

If a text problem can be solved safely by deterministic rules, solve it before NER.

Examples:

- whitespace and punctuation cleanup
- obvious semicolon splitting
- known public-body detection
- safe company-number extraction
- normalization of shallow formatting noise

### Rule 2: NER is for structured extraction from genuinely complex text

Use NER for cases where deterministic cleanup still leaves one string containing multiple actors or relationships.

Examples:

- free-text meeting attendee or counterparty strings
- names plus roles in one source field
- strings that imply multiple related entities and not just multiple labels

### Rule 3: Dedupe is for identity, not parsing

The dedupe layer should not have to clean up basic parser mistakes or composite source fields that should have been split earlier.

## Planned workflow

### Stage A: Crawl-time cleanup

- apply deterministic cleanup before creating entities
- preserve raw text when changes are material
- emit unresolved text as `namesMentioned` or notes where needed

### Stage B: NER candidate generation

- run on cleaned, emitted statement text
- focus on cases still marked as complex after deterministic cleanup
- avoid generating candidates for text that shared cleanup can now handle deterministically

### Stage C: NER review

- reviewers decide whether a complex string should become multiple FtM fragments
- approved candidates remain load-time transformations, preserving current architecture

### Stage D: Load/materialization

- apply approved NER replacements
- load transformed statements into resolver-aware SQL storage

### Stage E: Dedupe review

- review only true identity-level duplication across materialized entities

## Concrete integration changes

### 1. Tighten NER candidate eligibility

Current NER extraction considers selected `name` statements with heuristic complexity markers.

Improve this by adding a pre-check step based on shared cleanup logic:

- if deterministic splitting fully resolves the text, do not generate a candidate
- if classification and splitting leave a single safe actor, do not generate a candidate
- if cleanup produces unresolved leftovers, that is a strong candidate for NER

This should reduce low-value NER review volume.

### 2. Add cleanup metadata to NER candidates

Extend candidate generation or storage with optional metadata such as:

- cleanup-normalized source text
- deterministic split results attempted
- reason NER was invoked, such as `composite_counterparties` or `role_embedded_text`

This makes review more understandable and supports later analysis.

### 3. Keep fingerprint behavior explicit

Current approved-candidate lookup is keyed by `(property_name, fingerprint)` and fingerprinting is based on raw text hashing.

Do not silently change this behavior.

If cleanup-normalized fingerprinting is desired later, treat it as a deliberate migration with explicit compatibility rules.

### 4. Align review language across systems

NER review and dedupe review should use clearer, parallel mental models.

Suggested distinctions:

- NER review asks: "What entities are present in this text?"
- dedupe review asks: "Are these materialized entities the same actor?"

This should be reflected in docs, reviewer instructions, and UI copy.

### 5. Add optional NER triage reasons to emitted notes

Where a crawler intentionally leaves text unresolved for later NER, add a consistent note pattern or metadata trail so reviewers know the unresolved text was expected, not accidental.

## UX and command model

### CLI documentation

Document a recommended human workflow:

1. crawl datasets
2. run cleanup-aware NER extraction where relevant
3. review NER candidates
4. load data
5. run xref/dedupe review
6. build and publish release

### Review surfaces

Keep NER review and dedupe review separate in the first version.

Do not build a unified review UI yet.

Reason:

- the tasks are conceptually different
- the current surfaces already exist
- the higher-value work is reducing cross-stage confusion, not merging interfaces prematurely

## Testing plan

Add tests for cross-stage behavior:

- cleaned text that should no longer generate NER candidates
- complex text that still should generate NER candidates
- approved NER candidates that reduce downstream dedupe noise
- no unintended fingerprint drift from cleanup-only refactors
- materialized entities from approved NER still participate correctly in resolver/dedupe workflows

## Deliverables

- documented operating model for cleanup vs NER vs dedupe
- NER candidate generation integrated with shared cleanup logic
- optional extra candidate metadata for review context
- tests covering the stage boundaries
- updated developer docs for recommended workflow

## Risks

- making NER extraction too conservative and missing useful candidates
- changing candidate volume in ways reviewers do not expect
- accidental incompatibility with existing approved-candidate fingerprints

## Mitigations

- start with a narrow set of cleanup-aware exclusions
- log candidate counts before and after the change
- treat fingerprint changes as explicit migrations, not incidental refactors

## Success criteria

- fewer low-value NER candidates caused by deterministic text messiness
- clearer separation of responsibilities between cleanup, NER, and dedupe
- lower review burden without losing high-value extractions
- predictable load-time materialization behavior after cleanup improvements

## Suggested milestones

1. Document the stage responsibilities in Muckrake docs.
2. Add cleanup-aware eligibility checks to NER extraction.
3. Add candidate metadata explaining why NER was invoked.
4. Add regression tests across cleanup, NER, and materialization boundaries.
5. Update CLI docs and operator workflow guidance.
