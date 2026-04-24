# Muckrake vs UnderTheInfluence: End-to-End Comparison

## Scope and method

This report is based on direct code review of both codebases, not just README or architecture docs. I reviewed the core runtime, representative importers/crawlers, API layers, cleanup/entity-resolution code, release/materialization code, and available tests.

The headline conclusion is simple:

- `muckrake/` is the stronger data pipeline platform.
- `undertheinfluence/` is the stronger cleanup, enrichment, and product-analytics application.
- The best path for Muckrake is to keep its current pipeline/release architecture and selectively import UnderTheInfluence's cleanup, enrichment, and testing ideas.

## Executive summary

- Muckrake is built around `FollowTheMoney` statements, `nomenklatura` resolution, immutable crawl artifacts, explicit dataset run tracking, and a release/publish workflow that loads into a separate published database (`muckrake/src/muckrake/crawl.py:96-217`, `muckrake/src/muckrake/load.py:44-70`, `muckrake/src/muckrake/release.py:198-355`).
- UnderTheInfluence is built around Django ORM models and management commands that import directly into the application database, with file-based caching under `data/`, then later cleanup/enrichment/entity-resolution passes (`undertheinfluence/datafetch/helpers.py:14-61`, `undertheinfluence/datafetch/management/commands/import_ec.py:38-280`, `undertheinfluence/datafetch/management/commands/clean_data.py:1-280`, `undertheinfluence/datafetch/management/commands/populate_canonical.py:121-320`).
- Muckrake is clearly better at provenance, replayability, release discipline, canonical serving, and search materialization.
- UnderTheInfluence is clearly better at messy-input cleanup, Companies House enrichment, director/PSC ingestion, and test coverage.
- UnderTheInfluence's API/product layer is more analytical and application-specific, but its canonical-actor usage is not fully consistent: several aggregate views still group/count using raw `donor_id`, `recipient_id`, `agency_id`, and `client_id` rather than canonical fields (`undertheinfluence/api/v2/views.py:41-64`, `undertheinfluence/api/v2/views.py:157-179`, `undertheinfluence/api/v2/views.py:273-286`).
- Muckrake should borrow UnderTheInfluence's cleanup/enrichment patterns, not its direct-to-ORM ingestion architecture.

## 1. Architecture in one sentence

### Muckrake

Muckrake is a config-driven FtM statement pipeline that crawls sources into immutable statement packs, resolves entities with `nomenklatura`, materializes canonicalized statements into SQL, and publishes curated releases into a separate serving database (`muckrake/src/muckrake/dataset.py:42-195`, `muckrake/src/muckrake/crawl.py:96-217`, `muckrake/src/muckrake/store.py:53-116`, `muckrake/src/muckrake/release.py:198-355`).

### UnderTheInfluence

UnderTheInfluence is a Django application that imports source data directly into Popolo-like ORM models, then improves data quality through cleanup commands, enrichment commands, and canonical backfill services before exposing the data through Django/Wagtail/DRF product surfaces (`undertheinfluence/datafetch/management/commands/import_ministerial_meetings.py:223-317`, `undertheinfluence/datafetch/management/commands/clean_data.py:1-280`, `undertheinfluence/datafetch/services/entity_resolution.py:58-320`, `undertheinfluence/docs/systems-architecture.md:24-87`).

## 2. End-to-end pipeline comparison

### 2.1 Ingestion entry points and caching

#### Muckrake

