# Spec Delta

## Purpose
Turns heterogeneous raw documents into structured outage notices that match the shared contract, with honest confidence and verification status.

## ADDED Requirements

### Requirement: Structured notice output
For each raw document, the system SHALL produce zero or more notices that conform to the notice-extracted contract. Each notice includes the service type, provider, city, location mentions with number specs, start and end times, source attribution, per-field confidence, a status and the extractor metadata.

#### Scenario: Irrelevant post
- **WHEN** a document contains no outage information (for example, a general news item)
- **THEN** no notice is published and the extraction run is recorded as `no_notice`

### Requirement: One notice per outage
A document that announces several separate outages (for example, several table rows or several days) SHALL produce one notice per outage, each with its own stable external id.

#### Scenario: Multi-row power table
- **WHEN** a power-outage page lists four rows, each with its own area and time window
- **THEN** four notices are produced, each with its own external id, locations and times

### Requirement: Extraction cascade
The system SHALL apply the source-specific parser and the deterministic rules first, then language analysis. It SHALL call a language model only for documents whose required fields are missing or below the confidence threshold, unless evaluation mode is on. The methods actually used SHALL be recorded in the notice.

#### Scenario: Rules suffice
- **WHEN** rules extract service type, at least one location and a start time, each above the threshold
- **THEN** no language-model call is made and the methods list does not include `llm`

#### Scenario: Language-model fallback
- **WHEN** rules cannot extract any street from free text
- **THEN** a language model is asked for structured output, and the result is accepted only if it validates against the notice schema

### Requirement: Serbian text handling
The system SHALL handle Cyrillic and Latin script, diacritics and the forms "dj" and "đ", relative dates (for example "sutra", "u ponedeljak") resolved against the publication date, time ranges (for example "od 08 do 14 časova"), and house-number expressions (ranges, even or odd numbers, lists, "bb"). Street mentions SHALL be reduced to their base (nominative) form where possible.

#### Scenario: Inflected street
- **WHEN** the text says "u ulici Vožda Karađorđa od broja 10 do 30"
- **THEN** the notice contains a street mention "Vožda Karađorđa" with a range spec from 10 to 30

#### Scenario: Relative date
- **WHEN** a notice published on 2026-12-10 says "sutra od 9 do 13h"
- **THEN** start is 2026-12-11T09:00 and end is 2026-12-11T13:00, local time

### Requirement: Verification status and privacy
Each notice SHALL be `confirmed` when every required field has confidence above the threshold and the cross-checks pass (end after start, start within a plausible window around publication). It SHALL be `partial` when some required field is missing, and `unverified` when a check fails or only unvalidated model output is available. No user data SHALL ever be sent to a language model.

#### Scenario: Contradictory times
- **WHEN** the extracted end time is before the start time
- **THEN** the notice status is `unverified`

### Requirement: Cached, replayable extraction
Language-model results SHALL be cached by content hash, model and prompt version. Re-running extraction on stored raw documents SHALL be possible without fetching from the sources again.

#### Scenario: Replay without quota use
- **WHEN** extraction is replayed on a document already processed with the same model and prompt version
- **THEN** the cached result is used and no external call is made
