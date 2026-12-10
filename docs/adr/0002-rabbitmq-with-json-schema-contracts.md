# 0002 — RabbitMQ with language-neutral JSON Schema / AsyncAPI contracts

**Status:** Accepted (2026-12-10)

## Context
The Python workers and the .NET core must exchange "document fetched" and "notice extracted" events. They need retries, the ability to work through a backlog, and loose coupling. The alternatives considered:
- **Postgres as a queue:** couples the services through shared tables.
- **Direct HTTP calls:** leaves retries and backpressure to us.
- **MassTransit:** uses its own message envelope, which makes Python interop awkward, and v9 has a commercial license.

## Decision
- **Broker:** RabbitMQ 4 with one topic exchange, `obavestime`.
- **Routing keys:** `document.fetched`, `notice.extracted` and `source.health`.
- **Payloads:** plain JSON, described by JSON Schema (draft-07, the AsyncAPI default) in `contracts/`. All channels are documented in `contracts/asyncapi.yaml`.
- **Clients:** .NET uses `RabbitMQ.Client` 7 directly. Python uses `aio-pika`.
- **Envelope:** every message has `message_id`, `schema_version` and `occurred_at`. Consumers are idempotent on `message_id`.
- **Failures:** each queue has a dead-letter queue.
- **Breaking changes:** bump `schema_version`, and consumers accept N and N−1.

## Consequences
- **Good:** contracts are machine-checkable on both sides through contract tests, and they double as documentation.
- **Cost:** one more container and a little hand-written consumer code, but no framework lock-in.