- Datasets are discovered from `datasets/**/config.yml` and loaded into `followthemoney.Dataset` objects (`muckrake/src/muckrake/dataset.py:42-45`, `muckrake/src/muckrake/dataset.py:157-195`).
- Crawlers operate through a shared `Dataset` context that provides stable ID generation, FtM entity creation, statement emission, SQL-backed HTTP caching, and local resource download helpers (`muckrake/src/muckrake/dataset.py:47-155`).
- Every crawl creates a `dataset_runs` record, stores immutable artifacts, and writes a manifest; the local `data/datasets/{name}/statements.pack.csv` is only a compatibility mirror, not the primary source of truth (`muckrake/src/muckrake/crawl.py:114-205`).
- The crawl runtime also carries `first_seen` forward from the previous successful artifact, which improves temporal consistency across reruns (`muckrake/src/muckrake/crawl.py:25-38`, `muckrake/src/muckrake/crawl.py:106-113`).
- Representative crawler quality is strong. The ORCL crawler handles Salesforce/A4J postbacks, viewstate reuse, profile HTML caching, quarter snapshot caching, and paginated client extraction, then emits FtM `LegalEntity` and `Representation` statements (`muckrake/datasets/gb/orcl/crawler.py:87-320`).
- Even simpler crawlers still emit normalized graph data instead of app-specific rows. For example, PRCA creates `Company`, `Person`, `Employment`, and `Representation` entities from one page flow (`muckrake/datasets/gb/prca/crawler.py:23-176`).

#### UnderTheInfluence

- Imports are command-specific and write directly into Django models. There is no equivalent shared statement-pack layer (`undertheinfluence/datafetch/management/commands/import_ec.py:191-247`, `undertheinfluence/datafetch/management/commands/import_ministerial_meetings.py:223-317`).
- Caching is simple and pragmatic: `helpers.fetch_text`, `fetch_json`, and `fetch_file` store mutable files under `data/` and skip refetching unless `--refresh` is used (`undertheinfluence/datafetch/helpers.py:14-61`).
- The command surface is broad and practical. `import_ministerial_meetings` supports manual files, URLs, or bulk GOV.UK discovery, and creates meetings plus attendee records with matching hooks (`undertheinfluence/datafetch/management/commands/import_ministerial_meetings.py:132-317`).
- `import_ec` fetches CSVs from the Electoral Commission and creates donors, recipients, identifiers, and donations directly in ORM models (`undertheinfluence/datafetch/management/commands/import_ec.py:249-280`, `undertheinfluence/datafetch/management/commands/import_ec.py:38-247`).
- The PRCA importer contains dataset-specific remediation logic, including concatenated client splitting during import (`undertheinfluence/datafetch/management/commands/import_appc.py:39-98`, `undertheinfluence/datafetch/management/commands/import_appc.py:183-217`).
- Historical PRCA PDFs are handled by a separate archive import command, which normalizes names and materializes consultancies from parsed PDFs (`undertheinfluence/datafetch/management/commands/import_appc_archive.py:130-238`).

#### Verdict

Muckrake has the better ingestion architecture because it separates crawling from serving, captures immutable outputs, and makes reruns reproducible. UnderTheInfluence has the better source-specific ingestion heuristics because it is willing to embed cleanup logic very close to the importer.

### 2.2 Normalization and modeling

#### Muckrake

- The core normalization choice is to represent everything as FtM schemata and statements. That gives a consistent cross-dataset vocabulary for people, companies, public bodies, memberships, representations, donations, and so on.
- Stable IDs are first-class. `Dataset.make_id` prefers structured `org-id` IDs when registration numbers are available, otherwise falls back to hashed stable IDs (`muckrake/src/muckrake/dataset.py:98-111`).
- Load-time materialization is intentionally late: crawlers emit statements first, and SQL storage plus resolver logic impose the canonical shape later (`muckrake/src/muckrake/load.py:32-70`, `muckrake/src/muckrake/store.py:53-116`).
- Muckrake also has an LLM-assisted extraction path for composite text fields. Approved NER candidates are reapplied during materialization, and approved mappings are keyed by `(property_name, fingerprint)`, which allows identical text fragments to be reused beyond a single dataset/entity context (`muckrake/src/muckrake/extract/ner/materialize.py:57-106`).

#### UnderTheInfluence

