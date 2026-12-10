# ObavestiMe — Architecture (MVP)

> Status: accepted design for the MVP (December 2026). The decisions behind it are in [`docs/adr/`](adr/).
> The behavior contracts are in [`openspec/`](../openspec/), and the message contracts are in [`contracts/`](../contracts/).

## 1. Goal and scope

ObavestiMe collects public announcements about utility outages from several sources and turns them into one structured model. It then sends each citizen an alert when an outage affects a street they follow.

**MVP scope:**

| Area | MVP decision |
|---|---|
| Sources | JKP Naissus (water), EDS planned outages (power), Gradska toplana Niš (heating). Only Niš for now; other cities come later, added through configuration. |
| Freshness | A new announcement is detected within **15–30 minutes** of being published |
| Interpretation | Cascade: source parser → rules → NLP (CLASSLA) → free LLM APIs |
| Location | **Street-level text matching** against a street gazetteer (no geocoding yet; the schema is ready for PostGIS) |
| Users | React SPA with **passwordless magic-link** login |
| Channels | **Email** and **Telegram**, plus a public **REST API and Atom/RSS feed** (optionally CAP 1.2) |
| Runtime | Docker Compose on a laptop for the demo; the same file moves to a VPS later |
| Team / time | One developer, about 6 weeks |

## 2. Tech stack

| Layer | Choice |
|---|---|
| Core backend | .NET 10 (LTS), ASP.NET Core Minimal APIs, EF Core 10 + Npgsql. One modular-monolith host runs the API, the message consumers and the dispatcher. |
| Messaging | RabbitMQ 4: a topic exchange with plain JSON messages. .NET uses `RabbitMQ.Client` 7 and Python uses `aio-pika`. |
| Contracts | JSON Schema (draft-07, the AsyncAPI default) for each message, plus an AsyncAPI 3 document |
| Ingestion / extraction | Python 3.12 managed with `uv`, plus httpx, selectolax/BeautifulSoup+lxml, pdfplumber, Playwright (only where a site needs JavaScript), APScheduler, pydantic v2, SQLAlchemy + Alembic |
| NLP | CLASSLA (Serbian tokenization, lemmatization and NER), rapidfuzz |
| LLM | LiteLLM in front of free tiers: Gemini Flash, Groq, OpenRouter `:free`, Cloudflare Workers AI, NVIDIA NIM; Ollama is optional |
| Database | PostgreSQL 17 (`postgis/postgis` image) with `unaccent` and `pg_trgm`. Schemas: `ingestion` (Python) and `core` (.NET). |
| Frontend | React + Vite + TypeScript, TanStack Query, React Router, Mantine, Leaflet (optional) |
| Auth | Magic link → HttpOnly cookie session (ASP.NET cookie auth), plus an admin role |
| Email / Telegram | MailKit (SMTP; Mailpit in dev) / Telegram.Bot with deep-link account linking |
| Ops | Docker Compose, Serilog, healthchecks (Seq is optional) |
| Process | OpenSpec (spec-driven changes) + ADRs |

## 3. System context

```mermaid
flowchart LR
  subgraph Sources["Public sources"]
    N[JKP Naissus<br/>WordPress HTML / RSS]
    E[EDS planned outages<br/>HTML tables per day]
    T[Gradska toplana Niš<br/>HTML news]
  end

  subgraph PY["Python ingestion (one image, two roles)"]
    W[Watcher<br/>scheduler + change detection<br/>connectors from sources/*.yml]
    X[Extractor<br/>parser → rules → CLASSLA → LLM<br/>validate + confidence]
  end

  MQ[(RabbitMQ<br/>exchange: obavestime)]

  subgraph NET[".NET 10 core (modular monolith)"]
    R[Notice consumer<br/>street resolution · dedup · versioning]
    M[Matcher<br/>outage × subscriptions]
    D[Dispatcher<br/>outbox → Email / Telegram]
    API[REST API · Atom/RSS · CAP<br/>auth · subscriptions · admin review]
  end

  DB[(PostgreSQL 17<br/>ingestion · core)]
  WEB[React SPA]
  USR((Citizen))
  EXT((Third-party apps))
  LLM[[Free LLM APIs<br/>via LiteLLM]]

  N & E & T --> W
  W -- raw document --> DB
  W -- document.fetched --> MQ
  MQ --> X
  X <--> LLM
  X -- notice.extracted --> MQ
  MQ --> R
  R --> DB
  R --> M --> D
  D -- email / telegram --> USR
  USR --> WEB <--> API <--> DB
  EXT --> API
```

