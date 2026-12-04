# REM-10 Part 25 — Event and Synchronisation Requirement Extraction Matrix (Sections 121–122)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 121–122 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-366`.

---

## Extraction scope

This part covers all eleven conformance requirements, all twenty-six required Relay v0.1 Event operations and the first-reference optional-feature boundary.

Requirement identifiers continue at `REM-10-367`.

---

## REM-10-367 — Stable Event Identifiers

**Source**  
Section 121 lists this behaviour among the requirements a compliant Relay Event implementation must satisfy.

**Requirement**  
A compliant Relay Event implementation MUST assign stable Event Identifiers.

**Classification**  
Conformance requirement; stable identity; mandatory implementation behaviour.

---

## REM-10-368 — Source attribution preservation

**Source**  
Section 121 lists this behaviour among the requirements a compliant Relay Event implementation must satisfy.

**Requirement**  
A compliant Relay Event implementation MUST preserve Event Source attribution.

**Classification**  
Conformance requirement; source provenance; mandatory implementation behaviour.

---

## REM-10-369 — Ordered stream cursors

**Source**  
Section 121 lists this behaviour among the requirements a compliant Relay Event implementation must satisfy.

**Requirement**  
A compliant Relay Event implementation MUST support ordered Event Cursors within an Event Stream.

**Classification**  
Conformance requirement; stream ordering; mandatory implementation behaviour.

---

## REM-10-370 — Stream resumption

**Source**  
Section 121 lists this behaviour among the requirements a compliant Relay Event implementation must satisfy.

**Requirement**  
A compliant Relay Event implementation MUST permit Event Stream resumption.

**Classification**  
Conformance requirement; resumption; mandatory implementation behaviour.

---

## REM-10-371 — Authenticated delivery

**Source**  
Section 121 lists this behaviour among the requirements a compliant Relay Event implementation must satisfy.

**Requirement**  
A compliant Relay Event implementation MUST sign or authenticate Event delivery.

**Classification**  
Conformance requirement; delivery authenticity; mandatory implementation behaviour.

---

## REM-10-372 — Duplicate-safe processing

**Source**  
Section 121 lists this behaviour among the requirements a compliant Relay Event implementation must satisfy.

**Requirement**  
A compliant Relay Event implementation MUST support duplicate-safe Event processing.

**Classification**  
Conformance requirement; idempotency; mandatory implementation behaviour.

---

## REM-10-373 — Replay or canonical resynchronisation

**Source**  
Section 121 lists this behaviour among the requirements a compliant Relay Event implementation must satisfy.

**Requirement**  
A compliant Relay Event implementation MUST expose Event Replay or canonical resynchronisation.

**Classification**  
Conformance requirement; recovery; mandatory implementation behaviour.

---

## REM-10-374 — Revocation stops protected delivery

**Source**  
Section 121 lists this behaviour among the requirements a compliant Relay Event implementation must satisfy.

**Requirement**  
A compliant Relay Event implementation MUST stop protected Event delivery after revocation.

**Classification**  
Conformance requirement; revocation; mandatory implementation behaviour.

---

## REM-10-375 — Canonical and derived Event distinction

**Source**  
Section 121 lists this behaviour among the requirements a compliant Relay Event implementation must satisfy.

**Requirement**  
A compliant Relay Event implementation MUST distinguish canonical Events from derived Events.

**Classification**  
Conformance requirement; canonical boundary; mandatory implementation behaviour.

---

## REM-10-376 — Gap-condition exposure

**Source**  
Section 121 lists this behaviour among the requirements a compliant Relay Event implementation must satisfy.

**Requirement**  
A compliant Relay Event implementation MUST expose Gap conditions.

**Classification**  
Conformance requirement; Gap Detection; mandatory implementation behaviour.

---

## REM-10-377 — Event-to-Commit references

**Source**  
Section 121 lists this behaviour among the requirements a compliant Relay Event implementation must satisfy.

**Requirement**  
A compliant Relay Event implementation MUST preserve Event-to-Commit references where applicable.

**Classification**  
Conformance requirement; qualified traceability; mandatory implementation behaviour.

---

## REM-10-378 — Required operation: Publish Repository Event

**Source**  
Section 122 lists `Publish Repository Event` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to publishing a Repository Event.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-379 — Required operation: Publish Identity Event

**Source**  
Section 122 lists `Publish Identity Event` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to publishing a Relay Identity Event.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-380 — Required operation: Publish Permission Grant Event

**Source**  
Section 122 lists `Publish Permission Grant Event` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to publishing a Permission Grant Event.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-381 — Required operation: Create Event Subscription

**Source**  
Section 122 lists `Create Event Subscription` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to creating an Event Subscription.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-382 — Required operation: Authorise Subscription

