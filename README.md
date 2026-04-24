# OpenLobbying Recommendation Plans

This directory contains detailed implementation plans for the major recommendations identified in `muckrake-vs-undertheinfluence-report.md`.

These plans are written for the current OpenLobbying architecture:

- `muckrake/` remains the data pipeline and publishing system.
- `muckrake/openlobbying/` remains the public web frontend.
- The current release workflow, canonical serving model, and published database separation are preserved.
- Basic comparison-time normalization should stay in the blocking/matching/dedupe layer, reusing `nomenklatura` and `rigour` patterns instead of duplicating them in crawlers.
- Import-time cleanup should be reserved for graph-shaping source parsing problems, such as splitting composite fields, extracting structured identifiers, or preserving unresolved/raw text safely.

## Plan set

- `01-cleanup-and-entity-extraction.md`
  Consolidated cleanup architecture covering crawl-time graph shaping, NER boundaries, dedupe boundaries, and stage-specific internal/external dependencies.
- `02-automated-testing.md`
  A staged automated testing strategy across crawlers, load/materialization, canonical serving, release publishing, and API behavior.
- `03-companies-house-enrichment.md`
  A dedicated enrichment and review workflow for Companies House matching, metadata augmentation, and optional director/PSC expansion.
- `04-analytical-materializations.md`
  Product-facing analytical views and endpoints for the OpenLobbying homepage, search, and profile pages.
- `05-release-and-canonical-hardening.md`
  Hardening work around releases, provenance, published-database safety, canonical correctness, and operational observability.

## Suggested execution order

1. `01-cleanup-and-entity-extraction.md`
2. `02-automated-testing.md`
3. `03-companies-house-enrichment.md`
4. `04-analytical-materializations.md`
5. `05-release-and-canonical-hardening.md`

## Why this order

- Cleanup boundaries should be settled before adding more dataset-specific logic.
- Graph-shaping cleanup should be narrow and explicit so it does not duplicate comparison-time normalization that already belongs in matching and dedupe.
- Tests should land early enough to protect the refactors and new pipeline stages.
- Companies House enrichment is high-value, but it is safer once cleanup and tests are in place.
- Analytical views should sit on top of cleaner, better-tested, more enriched data.
- Release and canonical hardening is partly already present in Muckrake, so the work here is mostly reinforcement, observability, and guardrails rather than architectural replacement.
