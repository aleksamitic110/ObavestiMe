# Spec Delta

## Purpose
Measures, reproducibly, how well each extraction method and model performs, to answer the project's research questions.

## ADDED Requirements

### Requirement: Gold dataset
The project SHALL maintain a versioned, hand-annotated gold set of at least 100 real announcements from the supported sources. Each item records the expected notices: service type, resolved streets and number specs, start and end times, and whether the item is an outage at all.

#### Scenario: Annotate from stored documents
- **WHEN** a raw document is selected for the gold set
- **THEN** its annotation references the stored raw document, so that every method is evaluated on the identical input

### Requirement: Method comparison
The evaluation SHALL run each configured method on the gold set: rules only, rules plus language analysis, and each configured language model alone and as a fallback. For every method it SHALL report precision, recall and F1 per field, street-resolution accuracy, notice-level exact match, average latency and failure rate.

#### Scenario: Compare free models
- **WHEN** the evaluation runs with three configured language-model providers
- **THEN** the report lists the metrics for each provider side by side with the rule-based baselines

### Requirement: Reproducibility
Every evaluation report SHALL record the gold-set version, extractor version, model identifiers and prompt versions. It SHALL be possible to re-run an evaluation from cached results without external calls.

#### Scenario: Re-run report
- **WHEN** the evaluation is re-run with unchanged inputs
- **THEN** it produces identical metrics without consuming any API quota
