# Plan: Companies House Enrichment

## Goal

Add a dedicated enrichment stage to Muckrake for matching relevant organizations to Companies House records, storing reviewable match decisions, and augmenting the published graph with company metadata and optional officer/PSC relationships.

This should be implemented as an explicit post-crawl, pre-release enrichment workflow, not as a replacement for the current crawl and release architecture.

## Why this matters

Muckrake already benefits when source data includes company registration numbers, but many organizations enter the graph with names only. UnderTheInfluence demonstrates that Companies House enrichment is one of the highest-value additions for UK influence analysis.

Benefits:

- stronger entity resolution hints
- more complete organization metadata
- better duplicate detection for corporate actors
- richer network analysis through directors and beneficial owners
- improved filtering and search for corporate entities

## Non-goals

- replacing FtM/nomenklatura resolution with a Companies House-first identity model
- writing directly into crawler outputs after the fact
- auto-enriching every legal entity without relevance thresholds

## Architectural position

The enrichment stage should sit alongside existing Muckrake stages.

Proposed workflow:

1. `crawl`
2. optional deterministic cleanup
3. optional NER extraction/review
4. Companies House candidate generation
5. match review / auto-approval for high-confidence matches
6. `load` or `release-build`
7. `release-publish`

This preserves the current strengths:

- immutable crawl artifacts remain the source of raw extracted statements
- enrichment decisions are reviewable state in the database
- published data is still served from the separate published DB

## Proposed command surface

Add CLI commands to `muckrake/src/muckrake/cli.py`.

Suggested commands:

- `muckrake ch-match [dataset]`
- `muckrake ch-review [dataset]`
- `muckrake ch-apply [dataset]`
- optional: `muckrake ch-fetch-people [dataset]`

Suggested responsibilities:

- `ch-match`: generate match candidates for organizations in selected datasets or the whole graph
- `ch-review`: terminal review flow for pending borderline candidates
- `ch-apply`: materialize approved CH data into statements or enrichment tables used by load/release
- `ch-fetch-people`: optional director/PSC expansion for approved matches

## Data model

Add explicit tables in `muckrake/src/muckrake/db.py` for reviewable enrichment state.

Suggested tables:

- `ch_match_candidates`
- `ch_company_cache`
- `ch_officer_cache`
- `ch_psc_cache`

Suggested `ch_match_candidates` fields:

- `id`
- `entity_id`
- `dataset`
- `canonical_id` if available at generation time
- `entity_name_raw`
- `entity_name_normalized`
- `company_number`
- `company_name`
- `match_reason`
- `confidence`
- `status` with `pending`, `approved`, `rejected`, `auto_approved`
- `matched_on`
- `source_json`
- timestamps and reviewer fields

Important uniqueness choices:

- unique enough to make reruns idempotent
- separate candidate generation from approval status so the review trail survives reruns

## Matching strategy

Use a staged strategy similar to the strongest parts of UnderTheInfluence, but adapted to Muckrake’s architecture.

### Pass 1: Existing registration number

If an entity already has a reliable `GB-COH` registration number, use that directly and optionally fetch authoritative company metadata.

### Pass 2: Exact normalized name

Use comparison-time normalization in the style of `rigour`/`nomenklatura` to compare organization names to Companies House search results.

If Muckrake needs direct access to those helpers, it should add `rigour` as an explicit dependency instead of relying on `nomenklatura` transitively.

### Pass 3: CH-specific similarity

Support common UK company-name realities:

- legal suffix variation
- trading-name vs registered-name differences
- common modifiers like `UK`, `Group`, `Holdings`, `International`

### Pass 4: Controlled fuzzy match

Allow fuzzy candidates above a threshold, but route borderline cases to review rather than auto-approving aggressively.

### Pass 5: Duplicate detection

If two Muckrake entities map to the same approved company number, generate a high-priority resolver hint or review record.

## Review workflow

Build a review loop similar in spirit to the current NER and dedupe review philosophy.

Requirements:

- sort pending candidates by confidence descending, then recency
- show source entity details, dataset context, current identifiers, candidate company name/number, and match reason
- approve, reject, or skip
- support optional JSON edit for advanced cases only if really needed

Keep the review model simple in the first version.

## Materialization design

There are two viable models:

### Model A: Enrichment statements at load/release time

Generate additional FtM statements from approved CH matches and merge them into the loaded graph.

Examples:

- registration number
- legal company name as alias or official name field
- classification
- founding date
- dissolution date
- address

Advantages:

- fits Muckrake’s FtM-first architecture
- everything remains visible in statement storage and published DB

### Model B: Side tables used only for resolution/search

Store approved CH data in separate tables and use it for resolver hints or API augmentation.

Advantages:

- simpler first step

Disadvantages:

- weaker integration with the published graph

Recommended approach:

- start with Model A for core company metadata
- use side caches for raw API payloads and incremental refreshes

## Director and PSC expansion

This should be a second-phase feature, not required for the first CH rollout.

### Directors

For approved company matches:

- fetch active officers
- classify corporate vs individual officers
- emit `Person` or `Organization` entities as appropriate
- link them through FtM relationships that best fit the available schema

### PSCs

For approved company matches:

- fetch beneficial owners where available
- emit entities conservatively
- connect them with explicit ownership/control relationships where the schema supports it

Important caution:

- director/PSC data can create a large volume of new entities quickly
- it should be gated by approval status, rate limits, and source relevance

## API and frontend impact

Short term:

- no public UI change required for phase 1
- admin/reviewer paths can be CLI-only at first

Later:

- expose CH-enriched metadata on profile pages
- add badges such as verified company number or dissolved company
- allow search and filters on registration number and company status

Likely touchpoints:

- API serialization in `muckrake/src/muckrake/api/serialization.py`
- profile endpoint in `muckrake/src/muckrake/api/server.py`
- frontend profile page in `muckrake/openlobbying/src/routes/profile/[id]/+page.ts`

## Operational considerations

- add `COMPANIES_HOUSE_API_KEY` to documented environment configuration
- respect rate limits and cache raw responses
- support refresh windows rather than unconditional re-fetches
- make candidate generation resumable and idempotent

## Testing plan

Add tests for:

- exact match from existing company number
- exact normalized name match
- CH-specific similarity cases
- tie detection and review-required cases
- duplicate Muckrake entities mapping to the same company number
- materialization of approved metadata into statements
- no public-graph changes from rejected or pending matches

Use recorded fixtures for search and company profile responses.

## Deliverables

- CH API client and cache layer
- candidate generation command
- review command
- approved-match materialization path
- docs for environment and workflow
- tests around matching and materialization

## Risks

- bad auto-approval causing incorrect company identity assignments
- over-enrichment of non-company organizations
- API rate limiting and slow runs
- schema misuse for officers/PSCs

## Mitigations

- conservative auto-approve thresholds
- skip public bodies, charities, universities, councils, and other likely non-CH entities unless clearly registrable
- cache raw API responses aggressively
- roll out metadata enrichment before people/control expansion

## Success criteria

- a meaningful share of lobbying-relevant organizations gain authoritative CH identifiers
- duplicate corporate actors become easier to merge or review
- company profiles become more informative in published data
- the new stage fits cleanly into Muckrake’s existing release/publish architecture

## Suggested milestones

1. Add CH client, config, and cache tables.
2. Implement candidate generation and reviewable storage.
3. Add CLI review flow and approval lifecycle.
4. Materialize approved company metadata into the graph.
5. Add duplicate-detection hints for shared company numbers.
6. Add optional director expansion.
7. Add optional PSC expansion.
