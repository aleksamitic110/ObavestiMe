# Spec Delta

## Purpose
Detects new, changed and removed announcements within 15–30 minutes of publication, while keeping the load on source websites minimal.

## ADDED Requirements

### Requirement: Ordered detection strategies
For each source, the system SHALL apply the source's configured strategies from cheapest to most expensive: feed or API, conditional request, region fingerprint, then item-set diff. Each run SHALL stop as soon as a strategy shows that nothing has changed.

#### Scenario: Not modified
- **WHEN** the source answers a conditional request with "not modified"
- **THEN** the run ends without parsing any content and reports the outcome `not_modified`

#### Scenario: Cosmetic page change
- **WHEN** the page changes only outside the configured content region (for example, a banner or a timestamp)
- **THEN** the region fingerprint is unchanged and the run reports `unchanged` without fetching any items

### Requirement: Item-level change classification
When the content region has changed, the system SHALL extract the current item set, keyed by stable item keys. It SHALL classify each item as new, changed (different content hash) or removed (present before, now absent) and SHALL fetch details only for new and changed items.

#### Scenario: New announcement
- **WHEN** an item key appears that was not in the previous item set
- **THEN** its details are fetched, stored as a raw document and published with change kind `new`

#### Scenario: Cancelled row
- **WHEN** a previously seen table row disappears from a source whose definition marks removal as meaningful
- **THEN** a document-fetched message with change kind `removed` is published for that item

### Requirement: Adaptive polite scheduling
The system SHALL poll each source at its base interval (default 15 minutes) with random jitter of up to ±20 % between 07:00 and 20:00 local time, and at most hourly outside that window. After consecutive errors the interval SHALL grow exponentially up to a configured maximum, and it SHALL return to normal after a success.

#### Scenario: Freshness target
- **WHEN** a source publishes a new announcement at 10:00 and the source is reachable
- **THEN** the announcement is detected no later than 10:30

#### Scenario: Backoff on failure
- **WHEN** a source fails three runs in a row
- **THEN** the next run is scheduled at a longer interval than the base interval and a health message reports the error

### Requirement: Source health reporting
After every run, the system SHALL publish a source-health message with the outcome, the strategy used, item counts, the duration, any error, and the next scheduled run. A run that parses zero items from a content region that has changed SHALL be reported as an error.

#### Scenario: Broken selector
- **WHEN** a site redesign makes the configured selectors match nothing
- **THEN** the run reports outcome `error` with a message indicating that zero items were parsed