### Components and ownership

| Component | Runtime | Owns | Talks via |
|---|---|---|---|
| **Watcher** | Python (`role=watcher`) | `ingestion.sources`, `source_state`, `raw_documents` | publishes `document.fetched` and `source.health` |
| **Extractor** | Python (`role=extractor`) | `ingestion.extraction_runs`, `llm_cache` | consumes `document.fetched`; publishes `notice.extracted` |
| **Core** | .NET host | the whole `core` schema | consumes `notice.extracted` and `source.health`; serves HTTP |
| **Web** | React SPA (static, served by Caddy/nginx or Vite in dev) | — | the core's REST API |

**Rule:** a service never writes to a schema it does not own. Data crosses the Python/.NET boundary **only as RabbitMQ messages** whose structure is defined in [`contracts/`](../contracts/).

## 4. End-to-end flow

```mermaid
sequenceDiagram
  autonumber
  participant S as Source site
  participant W as Watcher
  participant Q as RabbitMQ
  participant X as Extractor
  participant L as LLM (free tier)
  participant C as .NET Core
  participant DB as PostgreSQL
  participant U as Citizen

  W->>S: conditional GET / feed (every ~15 min, adaptive)
  S-->>W: 304 Not Modified | 200 + body
  W->>W: region fingerprint → item-set diff
  W->>DB: insert raw_document (new/changed item)
  W->>Q: document.fetched
  Q->>X: document.fetched
  X->>DB: load raw_document
  X->>X: parser → rules → CLASSLA
  opt low confidence (or eval mode)
    X->>L: structured extraction (JSON schema)
    L-->>X: JSON (cached by content hash)
  end
  X->>Q: notice.extracted
  Q->>C: notice.extracted
  C->>DB: resolve streets, dedup, upsert outage revision
  C->>DB: match subscriptions → notifications outbox
  C->>U: email / Telegram (new | updated | cancelled)
```

## 5. Detecting new data ("when to scrape")

Each source's YAML lists its detection strategies in order. The Watcher tries them from cheapest to most expensive:

1. **Feed / API first.** Use RSS/Atom, the WordPress REST API (`/wp-json/wp/v2/posts?after=…`) or `/feed/`. These give structured, timestamped items.
2. **Conditional GET.** Store `ETag` / `Last-Modified`. A `304` response ends the run.
3. **Region fingerprint.** Take only the part of the page matched by the configured CSS selector, normalize it (remove scripts, nonces, relative times and whitespace), then hash it with SHA-256. If the hash hasn't changed, stop.
4. **Item-set diff.** Parse items into stable keys (the URL, or a row key for EDS tables) and compare each item's content hash. This classifies items as **new**, **changed** or **removed**. For EDS a removed row may mean the outage was cancelled.
5. **Adaptive scheduling.** Poll every 15 min with ±20 % jitter between 07:00 and 20:00, and every 60 min at night. Back off exponentially on errors. Honor `robots.txt` and send an identifying User-Agent.

Every new or changed item is stored as an immutable **raw document**. This gives provenance (where a fact came from and when it was fetched). It also enables **replay**, meaning extraction can be re-run whenever the rules or models change, which the evaluation depends on.

## 6. Interpreting the data: extraction cascade

