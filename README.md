# ObavestiMe

A platform that integrates public announcements of utility outages (water, power, heating) in Serbia and alerts citizens about the streets they follow, by email and Telegram. It also publishes the normalized data as an open API and feeds.

MVP in progress. The original proof-of-concept prototype lives on the `prototype` branch.

- **Architecture:** [`docs/architecture.md`](docs/architecture.md)
- **Decisions:** [`docs/adr/`](docs/adr/README.md)
- **Behavior specs and tasks (OpenSpec):** [`openspec/changes/add-mvp-foundation/`](openspec/changes/add-mvp-foundation/)
- **Message contracts (JSON Schema + AsyncAPI):** [`contracts/`](contracts/)

**Stack:** .NET 10 core, Python 3.12 ingestion and extraction, PostgreSQL 17, RabbitMQ, React + Vite.
