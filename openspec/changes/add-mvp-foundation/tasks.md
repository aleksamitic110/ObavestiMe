# Tasks

## 1. Week 1 — Foundation and source research

- [ ] 1.1 Repo skeleton: `src/core`, `src/ingestion`, `src/web`, `sources/`, `eval/`; root README with how to run
- [ ] 1.2 `docker-compose.yml`: postgis/postgis:17, rabbitmq:4-management, mailpit; healthchecks; `.env.example`
- [ ] 1.3 Check the JKP Naissus source: does it have an RSS feed (`/feed/`) or `wp-json`? Does it send ETag/Last-Modified? What does robots.txt allow? Record findings in `sources/README.md`
- [ ] 1.4 Check the EDS planned-outages pages: URLs per region and day, table structure, whether JavaScript is needed, ETag support
- [ ] 1.5 Check Gradska toplana Niš: where announcements are published and in what format. Decide whether to keep or replace it
- [ ] 1.6 Write `sources/nis-naissus-water.yml`, `sources/nis-eds-power.yml`, `sources/nis-toplana-heating.yml`
- [ ] 1.7 Gazetteer import job: OSM Overpass → Niš settlements and streets with Cyrillic/Latin names and aliases (output as a seed file)
- [ ] 1.8 Contract tests: validate sample messages against `contracts/*.schema.json` in Python (jsonschema) and .NET (JsonSchema.Net)

## 2. Week 2 — Watcher (source-ingestion, change-detection)

- [ ] 2.1 Python project (uv), settings, logging; Alembic set up for the `ingestion` schema (port from the `project_setup` branch)
- [ ] 2.2 Tables `sources`, `source_state`, `raw_documents`; loading and validating the YAML definitions
- [ ] 2.3 Connector registry (`@connector`), with the `html_list` connector ported from the prototype's Naissus scraper
- [ ] 2.4 `html_table` connector for EDS (stable row keys) and a connector for Toplana
- [ ] 2.5 Strategy chain: feed, conditional GET, region fingerprint, item diff (new/changed/removed)
- [ ] 2.6 Adaptive scheduler: jitter, day/night intervals, exponential backoff, robots.txt, one request at a time per host
- [ ] 2.7 Publish `document.fetched` and `source.health` (aio-pika); exchange, queues and DLQs declared at startup
- [ ] 2.8 Tests: change classification on recorded HTML fixtures; "zero items parsed" reported as an error; content that is the same is not stored twice

## 3. Week 3 — Extractor (notice-extraction)

- [ ] 3.1 `extract/normalize.py` passes every vector in `contracts/sr-normalization.vectors.json`
- [ ] 3.2 Source parsers (Naissus article, EDS row, Toplana post) producing the input for the rules step
- [ ] 3.3 Rules: dates and times, relative dates, service type, splitting street lists, house-number specs (range/even/odd/list/bb)
- [ ] 3.4 CLASSLA step: lemmatize street and settlement mentions to the nominative
- [ ] 3.5 LLM step through LiteLLM: provider config, JSON-schema prompt, pydantic validation, one retry, `llm_cache`
- [ ] 3.6 Merge, confidence, cross-checks and status; publish `notice.extracted`; record `extraction_runs`
- [ ] 3.7 Replay CLI: re-extract the stored raw documents (by source, date range or id)
- [ ] 3.8 Tests: rule unit tests (reusing the prototype matcher cases), a multi-row EDS fixture, relative dates, contradictory times → unverified

## 4. Week 4 — .NET core (street-resolution, outage-versioning, notification-delivery)

- [ ] 4.1 .NET 10 solution (Api, Domain, Infrastructure, Tests); EF Core `core` schema; Serilog; health endpoints
- [ ] 4.2 Gazetteer tables plus seed; SQL `core.normalize_sr()` passing the shared vectors; `unaccent` + `pg_trgm` indexes
- [ ] 4.3 RabbitMQ consumer for `notice.extracted` (idempotent on message_id, DLQ) and for `source.health`
- [ ] 4.4 Street resolution: exact alias match, then trigram match with threshold and margin; review items
- [ ] 4.5 Outages, revisions and sources; material-field hash; cancellation; cross-source dedup (Jaccard ≥ 0.6)
- [ ] 4.6 Matching outage revision × subscriptions (number spec semantics) → `notifications` outbox
- [ ] 4.7 Dispatcher: email (MailKit, Serbian templates new/updated/cancelled) and Telegram (Telegram.Bot), with retries
- [ ] 4.8 Tests: resolution cases (script, typo, ambiguous), revision rules, number-spec matching, exactly-once delivery

## 5. Week 5 — Users and public data (subscriptions-auth, public-outage-feed)

- [ ] 5.1 Magic-link endpoints (request/verify, hashed token, 15 min, single use) and cookie session; admin role
- [ ] 5.2 Subscription API; street search in either script; settlement subscriptions; account deletion
- [ ] 5.3 Telegram deep-link linking flow and the bot's `/start` handler; email unsubscribe link
- [ ] 5.4 React + Vite SPA: sign-in, street search and subscriptions, channels, list of current outages (map optional)
- [ ] 5.5 Admin pages: review queue (resolve a mention → save it as an alias), source health
- [ ] 5.6 Public `/api/v1/outages` with OpenAPI, `/feeds/outages.atom`, rate limiting; optional CAP 1.2 feed
- [ ] 5.7 Tests: auth flows (expired or reused link, no account enumeration), feed contents, no personal data on public endpoints

## 6. Week 6 — Evaluation and wrap-up (extraction-evaluation)

- [ ] 6.1 Annotate a gold set of 100 or more notices (JSONL linked to raw document ids)
- [ ] 6.2 Evaluation runner: rules, rules+NLP, each LLM alone and as a fallback; metrics per field, street accuracy, latency, failure rate
- [ ] 6.3 Report with recorded versions (gold set, extractor, models, prompts); can be re-run from the cache
- [ ] 6.4 End-to-end demo script: replay a stored Naissus notice → alert arrives in Mailpit and in the Telegram test chat
- [ ] 6.5 Update docs/architecture.md with the findings; retire the `project_setup` branch
