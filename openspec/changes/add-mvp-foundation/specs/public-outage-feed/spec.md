# Spec Delta

## Purpose
Opens the integrated, normalized outage data to citizens and third-party systems through standard, documented formats.

## ADDED Requirements

### Requirement: Public JSON API
The system SHALL expose an unauthenticated, read-only JSON API of current and recent outages, documented by a machine-readable OpenAPI description. It SHALL support filtering by city, service type, street, and time window. Each outage SHALL include its latest revision, resolved locations, status, and every source link with its fetch time.

#### Scenario: Filter by street and service
- **WHEN** a client requests water outages for a given street in the next 7 days
- **THEN** only matching outages are returned, and each one includes its source attribution

### Requirement: Syndication feeds
The system SHALL publish an Atom feed of outages that can be filtered by city and service type. An entry's update time SHALL change whenever the outage gets a new revision.

#### Scenario: Feed reader update
- **WHEN** an outage in the feed is cancelled
- **THEN** its feed entry is updated with the cancelled state and a new updated timestamp

### Requirement: Standard alert format
When the CAP feed is enabled, the system SHALL publish outages as Common Alerting Protocol 1.2 alerts, mapping new, updated and cancelled to the CAP message types Alert, Update and Cancel.

#### Scenario: CAP cancel
- **WHEN** an outage is cancelled
- **THEN** the CAP feed contains a Cancel message that references the original alert

### Requirement: No personal data exposure
Public endpoints SHALL NOT expose any user, subscription or channel information. They SHALL be rate limited per client.

#### Scenario: Excessive polling
- **WHEN** a client exceeds the rate limit
- **THEN** it receives HTTP 429 until its window resets