- UnderTheInfluence models the world directly in Django ORM terms: `Actor`, `Person`, `Organization`, `Donation`, `Consultancy`, `MeetingAttendee`, and related Popolo structures.
- That model is less reusable as a pipeline interchange format than FtM, but it is very good for application-specific fields and query patterns.
- The standout asset is centralized cleanup logic. `data_cleanup.py` is explicitly the single source of truth for organization-pattern detection, person-vs-organization classification, name splitting, and event description parsing (`undertheinfluence/datafetch/utils/data_cleanup.py:1-18`).
- The cleanup utilities are broad and operationally useful: organization-type detection, non-Companies-House detection, concatenation detection, title-based person classification, and large keyword sets for ambiguous names (`undertheinfluence/datafetch/utils/data_cleanup.py:24-130`, `undertheinfluence/datafetch/utils/data_cleanup.py:163-260`).
- `clean_data.py` then turns those utilities into an explicit staged remediation pipeline: general quality fixes, splitting, type correction, name cleanup, deduplication, and categorization (`undertheinfluence/datafetch/management/commands/clean_data.py:11-39`, `undertheinfluence/datafetch/management/commands/clean_data.py:125-143`).

#### Verdict

Muckrake has the stronger long-term modeling choice because FtM gives better interoperability and less schema drift across datasets. UnderTheInfluence has the stronger normalization implementation today because its cleanup rules are much richer and more centralized.

### 2.3 Entity resolution and deduplication

#### Muckrake

- Entity resolution is part of the platform, not an afterthought. The CLI exposes cross-reference generation, review, manual merges, explode, prune, and edge deduplication (`muckrake/src/muckrake/cli.py:159-247`).
- The SQL serving layer is resolver-aware. `MergedSQLView` assembles all statements that share a `canonical_id` into a single served entity, rather than merely picking one row as canonical (`muckrake/src/muckrake/store.py:53-97`).
- Loading comments make the intent explicit: the SQL writer applies canonical ID resolution during materialization (`muckrake/src/muckrake/load.py:38-41`).
- Release publishing copies resolver state into the published database before loading the release pack, which keeps canonical IDs consistent between the working DB and the serving DB (`muckrake/src/muckrake/release.py:297-337`).
- Muckrake also has a dedicated edge-deduplication path for duplicate `Representation` relationships across datasets, which is a useful graph-level refinement beyond ordinary actor merging (`muckrake/src/muckrake/cli.py:226-243`).

#### UnderTheInfluence

- UnderTheInfluence has a serious entity-resolution service. `EntityResolutionService` runs multi-pass matching across identifiers, Electoral Commission IDs, exact names, aliases, strong normalization, and weak normalization (`undertheinfluence/datafetch/services/entity_resolution.py:11-30`, `undertheinfluence/datafetch/services/entity_resolution.py:66-107`, `undertheinfluence/datafetch/services/entity_resolution.py:244-300`).
- It also builds in-memory indexes for names, normalized names, aliases, Companies House numbers, and EC IDs, which is exactly the kind of optimization batch backfills need (`undertheinfluence/datafetch/services/entity_resolution.py:109-193`).
- `populate_canonical` is a real bootstrap workflow, with batching, progress tracking, fast mode, skip-existing behavior, and per-dataset processing for meetings, donations, and consultancies (`undertheinfluence/datafetch/management/commands/populate_canonical.py:1-27`, `undertheinfluence/datafetch/management/commands/populate_canonical.py:121-320`).
- Companies House enrichment goes further than basic matching. `CompaniesHouseMatcher` tries identifier, exact, normalized, CH-specific, and fuzzy matches; detects ties; and creates duplicate-resolution records when multiple orgs share a company number (`undertheinfluence/datafetch/utils/companies_house_matcher.py:392-704`).
- Director and PSC matching is another real advantage. `DirectorMatcher` links officers and beneficial owners to existing actors or creates new ones with explicit confidence levels (`undertheinfluence/datafetch/utils/director_matcher.py:1-240`).

#### Important caveat in UnderTheInfluence

- The project has canonical backfill infrastructure, but canonical usage is not consistently enforced at query time.
- `TopDonorsView` says it aggregates by canonical donor, but actually groups on `donor_id` and `donor__name` (`undertheinfluence/api/v2/views.py:41-64`).
- `TopRecipientsView` does the same for `recipient_id` (`undertheinfluence/api/v2/views.py:157-179`).
- `NetworkStatsView` counts distinct `donor_id`, `recipient_id`, `agency_id`, and `client_id`, not the canonical fields that `populate_canonical` exists to fill (`undertheinfluence/api/v2/views.py:273-286`).

