# Design

## Context

The full design is in [`docs/architecture.md`](../../../docs/architecture.md), and the decisions behind it are in [`docs/adr/0001–0006`](../../../docs/adr/README.md). This file only summarizes how the specs map onto components and which choices are still open.

**Constraints:**
- one developer, about 6 weeks;
- the demo runs in Docker Compose on a laptop;
- LLMs on free tiers only;
- sources are three Niš providers with no webhooks.

## Goals / Non-Goals

**Goals:**
- A working end-to-end flow: source → raw document → notice → outage → alert (email and Telegram).
- New sources and cities added by configuration.
- A measurable comparison of the extraction methods.

**Non-Goals:**
- Geocoding and spatial matching (PostGIS is reserved for later).
- A mobile app and web push.
- Production hosting, high availability and horizontal scaling.
- Cities other than Niš (only the mechanism for adding them is in scope).

## Decisions

| Capability | Component | Key decision |
|---|---|---|
| source-ingestion, change-detection | Python `watcher` | YAML source definitions plus a connector registry. Strategy chain: feed → conditional GET → region SHA-256 → item diff. APScheduler with jitter and backoff. Raw documents in `ingestion.raw_documents` (ADR 0003). |
| notice-extraction | Python `extractor` | parser → regex rules → CLASSLA → LiteLLM (Gemini/Groq/OpenRouter/Cloudflare/NIM) with pydantic validation and an `llm_cache` (ADR 0004). |
| street-resolution | .NET core + SQL | `core.normalize_sr()` checked for parity with `contracts/sr-normalization.vectors.json`; exact alias lookup, then `pg_trgm`; review queue (ADR 0005). |
| outage-versioning | .NET core | `outages` / `outage_revisions` / `outage_sources`; a material-field hash decides whether a new revision is needed; Jaccard ≥ 0.6 for cross-source deduplication. |
| subscriptions-auth | .NET core + React | Magic link → cookie session; Telegram deep-link linking (ADR 0006). |
| notification-delivery | .NET core | Transactional outbox, unique on `(user, revision, channel)`; MailKit and Telegram.Bot; retries with backoff. |
| public-outage-feed | .NET core | Minimal API + OpenAPI; Atom via `System.ServiceModel.Syndication`; CAP 1.2 XML is optional; rate limiting middleware. |
| extraction-evaluation | Python `eval/` | Gold set in JSONL tied to raw document ids; runner + metrics report in Markdown/CSV. |

**Integration:** RabbitMQ topic exchange `obavestime`. JSON payloads follow `contracts/*.schema.json` and are described in `contracts/asyncapi.yaml` (ADR 0002). Contract tests on both sides validate sample messages against these schemas.

## Risks / Trade-offs

- [EDS pages may be rendered with JavaScript or change URLs] → Check in week 1; use a Playwright connector only for that source.
- [Toplana Niš may publish only on social media] → Check in week 1; drop or replace the source.
- [Free LLM quotas and models change] → At least two providers, a cache, and the LLM only as a fallback.
- [Two toolchains for one developer] → A strict ownership boundary (one schema per service, messages only), plus a single Compose file and a single `make`/script entry point.
- [Wrong extraction leads to false alerts] → Per-field confidence, the `unverified` label in alerts, and the admin review queue.
