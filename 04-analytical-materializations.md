# Plan: Analytical Materializations

## Goal

Add a small set of opinionated, product-facing analytical views to OpenLobbying without weakening the current generic entity graph and canonical serving model.

The target is not to turn Muckrake into a monolithic analytics app. The target is to expose a few high-value computed views that make the public site more useful and more understandable.

## Why this matters

OpenLobbying already has:

- generic search via `/search`
- profile pages via `/profiles/{id}`
- graph data via `/entities/{id}/graph`
- homepage stats via `/stats`

These are solid foundations, but they are still mostly general-purpose entity explorer features. UnderTheInfluence shows the value of more analytical endpoints such as top donors, concentration metrics, and dual-role actors.

OpenLobbying should add a carefully chosen subset that fits its current data strengths.

## Design constraints

- keep FtM entity/profile serving intact
- build analytical views on canonical IDs, not raw unresolved references
- prefer materialized SQL views or explicit SQL endpoints over expensive per-request Python scans
- expose only a small number of public analytical endpoints at first

## Candidate feature set

### Phase 1 features

- top lobbying actors by number of linked relationships
- top public-sector counterparties
- top represented clients
- most connected cross-dataset actors
- dataset coverage summaries by source and schema

### Phase 2 features

- actors active across multiple influence channels
- concentration metrics for representation activity
- temporal trends by quarter or year
- sector summaries based on enriched organization types

## Proposed implementation model

### SQL-first materializations

Add explicit materialized views or cached SQL queries for high-value analytics in the published database.

Why:

- current search already benefits from explicit materialization through `entity_search`
- the same approach fits analytical summaries well
- this avoids expensive Python scans in public endpoints

Suggested new materializations:

- `actor_rankings`
- `counterparty_rankings`
- `client_rankings`
- `dataset_summary`
- optional later: `actor_channel_activity`

Refresh strategy:

- rebuild during `release-publish`
- or rebuild as part of the same post-load refresh path as `entity_search`

## API plan

Add new public endpoints to `muckrake/src/muckrake/api/server.py`.

Suggested first endpoints:

- `GET /analytics/top-actors`
- `GET /analytics/top-public-bodies`
- `GET /analytics/top-clients`
- `GET /analytics/datasets/summary`

Optional filters:

- `dataset`
- `schema`
- `limit`
- date window where feasible

Important rule:

- all analytics endpoints should be explicitly canonical-aware

## Frontend plan

### Homepage

Current homepage loads `/api/stats` and shows high-level counts plus two rankings (`openlobbying/src/routes/+page.ts`, `+page.svelte`).

Enhance the homepage with:

- one additional analytical card, such as top public-sector counterparties
- a short explanation of what rankings mean
- links from rankings into profile pages and search filters

### Search

Current search is entity-oriented (`openlobbying/src/routes/search/+page.ts`).

Add:

- optional "browse rankings" entry point from search page
- links to analytical views for users who do not start with a known actor name

### Profiles

Profile pages should show a small number of computed badges or summary facts once analytics exist.

Examples:

- appears in top lobbying actors
- active in multiple datasets
- appears in representation and meetings data

## Data definitions

Define each metric carefully and document it.

### Top actors

Default definition:

- rank canonical actors by count of resolved entity-reference connections in the published graph

This is already close to current homepage ranking logic and can be made more explicit.

### Top public bodies

Potential definition:

- rank canonical `PublicBody` actors by number of distinct linked meetings, gifts, hospitality, or travel-related references

### Top clients

Potential definition:

- rank actors appearing as `client` in `Representation` relationships by number of distinct agents and/or relationship instances

### Cross-dataset actors

Potential definition:

- actors appearing in more than one dataset, ranked by dataset coverage and connection count

## Rollout plan

### Phase 1: Harden existing stats model

Before adding many new analytics, formalize the meaning of `/stats` fields and the homepage ranking logic.

Tasks:

- document current ranking semantics
- add tests for `/stats`
- ensure canonical correctness in ranking queries

### Phase 2: Add one new materialized ranking

Start with `top-public-bodies` or `top-clients`, whichever best fits the current published graph.

### Phase 3: Add analytics endpoints and frontend cards

- new API endpoint
- route loader in the frontend
- simple homepage or dedicated analytics UI

### Phase 4: Add dedicated analytics page if justified

Only do this after at least two or three analytics are strong enough to support a coherent page.

## Testing plan

Add tests for:

- SQL/materialized-view correctness
- canonical-ID aggregation behavior
- response shape for each analytics endpoint
- frontend route loader handling of empty vs populated results

## Deliverables

- documented analytics definitions
- one or more new materialized views or optimized SQL queries
- new analytics endpoints
- frontend integration for homepage and/or analytics pages
- tests for ranking correctness and API contracts

## Risks

- shipping rankings that are easy to misunderstand
- expensive queries on the public API
- analytics built on noisy pre-cleanup data

## Mitigations

- keep definitions explicit in code and docs
- prefer SQL materialization over live heavy queries
- sequence this work after cleanup and test improvements

## Success criteria

- the homepage and search experience become more informative for non-expert users
- analytics are fast, stable, and canonical-aware
- the new product layer still feels grounded in the graph rather than disconnected from it

## Suggested milestones

1. Document and test current `/stats` semantics.
2. Add first new analytical materialization.
3. Add corresponding API endpoint.
4. Integrate into homepage or a lightweight analytics route.
5. Expand to 2-3 analytics only if the first one proves useful and stable.
