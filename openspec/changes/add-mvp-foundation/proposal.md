# Proposal

## Why

The prototype (branch `prototype`) watches a single source, for a single user, sending email only. It stores no structured outage data and handles no updates or cancellations. The master project needs a platform that integrates heterogeneous public sources into one standardized model, links notices to streets, and alerts many users. Its extraction methods must also be measurable. This change defines the MVP that the remaining ~6 weeks build toward.

## What Changes

- New Python ingestion service with two roles. The **watcher** detects new, changed and removed announcements cheaply and stores raw documents. The **extractor** turns raw documents into structured notices through a rules → NLP → LLM cascade.
- New .NET core. It resolves street mentions against a gazetteer, deduplicates and versions outages, matches them to subscriptions, and delivers alerts by email and Telegram.
- Language-neutral message contracts (JSON Schema + AsyncAPI) over RabbitMQ between the two services.
- React SPA: magic-link sign-in, street subscriptions, Telegram linking, and a list of current outages.
- A public read API plus Atom (and optional CAP) feeds of normalized outages.
- An evaluation harness that compares extraction methods and models against a hand-annotated gold set.
- Initial sources: JKP Naissus (water), EDS planned outages (power), Gradska toplana Niš (heating), all in Niš.

## Capabilities

### New Capabilities
- `source-ingestion`: config-driven source definitions, connectors, and immutable raw-document storage with provenance
- `change-detection`: deciding cheaply whether a source has new, changed or removed items, and polling on a polite adaptive schedule
- `notice-extraction`: turning a raw document into structured outage notices with per-field confidence and a verification status
- `street-resolution`: mapping extracted location mentions to gazetteer streets and settlements, script- and case-insensitively
- `outage-versioning`: keeping one outage per real-world event across updates, cancellations and duplicate reports
- `subscriptions-auth`: passwordless sign-in, street subscriptions per service type, and channel linking
- `notification-delivery`: deciding who is affected and delivering exactly one alert per outage revision and channel
- `public-outage-feed`: open read access to normalized outages through a JSON API and syndication feeds
- `extraction-evaluation`: reproducible measurement of extraction quality per method and model

### Modified Capabilities
<!-- none: no existing specs -->

## Impact

- New code: `src/ingestion` (Python), `src/core` (.NET), `src/web` (React), `contracts/`, `sources/`, `eval/`, `docker-compose.yml`.
- New infrastructure: PostgreSQL (postgis image), RabbitMQ, Mailpit (dev), and a Telegram bot.
- External dependencies: source websites (polled politely), free LLM API tiers, and the OSM Overpass API (one-off gazetteer import).
- The `project_setup` branch is retired once its reusable parts have been ported.
