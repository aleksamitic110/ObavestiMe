# 0005 — Street-level text matching via a gazetteer (geo later)

**Status:** Accepted (2026-12-10)

## Context
Announcements name streets, house-number ranges and settlements, not coordinates. Precise geocoding (PostGIS, street geometries, spatial joins) is a stronger research topic but too much work for the MVP.

## Decision
- **Matching unit:** users subscribe to a street from a gazetteer (optionally with a house number). Outages are resolved to street ids plus a number spec: `all`, `range`, `even`, `odd` or `list`.
- **Gazetteer:** built for each city from OSM (Overpass), with Cyrillic and Latin names and aliases.
- **Normalization:** one shared normalizer. In SQL it is `core.normalize_sr`; in Python it uses the same rules. Parity is checked against `contracts/sr-normalization.vectors.json`.
- **Fuzzy fallback:** `pg_trgm`. Mentions that can't be resolved go to admin review.
- **Future geo work:** the database image includes PostGIS, and nullable geometry columns are reserved.

## Consequences
- **Good:** simple, explainable matching that is easy to evaluate (street-resolution accuracy).
- **Limitation:** announcements that describe areas ("naselje X") need settlement-level subscriptions or a settlement → streets expansion.