```
raw document
 → 1. source parser    structure: EDS table rows; article title / body / published date
 → 2. rules            dates and times ("od 08 do 14 h", "sutra"), service keywords,
                       street-list splitting, house numbers ("1-25", "parni", "bb")
 → 3. NLP (CLASSLA)    lemmatize/NER street & settlement mentions (case → nominative)
 → 4. LLM              only when confidence < threshold (or for every document in eval mode);
                       JSON-schema output, pydantic validation,
                       cache key = (content_hash, model, prompt_version)
 → 5. merge + validate per-field confidence; cross-checks (end > start, date near publication)
 → ExtractedNotice     status: confirmed | partial | unverified
```

- Only **public announcement text** is sent to an LLM. User data never is.
- Several LLM providers are configured, so a provider whose free quota runs out can be skipped.
- **Evaluation:** a hand-annotated gold set of 100–150 notices is replayed through each method and model. For every field (service, streets, house numbers, start, end) we report precision, recall and F1, plus latency and failure rate.

## 7. Core processing (.NET)

1. **Street resolution.** Each street mention is normalized with the SQL function `core.normalize_sr()`: Cyrillic → Latin, `unaccent`, lowercase, punctuation collapsed. Python uses the same rules, and both are checked against [`contracts/sr-normalization.vectors.json`](../contracts/sr-normalization.vectors.json). The normalized name is matched against `streets` + `street_aliases`, first exactly and then with `pg_trgm` similarity. Mentions that can't be resolved go to the **admin review queue**.
2. **Versioning and deduplication.**
   - **Same `(source, external_id)`:** a new **revision** of the existing outage (updated or cancelled).
   - **Different source:** treated as a duplicate when provider and service match, the time windows overlap, and the street sets have Jaccard similarity ≥ 0.6. The outage then gets an extra source reference.
3. **Matching.** `outage_segments(street_id, number_spec)` is joined against `subscriptions(street_id, house_number?, services[])`. A number spec is `all`, `range a–b`, `even`, `odd` or `list`. Each match inserts a `notifications` outbox row, unique on `(user, outage_revision, channel)`.
4. **Dispatch.** A background service drains the outbox with retries and backoff. It uses separate templates for *new*, *updated* and *cancelled*. Every message shows the original source link and the time the source was fetched.

## 8. Message contracts

The topic exchange is `obavestime`, and the payloads are JSON (UTF-8).

| Routing key | Producer → consumer | Schema |
|---|---|---|
| `document.fetched` | Watcher → Extractor | [`document-fetched.schema.json`](../contracts/document-fetched.schema.json) |
| `notice.extracted` | Extractor → Core | [`notice-extracted.schema.json`](../contracts/notice-extracted.schema.json) |
| `source.health` | Watcher → Core | [`source-health.schema.json`](../contracts/source-health.schema.json) |

- Every message has the envelope fields `message_id` (UUID), `schema_version` and `occurred_at`.
- Consumers are idempotent on `message_id`.
- Each queue has a dead-letter queue.

The complete description is in [`contracts/asyncapi.yaml`](../contracts/asyncapi.yaml).

## 9. Data model

```mermaid
erDiagram
  CITIES ||--o{ SETTLEMENTS : has
  CITIES ||--o{ STREETS : has
  SETTLEMENTS ||--o{ STREETS : contains
  STREETS ||--o{ STREET_ALIASES : "known as"
  PROVIDERS ||--o{ OUTAGES : announces
  OUTAGES ||--o{ OUTAGE_REVISIONS : versions
  OUTAGE_REVISIONS ||--o{ OUTAGE_SEGMENTS : affects
  STREETS ||--o{ OUTAGE_SEGMENTS : "affected street"
  OUTAGES ||--o{ OUTAGE_SOURCES : "reported by"
  USERS ||--o{ SUBSCRIPTIONS : has
  STREETS ||--o{ SUBSCRIPTIONS : watched
  USERS ||--o{ CHANNEL_LINKS : "email / telegram"
  USERS ||--o{ NOTIFICATIONS : receives
  OUTAGE_REVISIONS ||--o{ NOTIFICATIONS : triggers
```

