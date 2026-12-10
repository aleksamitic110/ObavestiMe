# Architecture Decision Records

| # | Decision | Status |
|---|---|---|
| [0001](0001-polyglot-dotnet-core-python-workers.md) | .NET core + Python ingestion workers + PostgreSQL + React | Accepted |
| [0002](0002-rabbitmq-with-json-schema-contracts.md) | RabbitMQ with language-neutral JSON Schema / AsyncAPI contracts | Accepted |
| [0003](0003-layered-change-detection.md) | Layered change detection (feed → conditional GET → fingerprint → item diff) | Accepted |
| [0004](0004-extraction-cascade-free-llms.md) | Extraction cascade: rules → CLASSLA → free LLMs via LiteLLM | Accepted |
| [0005](0005-street-level-text-matching.md) | Street-level text matching via gazetteer (geo later) | Accepted |
| [0006](0006-magic-link-email-telegram-open-feeds.md) | Magic-link auth; Email + Telegram; public REST/Atom/CAP | Accepted |

Format: Context → Decision → Consequences. Add a new ADR rather than editing an accepted one.