#### Verdict

Muckrake has the cleaner canonical-serving model. UnderTheInfluence has the richer domain-specific matching and enrichment machinery. If the question is "which one serves canonicalized entities more coherently," the answer is Muckrake. If the question is "which one has more real-world cleanup/enrichment heuristics around people and companies," the answer is UnderTheInfluence.

### 2.4 Storage, materialization, search, and publishing

#### Muckrake

- Muckrake stores crawled output as statement packs, then loads those into SQL only as a downstream step (`muckrake/src/muckrake/crawl.py:148-205`, `muckrake/src/muckrake/load.py:44-70`).
- Search is materialized explicitly in Postgres as `entity_search`, with `tsvector` and trigram indexes over canonicalized actor names and aliases (`muckrake/src/muckrake/db.py:273-328`).
- The API search layer is built directly against that materialized view with ranked full-text plus trigram similarity logic (`muckrake/src/muckrake/api/server.py:66-121`).
- Releases are first-class objects. `release-build` concatenates latest successful dataset artifacts into a release pack plus manifest; `release-publish` loads that pack into a separate published database and refuses to run if the published DB is not distinct from the working DB (`muckrake/src/muckrake/release.py:198-267`, `muckrake/src/muckrake/release.py:278-355`).

#### UnderTheInfluence

- UnderTheInfluence writes directly into the primary application database. I did not find an equivalent immutable artifact layer, release manifest layer, or separate published-database publish step.
- That makes the system simpler to reason about as an app, but weaker as a reproducible data pipeline. Reconstructing "exactly what import state produced this production result" is harder when the DB itself is the primary changing artifact.
- The codebase has application queries and filters, but not an equivalent explicit search-materialization mechanism comparable to Muckrake's `entity_search` view.

#### Verdict

This category is a clear Muckrake win. Its storage and publish story is materially stronger.

### 2.5 API, frontend, and product layer

#### Muckrake

- Muckrake serves data through FastAPI over the canonicalized statement store (`muckrake/src/muckrake/api/server.py:66-219`).
- The frontend is a separate SvelteKit app (`muckrake/openlobbying/package.json:1-46`, `muckrake/README.md:70-88`).
- This separation is technically clean and makes the data layer reusable, but the in-repo product layer currently looks more like a general-purpose data explorer than a highly opinionated analytics application.

#### UnderTheInfluence

- UnderTheInfluence is much more application-shaped. It combines Django, Wagtail, DRF, server-rendered templates, and React islands (`undertheinfluence/docs/systems-architecture.md:24-87`, `undertheinfluence/package.json:1-31`).
- The API v2 layer includes aggregate and analysis-oriented endpoints such as top donors, top recipients, network stats, party funding, and dual-influence style queries (`undertheinfluence/api/v2/views.py:41-297` and further in the same file).
- The aggregate views also include pragmatic query optimizations, like paginating the aggregate queryset before loading the related actors (`undertheinfluence/api/v2/views.py:68-137`, `undertheinfluence/api/v2/views.py:181-235`).

#### Verdict

UnderTheInfluence has the better product surface today. Muckrake has the cleaner data/API separation.

### 2.6 Operations and deployment

#### Muckrake

- Muckrake has an explicit deployment runbook and deploy assets in-repo: VPS deploy script, systemd templates, and Caddy config (`muckrake/ops/README.md:1-15`).
- The production environment explicitly distinguishes `MUCKRAKE_DATABASE_URL` from `MUCKRAKE_PUBLISHED_DATABASE_URL`, which matches the code-level release/publish separation (`muckrake/ops/README.md:8-15`, `muckrake/src/muckrake/release.py:352-355`).

#### UnderTheInfluence

- UnderTheInfluence has strong architecture documentation for its Docker-based development setup and application layering (`undertheinfluence/docs/systems-architecture.md:52-87`, `undertheinfluence/docs/systems-architecture.md:220-260`).
- I did not find a comparably explicit publish workflow for moving a reviewed dataset snapshot into a separate serving database.

#### Verdict

