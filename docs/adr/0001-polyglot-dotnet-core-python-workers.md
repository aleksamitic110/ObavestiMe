# 0001 — .NET core, Python ingestion workers, PostgreSQL, React

**Status:** Accepted (2026-12-10)

## Context
The platform has two very different halves:
- **Scraping, NLP and LLM extraction:** the strongest ecosystem for this is Python (httpx, BeautifulSoup, pdfplumber, CLASSLA, LiteLLM).
- **A long-running transactional core:** the API, auth, subscriptions, matching and delivery with retries.

The developer prefers .NET for that core. The project is built by one developer in about 6 weeks and demoed with Docker Compose on a laptop. The earlier `project_setup` branch was all-Python, built for a 1 GB VM.

## Decision
- **Core:** .NET 10 (LTS), ASP.NET Core Minimal APIs and EF Core with Npgsql. It is a single modular-monolith host that runs the API, the consumers and the dispatcher.
- **Ingestion:** Python 3.12 (uv). One image runs in two roles: `watcher` and `extractor`.
- **Database:** PostgreSQL 17 (postgis image). The `ingestion` schema is owned by Python (Alembic) and the `core` schema by .NET (EF migrations).
- **Frontend:** React + Vite + TypeScript SPA.

## Consequences
- **Good:** each half uses the best tools for its job, and the boundary between languages is explicit. That boundary is itself an interoperability artifact for the course.
- **Cost:** two toolchains and two migration systems. To limit this, each schema has a single owner, and the services exchange data only through messages (ADR 0002).
- **Accepted for now:** a single .NET host instead of microservices. Modules can be split out later.
