# 0006 — Magic-link auth; Email + Telegram delivery; public REST/Atom/CAP feeds

**Status:** Accepted (2026-12-10)

## Context
Citizens should be able to subscribe without creating a password. Email and Telegram are free and cover most users. The normalized outage data is valuable to others and fits the course's interoperability theme.

## Decision
- **Auth:** a magic link carries a single-use token. Only its hash is stored, and it expires after 15 minutes. Using it creates an HttpOnly, Secure, SameSite=Lax cookie session. Admins have a role.
- **Email:** MailKit over SMTP. Mailpit is used in development.
- **Telegram:** Telegram.Bot. The account is linked through a deep link `t.me/<bot>?start=<one-time-token>`, after which the `chat_id` is stored.
- **Delivery guarantees:** a transactional outbox (`notifications`) with a unique key on `(user, outage_revision, channel)`, plus retries with backoff. There are separate templates for new, updated and cancelled outages.
- **Public data:** `/api/v1/outages` (JSON, OpenAPI), `/feeds/outages.atom`, and optionally `/feeds/outages.cap.xml` (OASIS CAP 1.2). Every record includes its source link, fetch time and verification status.

## Consequences
- **Good:** no passwords to store, delivery is idempotent, and others can reuse the data through standard formats.
- **Cost:** email deliverability depends on the SMTP provider, and the Telegram bot token must be kept secret.
