# Spec Delta

## Purpose
Keeps exactly one outage record per real-world event while sources publish updates, cancellations and duplicate reports.

## ADDED Requirements

### Requirement: Revisions per source item
Notices with the same source id and external id SHALL be revisions of one outage. A new revision SHALL be created only when a material field changes: times, affected locations, service type or status. A notice with change kind `removed`, or one whose text states a cancellation, SHALL create a revision with state `cancelled`.

#### Scenario: Time update
- **WHEN** a source updates an announcement so that the end time moves from 14:00 to 16:00
- **THEN** the outage gets a new revision with the new end time, and the previous revision is kept

#### Scenario: Unchanged re-extraction
- **WHEN** a notice arrives whose material fields equal the latest revision
- **THEN** no new revision is created and no notification is triggered

### Requirement: Cross-source deduplication
Notices from different sources SHALL be linked to the same outage when the provider and service type match, their time windows overlap, and their resolved street sets have a Jaccard similarity of at least 0.6. The outage SHALL then list every reporting source.

#### Scenario: Same outage reported twice
- **WHEN** a utility's site and a city portal both announce the same water outage on the same streets and window
- **THEN** a single outage exists that references both sources, and subscribers are notified once

### Requirement: Idempotent consumption
Processing the same notice message more than once SHALL have the same effect as processing it once.

#### Scenario: Redelivered message
- **WHEN** the broker redelivers a notice message that was already processed
- **THEN** no new revision or notification is created