Muckrake is stronger operationally where pipeline safety matters. UnderTheInfluence is stronger in architecture narration and dev-environment explanation.

### 2.7 Testing and verification

#### Muckrake

- I did not find a conventional automated test suite under normal `tests/` or `test_*.py` locations in the `muckrake/` repo during this review.
- Given how much of Muckrake's value depends on parser correctness, canonicalization, and publish safety, this is one of the biggest current risks in the project.

#### UnderTheInfluence

- UnderTheInfluence has visible tests for API behavior, data quality, canonical fields, and entity resolution (`undertheinfluence/tests/api/v2/test_views.py`, `undertheinfluence/tests/test_data_quality.py`, `undertheinfluence/tests/integration/test_canonical_fields.py`, `undertheinfluence/datafetch/tests/test_entity_resolution.py`).
- The API tests also show a healthy regression mindset: the file header explicitly says that bugs found in manual testing should become regression tests (`undertheinfluence/tests/api/v2/test_views.py:1-29`).

#### Verdict

This is a clear UnderTheInfluence win.

## 3. What Muckrake does better

### 3.1 Reproducibility and provenance

Muckrake treats crawls, artifacts, releases, and published state as separate concerns. That is the right architecture for a public-interest data pipeline where replayability matters.

### 3.2 Canonical serving discipline

Canonical IDs are baked into load, store, search, and publish behavior, not just mentioned in docs. `MergedSQLView`, `entity_search`, and release-time resolver copying make the canonical model operationally real (`muckrake/src/muckrake/store.py:53-97`, `muckrake/src/muckrake/db.py:273-328`, `muckrake/src/muckrake/release.py:323-337`).

### 3.3 Better separation of concerns

Crawler output, working DB state, published DB state, API serving, and frontend rendering are all cleanly separated. UnderTheInfluence is more entangled because import code writes straight into the app database.

### 3.4 Better interoperability

Using FtM means Muckrake is naturally closer to the wider investigative-data ecosystem than a bespoke Django schema.

### 3.5 Better search materialization

The explicit `entity_search` materialized view is a strong implementation detail that supports fast search without pushing search complexity into every request (`muckrake/src/muckrake/db.py:273-328`, `muckrake/src/muckrake/api/server.py:66-121`).

### 3.6 More forward-looking extraction pipeline

The NER review/materialization path is more advanced than anything I found in UnderTheInfluence. The fingerprint-based approved-candidate reuse is especially good (`muckrake/src/muckrake/extract/ner/materialize.py:57-106`).

## 4. What UnderTheInfluence does better

### 4.1 Import-time cleanup

UnderTheInfluence is much more willing to fix bad source data before or during import. The cleanup rules are centralized, explicit, and used by multiple commands (`undertheinfluence/datafetch/utils/data_cleanup.py:1-18`, `undertheinfluence/datafetch/management/commands/clean_data.py:11-39`).

### 4.2 Companies House enrichment

The Companies House workflow is one of the strongest reusable pieces in either repo: matching strategies, review thresholds, duplicate detection, company-type mapping, and enrichment of identifiers and organization metadata (`undertheinfluence/datafetch/utils/companies_house_matcher.py:392-704`, `undertheinfluence/datafetch/management/commands/enrich_companies_house.py:1-320`).

### 4.3 Director and PSC ingestion

UnderTheInfluence extends enrichment beyond the matched company itself into officers and beneficial owners, which is highly relevant to lobbying/influence analysis (`undertheinfluence/datafetch/utils/director_matcher.py:1-240`, `undertheinfluence/datafetch/management/commands/enrich_companies_house.py:154-185`).

### 4.4 Product analytics

The API and frontend are more obviously designed for analytical narratives and dashboards, not only for generic entity retrieval (`undertheinfluence/api/v2/views.py:41-297`, `undertheinfluence/docs/systems-architecture.md:24-47`).

### 4.5 Testing discipline

UnderTheInfluence has broader visible test coverage and a better regression-testing culture.

## 5. What Muckrake should borrow from UnderTheInfluence

### 5.1 A shared cleanup module