**Source**  
Section 122 lists `Authorise Subscription` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to authorising an Event Subscription.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-383 — Required operation: Filter Subscription

**Source**  
Section 122 lists `Filter Subscription` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to filtering an Event Subscription.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-384 — Required operation: Read Event Stream

**Source**  
Section 122 lists `Read Event Stream` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to reading an Event Stream.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-385 — Required operation: Read Events after Cursor

**Source**  
Section 122 lists `Read Events after Cursor` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to reading Events after an Event Cursor.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-386 — Required operation: Deliver Signed Webhook

**Source**  
Section 122 lists `Deliver Signed Webhook` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to delivering a signed webhook.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-387 — Required operation: Acknowledge Delivery

**Source**  
Section 122 lists `Acknowledge Delivery` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to acknowledging Event delivery.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-388 — Required operation: Retry Failed Delivery

**Source**  
Section 122 lists `Retry Failed Delivery` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to retrying failed Event delivery.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-389 — Required operation: Detect Duplicate Event

**Source**  
Section 122 lists `Detect Duplicate Event` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to detecting a duplicate Event.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-390 — Required operation: Pause Subscription

**Source**  
Section 122 lists `Pause Subscription` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to pausing an Event Subscription.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-391 — Required operation: Resume Subscription

**Source**  
Section 122 lists `Resume Subscription` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to resuming an Event Subscription.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-392 — Required operation: Revoke Subscription

**Source**  
Section 122 lists `Revoke Subscription` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to revoking an Event Subscription.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-393 — Required operation: Report Delivery Failure

**Source**  
Section 122 lists `Report Delivery Failure` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to reporting Event-delivery failure.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-394 — Required operation: Request Event Replay

**Source**  
Section 122 lists `Request Event Replay` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to requesting Event Replay.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-395 — Required operation: Report Cursor Gap

**Source**  
Section 122 lists `Report Cursor Gap` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to reporting an Event Cursor Gap.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-396 — Required operation: Initiate Canonical Resynchronisation

**Source**  
Section 122 lists `Initiate Canonical Resynchronisation` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to initiating canonical resynchronisation.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-397 — Required operation: Retrieve Commits after Known Head

**Source**  
Section 122 lists `Retrieve Commits after Known Head` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to retrieving Commits after a known Repository Head.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-398 — Required operation: Create Repository Snapshot

**Source**  
Section 122 lists `Create Repository Snapshot` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to creating a Repository Snapshot.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-399 — Required operation: Apply Incremental Change Set

**Source**  
Section 122 lists `Apply Incremental Change Set` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to applying an incremental Change Set.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-400 — Required operation: Verify Synchronised Repository Head

**Source**  
Section 122 lists `Verify Synchronised Repository Head` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to verifying a synchronised Repository Head.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-401 — Required operation: Detect Synchronisation Conflict

**Source**  
Section 122 lists `Detect Synchronisation Conflict` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to detecting a Synchronisation conflict.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-402 — Required operation: Detect Repository Fork

**Source**  
Section 122 lists `Detect Repository Fork` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to detecting a Repository fork.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-403 — Required operation: Produce Synchronisation Receipt

**Source**  
Section 122 lists `Produce Synchronisation Receipt` among the operations a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to producing a Synchronisation receipt.

**Classification**  
v0.1 required operation; compliant implementation; independently testable operation.

---

## REM-10-404 — Optional first-reference Firehose and Event encryption

**Source**  
Section 122 states that public Firehose aggregation and encrypted Event payloads may remain optional in the first reference implementation.

**Requirement**  
Public Firehose aggregation and encrypted Event payloads MAY remain optional in the first reference implementation.

**Classification**  
First reference implementation; optional features; Firehose and Event encryption.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 121–122; Section 123 and later Event invariants are excluded.
- All conformance controls and required operations are independently traceable.
- No endpoint, transport binding, operation schema, Firehose architecture or encryption scheme is selected.

## Numbering verification

- Previous endpoint: `REM-10-366`.
- Current range: `REM-10-367` through `REM-10-404`.
- Thirty-eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All eleven conformance requirements remain independently represented.
- All twenty-six required v0.1 operations remain independently represented.
- The first-reference optional-feature boundary remains separate from mandatory operation coverage.

## Normative-language verification

- Every Section 121 conformance control retains mandatory force.
- Every Section 122 required operation retains mandatory support force.
- “Where applicable” remains explicit for Event-to-Commit references.
- Firehose aggregation and encrypted payloads remain optional only for the first reference implementation.

## Editorial verification

- No independent conformance control or required operation is consolidated away.
- Optional first-reference features do not weaken required Event or Synchronisation operations.
- Behavioural requirements do not select endpoint paths or wire formats.
