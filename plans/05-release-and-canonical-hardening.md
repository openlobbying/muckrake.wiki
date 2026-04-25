# Plan: Release and Canonical Hardening

## Goal

Preserve and strengthen the parts of Muckrake that are already architecturally ahead: immutable crawl provenance, release build/publish discipline, separate published database serving, and canonicalized entity serving.

This is not a redesign plan. It is a hardening plan.

## Why this matters

Muckrake’s release and canonical architecture is one of the clearest project strengths.

Already present today:

- dataset runs with status and stats in `dataset_runs`
- immutable artifacts and manifests for crawls and releases
- explicit `release-build` and `release-publish`
- published DB separation enforced in code
- resolver state copied into the published DB before release load
- canonical-aware serving via `MergedSQLView`
- materialized `entity_search` for search performance

These strengths should be protected as the project adds cleanup, enrichment, tests, and analytics.

## Hardening themes

### Theme 1: Better provenance visibility

The underlying data is there, but operators and developers need easier visibility into what release is live and what it contains.

### Theme 2: Stronger release guardrails

The publish path should be harder to misuse and easier to diagnose.

### Theme 3: Canonical correctness checks

As more pipeline stages are added, there should be explicit checks that published data remains canonicalized and internally coherent.

### Theme 4: Refresh discipline for derived materializations

Search and future analytics views must be rebuilt reliably as part of release publication.

## Proposed work

### 1. Release manifest expansion

Enhance release manifests to include more operational context.

Suggested additions:

- code version for the release build process
- config hashes for all included datasets
- artifact sizes and checksums in one place
- timestamp of publish step
- counts for statements and actors after publish
- refresh status for `entity_search` and future analytical materializations

This can build on the existing release manifest structure in `muckrake/src/muckrake/release.py`.

### 2. Published DB verification checks

After `release-publish`, run explicit verification queries.

Suggested checks:

- `statement` table not empty
- datasets expected by the release are present
- `entity_search` exists and has rows
- canonical actor counts are within a plausible range
- resolver table in published DB is populated

If any hard check fails, mark the release publish as failed.

### 3. Canonical consistency checks

Add verification routines for canonical behavior.

Examples:

- count statements with null `canonical_id` among actor schemata and track that trend
- sample merged entities to ensure `MergedSQLView` assembles expected statements
- verify that analytics and ranking queries group by canonical identities where intended

These can begin as test helpers and later become lightweight operational checks.

### 4. Release inspection tooling

Add read-only commands for easier operator visibility.

Suggested commands:

- `muckrake release-show {id}`
- `muckrake runs-list [dataset]`
- optional: `muckrake publish-check {id}`

Purpose:

- inspect included dataset runs
- inspect artifact keys and checksums
- inspect publish status and summary metrics

### 5. Published API metadata

Expose minimal release metadata via the public API.

Suggested endpoint:

- `GET /meta/release`

Include:

- current published release ID
- published timestamp
- dataset names included
- maybe code version and manifest checksum

Frontend use cases:

- display data freshness on homepage or datasets page
- help users and maintainers verify what release they are viewing

### 6. Materialization refresh framework

Generalize the current `entity_search` refresh pattern so future derived views are refreshed consistently.

Potential design:

- one `refresh_published_materializations()` function
- sub-steps for `entity_search` and future analytics views
- release manifest captures refresh success/failure and row counts

This avoids future drift where a new analytical view exists but is forgotten during publish.

### 7. Operational metrics and logging

Add clearer logs and summary metrics during release build and publish.

Capture:

- datasets included
- input run IDs
- row counts loaded
- refresh durations
- verification results

Where practical, write summary stats into release metadata or release-adjacent tables.

## Implementation touchpoints

- `muckrake/src/muckrake/release.py`
- `muckrake/src/muckrake/runs.py`
- `muckrake/src/muckrake/db.py`
- `muckrake/src/muckrake/api/view.py`
- `muckrake/src/muckrake/api/server.py`
- `muckrake/openlobbying/src/routes/datasets/+page.ts`
- `muckrake/openlobbying/src/routes/+page.ts`

## Testing plan

Add tests for:

- publish refusal when DB URLs are equal
- manifest contains expected inputs and artifacts
- verification failures mark publish as failed
- `entity_search` refresh is executed during publish
- release metadata endpoint shape and contents

## Deliverables

- richer release manifest
- publish verification checks
- release inspection commands
- public release metadata endpoint
- generalized materialization refresh path
- tests for release safety and metadata correctness

## Risks

- adding too many checks that create noisy failures
- mixing operational metadata with public-facing semantics too early
- overcomplicating a currently understandable release path

## Mitigations

- keep hard checks focused on correctness, not perfection
- expose only minimal public metadata first
- prefer additive tooling over architectural rewrites

## Success criteria

- operators can easily tell what is published and why
- bad publishes fail early and clearly
- future cleanup/enrichment/analytics stages do not erode canonical or release discipline
- published data remains traceable back to concrete dataset runs and artifacts

## Suggested milestones

1. Expand release manifest contents.
2. Add post-publish verification checks.
3. Add release inspection CLI commands.
4. Expose release metadata endpoint.
5. Generalize materialization refresh for search and future analytics.
6. Add operational tests around publish safety and canonical consistency.
