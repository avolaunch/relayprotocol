# REM-10 Part 2 — Event and Synchronisation Requirement Extraction Matrix (Sections 6–10)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 6–10 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-015`.

---

## Extraction scope

This part covers Sections 6–10: Event Source, Event Subject, Event Type, Event Type semantics and Event identity.

Requirement identifiers continue at `REM-10-016`.

---

## REM-10-016 — Event Source definition

**Source**  
Section 6 defines the Event Source as identifying the system or authority that emitted the Event.

**Requirement**  
An Event Source MUST identify the system or authority that emitted the Relay Event.

**Classification**  
Event Source; emitter; core definition.

---

## REM-10-017 — Event Source examples are non-normative

**Source**  
Section 6 lists a Relay Repository, Relay Identity Service, authorisation Service, Relationship Index, moderation Service, Provider, Application, witness and Resolver as possible Event Sources, and gives `repo:relay:alice` as an example.

**Requirement**  
**Non-normative Examples:** an Event Source may be a Relay Repository, Relay Identity Service, authorisation Service, Relationship Index, moderation Service, Provider, Application, witness or Resolver and may use a value such as `repo:relay:alice`.

**Classification**  
Non-normative; illustrative Event Sources; source identifier.

---

## REM-10-018 — Source and affected entity distinction

**Source**  
Section 6: “The source must be distinguishable from the identity or record affected by the event.”

**Requirement**  
An Event Source MUST be distinguishable from the Relay Identity or Relay Record affected by the Event.

**Classification**  
Event Source; Event Subject boundary; distinguishability.

---

## REM-10-019 — Event Subject definition

**Source**  
Section 7 defines the Event Subject as identifying the entity or object to which the Event relates.

**Requirement**  
An Event Subject MUST identify the entity or object to which the Relay Event relates.

**Classification**  
Event Subject; affected entity; core definition.

---

## REM-10-020 — Event Subject examples are non-normative

**Source**  
Section 7 lists Relay Identity, Relay Repository, Relay Record, Permission Grant, Relationship, Application, Provider, migration, Schema and checkpoint as possible subjects and gives illustrative identifiers.

**Requirement**  
**Non-normative Examples:** an Event Subject may identify a Relay Identity, Relay Repository, Relay Record, Permission Grant, Relationship, Application, Provider, migration, Schema or checkpoint using an appropriate identifier.

**Classification**  
Non-normative; illustrative Event Subjects; subject identifier.

---

## REM-10-021 — Stable machine-readable Event Type

**Source**  
Section 8: “Every event must declare a stable machine-readable type.”

**Requirement**  
Every Relay Event MUST declare a stable, machine-readable Event Type.

**Classification**  
Event Type; stability; machine readability.

---

## REM-10-022 — Core Event Type names are non-normative

**Source**  
Section 8 lists possible core Event Type strings for Identity, Repository, Record, Relationship, Permission, Application, Provider and moderation changes.

**Requirement**  
**Non-normative Examples:** core Event Types may use namespaced strings describing Identity, Repository, Record, Relationship, Permission, Application, Provider or moderation changes.

**Classification**  
Non-normative; illustrative Event Type vocabulary; namespaced string.

---

## REM-10-023 — Third-party Event Types

**Source**  
Section 8: “Third parties may define additional namespaced event types.”

**Requirement**  
Third parties MAY define additional namespaced Event Types.

**Classification**  
Event extensibility; third party; namespaced Event Type.

---

## REM-10-024 — Event Type semantic definition

**Source**  
Section 9 states that each Event Type should define eight named semantic properties.

**Requirement**  
Each Event Type SHOULD define:

1. its triggering condition;
2. its required fields;
3. its visibility;
4. whether delivery is security-critical;
5. whether Events may be coalesced;
6. whether replay is required;
7. which canonical object confirms the Event; and
8. whether acknowledgement is required.

**Classification**  
Event Type semantics; required metadata; recommendation.

---

## REM-10-025 — Event Type behaviour examples are non-normative

**Source**  
Section 9 illustrates a permission-revocation Event as security-critical and access-stopping, while a Record-update Event may instruct a feed client to refresh the Record.

**Requirement**  
**Non-normative Examples:** a permission-revocation Event may be security-critical and prompt future access to stop, whereas a Record-update Event may prompt a feed client to refresh the Record.

**Classification**  
Non-normative; illustrative Event behaviour; security and refresh.

---

## REM-10-026 — Unique Event Identifier

**Source**  
Section 10: “Each event must have a unique Event Identifier.”

**Requirement**  
Each Relay Event MUST have a unique Event Identifier.

**Classification**  
Event identity; uniqueness; Event Identifier.

---

## REM-10-027 — Source uniqueness and retry stability

**Source**  
Section 10 states that an Event Identifier should be unique within the Event Source and stable across delivery retries.

**Requirement**  
An Event Identifier SHOULD be unique within its Event Source and SHOULD remain stable across delivery retries.

**Classification**  
Event Identifier; source uniqueness; retry stability.

---

## REM-10-028 — Repeated delivery retains Event Identifier

**Source**  
Section 10: “If the same event is delivered five times, it must retain the same Event Identifier.”

**Requirement**  
Repeated delivery of the same Relay Event MUST retain the same Event Identifier.

**Classification**  
Duplicate delivery; Event Identifier continuity; deduplication.

---

## REM-10-029 — Retry is not a new canonical Event

**Source**  
Section 10: “A retry must not appear as a new canonical event.”

**Requirement**  
A delivery retry MUST NOT appear as a new canonical Relay Event.

**Classification**  
Delivery retry; canonical Event identity; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 6–10; Section 11 and later Event field requirements are excluded.
- Source, Subject, Event Type strings and behaviour illustrations remain non-normative examples.
- No Event Type registry or identifier syntax is selected.

## Numbering verification

- Previous endpoint: `REM-10-015`.
- Current range: `REM-10-016` through `REM-10-029`.
- Fourteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All eight Event Type semantic properties remain represented.
- Event Source, Event Subject, Event Type and Event Identifier remain independently traceable.

## Normative-language verification

- Event Source and Subject retain definitional force.
- Event Type stability and machine readability remain mandatory.
- Third-party namespaced Event Types remain permitted.
- Identifier source uniqueness and retry stability retain recommendation strength.
- Repeated delivery retains identity and retries cannot appear canonical.

## Non-normative verification

- No literal source value, subject value or core Event Type string is standardised.
- Illustrative permission-revocation and Record-refresh behaviour remains non-normative.

## Editorial verification

- Event Source remains distinct from the affected Identity or Record.
- Retry handling supports duplicate detection without creating canonical changes.
- Event Type extensibility remains namespaced.