- **`ingestion` schema:**
  - `sources` (mirrors `sources/*.yml`)
  - `source_state` (etag, last_modified, region_hash, item keys + hashes, consecutive_failures, next_run_at)
  - `raw_documents`
  - `extraction_runs`
  - `llm_cache`
- **`core` schema:**
  - **Places:** `cities`, `settlements`, `streets`, `street_aliases`
  - **Outages:** `providers`, `outages`, `outage_revisions`, `outage_segments`, `outage_sources`
  - **Users:** `users`, `login_tokens`, `subscriptions`, `channel_links`
  - **Delivery and review:** `notifications`, `review_items`
  - Nullable geometry columns are kept for a later PostGIS step.
- **Gazetteer seed:** a one-off Python job imports the named `highway` ways in the Niš administrative area from the OSM Overpass API. It stores the Cyrillic and Latin names plus aliases.

## 10. Adding a source or a city

1. Add `sources/<city>-<provider>.yml` with these fields:
   - connector: `wp_feed` | `rss` | `html_list` | `html_table` | `pdf`
   - URL and selectors
   - detection strategies
   - city, provider, service type
   - interval
2. If no generic connector fits, write one Python class registered with `@connector("key")`.
3. For a new city, also run the gazetteer import once.
4. **The .NET core and the database schema stay unchanged.**

## 11. Public data and interoperability

- `GET /api/v1/outages?city=&service=&street=&from=&to=` returns JSON and is documented with OpenAPI.
- `GET /feeds/outages.atom?city=nis&service=water` is an Atom feed that any RSS reader can subscribe to.
- `GET /feeds/outages.cap.xml` (optional) is a **CAP 1.2** feed. CAP is the OASIS Common Alerting Protocol, an international standard for public alerts.
- Every record includes its source link, the time it was fetched, and its verification status.

## 12. Repository layout

```
ObavestiMe/
  openspec/            specs (behavior contracts) and changes (proposals, designs, tasks)
  docs/                architecture.md, adr/
  contracts/           JSON Schemas, asyncapi.yaml, normalization test vectors
  sources/             source YAML definitions
  src/core/            .NET solution: ObavestiMe.Api, .Domain, .Infrastructure, tests
  src/ingestion/       Python package obavestime_ingest: watcher, connectors, extract, llm, gazetteer
  src/web/             React + Vite
  eval/                gold set, runners, reports
  docker-compose.yml   postgres (postgis), rabbitmq, core, watcher, extractor, web, mailpit, (seq)
```

## 13. Reuse from earlier branches

- **`prototype` branch:**
  - The Naissus selectors, `DATE_RE` and content cleanup (`water_alerts/scraper.py`) become the `naissus` connector.
  - The Cyrillic/Latin normalization (`water_alerts/text.py`) becomes `extract/normalize.py` and the SQL function `core.normalize_sr()`.
  - The matcher tests become rule test vectors.
- **`project_setup` branch:**
  - The scraper registry decorator becomes the connector registry.
  - The Alembic setup moves to the `ingestion` schema.
  - Its table ideas (scraper sources, scraped items, notification log, location hierarchy) are folded into section 9.
  - Its Compose skeleton is reused.
  - The branch is then retired.

## 14. Risks

| Risk | Mitigation |
|---|---|
| A source changes its HTML | Selectors live in YAML; we get health alerts from `source.health`; raw documents are kept so extraction can be replayed |
| EDS pages are rendered with JavaScript | Fall back to the Playwright connector for that source only |
| Toplana Niš only posts on social media | Check in week 1; drop or replace the source |
| A free LLM quota runs out or a model changes | Several providers configured, a result cache, and the LLM used only as a fallback below the confidence threshold |
| Extraction is wrong | Per-field confidence, a status shown to users, and an admin review queue |
| Terms of use / load on sources | Honor `robots.txt`, adaptive polling, and attribution plus a link to the source on every record |
| Privacy | Only email and Telegram chat id are stored; users are matched by street (no geolocation); user data never goes to an LLM |