Muckrake should add a centralized cleanup/normalization module similar in spirit to `data_cleanup.py` and use it from crawlers, NER materialization, and any future enrichment steps.

The most valuable first capabilities would be:

- person-vs-organization classification
- organization-type detection
- concatenated-name splitting
- event-description parsing
- source-specific normalization helpers

Right now, too much of this kind of knowledge is either absent or embedded in individual crawlers.

### 5.2 An enrichment stage for Companies House

Muckrake already benefits when sources expose registration numbers, but it does not yet appear to have a comparable in-repo enrichment pipeline for company matching and augmentation.

It should borrow these specific ideas:

- multi-strategy CH matching with confidence thresholds
- review queue for borderline matches
- duplicate detection when multiple entities map to the same CH number
- classification/founding/dissolution/address enrichment
- optional director and PSC import

This would materially improve corporate-network depth.

### 5.3 More import-side cleanup before dedupe

UnderTheInfluence gets value by reducing junk before canonicalization. Muckrake currently relies more on later resolver and NER stages. That is good for platform cleanliness, but it can leave avoidable noise in the graph.

Muckrake should especially adopt earlier cleanup for:

- composite attendee/client strings
- agency/client name normalization
- known non-company public-sector entities
- recurring archive-format parsing quirks

### 5.4 Stronger regression tests

Muckrake needs tests around:

- representative crawlers and parser fixtures
- load/materialization behavior
- resolver/canonical ID behavior
- release build/publish workflow
- API search and aggregate behavior
- NER approval/materialization behavior

UnderTheInfluence shows the right habit here: once a bug is found manually, keep it fixed with a test.

### 5.5 More product-facing aggregates

If OpenLobbying wants more analytical value from Muckrake's data, it should borrow UnderTheInfluence's habit of exposing computed views such as top actors, concentration metrics, dual-role actors, and other narrative-friendly aggregates.

## 6. What Muckrake should not borrow

### 6.1 Direct-to-ORM ingestion as the main architecture

That would give up one of Muckrake's biggest advantages: immutable, replayable crawl artifacts.

### 6.2 Mutable file caches as a provenance substitute

UnderTheInfluence's `data/` cache is pragmatic, but it is not a replacement for tracked dataset runs and immutable artifacts.

### 6.3 Partial canonical-field usage

Muckrake's current canonical-ID-at-storage-and-serving model is better than having canonical fields available but inconsistently used across application queries.

## 7. Prioritized recommendations for Muckrake

### Priority 1: Build a shared cleanup layer

Add a small, explicit module for the messy-name and actor-classification problems that keep recurring across datasets.

Why first:

- highest likely data-quality improvement per unit of effort
- directly reusable by multiple datasets
- complements, rather than replaces, the existing FtM/resolver architecture

### Priority 2: Add Companies House enrichment and review

Implement this as a separate enrichment stage, not by weakening the crawler/release pipeline.

Why second:

- biggest gap in graph richness compared with UnderTheInfluence
- high value for UK lobbying/company analysis
- naturally produces better resolver hints and duplicate detection

### Priority 3: Add automated tests around the pipeline spine

Start with crawl fixture tests, release tests, and canonical serving tests.

Why third:

- Muckrake's architecture is strong enough that failures will often be subtle
- publish-safety bugs are expensive
- parser regressions are inevitable without fixtures

### Priority 4: Add a few opinionated analytical materializations

Keep the generic FtM entity API, but add a small number of product-facing views for common questions.

### Priority 5: Keep the current release/publish architecture intact

This is not an area where Muckrake needs to learn from UnderTheInfluence. It is an area where UnderTheInfluence would benefit from learning from Muckrake.

## Final judgement

If the goal is to run a robust, reproducible, multi-dataset public-interest data pipeline, Muckrake is the better architecture.

If the goal is to ship a polished application with aggressive data cleanup, company enrichment, and analyst-friendly endpoints on top of messy UK influence data, UnderTheInfluence currently has more mature application-layer behavior.

The right synthesis is not to choose one design over the other. It is to keep Muckrake's pipeline/release/canonical-serving model, then import the best parts of UnderTheInfluence's cleanup, enrichment, and testing culture into that architecture.
