# OpenLobbying Recommendation Plans

This directory contains detailed implementation plans for the major recommendations identified in `muckrake-vs-undertheinfluence-report.md`.

These plans are written for the current OpenLobbying architecture:

- `muckrake/` remains the data pipeline and publishing system.
- `muckrake/openlobbying/` remains the public web frontend.
- The current release workflow, canonical serving model, and published database separation are preserved.

## Plan set

- `01-cleanup-foundations.md`
  Centralized cleanup and normalization primitives shared across datasets, NER materialization, and future enrichment workflows.
- `02-import-time-cleanup.md`
  Earlier source-specific cleanup for the messiest datasets, especially meetings and composite counterparties.
- `03-companies-house-enrichment.md`
  A dedicated enrichment and review workflow for Companies House matching, metadata augmentation, and optional director/PSC expansion.
- `03b-cleanup-ner-and-review-integration.md`
  Integration plan for deterministic cleanup, NER candidate generation/review, and dedupe review so these workflows reinforce each other instead of competing.
- `04-automated-testing.md`
  A staged automated testing strategy across crawlers, load/materialization, canonical serving, release publishing, and API behavior.
- `05-analytical-materializations.md`
  Product-facing analytical views and endpoints for the OpenLobbying homepage, search, and profile pages.
- `06-release-and-canonical-hardening.md`
  Hardening work around releases, provenance, published-database safety, canonical correctness, and operational observability.

## Suggested execution order

1. `01-cleanup-foundations.md`
2. `02-import-time-cleanup.md`
3. `03b-cleanup-ner-and-review-integration.md`
4. `04-automated-testing.md`
5. `03-companies-house-enrichment.md`
6. `05-analytical-materializations.md`
7. `06-release-and-canonical-hardening.md`

## Why this order

- Cleanup foundations should exist before adding more dataset-specific cleanup logic.
- Earlier cleanup reduces noise before adding enrichment and more ambitious analytics.
- Cleanup and NER/review integration should be designed before the review surface fragments further.
- Tests should land early enough to protect the refactors and new pipeline stages.
- Companies House enrichment is high-value, but it is safer once cleanup and tests are in place.
- Analytical views should sit on top of cleaner, better-tested, more enriched data.
- Release and canonical hardening is partly already present in Muckrake, so the work here is mostly reinforcement, observability, and guardrails rather than architectural replacement.
