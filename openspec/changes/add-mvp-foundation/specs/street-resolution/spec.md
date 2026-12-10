# Spec Delta

## Purpose
Links free-text location mentions to canonical streets and settlements so that outages can be matched precisely to subscriptions.

## ADDED Requirements

### Requirement: City gazetteer
The system SHALL maintain, for each supported city, a catalog of settlements and streets. Each street has its canonical name in Cyrillic and Latin script and any number of aliases (former names, abbreviations). A city's catalog SHALL be importable from open map data without code changes.

#### Scenario: Import a city
- **WHEN** the gazetteer import runs for Niš
- **THEN** the named streets of Niš are available for subscriptions and resolution, each with a Latin and Cyrillic name

### Requirement: Shared normalization
Mentions and gazetteer names SHALL be compared through one normalization: Cyrillic is transliterated to Latin, diacritics are removed, text is lowercased, and punctuation is collapsed. The normalization SHALL produce the expected output for every vector in the shared normalization test file, in every component that implements it.

#### Scenario: Script-independent match
- **WHEN** a notice mentions "Вожда Карађорђа" and the gazetteer holds "Vožda Karađorđa"
- **THEN** the mention resolves to that street

### Requirement: Fuzzy resolution with review
If no exact normalized match exists, the system SHALL fall back to similarity matching within the notice's city. It SHALL accept the best candidate only when its similarity is above a threshold and clearly better than the runner-up. Otherwise the mention SHALL be left unresolved and an item SHALL be added to the admin review queue. An admin's decision SHALL be saved as an alias, so that the same mention resolves automatically later.

#### Scenario: Typo
- **WHEN** a notice mentions "Vozda Karadjordjeva"
- **THEN** it resolves to "Vožda Karađorđa" if that is the clear best similarity match

#### Scenario: Ambiguous mention
- **WHEN** a mention matches two streets with nearly equal similarity
- **THEN** neither is chosen, a review item is created, and the outage is stored with the mention unresolved

### Requirement: Settlement-level mentions
A mention that names a settlement or area instead of a street SHALL resolve to that settlement and affect every subscription in it.

#### Scenario: Whole settlement
- **WHEN** a notice says the outage affects "Niška Banja"
- **THEN** every subscription to a street in Niška Banja is considered affected
