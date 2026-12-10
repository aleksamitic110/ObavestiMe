# Spec Delta

## Purpose
Defines how outage announcement sources are declared and connected, and how every fetched document is kept as immutable, attributable raw input for extraction.

## ADDED Requirements

### Requirement: Declarative source definitions
The system SHALL load each source from a declarative definition. A definition contains: a unique source id, city, provider, service type, connector type, entry URL(s), the selectors or parameters the connector needs, an ordered list of detection strategies, and a base polling interval. Adding a source that uses an existing connector type SHALL NOT require code changes outside the definition.

#### Scenario: Add a source by configuration
- **WHEN** a new definition using an existing connector type is added and the watcher restarts
- **THEN** the new source is polled on its interval and its documents are stored, with no change to the core service

#### Scenario: Invalid definition
- **WHEN** a definition is missing a required field or names an unknown connector type
- **THEN** that source is not scheduled, an error naming the source and the field is logged, and the other sources keep running

### Requirement: Immutable raw documents with provenance
The system SHALL store every new or changed item as a raw document. A raw document records the source id, a stable item key (external id), the URL, the fetch timestamp, HTTP metadata, content type, the content itself and a SHA-256 content hash. Stored raw documents SHALL NOT be modified.

#### Scenario: Changed item creates a new version
- **WHEN** an item that is already stored is fetched again with a different content hash
- **THEN** a new raw document is stored for the same external id and the earlier version is kept unchanged

#### Scenario: Identical content is not duplicated
- **WHEN** an item is fetched with the same content hash as its latest stored version
- **THEN** no new raw document is stored and no message is published

### Requirement: Document fetched event
The system SHALL publish a document-fetched message that conforms to the shared contract for every stored raw document and every detected removal.

#### Scenario: Event after storage
- **WHEN** a raw document is stored
- **THEN** a document-fetched message containing its id, source id, external id, change kind, URL and content hash is published, and only after the document is durably stored

### Requirement: Polite access
The system SHALL identify itself with a descriptive User-Agent, honor each source's robots.txt rules, and never send more than one request at a time to a single source host.

#### Scenario: Disallowed path
- **WHEN** a source's robots.txt disallows a configured URL
- **THEN** the URL is not fetched and the source reports an error in its health status
