# 0003 — Layered change detection

**Status:** Accepted (2026-12-10)

## Context
Users should hear about a new announcement within 15–30 minutes. The sources have no webhooks. Some may offer RSS or the WordPress REST API, others only HTML pages or tables. Re-scraping everything in full every 15 minutes wastes bandwidth and generates false "changes" from dynamic markup.

## Decision
Each source YAML lists its detection strategies, and the Watcher tries the cheapest first:
1. Feed/API (RSS, Atom, `wp-json`).
2. Conditional GET (`ETag` / `Last-Modified`).
3. SHA-256 fingerprint of the normalized content region (CSS selector).
4. Item-set diff with a per-item content hash. This yields new, changed and removed items.

Scheduling is adaptive:
- every 15 min with ±20 % jitter between 07:00 and 20:00;
- every 60 min at night;
- exponential backoff on errors;
- `robots.txt` is honored.

Each new or changed item is stored as an immutable raw document before anything else happens.

## Consequences
- **Good:** cheap polling, no false positives from page chrome, and updates and cancellations are detected too, not only new posts. Stored raw documents allow replay for the evaluation.
- **Cost:** a fingerprint selector must be maintained per source. A selector that silently breaks is caught by `source.health`: for example, "0 items parsed" is reported as an error.
