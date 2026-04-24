# Plan: Import-Time Cleanup

## Goal

Reduce graph noise before dedupe and release publishing by applying source-specific deterministic cleanup during crawling, especially in datasets with composite or inconsistent actor text.

This plan depends on the cleanup primitives defined in `01-cleanup-foundations.md`.

## Why this matters

Muckrake currently does a good job once data reaches resolver-aware storage, but several datasets still emit entities from raw source strings that are visibly messy.

Examples already visible in the codebase:

- `datasets/gb/meetings/open_access/crawler.py` currently emits a single `LegalEntity` from `organisation` text (`open_access/crawler.py:21-33`), which is likely too shallow for composite fields.
- `datasets/gb/meetings/hmtreasury/crawler.py` already has custom counterparty splitting and safe-resolution logic (`hmtreasury/crawler.py:89-120`, `159-219`). That is useful, but it is a sign that the same family of cleanup problems is being solved ad hoc.
- `datasets/gb/prca/crawler.py` emits clients from line-based text blocks that are susceptible to concatenation and inconsistent formatting (`prca/crawler.py:146-176`).
- Parliament and interests datasets contain donor, payer, employer, witness, and organization names extracted from semi-structured fields, some of which already need registration-number parsing or schema decisions.

## Design goal

The target is not "perfect cleanup during crawl." The target is "remove obvious, deterministic junk before the graph gets larger and harder to reason about."

## Scope

Apply import-time cleanup to these problem classes:

- composite counterparty strings in meetings and hospitality data
- line-broken or concatenated client/practitioner text in lobbying register data
- repeated organization formatting quirks such as legal suffix noise
- known public-body and government-entity labeling issues
- obviously invalid or empty actor names

Do not include:

- fuzzy dedupe at crawl time
- automatic cross-dataset identity merges
- broad use of LLM cleanup for basic deterministic cases

## Datasets to prioritize

### Priority A

- `datasets/gb/meetings/open_access/`
- `datasets/gb/meetings/hmtreasury/`
- `datasets/gb/prca/`
- `datasets/gb/orcl/`

### Priority B

- `datasets/gb/parliament/register_interests/`
- `datasets/gb/firs/`
- other Parliament witness/evidence datasets

## Implementation strategy

### Pattern 1: Normalize before entity construction

Before calling `dataset.make(...)` and `entity.add("name", ...)`, apply shared cleanup functions to the raw string.

Use this for:

- whitespace cleanup
- punctuation cleanup
- legal-suffix simplification only when the canonical display name should change
- trimming obvious junk like trailing delimiters

### Pattern 2: Split only when the source semantics clearly support multiple parties

Apply safe splitting in places where the source column is explicitly plural or composite.

Examples:

- HMT `counterparty`
- Open Access `organisation` or `others_at_the_meeting` when used as extraction targets
- PRCA client lists
- ORCL client snapshot lists

### Pattern 3: Emit uncertainty explicitly

When a string cannot be safely turned into an FtM entity:

- retain the text in `namesMentioned` or `notes`
- do not fabricate a confident actor schema
- leave a clean trail for later NER or review

This pattern already exists in HMT and should be generalized, not replaced.

## Proposed changes by dataset

### Open Access meetings

Current issue:

- `organisation` is handled as a single raw value in `crawl_row`, even though meeting data often contains multiple people or organizations.

Plan:

- route `organisation` through shared composite splitting
- classify resulting fragments as `Person`, `Organization`, `PublicBody`, or fallback `LegalEntity`
- emit `namesMentioned` for fragments that remain unsafe
- optionally add this dataset as a first deterministic pre-NER target

### HM Treasury meetings and hospitality

Current issue:

- this dataset already has sophisticated source-specific parsing, but the logic is trapped inside the dataset helper path.

Plan:

- migrate splitting and classification decisions onto shared cleanup functions
- preserve the current conservative fallback behavior
- tighten the unresolved-text notes format so it is machine-searchable and review-friendly

### PRCA current register

Current issue:

- line-based extraction is vulnerable to concatenated names, formatting oddities, and mixed client/person strings.

Plan:

- normalize practitioner and client names before entity creation
- add safe splitting for clearly concatenated lines
- classify suspicious entries before choosing `Person` vs `Organization`
- capture the original raw text in notes when normalization materially changes the emitted name

### ORCL

Current issue:

- extraction is technically strong, but client names from snapshots will still benefit from shared cleanup and classification.

Plan:

- normalize client names before creating `LegalEntity`
- detect and flag public-body-like names
- preserve raw quarterly snapshot strings when a cleaned entity name differs substantially

### Parliament interests and related datasets

Current issue:

- these datasets already parse some structured identifiers such as company numbers, but still rely on semi-structured names for donors, employers, witnesses, and organization references.

Plan:

- centralize company-number extraction patterns where reusable
- normalize donor/payer/employer names before schema creation
- add explicit fallback rules when a value looks like multiple actors in one field

## Command and workflow impact

This plan should not require a new top-level workflow. It should fit into existing crawl commands.

Impact points:

- `uv run muckrake crawl {dataset}` should produce cleaner statement packs
- `uv run muckrake load` should require fewer downstream corrections
- `uv run muckrake xref` should yield fewer low-value duplicate candidates
- future release builds should show lower graph noise

## Observability plan

Add structured counters during crawl for cleanup behavior, for example:

- `cleanup_names_normalized`
- `cleanup_names_split`
- `cleanup_names_unresolved`
- `cleanup_public_bodies_detected`

These can be written into dataset run stats via the existing `dataset_runs.stats_json` mechanism if practical.

## Testing plan

Use representative fixtures from real datasets.

Add tests for:

- Open Access rows with single and multiple organizations
- HMT rows with multiple counterparties and unresolved text
- PRCA lines with concatenated clients
- ORCL snapshot names with public-sector entities
- Parliament interest entries with embedded company numbers and mixed formatting

## Deliverables

- crawl-time adoption of shared cleanup helpers in priority datasets
- clearer unresolved-text handling
- dataset run metrics for cleanup effects
- fixture tests covering the main messy-input shapes

## Risks

- introducing cleanup regressions into currently working crawlers
- changing emitted IDs because names change after normalization
- accidentally reducing raw-source traceability

## Mitigations

- preserve stable ID rules unless there is a clear migration decision
- capture raw text in notes when cleaned names differ materially
- roll out dataset by dataset behind tests and fixture review

## Success criteria

- fewer duplicate entities from composite strings
- more meetings and lobbying records linked to usable counterparties
- reduced dedupe review burden for shallow formatting issues
- cleaner releases without weakening crawl reproducibility

## Suggested milestones

1. Adopt shared cleanup in HMT meeting helpers.
2. Upgrade Open Access organization parsing to support safe multi-party handling.
3. Add PRCA and ORCL import-time normalization and concatenation handling.
4. Add Parliament/FIRS cleanup for high-value semi-structured actor fields.
5. Record cleanup metrics in dataset run stats.
