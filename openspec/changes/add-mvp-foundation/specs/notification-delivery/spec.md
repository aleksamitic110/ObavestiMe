# Spec Delta

## Purpose
Decides which users are affected by an outage revision and delivers clear alerts exactly once per revision and channel.

## ADDED Requirements

### Requirement: Affected-user matching
A user SHALL be affected by an outage revision when one of their subscriptions has a matching service type and its street (or settlement) is among the revision's resolved locations. If the subscription has a house number, the number SHALL satisfy the location's number specification (all, range, even, odd or list).

#### Scenario: Outside number range
- **WHEN** an outage affects numbers 1–25 of a street and the subscription is for number 40
- **THEN** that user is not notified

#### Scenario: Other service not followed
- **WHEN** a power outage affects a street where the user follows only water
- **THEN** that user is not notified

### Requirement: Exactly-once per revision and channel
The system SHALL record each intended delivery before sending it, and SHALL deliver at most one message per user, outage revision and channel. Failed deliveries SHALL be retried with backoff up to a maximum number of attempts and then marked failed.

#### Scenario: Channel temporarily down
- **WHEN** the email server is unavailable for 5 minutes
- **THEN** pending emails are sent after it recovers and none are duplicated

### Requirement: Message content
Each alert SHALL be in Serbian and state: the kind of alert (new, updated or cancelled), service type, provider, the affected street and numbers, start and end time, the reason if known, the verification status, the original source link, and the time the source was fetched. Alerts for `unverified` outages SHALL be clearly labeled as unverified.

#### Scenario: Update alert
- **WHEN** an outage the user was already notified about gets a revision with a new end time
- **THEN** the user receives an "updated" alert that shows the new time

### Requirement: Supported channels
The system SHALL support email and Telegram. Each user SHALL receive alerts on every channel they have linked and enabled.

#### Scenario: Two channels
- **WHEN** an affected user has both email and Telegram enabled
- **THEN** one alert is delivered on each channel
