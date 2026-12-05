# EA-05-10 — Event and Synchronisation Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Event and Synchronisation

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

---

## Abstract

This document is the canonical Event and Synchronisation Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-10 Parts 1–28 and preserves bidirectional traceability to REM-10 and the authoritative Event and Synchronisation Model.

All twelve Section 125 open questions remain explicitly unresolved. The exact Event serialisation boundary remains deferred and provisional. All twenty-one provisional entries retain visible provisional status: three source-modal decisions remain provisionally numbered and eighteen non-modal provisional entries remain outside ordinary requirement numbering. Non-normative examples, options, contexts, rationales and fixtures remain outside the normative requirement set.

## Catalogue Statistics

| Measure | Value |
|---|---:|
| Source sections | 127 |
| REM entries accounted for | 472 |
| Catalogue parts | 28 |
| Normative or source-modal provisional requirements | 360 |
| Requirement range | REL-EVT-001 through REL-EVT-360 |
| Non-normative entries excluded | 82 |
| Open design questions carried forward | 12 |
| Provisional entries carried forward | 21 |
| Non-modal provisional entries outside ordinary numbering | 18 |

## Table of Contents

1. Event Foundations, Canonical Boundaries and Core Components
2. Event Source, Subject, Type and Identity
3. Event Cursors, Ordering, Streams and Payloads
4. Canonical Confirmation, Commit References and Transactional Publication
5. Subscription Authority, Filtering, Duration and State
6. Delivery Methods, Webhooks, Pull, Persistent Streams and Signatures
7. Source Verification, Replay Protection, At-Least-Once Delivery and Acknowledgement
8. Retry, Dead-Letter Handling, Batching, Coalescing and Security-Critical Events
9. Event Privacy, Encryption, Public Streams and Deletion Propagation
10. Deletion, Revocation and Migration Stream Boundaries
11. Cursor Portability, Synchronisation Modes and Canonical Anchors
12. Commit Synchronisation, Change Sets and Snapshots
13. Snapshot Verification, Filtering and Local Views
14. Backfill, Retention, Replay and Synchronisation Conflict
15. Offline Operations, Multi-Device State and Mirrors
16. Backup, Index, Feed, Notification and Aggregation
17. Aggregate Ordering, Firehoses and Event Provenance
18. Event Schemas, Unknown Types and Permission Minimisation
19. Subscription Inspection, Revocation and Provider Status
20. Event-Driven Writes, Automation Provenance and Audit
21. Receipts, Failures, Forks and Recovery
22. Blob Synchronisation, Rate Limits and Backpressure
23. Retention Recovery, Multi-Source Coordination and Consistency
24. Notifications, Privacy, Event Correction and Cancellation
25. Conformance Controls and Required Operations
26. Event and Synchronisation Invariants
27. Compliance Scenario
28. Open Questions, Provisional Decisions and Core Principle

---

<!-- Part 1 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 1 — Event Foundations, Canonical Boundaries and Core Components

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Relay Event foundations, authorised change awareness, canonical-state boundaries, the model's required components and permitted Event purposes.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 1–5 and `REM-10-001–015`. Section 6 and later Event Source requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-001

### Title

Relay Event Definition

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Event **MUST** be treated as a structured notification that a meaningful change has occurred within a Relay Identity, Repository, Permission system, Relationship graph or associated Service.

### Rationale

A common definition distinguishes Event signalling from the changed object itself.

### Source

- REM-10-001
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-002

### Title

Authorised Change-Awareness Model

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Event and Synchronisation Model **MUST** define how authorised systems learn about relevant changes without repeatedly downloading and comparing entire Repositories.

### Rationale

Authorised incremental awareness is the model's operational scope.

### Source

- REM-10-002
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-003

### Title

Event Is Not Automatically Canonical

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Event **MUST NOT** be treated as automatically being the canonical source of the change it describes.

### Rationale

Notification cannot displace the authority that accepted the change.

### Source

- REM-10-004
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-004

### Title

Underlying Signed State Remains Canonical

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The underlying signed Identity, Repository or authority Record **MUST** remain the canonical source for the change described by a Relay Event.

### Rationale

Canonical proof remains anchored in signed authoritative state.

### Source

- REM-10-005
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-005

### Title

Canonical Inspection or Synchronisation Signal

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A receiving system **SHOULD** use a Relay Event as a signal to inspect or synchronise the applicable canonical state.

### Rationale

Event consumption directs the receiver back to authoritative state.

### Source

- REM-10-006
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-006

### Title

Authorised Event-Service Capabilities

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Event and Synchronisation Model **SHOULD** enable authorised Services to react promptly, maintain local Indexes, refresh cached Records, stop access after revocation, follow migrations, deliver notifications, synchronise offline devices, detect missing updates and resume after interruption.

### Rationale

All nine source capabilities define the intended operational benefit of Event awareness.

### Source

- REM-10-008
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-007

### Title

Awareness without Competing Truth

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

Relay Events **MUST** accelerate awareness of canonical changes and **MUST NOT** become a second competing source of truth.

### Rationale

Prompt awareness and singular canonical authority are complementary model requirements.

### Source

- REM-10-009
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-008

### Title

Event-Model Core Components

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Event and Synchronisation Model **MUST** contain Event, Event Type, Event Source, Event Subject, Event Cursor, Event Stream, Subscription, Delivery Endpoint, Delivery Attempt, Acknowledgement, Replay, Synchronisation Session, Change Set, Snapshot, Gap Detection, Backfill, Delivery Signature and Filtering Rule.

### Rationale

All eighteen components define the model's required conceptual surface.

### Source

- REM-10-010
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-009

### Title

Structured Change-or-Condition Notification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Event **MUST** be a structured notification that describes a change or condition.

### Rationale

The definition supports machine-readable signalling without asserting canonical truth.

### Source

- REM-10-011
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-010

### Title

Permitted Event Purposes

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Event **MAY** serve one or more notification, Synchronisation, security-signalling, operational-signalling, Index-maintenance or user-experience purposes.

### Rationale

Multi-purpose Events remain permitted without requiring each Event to serve every role.

### Source

- REM-10-014
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-011

### Title

No Universal End-User Display Assumption

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** assume that every Relay Event is intended for end-user display.

### Rationale

Protocol Events and Application presentation remain separate.

### Source

- REM-10-015
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08

---

# 4. Non-Normative and Provisional Material Accounting

- `REM-10-003`: change categories remain non-normative examples.
- `REM-10-007`: ecosystem participants remain non-normative context.
- `REM-10-012`: the JSON Event and its fields remain a non-normative serialisation example.
- `REM-10-013`: exact Event serialisation remains a **Provisional Design Boundary** and receives no ordinary requirement identifier.

No Event Type vocabulary, actor set, JSON field name, identifier syntax, cursor encoding or timestamp representation is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-001–015` appears in a Source field. All three non-normative entries and the provisional serialisation boundary remain individually accounted for outside ordinary catalogue numbering. All eighteen core components and all nine authorised-Service capabilities remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 1–5; `REM-10-001–015`.
- Numbering: `REL-EVT-001–011`.
- Event notification remains distinct from canonical state.
- The underlying signed authority Record remains canonical.
- Both awareness and non-competing-truth effects retain mandatory force.
- Event purposes retain permission strength.
- End-user display remains an Application decision rather than a universal Event assumption.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 1 establishes Event signalling and canonical proof as complementary rather than competing mechanisms, without settling the provisional wire representation.

This part is ready for founder review and later assembly into the eventual `EA-05-10 — Event and Synchronisation Requirements Catalogue v1.0`.

<!-- Part 2 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 2 — Event Source, Subject, Type and Identity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Event Source and Subject identity, stable extensible Event Types, Event Type semantics and retry-stable Event identity.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 6–10 and `REM-10-016–029`. Section 11 and later Event Cursor requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-012

### Title

Event Source Definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An Event Source **MUST** identify the system or authority that emitted the Relay Event.

### Rationale

This requirement preserves the reviewed source boundary for independently attributable, machine-readable and duplicate-safe Event delivery.

### Source

- REM-10-016
- `design-notes/10-event-and-synchronisation-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-013

### Title

Source and Affected Entity Distinction

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An Event Source **MUST** be distinguishable from the Relay Identity or Relay Record affected by the Event.

### Rationale

This requirement preserves the reviewed source boundary for independently attributable, machine-readable and duplicate-safe Event delivery.

### Source

- REM-10-018
- `design-notes/10-event-and-synchronisation-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-014

### Title

Event Subject Definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An Event Subject **MUST** identify the entity or object to which the Relay Event relates.

### Rationale

This requirement preserves the reviewed source boundary for independently attributable, machine-readable and duplicate-safe Event delivery.

### Source

- REM-10-019
- `design-notes/10-event-and-synchronisation-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-015

### Title

Stable Machine-Readable Event Type

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Every Relay Event **MUST** declare a stable, machine-readable Event Type.

### Rationale

This requirement preserves the reviewed source boundary for independently attributable, machine-readable and duplicate-safe Event delivery.

### Source

- REM-10-021
- `design-notes/10-event-and-synchronisation-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-016

### Title

Third-Party Namespaced Event Types

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Third parties **MAY** define additional namespaced Event Types.

### Rationale

This requirement preserves the reviewed source boundary for independently attributable, machine-readable and duplicate-safe Event delivery.

### Source

- REM-10-023
- `design-notes/10-event-and-synchronisation-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-017

### Title

Event Type Semantic Definition

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Each Event Type **SHOULD** define its triggering condition, required fields, visibility, security-critical status, coalescing policy, Replay requirement, canonical confirmation object and Acknowledgement requirement.

### Rationale

This requirement preserves the reviewed source boundary for independently attributable, machine-readable and duplicate-safe Event delivery.

### Source

- REM-10-024
- `design-notes/10-event-and-synchronisation-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-018

### Title

Unique Event Identifier

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Each Relay Event **MUST** have a unique Event Identifier.

### Rationale

This requirement preserves the reviewed source boundary for independently attributable, machine-readable and duplicate-safe Event delivery.

### Source

- REM-10-026
- `design-notes/10-event-and-synchronisation-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-019

### Title

Source Uniqueness and Retry Stability

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Event Identifier **SHOULD** be unique within its Event Source and **SHOULD** remain stable across delivery retries.

### Rationale

This requirement preserves the reviewed source boundary for independently attributable, machine-readable and duplicate-safe Event delivery.

### Source

- REM-10-027
- `design-notes/10-event-and-synchronisation-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-020

### Title

Repeated Delivery Identifier Continuity

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Repeated delivery of the same Relay Event **MUST** retain the same Event Identifier.

### Rationale

This requirement preserves the reviewed source boundary for independently attributable, machine-readable and duplicate-safe Event delivery.

### Source

- REM-10-028
- `design-notes/10-event-and-synchronisation-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-021

### Title

Retry Is Not a New Canonical Event

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A delivery retry **MUST NOT** appear as a new canonical Relay Event.

### Rationale

This requirement preserves the reviewed source boundary for independently attributable, machine-readable and duplicate-safe Event delivery.

### Source

- REM-10-029
- `design-notes/10-event-and-synchronisation-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-10-017`: possible Event Sources and source identifier remain examples.
- `REM-10-020`: possible Event Subjects and identifiers remain examples.
- `REM-10-022`: possible core Event Type strings remain examples.
- `REM-10-025`: Permission-revocation and Record-refresh behaviour remains illustrative.

No Event Source syntax, Event Subject syntax, core Event Type registry or behaviour-specific endpoint is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-016–029` appears in a Source field. All four non-normative entries remain accounted for. All eight Event Type semantic properties remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 6–10; `REM-10-016–029`.
- Numbering: `REL-EVT-012–021`, continuous after `REL-EVT-011`.
- Event Source remains distinguishable from the affected Identity or Record.
- Event Types remain stable, machine-readable and open to namespaced extension.
- Event Identifiers retain source uniqueness and retry stability qualifications.
- Repeated delivery cannot create a new canonical Event.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 2 establishes attributable Event identity without selecting literal identifier or Event Type vocabularies.

This part is ready for founder review and later canonical assembly.

<!-- Part 3 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 3 — Event Cursors, Ordering, Streams and Payloads

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines stream-scoped Event Cursors, deterministic source ordering, cross-Repository ordering limits, Event Stream separation and purpose-limited payloads.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 11–15 and `REM-10-030–048`. Section 16 and later canonical-confirmation requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-022

### Title

Event Cursor Position

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An Event Cursor **MUST** identify a position within an ordered Event Stream.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-030
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-023

### Title

Cursor-Based Continuation

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

An Event consumer **MAY** use an Event Cursor to request Events after the identified stream position.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-032
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-024

### Title

Cursor Ordering Scope

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

An Event Cursor **MUST NOT** be treated as global across unrelated Event Streams unless the protocol explicitly defines shared ordering.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-033
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-025

### Title

Deterministic Source Ordering

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Events emitted by one Repository or authority source **SHOULD** have deterministic order corresponding to canonical state changes.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-034
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-026

### Title

Repository Commit Ordering Anchor

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A Repository Event Stream **SHOULD** use the Repository Commit sequence as its ordering anchor.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-035
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-027

### Title

No Universal Cross-Repository Order

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

Consumers **MUST NOT** assume that Events from different Repositories have one universal order.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-037
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-028

### Title

No Timestamp-Only Global Sequence

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

Timestamp comparison alone **MUST NOT** be used to infer a globally authoritative Event sequence.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-038
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-029

### Title

Event Stream Definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An Event Stream **MUST** be an ordered sequence of Events published by one Event Source or Service.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-039
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-030

### Title

Multiple Visibility and Retention Streams

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

An Event Source **MAY** expose multiple Event Streams with different visibility and retention policies.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-041
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-031

### Title

No Single Public Stream

**Level:** Implementation

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** place all Events into one public Event Stream.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-042
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-032

### Title

Purpose-Limited Event Payload

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

An Event payload **SHOULD** contain only the information necessary for the Event's purpose.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-044
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-033

### Title

Record Body Omission

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

A public Record-update Event **MAY** omit the entire Record body.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-046
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-034

### Title

Canonical Record Retrieval

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An authorised Application **MUST** be able to retrieve the current canonical Record after receiving a Record-update Event.

### Rationale

The requirement preserves ordered, scoped and privacy-conscious Event awareness without treating Event payloads as canonical Record replacements.

### Source

- REM-10-047
- `design-notes/10-event-and-synchronisation-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-10-031`, `036`, `040`, `043`, `045` and `048` remain non-normative cursor options, ordering examples, stream examples, stream classes, payload examples and minimisation rationale.

No cursor encoding, cross-stream clock, stream taxonomy, payload schema or comparison algorithm is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-030–048` appears in a Source field. All six non-normative entries remain accounted for. Cursor scope, cross-Repository ordering and canonical Record retrieval remain separate.

---

# 6. Editorial QA

- Coverage: Sections 11–15; `REM-10-030–048`.
- Numbering: `REL-EVT-022–034`, continuous after `REL-EVT-021`.
- Cursor globality retains the explicit-shared-order qualification.
- Deterministic source and Commit ordering retain recommendation strength.
- Cross-Repository universal order and timestamp-only authority remain prohibited.
- Payload minimisation retains purpose limitation.
- Event payloads remain signals rather than canonical Record bodies.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 3 makes ordering useful within known domains without inventing global chronology.

This part is ready for founder review and later canonical assembly.

<!-- Part 4 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 4 — Canonical Confirmation, Commit References and Transactional Publication

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines canonical Event confirmation, causal Commit references, accepted-operation publication, Event timing and transactional consistency.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 16–20 and `REM-10-049–066`. Section 21 and later Subscription requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-035

### Title

Canonical Event Confirmation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An Event receiver **MUST** be able to confirm a Relay Event against applicable canonical state.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-049
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-036

### Title

Record-Update Confirmation Steps

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

For a Record-update Event, a receiver **MAY** verify the Event signature, resolve the current Repository, retrieve the referenced Commit or Record, and verify Record version and Repository Head.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-050
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-037

### Title

Event Signal Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Event **MUST** be treated as a signal about a change or condition.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-051
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-038

### Title

Repository Record Truth

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Repository **MUST** remain the source of truth for its Records.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-052
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-039

### Title

Causal Commit Reference

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A Repository Event **SHOULD** normally reference the Commit that caused it.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-053
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-040

### Title

Multiple Events per Batch Commit

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

Multiple Record Events **MAY** refer to one batch Commit.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-055
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-041

### Title

Commit Retrieval for Full Synchronisation

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

A consumer requiring full Synchronisation **MAY** retrieve the referenced Commit instead of processing each related Event independently.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-056
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-042

### Title

Permitted Event-Generation Triggers

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

Events **MAY** be generated after Commit acceptance, Identity Document publication, Permission Grant state change, Relationship state change, Provider operational change, migration state transition or security action.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-057
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-043

### Title

No Premature Success Publication

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Event **MUST NOT** be published as successful before the underlying canonical operation has been accepted.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-058
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-044

### Title

Prompt Post-Success Publication

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** publish an Event promptly after the applicable canonical operation succeeds.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-060
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-045

### Title

Delivery Time Is Not Occurrence Time

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Event receivers **MUST NOT** assume that Event delivery time equals Event occurrence time.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-062
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-046

### Title

Distinct Event Times

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

An Event **SHOULD** distinguish its occurrence time, publication time and receipt time.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-063
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-047

### Title

Transactional Publication Guarantees

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** use transactional Event publication ensuring that a canonical change is not committed without its Event becoming publishable and that an Event is not permanently published for a failed change.

### Rationale

This requirement preserves consistency between Event history, accepted canonical operations and independently verifiable Repository state.

### Source

- REM-10-064
- `design-notes/10-event-and-synchronisation-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-10-054`, `059`, `061`, `065` and `066` remain non-normative field examples, premature-creation illustration, delay context, transactional implementation options and consistency rationale.

No transaction technology, Event queue, outbox, Event table, field shape or retry architecture is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-049–066` appears in a Source field. All five non-normative entries remain accounted for. The two transactional guarantees remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-10-049–066`.
- Numbering: `REL-EVT-035–047`, continuous after `REL-EVT-034`.
- Event confirmation remains anchored in canonical state.
- Repository Record truth is not displaced by Event delivery.
- Causal Commit references retain the “normally” qualification.
- Successful publication remains gated on canonical acceptance.
- Publication promptness remains distinct from delivery delay.
- Occurrence, publication and receipt times remain distinct.
- Both transactional consistency guarantees remain represented.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 4 prevents Event and Repository histories from drifting without selecting a transaction implementation.

This part is ready for founder review and later canonical assembly.

<!-- Part 5 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 5 — Subscription Authority, Filtering, Duration and State

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Subscription configuration, Permission authority, filtering, duration, Grant-linked termination and state inspection.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-10-067–080`. Section 26 and later delivery-method requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-048

### Title

Subscription Definition

**Level:** Permission

**Normative Keyword:** **MUST**

### Statement

A Subscription **MUST** authorise or configure delivery of selected Events to an Event receiver.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-067
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-049

### Title

Subscription Information

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A Subscription **SHOULD** identify subscriber, Event Source, Event Types, resources or collections, delivery method, starting Event Cursor, expiration, visibility authority, Filtering Rules and Acknowledgement requirements.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-068
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-050

### Title

Subscription Cannot Exceed Authority

**Level:** Permission

**Normative Keyword:** **MUST NOT**

### Statement

A Subscription **MUST NOT** provide access beyond the subscriber's existing authority.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-070
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-051

### Title

Restricted Event Subscription Authority

**Level:** Permission

**Normative Keyword:** **MUST NOT**

### Statement

A subscriber **MUST NOT** subscribe to Events concerning private drafts, restricted Relationships, Permission audits or security matters unless separately authorised.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-072
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-052

### Title

Event Access Uses Permission Model

**Level:** Permission

**Normative Keyword:** **MUST**

### Statement

Access to Relay Events **MUST** be governed as part of the Relay Permission Model.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-073
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-053

### Title

Subscription Filtering Rules

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

A subscriber **MAY** filter Events by Event Type, collection, Record URI, Relationship type, visibility, subject Relay Identity, Application, minimum severity, Schema or Commit range.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-074
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-054

### Title

Filtering Reduces Delivery

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Subscription filtering **SHOULD** reduce unnecessary Event delivery.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-075
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-055

### Title

Filter Cannot Broaden Access

**Level:** Permission

**Normative Keyword:** **MUST NOT**

### Statement

A Subscription filter **MUST NOT** broaden the subscriber's access.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-076
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-056

### Title

Subscription Duration Modes

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

A Subscription **MAY** be session-limited, time-limited, linked to a Permission Grant, active until revoked or active while an Application installation remains valid.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-077
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-057

### Title

Grant Expiry or Revocation Stops Subscription

**Level:** Permission

**Normative Keyword:** **MUST**

### Statement

A Subscription linked to a Permission Grant **MUST** stop when that Grant expires or is revoked.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-078
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-058

### Title

Subscription-State Inspection

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

The subscriber and Controller **SHOULD** be able to inspect the current Subscription state.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-080
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-10-069`, `071` and `079` remain a non-normative JSON example, public-post authority illustration and possible Subscription-state vocabulary.

No Subscription encoding, webhook protocol, capability string or state enumeration is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-067–080` appears in a Source field. All three non-normative entries remain accounted for. All ten Subscription fields, ten filter criteria and five duration modes remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-10-067–080`.
- Numbering: `REL-EVT-048–058`, continuous after `REL-EVT-047`.
- Subscription configuration cannot create authority.
- Restricted Event categories retain separate-authorisation qualification.
- Event access remains governed by the Permission Model.
- Filters may narrow delivery but cannot broaden access.
- Grant expiry or revocation terminates the linked Subscription.
- State inspection remains available to subscriber and Controller at SHOULD strength.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 5 treats Event delivery as a revocable Permission capability rather than an implied consequence of application access.

This part is ready for founder review and later canonical assembly.

<!-- Part 6 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 6 — Delivery Methods, Webhooks, Pull, Persistent Streams and Signatures

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines supported Event-delivery methods, cross-transport semantics, webhook controls, pull and persistent-stream continuity, and delivery authentication.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-10-081–094`. Section 31 and later verification requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-059

### Title

Event delivery methods

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support Event delivery through:

1. webhook delivery to a registered HTTPS endpoint;
2. subscriber pull after a known Event Cursor;
3. a persistent connection;
4. an authorised message broker; or
5. local-device synchronisation during activation or background refresh.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-081
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-060

### Title

Common cross-transport semantics

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

The Relay Protocol **SHOULD** define common Event-delivery semantics across supported transports.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-082
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-061

### Title

Webhook source controls

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A webhook Event Source **SHOULD**:

1. use secure transport;
2. sign the delivery;
3. include the Event Identifier;
4. include the delivery timestamp;
5. support retries;
6. protect against replay;
7. validate registered Delivery Endpoints; and
8. avoid following arbitrary redirects.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-084
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-062

### Title

Webhook processing acknowledgement

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A webhook receiver **SHOULD** acknowledge successful Event processing.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-085
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-063

### Title

Pull pagination and gap detection

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A pull synchronisation interface **MUST** support pagination and Gap Detection.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-088
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-064

### Title

Persistent-stream cursor resumption

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A persistent Event Stream **MUST** support resumption from an Event Cursor after disconnection.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-090
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-065

### Title

No full resynchronisation after dropped connection

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A dropped persistent-stream connection **MUST NOT** require full Repository resynchronisation.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-091
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-066

### Title

Delivery authentication

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Each delivered Event or Event batch **SHOULD** be cryptographically signed or authenticated.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-092
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-067

### Title

Delivery-signature binding

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A Delivery Signature **SHOULD** bind:

1. Event content;
2. Event Identifier;
3. Event Source;
4. delivery time;
5. the intended receiver where appropriate;
6. batch identifier; and
7. protocol version.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-093
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-10-083`: Webhook suitability is non-normative context.
- `REM-10-086`: Pull-after-cursor request is non-normative.
- `REM-10-087`: Pull-synchronisation contexts are non-normative.
- `REM-10-089`: Persistent-stream applications are non-normative examples.
- `REM-10-094`: Signature protection is non-normative rationale.

No persistent-connection technology, broker, pull path, cursor literal or signature algorithm is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-081–094` appears in a Source field. All non-normative entries remain individually accounted for. All five delivery methods, eight webhook controls and seven signature bindings remain represented.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-10-081–094`.
- Numbering: `REL-EVT-059–067`, continuous after `REL-EVT-058`.
- Delivery methods remain permissions rather than universal transport mandates.
- Pull pagination, Gap Detection and persistent-stream resumption retain mandatory force.
- Dropped connections cannot require full Repository resynchronisation.
- Delivery signing and binding retain recommendation strength and the intended-receiver qualification.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 6 keeps transport choice open while fixing common delivery, continuity and authentication semantics.

This part is ready for founder review and later canonical assembly.

<!-- Part 7 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 7 — Source Verification, Replay Protection, At-Least-Once Delivery and Acknowledgement

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines delivery verification, replay controls, duplicate-safe processing, the provisional at-least-once delivery assumption and Acknowledgement boundaries.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-10-095–111`. Section 36 and later retry-policy requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-068

### Title

Event Source verification controls

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

An Event receiver **MUST** verify that:

1. the Event Source is authorised to emit the Event Type;
2. the Delivery Signature matches a valid source key;
3. the source key was valid at publication time;
4. the Event belongs to the expected Subscription; and
5. the Event has not been altered.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-095
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-069

### Title

Provider signature does not prove canonical Record existence

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A valid Provider signature **MUST NOT** be treated as automatically proving that the referenced canonical Record exists.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-096
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-070

### Title

Canonical-state confirmation remains permitted

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

An Event receiver **MAY** confirm the Event against canonical state after verifying delivery.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-097
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-071

### Title

Replay-protection inputs

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Event receivers **SHOULD** use:

1. Event Identifier deduplication;
2. delivery timestamp;
3. a nonce where appropriate;
4. Event Cursor position;
5. Subscription identifier; and
6. an accepted replay window.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-099
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-072

### Title

Duplicate Event canonical-action protection

**Level:** Implementation

**Normative Keyword:** **SHOULD NOT**

### Statement

A duplicate Event **SHOULD NOT** cause duplicate canonical actions.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-100
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-073

### Title

Provisional at-least-once delivery assumption

**Level:** Provisional

**Normative Keyword:** **SHOULD**

### Statement

**Provisional v0.1 Decision:** Relay v0.1 **SHOULD** assume at-least-once Event delivery.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-101
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-074

### Title

Valid Event may be delivered repeatedly

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

A valid Event **MAY** be delivered more than once.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-102
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-075

### Title

Idempotent Event processing

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

An Event receiver **MUST** process Events idempotently.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-103
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-076

### Title

Retry until acknowledgement or policy limit

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

An Event sender **MUST** retry delivery until the Event is acknowledged or applicable policy limits are reached.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-104
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-077

### Title

Processed-state storage

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

An Event receiver **SHOULD** store processed Event Identifiers or Event Cursor state.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-107
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-078

### Title

Repeated-Event receiver behaviour

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

When the same Event arrives again, the receiver **SHOULD**:

1. acknowledge it;
2. avoid repeating side effects;
3. avoid creating duplicate index entries; and
4. avoid notifying the user repeatedly unless appropriate.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-108
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-079

### Title

Permanent and temporary failure distinction

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

An Acknowledgement **SHOULD** distinguish permanent failure from temporary failure.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-110
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-080

### Title

Transport acknowledgement completion boundary

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A positive transport Acknowledgement **MUST NOT** be treated as necessarily proving that the Application completed every downstream action.

### Rationale

The requirement preserves authentic, replay-resistant and duplicate-safe delivery while distinguishing transport completion from canonical or downstream completion.

### Source

- REM-10-111
- `design-notes/10-event-and-synchronisation-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Provisional Material Accounting

- `REM-10-098`: Old-Event replay is non-normative threat context.
- `REM-10-105`: Exactly-once difficulty is non-normative rationale.
- `REM-10-106`: Canonical-state duplicate protection is non-normative rationale.
- `REM-10-109`: Acknowledgement values are non-normative examples.

`REL-EVT-073` preserves `REM-10-101` as an explicitly **Provisional v0.1 Decision** with its source-defined **SHOULD** strength. No replay-window duration, nonce format, retry count or Acknowledgement vocabulary is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-095–111` appears in a Source field. All non-normative entries remain accounted for. All five verification controls, six replay inputs and four repeated-delivery behaviours remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-10-095–111`.
- Numbering: `REL-EVT-068–080`, continuous after `REL-EVT-067`.
- Provider delivery signatures do not prove canonical Record existence.
- At-least-once delivery remains visibly provisional.
- Receiver processing remains idempotent and sender retry retains its policy-limit qualification.
- Repeated user notification retains “unless appropriate”.
- Positive transport Acknowledgement does not prove downstream completion.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 7 makes duplicate delivery safe without asserting an exactly-once guarantee.

This part is ready for founder review and later canonical assembly.

<!-- Part 8 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 8 — Retry, Dead-Letter Handling, Batching, Coalescing and Security-Critical Events

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines delivery retry, visible failure status, dead-letter recovery, Event batching, constrained coalescing and security-critical Event treatment.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-10-112–127`. Section 41 and later privacy requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-081

### Title

Temporary-failure retry methods

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

When Event delivery fails temporarily, the Event Source **MAY** retry using:

1. increasing delay;
2. capped exponential backoff;
3. retry limits;
4. dead-letter handling; or
5. pull-based recovery.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-112
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-082

### Title

Retry retains Event Identifier

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A delivery retry **MUST** retain the same Event Identifier.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-113
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-083

### Title

No invisible indefinite retry

**Level:** Implementation

**Normative Keyword:** **SHOULD NOT**

### Statement

An Event Source **SHOULD NOT** retry delivery indefinitely without exposing the delivery-failure status.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-114
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-084

### Title

Dead-letter state

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

An Event **MAY** enter a dead-letter state when repeated delivery attempts fail.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-115
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-085

### Title

Dead-letter record

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

For a dead-letter Event, the system **SHOULD** record:

1. the Subscription;
2. the Event;
3. the delivery attempts;
4. the last error;
5. the first failure time;
6. the last failure time; and
7. the recommended action.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-116
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-086

### Title

Dead-letter recovery actions

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

For a dead-letter Event, the subscriber or user **MAY**:

1. repair the Delivery Endpoint;
2. request Replay;
3. switch delivery method; or
4. terminate the Subscription.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-117
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-087

### Title

Event batching

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

Multiple Events **MAY** be delivered in one Event batch.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-118
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-088

### Title

Event batch metadata

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

An Event batch **SHOULD** identify:

1. the batch identifier;
2. the Event Source;
3. the Subscription;
4. the first Event Cursor;
5. the last Event Cursor;
6. the Event count; and
7. the Delivery Signature.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-119
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-089

### Title

Per-Event batch processing result

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

An Event-batch receiver **SHOULD** be able to determine which Events in the batch were processed successfully.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-120
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-090

### Title

Batching preserves Event identity and order

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

Event batching **MUST NOT** obscure individual Event identity or order.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-121
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-091

### Title

Event coalescing

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

High-volume Event Types **MAY** be coalesced.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-122
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-092

### Title

Coalescing where latest state matters

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Event coalescing **SHOULD** be limited to cases where only the latest state matters.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-124
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-093

### Title

Events unsuitable for coalescing

**Level:** Implementation

**Normative Keyword:** **SHOULD NOT**

### Statement

Events concerning security, Permission revocation, financial or legal matters, Repository Commit replication or auditable authority changes **SHOULD NOT** be coalesced.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-125
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-094

### Title

Security-critical Event treatment

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Security-critical Events **SHOULD** receive:

1. high delivery priority;
2. durable retention;
3. limited coalescing;
4. explicit Acknowledgement;
5. rapid pull availability; and
6. canonical confirmation.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-127
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-10-123`: Profile-update coalescing is non-normative.
- `REM-10-126`: Security-critical Event Type names are non-normative.

No retry schedule, dead-letter store, batch encoding, profile notification or security Event Type vocabulary is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-112–127` appears in a Source field. Both non-normative examples remain accounted for. All five retry methods, seven dead-letter fields, four recovery actions, seven batch fields and six security-critical treatments remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-10-112–127`.
- Numbering: `REL-EVT-081–094`, continuous after `REL-EVT-080`.
- Retries retain Event identity and expose indefinite failure.
- Batching cannot obscure Event identity or order.
- Coalescing retains the latest-state criterion and protected-category exclusions.
- Security-critical treatment retains recommendation strength.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 8 permits efficient delivery controls without sacrificing Event identity, auditability or security-sensitive handling.

This part is ready for founder review and later canonical assembly.

<!-- Part 9 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 9 — Event Privacy, Encryption, Public Streams and Deletion Propagation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines private Event minimisation, authorised encryption, public-stream disclosure limits, canonical Index retrieval and deletion propagation.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-10-128–142`. Section 46 and later deletion-policy requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-095

### Title

Private Event metadata minimisation and authorised streams

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Private Events **SHOULD** minimise metadata and **SHOULD** use authorised Event Streams.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-130
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-096

### Title

Intended-subscriber Event encryption

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

Restricted or private Events **MAY** be encrypted for the intended subscriber.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-132
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-097

### Title

Minimal encrypted Event envelope

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

An encrypted Event envelope **MAY** expose only:

1. the Event Source;
2. the Subscription;
3. the Event Cursor;
4. the encrypted payload; and
5. delivery metadata.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-133
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-098

### Title

Decryption authority

**Level:** Privacy

**Normative Keyword:** **MUST**

### Statement

A receiver of an encrypted Event **MUST** possess appropriate decryption authority.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-134
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-099

### Title

Encryption preserves duplicate and order detection

**Level:** Privacy

**Normative Keyword:** **MUST NOT**

### Statement

Event encryption **MUST NOT** prevent the authorised receiver from detecting duplicate Events or Event Stream order.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-135
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-100

### Title

Public Event Streams

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

A public Repository **MAY** publish a public Event Stream.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-136
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-101

### Title

Public-stream disclosure exclusions

**Level:** Implementation

**Normative Keyword:** **SHOULD NOT**

### Statement

A public Event Stream **SHOULD NOT** expose:

1. the existence of private Records;
2. private Relationship changes;
3. Application Grants;
4. recovery secrets; or
5. internal Provider data.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-138
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-102

### Title

Indexer retrieves canonical Record separately

**Level:** Privacy

**Normative Keyword:** **MUST**

### Statement

An Indexer receiving a public indexing Event **MUST** retrieve the current canonical Record separately when it requires the Record content.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-140
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-103

### Title

Deletion Event receiver capabilities

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A deletion Event **SHOULD** allow authorised systems to:

1. remove the Record from active Indexes;
2. stop serving cached content;
3. update feeds;
4. retain only permitted Tombstone data; and
5. stop future notification.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-141
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-104

### Title

Deletion Event information

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A deletion Event **SHOULD** identify:

1. the Record URI;
2. the deleted version;
3. the deletion Commit;
4. the visibility; and
5. the cache-handling instruction where applicable.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-142
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-10-128`: Event metadata sensitivity is non-normative threat context.
- `REM-10-129`: Health-related Event example is non-normative.
- `REM-10-131`: Event-privacy protections are non-normative options.
- `REM-10-137`: Public-stream consumers are non-normative examples.
- `REM-10-139`: Public indexing Event is non-normative.

No encryption scheme, opaque-subject format, health-data Event Type, public Index payload or cache-instruction vocabulary is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-128–142` appears in a Source field. All five non-normative entries remain accounted for. Minimal encrypted-envelope fields, public exclusions and deletion fields remain complete.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-10-128–142`.
- Numbering: `REL-EVT-095–104`, continuous after `REL-EVT-094`.
- Private Events minimise metadata and use authorised streams.
- Encryption retains duplicate and stream-order detectability.
- Public streams exclude five sensitive categories.
- Indexers retrieve canonical content separately where required.
- Deletion propagation retains permitted Tombstone and cache-handling qualifications.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 9 keeps Event visibility useful without making metadata or public delivery a privacy bypass.

This part is ready for founder review and later canonical assembly.

<!-- Part 10 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 10 — Deletion, Revocation and Migration Stream Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines deletion-propagation limits, subscriber policy, canonical Permission revocation and clean source/destination Event Stream migration boundaries.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-10-143–155`. Section 51 and later cursor-portability requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-105

### Title

Record-deletion notification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay **MUST** support notifying authorised subscribers that a Record was deleted.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-143
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-106

### Title

No universal external-copy destruction guarantee

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** claim to guarantee that every external party destroys every copy of a deleted Record.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-144
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-107

### Title

Subscriber deletion policy

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A compliant subscriber **SHOULD** define:

1. deletion response time;
2. cache-retention policy;
3. legal-retention exceptions; and
4. Index-removal behaviour.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-145
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-108

### Title

Deletion propagation scope

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Deletion propagation **MUST** be treated as an operational and contractual requirement as well as a technical Event.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-146
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-109

### Title

Permission-revocation effects

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a Permission Grant is revoked:

1. access-token issuance **MUST** stop;
2. existing refresh authority **MUST** fail;
3. delegated keys **MUST** be rejected;
4. Event Subscriptions under the Grant **MUST** terminate; and
5. private Event delivery under the Grant **MUST** cease.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-147
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-110

### Title

Canonical revocation enforcement despite Event delay

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The canonical authorisation Service **MUST** enforce Permission revocation even if the corresponding revocation Event is delayed.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-148
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-111

### Title

Revocation Event does not replace enforcement

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Permission-revocation Event **MUST NOT** be treated as replacing canonical revocation enforcement.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-149
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-112

### Title

Application migration-Event handling

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** use migration Events to:

1. avoid stale writes;
2. refresh Identity resolution;
3. obtain new Provider-issued credentials;
4. resume Event Subscriptions; and
5. update caches.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-151
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-113

### Title

Final source Event

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

After successful migration, the source Provider **SHOULD** publish a final Event containing:

1. the final source Event Cursor;
2. the final Repository Head;
3. the destination Identity Document reference;
4. the migration effective time; and
5. the source write status.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-152
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-114

### Title

Destination stream from migrated canonical head

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The destination Provider **SHOULD** establish its Event Stream from the migrated final Repository Head.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-153
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-115

### Title

No unsolicited historical replay

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The destination Provider **MUST NOT** replay the entire Repository history as new activity unless the subscriber explicitly requests historical Backfill.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-154
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-116

### Title

Migration-start cursor

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A destination Event Stream **MAY** begin with an Event Cursor representing migration start at the canonical Repository Head.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-155
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

# 4. Non-Normative Material Accounting

- `REM-10-150`: Migration Event Types are non-normative examples.

No deletion deadline, retention period, migration Event Type vocabulary or cursor encoding is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-143–155` appears in a Source field. The migration Event examples remain non-normative. All four deletion-policy properties, five revocation effects, five migration responses and five final-source fields remain complete.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-10-143–155`.
- Numbering: `REL-EVT-105–116`, continuous after `REL-EVT-104`.
- Deletion notification does not become a universal copy-destruction guarantee.
- Canonical revocation remains effective despite Event delay.
- Revocation Events do not replace enforcement.
- Migration establishes a clean source/destination boundary.
- Historical Events cannot be replayed as new activity absent explicit Backfill.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 10 preserves canonical enforcement and migration continuity while keeping operational and contractual deletion limits visible.

This part is ready for founder review and later canonical assembly.

<!-- Part 11 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 11 — Cursor Portability, Synchronisation Modes and Canonical Anchors

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider-specific cursor limits, migration references, Synchronisation modes, verifiable anchors and ordered incremental Commit application.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-10-156–167`. Section 56 and later Commit-based Synchronisation requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-117

### Title

Provider-specific cursor portability boundary

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider-specific Event Cursor **MUST NOT** be assumed to be portable to another Provider.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-156
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-118

### Title

Migration continuity references

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

During migration, subscribers **MAY** use:

1. the final source Event Cursor;
2. the final source Repository Head;
3. the destination starting Event Cursor; and
4. migration-receipt mapping.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-157
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-119

### Title

Repository Head as stronger continuity anchor

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A migrated Repository Head **SHOULD** be preferred over a Provider-specific Event Cursor as the cross-Provider continuity anchor.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-158
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-120

### Title

Synchronisation definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Synchronisation **MUST** be treated as the process of bringing a local or remote copy into agreement with canonical Repository state.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-159
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-121

### Title

Supported Synchronisation modes

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** support:

1. full Synchronisation of the complete Repository or authorised scope;
2. incremental Synchronisation after a known Commit or Event Cursor;
3. collection Synchronisation of selected collections;
4. Record Synchronisation of one specific Record;
5. Snapshot Synchronisation at a declared Repository Head; and
6. Event-assisted Synchronisation that retrieves identified canonical objects.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-161
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-122

### Title

Verifiable Synchronisation anchor

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A synchronising system **SHOULD** store a verifiable anchor such as:

1. a Repository Head;
2. the last processed Commit;
3. an Event Cursor;
4. a Snapshot Identifier; or
5. a Record version.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-162
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-123

### Title

Preferred Repository anchor

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A synchronising system **SHOULD** use the last verified Commit Identifier as its Repository-level Synchronisation anchor.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-163
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-124

### Title

Event Cursor insufficiency qualification

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A synchronising system **MUST NOT** assume that an Event Cursor alone is sufficient when Event retention has expired or the Event Stream has changed Providers.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-164
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-125

### Title

Incremental Commit verification and ordering

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A consumer performing incremental Repository Synchronisation **MUST** verify returned Commits and apply them in canonical order.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-166
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-10-160`: Synchronising systems are non-normative examples.
- `REM-10-165`: Incremental Synchronisation example is non-normative.
- `REM-10-167`: Commit Synchronisation strength is non-normative rationale.

No cursor format, migration-receipt representation, Snapshot Identifier or Synchronisation endpoint is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-156–167` appears in a Source field. All non-normative entries remain accounted for. All four migration references, six Synchronisation modes and five anchor forms remain represented.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-10-156–167`.
- Numbering: `REL-EVT-117–125`, continuous after `REL-EVT-116`.
- Provider-specific cursors are not assumed portable.
- Repository Head and last verified Commit remain preferred anchors.
- Event Cursor insufficiency retains retention-expiry and Provider-change qualifications.
- Incremental consumers verify Commits and apply canonical order.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 11 keeps Event Cursors useful while placing cross-Provider and Repository continuity on stronger canonical anchors.

This part is ready for founder review and later canonical assembly.

<!-- Part 12 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 12 — Commit Synchronisation, Change Sets and Snapshots

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Commit-based Synchronisation preservation, Change Sets, consistent Snapshots, permitted Snapshot contents and explicitly scoped partial Snapshots.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-10-168–181`. Section 61 and later Snapshot-verification requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-126

### Title

Commit-based Synchronisation preservation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Commit-based Synchronisation **MUST** preserve:

1. atomic operations;
2. Commit order;
3. Repository integrity; and
4. exact state progression.

### Rationale

This requirement preserves verifiable Repository state, canonical ordering and explicit scope across Commit- and Snapshot-based Synchronisation.

### Source

- REM-10-169
- `design-notes/10-event-and-synchronisation-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-127

### Title

Feed-reader Synchronisation alternative

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A simple feed reader **MAY** use filtered Record Events and current canonical Record retrieval instead of Commit-based Synchronisation.

### Rationale

This requirement preserves verifiable Repository state, canonical ordering and explicit scope across Commit- and Snapshot-based Synchronisation.

### Source

- REM-10-170
- `design-notes/10-event-and-synchronisation-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-128

### Title

Change Set definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Change Set **MUST** be treated as the collection of canonical changes required to move a consumer from one verified Repository state to another.

### Rationale

This requirement preserves verifiable Repository state, canonical ordering and explicit scope across Commit- and Snapshot-based Synchronisation.

### Source

- REM-10-171
- `design-notes/10-event-and-synchronisation-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-129

### Title

Change Set Commit ordering

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Change Set **MUST** preserve Commit ordering.

### Rationale

This requirement preserves verifiable Repository state, canonical ordering and explicit scope across Commit- and Snapshot-based Synchronisation.

### Source

- REM-10-173
- `design-notes/10-event-and-synchronisation-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-130

### Title

Snapshot definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Snapshot **MUST** be a consistent representation of Repository state at one declared Repository Head.

### Rationale

This requirement preserves verifiable Repository state, canonical ordering and explicit scope across Commit- and Snapshot-based Synchronisation.

### Source

- REM-10-174
- `design-notes/10-event-and-synchronisation-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-131

### Title

Snapshot contents

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Snapshot **MAY** contain:

1. Repository metadata;
2. current Records;
3. Tombstones;
4. State Root;
5. Blob manifest;
6. relevant Schemas; and
7. verification proof.

### Rationale

This requirement preserves verifiable Repository state, canonical ordering and explicit scope across Commit- and Snapshot-based Synchronisation.

### Source

- REM-10-175
- `design-notes/10-event-and-synchronisation-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-132

### Title

Partial Snapshot scopes

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A consumer **MAY** request a Snapshot limited to:

1. public Records;
2. one collection;
3. one date range;
4. Records authorised under a Permission Grant; or
5. metadata only.

### Rationale

This requirement preserves verifiable Repository state, canonical ordering and explicit scope across Commit- and Snapshot-based Synchronisation.

### Source

- REM-10-179
- `design-notes/10-event-and-synchronisation-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-133

### Title

Snapshot scope declaration

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Snapshot **MUST** clearly declare its scope.

### Rationale

This requirement preserves verifiable Repository state, canonical ordering and explicit scope across Commit- and Snapshot-based Synchronisation.

### Source

- REM-10-180
- `design-notes/10-event-and-synchronisation-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-134

### Title

Partial Snapshot completeness boundary

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A partial Snapshot **MUST NOT** be presented as the complete Repository state.

### Rationale

This requirement preserves verifiable Repository state, canonical ordering and explicit scope across Commit- and Snapshot-based Synchronisation.

### Source

- REM-10-181
- `design-notes/10-event-and-synchronisation-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-10-168`: Commit-based Synchronisation contexts are non-normative remains non-normative.
- `REM-10-172`: Change Set JSON is non-normative remains non-normative.
- `REM-10-176`: Snapshot uses are non-normative context remains non-normative.
- `REM-10-177`: Snapshot-plus-delta example is non-normative remains non-normative.
- `REM-10-178`: Snapshot bootstrapping rationale is non-normative remains non-normative.

No Change Set encoding, Snapshot format, literal head, Commit range, query syntax or transport endpoint is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-168–181` appears in a Source field. All non-normative entries remain accounted for. All four Commit-preservation properties, seven permitted Snapshot-content categories and five permitted partial-Snapshot scopes remain represented.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-10-168–181`.
- Numbering: `REL-EVT-126–134`, continuous after `REL-EVT-125`.
- Commit-based Synchronisation preserves atomic operations, Commit order, Repository integrity and exact state progression.
- Change Sets move between verified Repository states and preserve Commit ordering.
- Snapshots remain consistent at one declared Repository Head.
- Partial Snapshot scope is declared and cannot be presented as complete Repository state.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 12 retains lightweight Event-assisted alternatives while preserving the stronger integrity and completeness boundaries required by Commit- and Snapshot-based Synchronisation.

This part is ready for founder review and later canonical assembly.

<!-- Part 13 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 13 — Snapshot Verification, Filtering and Local Views

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Snapshot verification, filter enforcement, partial-client state, local views and gap detection.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-10-182–196`. Section 66 and later backfill requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-135

### Title

Filtered-client change-detection state

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A filtered client **SHOULD** track the Repository Head or collection-specific state needed to detect missed changes.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-183
- `design-notes/10-event-and-synchronisation-model.md`, Sections 61–65

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-136

### Title

Cross-collection atomic-Commit filtering semantics

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

The Relay Protocol **MUST** define how collection filtering interacts with an atomic Commit containing operations across multiple collections.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-184
- `design-notes/10-event-and-synchronisation-model.md`, Sections 61–65

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-137

### Title

Relevant-result application by partial client

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A partial client **MAY** apply only the result relevant to its authorised Synchronisation scope.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-186
- `design-notes/10-event-and-synchronisation-model.md`, Sections 61–65

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-138

### Title

Partial-client Commit context

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A partial client **MUST** preserve enough information to know:

1. which Commit produced the applied result;
2. that the full Commit contained additional operations; and
3. that the client's Local View is partial.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-187
- `design-notes/10-event-and-synchronisation-model.md`, Sections 61–65

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-139

### Title

Partial client cannot claim complete state

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A partial client **MUST NOT** claim to hold the complete Repository state.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-188
- `design-notes/10-event-and-synchronisation-model.md`, Sections 61–65

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-140

### Title

Local View definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Local View **MUST** be treated as a partial or derived representation maintained by an Application.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-189
- `design-notes/10-event-and-synchronisation-model.md`, Sections 61–65

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-141

### Title

Local View metadata

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Local View **SHOULD** record:

1. the source Repository;
2. the authorised scope;
3. the last verified Repository Head;
4. included collections;
5. excluded collections;
6. the last Event Cursor;
7. Synchronisation time; and
8. known Gaps.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-190
- `design-notes/10-event-and-synchronisation-model.md`, Sections 61–65

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-142

### Title

Gap definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Gap **MUST** be treated as a condition in which a consumer may have missed one or more Events or Commits.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-192
- `design-notes/10-event-and-synchronisation-model.md`, Sections 61–65

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-143

### Title

Gap Detection before uncertain continuation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A consumer **MUST** detect Gaps and **MUST NOT** silently continue from an uncertain Synchronisation state.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-194
- `design-notes/10-event-and-synchronisation-model.md`, Sections 61–65

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-144

### Title

Gap indicators

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A consumer **MAY** detect a Gap when:

1. a received Event Cursor jumps unexpectedly;
2. a previous Event hash does not match;
3. the earliest retained Event Cursor is later than the requested cursor;
4. the known Repository Head does not appear in ancestry;
5. migration changed Event Stream identity; or
6. the Event count differs from Commit changes.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-195
- `design-notes/10-event-and-synchronisation-model.md`, Sections 61–65

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-145

### Title

Gap recovery

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

After detecting a Gap, the consumer **SHOULD** initiate Backfill or resynchronisation.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-196
- `design-notes/10-event-and-synchronisation-model.md`, Sections 61–65

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-182`: Filtered-collection example is non-normative remains non-normative.
- `REM-10-185`: Partial-client Commit example is non-normative remains non-normative.
- `REM-10-191`: Local-view distinction is non-normative rationale remains non-normative.
- `REM-10-193`: Gap causes are non-normative examples remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-182–196` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Qualifications and scope boundaries are preserved from the reviewed REM evidence.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-10-182–196`.
- Numbering: `REL-EVT-135–145`, continuous after `REL-EVT-134`.
- Normative entries: 11; accounted non-normative or deferred entries: 4.
- Statements preserve source modals, lists, conditions and qualifications.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 13 preserves the distinction between canonical Repository truth and operational Event or Synchronisation mechanisms.

This part is ready for founder review and later canonical assembly.

<!-- Part 14 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 14 — Backfill, Retention, Replay and Synchronisation Conflict

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines backfill, Event retention, replay, canonical re-fetch and Synchronisation conflict handling.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-10-197–212`. Section 71 and later offline-operation requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-146

### Title

Backfill definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Backfill **MUST** be treated as the retrieval of missed historical Events or canonical changes.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-197
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-147

### Title

Backfill methods

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Backfill **MAY** use:

1. Event Replay;
2. Commit history;
3. Snapshot plus delta;
4. Record-collection comparison; or
5. a migration receipt.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-198
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-148

### Title

Canonical Commit-based Backfill preference

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A consumer **SHOULD** prefer canonical Commit-based Backfill when Event history is incomplete.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-199
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-149

### Title

Limited Event retention

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** retain Events for a limited period.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-200
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-150

### Title

Retention-policy disclosure

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** disclose its Event-retention policy.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-202
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-151

### Title

Canonical-history recovery after Event expiry

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Canonical Repository history **SHOULD** remain the recovery source after ordinary Event retention expires.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-203
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-152

### Title

Replay starting references

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A subscriber **MAY** request Replay from:

1. an Event Identifier;
2. an Event Cursor;
3. a timestamp;
4. a Repository Head; or
5. Subscription start.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-204
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-153

### Title

Replay respects current authority

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Event Replay **MUST** respect the subscriber's current authority.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-205
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-154

### Title

No revoked-Grant private Replay

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** use a historical Permission Grant to replay private Events after that Grant has been revoked.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-206
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-155

### Title

Post-revocation retained Event access

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

After revocation, a subscriber **MAY** retain access only to Event data already lawfully received and retained under the approved policy.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-207
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-156

### Title

No new private Replay after revocation

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A revoked subscriber **MUST NOT** replay new private Events.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-208
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-157

### Title

Subscriber audit history after revocation

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

After revocation, a Provider **MAY** expose the subscriber's own audit history where appropriate but **MUST NOT** reveal protected Repository content through that history.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-209
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-158

### Title

No automatic overwrite of newer canonical version

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A client **MUST NOT** automatically overwrite a newer canonical Record version with an older local version.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-211
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-159

### Title

Synchronisation-conflict handling

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

When local changes conflict with newer canonical state, the client **SHOULD**:

1. retrieve the current Record;
2. compare changes;
3. offer merge where safe;
4. create a new authorised operation; or
5. preserve a conflict copy.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-212
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-201`: Event-retention durations are non-normative examples remains non-normative.
- `REM-10-210`: Unsynchronised-change conflict is non-normative context remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-197–212` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Qualifications and scope boundaries are preserved from the reviewed REM evidence.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-10-197–212`.
- Numbering: `REL-EVT-146–159`, continuous after `REL-EVT-145`.
- Normative entries: 14; accounted non-normative or deferred entries: 2.
- Statements preserve source modals, lists, conditions and qualifications.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 14 preserves the distinction between canonical Repository truth and operational Event or Synchronisation mechanisms.

This part is ready for founder review and later canonical assembly.

<!-- Part 15 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 15 — Offline Operations, Multi-Device State and Mirrors

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines offline pending operations, reconnection, multi-device coordination, Mirrors and verification boundaries.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-10-213–226`. Section 76 and later backup and indexing requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-160

### Title

Offline client state

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A client **MAY** operate offline by storing:

1. its last verified Repository Head;
2. local drafts;
3. Pending Operations;
4. local device signatures; and
5. Synchronisation metadata.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-213
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-161

### Title

Offline operations are not canonical before acceptance

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

An offline operation **MUST NOT** be treated as canonical until accepted by the Repository.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-214
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-162

### Title

Offline/canonical distinction visibility

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A client interface **SHOULD** make the distinction between offline operations and canonically accepted operations visible.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-215
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-163

### Title

Pending Operation definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Pending Operation **MUST** be treated as a locally created change awaiting canonical acceptance.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-216
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-164

### Title

Pending Operation metadata

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Pending Operation **SHOULD** identify:

1. the target Record;
2. the expected version;
3. local creation time;
4. the authorising device or user;
5. the intended Application Grant; and
6. Synchronisation status.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-217
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-165

### Title

Multiple devices per Repository

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Multiple devices **MAY** interact with one Repository.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-219
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-166

### Title

Device Synchronisation responsibilities

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Each device **SHOULD**:

1. maintain its last verified Repository Head;
2. receive or poll for changes;
3. submit operations against expected state;
4. handle stale-head rejection;
5. preserve unsynchronised drafts; and
6. support device revocation.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-220
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-167

### Title

No stale local-current assumption

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A device **MUST NOT** assume that its local state remains current merely because it was current when the device was last opened.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-221
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-168

### Title

Device Event Subscriptions

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A device **MAY** subscribe to:

1. Repository updates;
2. security Events;
3. Application Grant changes;
4. device revocation; and
5. migration state.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-222
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-169

### Title

Revoked device loses protected Events

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A revoked device **MUST** stop receiving protected Events.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-223
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-170

### Title

Mirror Synchronisation sources

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A read-only Mirror **SHOULD** synchronise using canonical Commits or verified Snapshots.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-224
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-171

### Title

Mirror state publication

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A read-only Mirror **MUST** publish:

1. its source Repository;
2. the mirrored Repository Head;
3. last Synchronisation time;
4. lag;
5. read-only status; and
6. verification result.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-225
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-172

### Title

Mirror canonical-write prohibition

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A read-only Mirror **MUST NOT** accept canonical writes.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-226
- `design-notes/10-event-and-synchronisation-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-218`: Pending Operation states are non-normative examples remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-213–226` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Qualifications and scope boundaries are preserved from the reviewed REM evidence.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-10-213–226`.
- Numbering: `REL-EVT-160–172`, continuous after `REL-EVT-159`.
- Normative entries: 13; accounted non-normative or deferred entries: 1.
- Statements preserve source modals, lists, conditions and qualifications.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 15 preserves the distinction between canonical Repository truth and operational Event or Synchronisation mechanisms.

This part is ready for founder review and later canonical assembly.

<!-- Part 16 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 16 — Backup, Index, Feed, Notification and Aggregation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines backup Synchronisation, search-index updates, feed generation, notifications and aggregated Event Streams.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-10-227–243`. Section 81 and later aggregate-ordering requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-173

### Title

Backup Provider contents

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A backup Provider **MAY** maintain:

1. complete Commits;
2. encrypted Blobs;
3. Identity Document history; and
4. verification metadata.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-227
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-174

### Title

Durable gap-detecting backup Synchronisation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Backup Synchronisation **SHOULD** be durable and capable of detecting missing changes.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-228
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-175

### Title

Best-effort notification backup insufficiency

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A backup based only on best-effort notifications without verified Commit continuity **MUST NOT** be treated as sufficient for emergency restoration.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-229
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-176

### Title

Indexer authorised scope

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An Indexer **MAY** synchronise only public Records or Records within its authorised scope.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-230
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-177

### Title

Index provenance metadata

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Indexer **SHOULD** maintain:

1. the source Record URI;
2. observed Record version;
3. observed Repository Head;
4. indexing time;
5. deletion state; and
6. source visibility.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-231
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-178

### Title

Index deletion and visibility updates

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An Index **MUST** remove or update affected Records after receiving deletion or visibility-change Events, subject to the Indexer's disclosed policy.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-232
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-179

### Title

Feed-service Event Subscription

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A feed Service **MAY** subscribe to public Record and Relationship Events.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-233
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-180

### Title

Derived feed types

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A feed Service **MAY** derive:

1. chronological feeds;
2. topic feeds;
3. Relationship feeds; and
4. recommended feeds.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-234
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-181

### Title

Feed-entry projection status

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Feed entries **MUST** be treated as projections.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-235
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-182

### Title

Canonical feed Records remain in source Repositories

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Canonical Records represented by feed entries **MUST** remain in their source Repositories.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-236
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-183

### Title

Local or derived notification

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A notification **MAY** be local or derived.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-238
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-184

### Title

Notification canonical reference

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A notification **SHOULD** retain a reference to its canonical subject Event or Record.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-239
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-185

### Title

Multi-Repository Event aggregation

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An aggregation Service **MAY** combine Events from multiple Repositories.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-240
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-186

### Title

Aggregator provenance preservation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An aggregation Service **MUST** preserve:

1. the original Event Source;
2. the Event Identifier;
3. the Event Subject;
4. canonical references;
5. the original Event Cursor where meaningful; and
6. aggregation receipt time.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-242
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-187

### Title

Aggregator source-attribution preservation

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

An aggregation Service **MUST NOT** replace original Event Source attribution.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-243
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-237`: Notification Event examples are non-normative remains non-normative.
- `REM-10-241`: Aggregation-stream examples are non-normative remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-227–243` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Qualifications and scope boundaries are preserved from the reviewed REM evidence.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-10-227–243`.
- Numbering: `REL-EVT-173–187`, continuous after `REL-EVT-172`.
- Normative entries: 15; accounted non-normative or deferred entries: 2.
- Statements preserve source modals, lists, conditions and qualifications.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 16 preserves the distinction between canonical Repository truth and operational Event or Synchronisation mechanisms.

This part is ready for founder review and later canonical assembly.

<!-- Part 17 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 17 — Aggregate Ordering, Firehoses and Event Provenance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines aggregate ordering, firehoses, Event provenance, canonical anchoring and subscriber verification.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-10-244–261`. Section 86 and later Event-schema requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-188

### Title

Aggregator delivery sequence

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An aggregation Service **MAY** assign its own sequence for Event delivery.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-244
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-189

### Title

Aggregator sequence meaning

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An aggregator-assigned sequence **MUST** be treated as representing the order observed by that aggregator.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-245
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-190

### Title

No universal truth from aggregator order

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

An aggregator-assigned sequence **MUST NOT** be treated as establishing universal chronological truth across Repositories.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-246
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-191

### Title

Original source metadata availability

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Original Event Source metadata **MUST** remain available after aggregation.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-247
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-192

### Title

Firehose Service

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Firehose Service **MAY** expose a high-volume Event Stream of public Relay activity.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-248
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-193

### Title

Firehose public-distribution boundary

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Firehose access **MUST** remain limited to information that is intentionally public and allowed for Firehose distribution.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-250
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-194

### Title

Visibility separate from usage rights and law

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Technical visibility **MUST** be treated as separate from usage rights and legal restrictions.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-251
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-195

### Title

No required single global Firehose

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** require one global public Firehose Service.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-252
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-196

### Title

Multiple aggregators

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Multiple Event aggregation Services **MAY** exist.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-253
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-197

### Title

Application aggregation-source choice

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** choose:

1. direct Repository Events;
2. regional aggregators;
3. topic aggregators;
4. public-interest archives; or
5. commercial Indexing Services.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-254
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-198

### Title

Event-generation provenance

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Event **SHOULD** identify how it was generated.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-256
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-199

### Title

Republished Event provenance retention

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A republished Event **MUST** retain its original Event Source and Event Identifier.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-258
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-200

### Title

Derived Events are not automatically canonical

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A derived Event **MUST NOT** be treated as a canonical Repository Event unless explicitly accepted into a Repository.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-260
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-201

### Title

Derived Event producer and inputs

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A derived Event **MUST** identify its producer and source inputs where appropriate.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-261
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-249`: Firehose uses are non-normative context remains non-normative.
- `REM-10-255`: Decentralisation effect is non-normative rationale remains non-normative.
- `REM-10-257`: Event-provenance modes are non-normative examples remains non-normative.
- `REM-10-259`: Derived Event examples are non-normative remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-244–261` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Qualifications and scope boundaries are preserved from the reviewed REM evidence.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-10-244–261`.
- Numbering: `REL-EVT-188–201`, continuous after `REL-EVT-187`.
- Normative entries: 14; accounted non-normative or deferred entries: 4.
- Statements preserve source modals, lists, conditions and qualifications.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 17 preserves the distinction between canonical Repository truth and operational Event or Synchronisation mechanisms.

This part is ready for founder review and later canonical assembly.

<!-- Part 18 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 18 — Event Schemas, Unknown Types and Permission Minimisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Event schemas, unknown Event types, versioning, minimal disclosure and Permission-aware Event delivery.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 86–90 and `REM-10-262–276`. Section 91 and later subscription-inspection requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-202

### Title

Events require Schemas

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Relay Events **MUST** be defined by Event Schemas.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-262
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-203

### Title

Event Schema contents

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Event Schema **SHOULD** define:

1. Event Type;
2. required fields;
3. data payload;
4. visibility;
5. security priority;
6. Acknowledgement requirements;
7. canonical confirmation path; and
8. retention guidance.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-263
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-204

### Title

Third-party Event Type namespace

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Third-party Events **SHOULD** use namespaced Event Types.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-264
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-205

### Title

Unknown Event Type handling

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

For an unknown Event Type, a receiver **SHOULD**:

1. preserve basic Event-envelope information;
2. avoid performing unknown side effects;
3. acknowledge according to policy;
4. safely ignore or store the Event; and
5. refresh canonical state if the Event indicates a changed Repository Head.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-266
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-206

### Title

Cautious unknown security handling

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An unknown security-critical Event category **MUST** default to cautious handling where it is identifiable as security-critical.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-267
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-207

### Title

Material Event-change versioning

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Event Type **SHOULD** be versioned when its payload or semantics change materially.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-268
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-208

### Title

Optional-field version boundary

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Adding a new optional Event field **MAY** occur without defining a new major Event Type.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-269
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-209

### Title

Security and semantic changes require versioning

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A change to an Event's security meaning, Acknowledgement requirement, ordering semantics or Event Subject interpretation **SHOULD** require a new Event version or Event Type.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-270
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-210

### Title

Event Subscription permission and scope

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Permission Grant **MAY** authorise Event Subscription and limit that authority by:

1. collection;
2. Event Type;
3. duration;
4. background access;
5. visibility; and
6. Application installation.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-271
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-211

### Title

Read permission does not always imply background delivery

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Read permission alone **SHOULD NOT** always imply authority for continuous background Event delivery.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-273
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-212

### Title

Function-limited Event Subscription

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** subscribe only to Events needed for their function.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-274
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-213

### Title

Event minimisation is permission minimisation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Event minimisation **MUST** be treated as part of Permission minimisation.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-276
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-265`: Unknown Event Type is non-normative context remains non-normative.
- `REM-10-272`: Subscription capability string is non-normative remains non-normative.
- `REM-10-275`: Publishing-client Event needs are non-normative examples remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-262–276` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Qualifications and scope boundaries are preserved from the reviewed REM evidence.

---

# 6. Editorial QA

- Coverage: Sections 86–90; `REM-10-262–276`.
- Numbering: `REL-EVT-202–213`, continuous after `REL-EVT-201`.
- Normative entries: 12; accounted non-normative or deferred entries: 3.
- Statements preserve source modals, lists, conditions and qualifications.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 18 preserves the distinction between canonical Repository truth and operational Event or Synchronisation mechanisms.

This part is ready for founder review and later canonical assembly.

<!-- Part 19 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 19 — Subscription Inspection, Revocation and Provider Status

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines subscription inspection, revocation effects, Provider status Events, anti-spoofing controls and authoritative re-fetch.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-10-277–289`. Section 96 and later Event-driven write requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-214

### Title

User Subscription inspection

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be able to inspect:

1. which Applications receive Events;
2. which Event Types they receive;
3. which collections are included;
4. whether delivery is continuous;
5. last successful delivery;
6. recent failures;
7. expiration; and
8. the associated Permission Grant.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-277
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-215

### Title

Independent Subscription revocation

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

The Controller **MAY** revoke an Event Subscription without revoking the entire Application.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-278
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-216

### Title

Subscription-revocation effects

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

After Subscription revocation:

1. new Event delivery **MUST** stop;
2. Replay authority **MUST** stop; and
3. delivery credentials **MUST** become invalid.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-279
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-217

### Title

Separate interactive access survives where granted

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

After Subscription revocation, an Application **MAY** continue using separately granted interactive access.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-280
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-218

### Title

Provider operational Events

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** emit operational Events about its own Services.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-281
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-219

### Title

Provider operational assertion status

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider operational Event **MUST** be treated as an assertion by that Provider.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-283
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-220

### Title

Provider Events distinct from Repository Commits

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

A Provider operational Event **SHOULD NOT** be treated as a user-authorised Repository Commit.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-284
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-221

### Title

Service-status Event responses

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Service-status Event **MAY** help an Application choose between:

1. retrying;
2. using a Mirror;
3. entering read-only mode;
4. refreshing resolution; or
5. warning the user.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-285
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-222

### Title

Service-status signing and lifetime

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Service-status Event **SHOULD** be signed and time-limited.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-286
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-223

### Title

Spoofing verification controls

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Event receivers **MUST** verify:

1. Event Source identity;
2. Delivery Signature;
3. Subscription;
4. Event Type;
5. authority;
6. freshness; and
7. canonical state where necessary.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-288
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-224

### Title

No unverified authority override

**Level:** Interoperability

**Normative Keyword:** **MUST NEVER**

### Statement

An Event **MUST NEVER** directly override Relay Identity or Repository authority without verification.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-289
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-282`: Provider Event Type strings are non-normative examples remains non-normative.
- `REM-10-287`: Event-spoofing threats are non-normative remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-277–289` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions and qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-10-277–289`.
- Numbering: `REL-EVT-214–224`, continuous after `REL-EVT-213`.
- Normative entries: 11; accounted non-normative or deferred entries: 2.
- Statements preserve source modals, lists, conditions and qualifications.
- Provisional classifications, if present, remain visibly marked.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 19 keeps operational signals subordinate to canonical Repository truth and explicit authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 20 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 20 — Event-Driven Writes, Automation Provenance and Audit

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Event-driven writes, automation authority, loop prevention, provenance, auditability and idempotent processing.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 96–100 and `REM-10-290–306`. Section 101 and later receipt and recovery requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-225

### Title

Event-driven Repository operation

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** react to an Event by attempting another Repository operation.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-290
- `design-notes/10-event-and-synchronisation-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-226

### Title

Event does not grant write authority

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

Event receipt **MUST NOT** be treated as granting write authority.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-292
- `design-notes/10-event-and-synchronisation-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-227

### Title

Resulting operation requires Permission Grant

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** have a valid Permission Grant for an Event-triggered Repository operation.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-293
- `design-notes/10-event-and-synchronisation-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-228

### Title

Event receipt and operation authority separation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Event-receipt authority **MUST** be treated as separate from Repository-operation authority.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-294
- `design-notes/10-event-and-synchronisation-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-229

### Title

Automation provenance

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Events **SHOULD** support provenance identifying:

1. the originating Application;
2. the triggering Event;
3. the automation-chain identifier;
4. automation depth; and
5. a Correlation Identifier.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-296
- `design-notes/10-event-and-synchronisation-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-230

### Title

Loop-prevention policy

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** use Event-loop-prevention policies.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-297
- `design-notes/10-event-and-synchronisation-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-231

### Title

Correlation Identifier

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A workflow **MAY** use a Correlation Identifier across multiple Events and Commits.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-298
- `design-notes/10-event-and-synchronisation-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-232

### Title

Correlation does not replace Event or Commit identity

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Correlation Identifier **MUST NOT** replace an Event Identifier or Commit Identifier.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-300
- `design-notes/10-event-and-synchronisation-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-233

### Title

Causation reference

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An Event or Repository operation **MAY** reference the Event that caused it.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-301
- `design-notes/10-event-and-synchronisation-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-234

### Title

Known causation declaration

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Event or operation **SHOULD** declare its causation reference where the cause is known.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-304
- `design-notes/10-event-and-synchronisation-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-235

### Title

Synchronisation audit record

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Provider or client **MAY** record:

1. Synchronisation start;
2. source Repository Head;
3. target Repository Head;
4. Commits applied;
5. Records refreshed;
6. Blobs transferred;
7. conflicts;
8. result; and
9. completion time.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-305
- `design-notes/10-event-and-synchronisation-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-291`: Approval-to-publication example is non-normative remains non-normative.
- `REM-10-295`: Automation-loop context is non-normative remains non-normative.
- `REM-10-299`: Correlation examples and uses are non-normative remains non-normative.
- `REM-10-302`: Causation JSON is non-normative remains non-normative.
- `REM-10-303`: Causation benefits are non-normative rationale remains non-normative.
- `REM-10-306`: Synchronisation-audit contexts are non-normative remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-290–306` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions and qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 96–100; `REM-10-290–306`.
- Numbering: `REL-EVT-225–235`, continuous after `REL-EVT-224`.
- Normative entries: 11; accounted non-normative or deferred entries: 6.
- Statements preserve source modals, lists, conditions and qualifications.
- Provisional classifications, if present, remain visibly marked.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 20 keeps operational signals subordinate to canonical Repository truth and explicit authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 21 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 21 — Receipts, Failures, Forks and Recovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines processing receipts, failure Events, fork detection, canonical recovery and Synchronisation resumption.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 101–105 and `REM-10-307–317`. Section 106 and later Blob Synchronisation requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-236

### Title

Synchronisation receipt claim evidence

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Synchronisation receipt **MUST** be treated as evidence of what the consumer claims to have synchronised.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-308
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-237

### Title

Synchronisation-failure report

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Synchronisation failure **SHOULD** report:

1. last verified Repository Head;
2. expected target Repository Head;
3. missing Commits;
4. invalid signatures;
5. unavailable Blobs;
6. Schema failures;
7. authority failure; and
8. retry status.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-309
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-238

### Title

No verified-head advancement beyond verification

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A consumer **MUST NOT** advance its recorded verified Repository Head beyond the last successfully verified Commit.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-310
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-239

### Title

Fork-safe Synchronisation handling

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

If a consumer encounters a Repository fork, it **MUST**:

1. stop linear canonical Synchronisation;
2. preserve both branch references;
3. report the fork;
4. avoid silently selecting a branch; and
5. await canonical resolution.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-311
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-240

### Title

Synchronisation after Resolution Commit

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

After a valid Resolution Commit, Synchronisation **MAY** resume from the resolved branch.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-312
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-241

### Title

Post-recovery client Synchronisation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

After Relay Identity recovery, a client **MUST**:

1. refresh the Identity Document;
2. validate replacement keys;
3. identify the recognised Repository Head;
4. discard or quarantine invalid branch updates;
5. revalidate its Permission Grant; and
6. resume from the recovery state.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-313
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-242

### Title

Recovery Event priority

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Recovery Events **SHOULD** receive high delivery priority.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-314
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-243

### Title

Schema retrieval before Record application

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A consumer **MAY** retrieve a new Schema before applying a Record change that depends on that Schema.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-315
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-244

### Title

Schema references in Event or Commit

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An Event or Commit **MAY** reference:

1. Schema Identifier;
2. Schema revision; and
3. Schema hash.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-316
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-245

### Title

Schema-dependent Record processing

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

For a newly referenced Schema, the consumer **SHOULD**:

1. retrieve the Schema from a verified source;
2. verify its integrity;
3. validate the Record; and
4. preserve the Record if the Schema is unsupported.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-317
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-307`: Synchronisation receipt is non-normative example remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-307–317` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions and qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 101–105; `REM-10-307–317`.
- Numbering: `REL-EVT-236–245`, continuous after `REL-EVT-235`.
- Normative entries: 10; accounted non-normative or deferred entries: 1.
- Statements preserve source modals, lists, conditions and qualifications.
- Provisional classifications, if present, remain visibly marked.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 21 keeps operational signals subordinate to canonical Repository truth and explicit authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 22 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 22 — Blob Synchronisation, Rate Limits and Backpressure

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Blob Synchronisation, availability boundaries, rate limits, throttling, backpressure and bounded delivery behaviour.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 106–110 and `REM-10-318–332`. Section 111 and later retention-recovery requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-246

### Title

Blob-reference change indication

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Record Event **MAY** indicate that a Blob reference changed.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-318
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-247

### Title

Blob retrieval policy

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A consumer **MAY** retrieve Blobs:

1. immediately;
2. lazily on demand;
3. according to size policy;
4. according to media type; or
5. according to storage limits.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-319
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-248

### Title

Record and Blob Synchronisation state

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Synchronisation state **SHOULD** distinguish:

1. a synchronised Record;
2. a pending Blob;
3. a verified Blob; and
4. an unavailable Blob.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-320
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-249

### Title

No normal large-Blob Event embedding

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Large Blobs **SHOULD NOT** normally be embedded directly in Event payloads.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-321
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-250

### Title

Large-Blob Event reference metadata

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Event referencing a large Blob **SHOULD** provide:

1. Blob Identifier;
2. size;
3. media type;
4. authorised retrieval method; and
5. integrity hash.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-322
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-251

### Title

Resumable verifiable Blob transfer

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Blob transfer **SHOULD** support resumption and verification.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-323
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-252

### Title

Rate-limited Event operations

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An Event Source **MAY** rate-limit:

1. Subscription creation;
2. pull requests;
3. Replay;
4. webhook retries; and
5. high-volume public Event Streams.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-324
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-253

### Title

Rate-limit disclosure and revocation boundary

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Event rate limits **SHOULD** be disclosed and **MUST NOT** prevent security-critical revocation enforcement.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-325
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-254

### Title

Responsible Application delivery use

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** use Event batching and incremental Synchronisation responsibly.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-326
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-255

### Title

Backpressure controls

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

The Event-delivery system **MAY** support:

1. Acknowledgement windows;
2. maximum in-flight Events;
3. pause and resume;
4. batch-size controls;
5. pull mode; and
6. lag reporting.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-328
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-256

### Title

No silent Event discard without Gap

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

An Event Source **SHOULD NOT** silently discard Events without exposing a Gap condition.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-329
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-257

### Title

Persistent-lag inspection

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The user or operator **SHOULD** be able to inspect persistent subscriber lag.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-332
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-327`: Subscriber-processing limitation is non-normative context remains non-normative.
- `REM-10-330`: Subscriber-lag report is non-normative remains non-normative.
- `REM-10-331`: Subscriber-lag causes are non-normative examples remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-318–332` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions and qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 106–110; `REM-10-318–332`.
- Numbering: `REL-EVT-246–257`, continuous after `REL-EVT-245`.
- Normative entries: 12; accounted non-normative or deferred entries: 3.
- Statements preserve source modals, lists, conditions and qualifications.
- Provisional classifications, if present, remain visibly marked.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 22 keeps operational signals subordinate to canonical Repository truth and explicit authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 23 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 23 — Retention Recovery, Multi-Source Coordination and Consistency

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines retention-gap recovery, multi-source coordination, duplicate suppression, consistency checks and canonical convergence.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 111–115 and `REM-10-333–349`. Section 116 and later notification and correction requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-258

### Title

Retention-exceeded resynchronisation status

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

When subscriber lag exceeds Event-retention limits, the Event Source **SHOULD** report that the requested Event Cursor is unavailable and canonical resynchronisation is required.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-333
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-259

### Title

Retention-exceeded recovery sources

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

After Event-retention limits prevent cursor continuation, the subscriber **SHOULD** use:

1. the latest Snapshot;
2. Commit history;
3. collection Synchronisation; or
4. migration mapping.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-334
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-260

### Title

Multi-Provider Event domains

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Separate Providers **MAY** emit Events for:

1. Relay Identity;
2. Repository;
3. Vault;
4. Blobs; and
5. Permissions.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-337
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-261

### Title

Multi-source authority metadata

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Each Event Source **MUST** have:

1. a clear authority domain;
2. a separate Event Cursor;
3. separate signing keys;
4. a discoverable Delivery Endpoint; and
5. defined Event Types.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-338
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-262

### Title

No universal Provider-stream assumption

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** assume that Relay uses one universal Provider Event Stream.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-339
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-263

### Title

No required global distributed transaction

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay v0.1 **SHOULD NOT** require one global distributed transaction across all Services.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-341
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-264

### Title

Attributable cross-source reconciliation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Each Event Source **MUST** emit attributable Events, and participating systems **MUST** reconcile cross-source workflows through canonical state and workflow identifiers.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-342
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-265

### Title

Derived-system eventual consistency

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Derived systems **MAY** be eventually consistent.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-343
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-266

### Title

Canonical-before-derived update

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Canonical Repository state **MAY** update before derived systems reflect the change.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-345
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-267

### Title

Material stale-state disclosure

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** disclose stale or delayed derived state where materially relevant.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-346
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-268

### Title

Strong-consistency operations

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Stronger consistency **MUST** apply to:

1. Repository Commit acceptance;
2. Permission Grant revocation;
3. migration activation;
4. key rotation; and
5. fork resolution.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-347
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-269

### Title

Direct authoritative enforcement

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

The authoritative Service **MUST** directly enforce each strong-consistency operation.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-348
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-270

### Title

Eventual delivery cannot weaken security decision

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

Eventual Event delivery **MUST NOT** weaken a canonical security decision.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-349
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-335`: Resynchronisation message is non-normative remains non-normative.
- `REM-10-336`: Unbundled architecture is non-normative context remains non-normative.
- `REM-10-340`: Cross-source workflow is non-normative context remains non-normative.
- `REM-10-344`: Eventually consistent systems are non-normative examples remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-333–349` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions and qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 111–115; `REM-10-333–349`.
- Numbering: `REL-EVT-258–270`, continuous after `REL-EVT-257`.
- Normative entries: 13; accounted non-normative or deferred entries: 4.
- Statements preserve source modals, lists, conditions and qualifications.
- Provisional classifications, if present, remain visibly marked.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 23 keeps operational signals subordinate to canonical Repository truth and explicit authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 24 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 24 — Notifications, Privacy, Event Correction and Cancellation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines notification boundaries, privacy protection, Event correction, cancellation semantics and canonical re-evaluation.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 116–120 and `REM-10-350–366`. Section 121 and later conformance-control requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-271

### Title

Protocol Event definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A protocol Event **MUST** be treated as structured system information.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-350
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-272

### Title

User notification definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A user notification **MUST** be treated as an Application-specific presentation.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-351
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-273

### Title

No prescribed notification experience

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

The Relay Protocol **SHOULD NOT** prescribe one user-notification experience.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-353
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-274

### Title

Sensitive content exclusion from generic push

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Applications **SHOULD NOT** include sensitive Record content in generic push-notification payloads.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-355
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-275

### Title

Event retention after Record deletion

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An Event **MAY** be retained for operational history after its underlying Record is deleted.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-357
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-276

### Title

Deleted-content minimisation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A retained Event **SHOULD** minimise content from the deleted Record.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-358
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-277

### Title

Retained deletion-Event fields

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A retained Event **MAY** preserve:

1. Event Identifier;
2. Event Type;
3. Record URI;
4. Commit;
5. occurrence time; and
6. deletion state.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-359
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-278

### Title

Event-retention privacy and legal policy

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Event retention **MUST** respect applicable privacy and legal policy.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-360
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-279

### Title

Correction Event

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

If an Event contains incorrect non-canonical metadata, the Event Source **MAY** issue a correction Event.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-361
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-280

### Title

No silent replacement where auditable

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

An original Event **SHOULD NOT** be silently replaced where auditability matters.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-362
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-281

### Title

Correction Event references

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A correction Event **SHOULD** reference:

1. the original Event Identifier;
2. corrected fields;
3. the correction reason; and
4. canonical confirmation.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-363
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-282

### Title

Pre-canonical Event cancellation

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A proposed or scheduled Event **MAY** be cancelled before the corresponding canonical action occurs.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-364
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-283

### Title

No cancellation of accepted canonical history

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

A canonical Event describing an accepted Repository change **SHOULD NOT** be cancelled or represented as though it never occurred.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-365
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-284

### Title

Reversal as new canonical Event

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A reversal of an accepted Repository change **SHOULD** be represented through a new canonical Event.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-366
- `design-notes/10-event-and-synchronisation-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-352`: Notification outcomes are non-normative examples remains non-normative.
- `REM-10-354`: Push-provider metadata exposure is non-normative context remains non-normative.
- `REM-10-356`: Generic push message is non-normative remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-350–366` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions and qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 116–120; `REM-10-350–366`.
- Numbering: `REL-EVT-271–284`, continuous after `REL-EVT-270`.
- Normative entries: 14; accounted non-normative or deferred entries: 3.
- Statements preserve source modals, lists, conditions and qualifications.
- Provisional classifications, if present, remain visibly marked.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 24 keeps operational signals subordinate to canonical Repository truth and explicit authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 25 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 25 — Conformance Controls and Required Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the Event and Synchronisation conformance controls and the operations required to exercise them.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 121–122 and `REM-10-367–404`. Section 123 Event invariants is deferred.

---

# 3. Requirements

---

## REL-EVT-285

### Title

Stable Event Identifiers

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** assign stable Event Identifiers.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-367
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-286

### Title

Source attribution preservation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** preserve Event Source attribution.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-368
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-287

### Title

Ordered stream cursors

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** support ordered Event Cursors within an Event Stream.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-369
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-288

### Title

Stream resumption

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** permit Event Stream resumption.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-370
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-289

### Title

Authenticated delivery

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** sign or authenticate Event delivery.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-371
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-290

### Title

Duplicate-safe processing

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** support duplicate-safe Event processing.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-372
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-291

### Title

Replay or canonical resynchronisation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** expose Event Replay or canonical resynchronisation.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-373
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-292

### Title

Revocation stops protected delivery

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** stop protected Event delivery after revocation.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-374
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-293

### Title

Canonical and derived Event distinction

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** distinguish canonical Events from derived Events.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-375
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-294

### Title

Gap-condition exposure

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** expose Gap conditions.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-376
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-295

### Title

Event-to-Commit references

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** preserve Event-to-Commit references where applicable.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-377
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-296

### Title

Required operation: Publish Repository Event

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing a Repository Event.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-378
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-297

### Title

Required operation: Publish Identity Event

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing a Relay Identity Event.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-379
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-298

### Title

Required operation: Publish Permission Grant Event

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing a Permission Grant Event.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-380
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-299

### Title

Required operation: Create Event Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to creating an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-381
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-300

### Title

Required operation: Authorise Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to authorising an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-382
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-301

### Title

Required operation: Filter Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to filtering an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-383
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-302

### Title

Required operation: Read Event Stream

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to reading an Event Stream.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-384
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-303

### Title

Required operation: Read Events after Cursor

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to reading Events after an Event Cursor.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-385
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-304

### Title

Required operation: Deliver Signed Webhook

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to delivering a signed webhook.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-386
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-305

### Title

Required operation: Acknowledge Delivery

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to acknowledging Event delivery.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-387
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-306

### Title

Required operation: Retry Failed Delivery

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to retrying failed Event delivery.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-388
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-307

### Title

Required operation: Detect Duplicate Event

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to detecting a duplicate Event.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-389
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-308

### Title

Required operation: Pause Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to pausing an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-390
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-309

### Title

Required operation: Resume Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to resuming an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-391
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-310

### Title

Required operation: Revoke Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to revoking an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-392
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-311

### Title

Required operation: Report Delivery Failure

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to reporting Event-delivery failure.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-393
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-312

### Title

Required operation: Request Event Replay

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to requesting Event Replay.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-394
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-313

### Title

Required operation: Report Cursor Gap

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to reporting an Event Cursor Gap.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-395
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-314

### Title

Required operation: Initiate Canonical Resynchronisation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to initiating canonical resynchronisation.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-396
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-315

### Title

Required operation: Retrieve Commits after Known Head

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to retrieving Commits after a known Repository Head.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-397
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-316

### Title

Required operation: Create Repository Snapshot

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to creating a Repository Snapshot.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-398
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-317

### Title

Required operation: Apply Incremental Change Set

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to applying an incremental Change Set.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-399
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-318

### Title

Required operation: Verify Synchronised Repository Head

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to verifying a synchronised Repository Head.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-400
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-319

### Title

Required operation: Detect Synchronisation Conflict

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to detecting a Synchronisation conflict.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-401
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-320

### Title

Required operation: Detect Repository Fork

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to detecting a Repository fork.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-402
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-321

### Title

Required operation: Produce Synchronisation Receipt

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to producing a Synchronisation receipt.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-403
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-322

### Title

Optional first-reference Firehose and Event encryption

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Public Firehose aggregation and encrypted Event payloads **MAY** remain optional in the first reference implementation.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-404
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- No non-normative, unresolved or non-modal provisional REM entries occur in this extraction range.

Open design questions remain unresolved. Non-modal provisional decisions remain recorded as provisional editorial evidence and are not converted into settled normative catalogue entries. No illustrative value, payload, endpoint, transport binding or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every settled normative or explicitly modal provisional identifier in `REM-10-367–404` appears in a Source field. Every non-normative, unresolved or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions, qualifications and provisional markers remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 121–122; `REM-10-367–404`.
- Numbering: `REL-EVT-285–322`, continuous after `REL-EVT-284`.
- Normative or explicitly modal provisional entries: 38; accounted non-normative, unresolved or non-modal provisional entries: 0.
- Statements preserve source modals, lists, conditions and qualifications.
- Explicitly modal provisional decisions remain visibly marked as provisional.
- Open questions and non-modal provisional decisions are not promoted to settled requirements.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 25 preserves verification and traceability while keeping unresolved and provisional material at its source-defined editorial strength.

This part is ready for founder review and later canonical assembly.

<!-- Part 26 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 26 — Event and Synchronisation Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the invariant constraints that must hold across Event publication, delivery, replay and Synchronisation.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Section 123 and `REM-10-405–419`. Section 124 compliance scenario is deferred.

---

# 3. Requirements

---

## REL-EVT-323

### Title

Event notification and canonical-state boundary

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Relay Event **MUST** be treated as a notification of canonical or derived state and **MUST NOT** automatically be treated as the canonical state itself.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-405
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-324

### Title

Retry Event Identifier continuity

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A retry of the same Event **MUST** retain the same Event Identifier.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-406
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-325

### Title

Duplicate-safe receiver invariant

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Event receivers **MUST** be able to process duplicate deliveries safely.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-407
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-326

### Title

Delivery authority invariant

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

Event delivery **MUST NOT** grant access beyond the subscriber's Permission Grant.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-408
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-327

### Title

Revocation delivery termination invariant

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Revoking a Permission Grant **MUST** terminate protected Event delivery under that Grant.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-409
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-328

### Title

Commit-caused Event reference invariant

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Repository Event caused by a Commit **MUST** reference that Commit or the corresponding Repository Head.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-410
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-329

### Title

Stream-scoped cursor ordering invariant

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An Event Cursor **MUST** order Events within its Event Stream and **MUST NOT** be assumed to order Events across all Relay Identities.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-411
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-330

### Title

Detectable missed-Event Gap invariant

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A missed-Event Gap **MUST** be detectable.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-412
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-331

### Title

Authorised canonical recovery invariant

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Expired Event history **MUST** be recoverable through canonical Repository Synchronisation where authorised.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-413
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-332

### Title

Migration stream-boundary invariant

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Provider migration **MUST** establish a clear boundary between source and destination Event Streams.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-414
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-333

### Title

No pre-acceptance success invariant

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

An Event **MUST NOT** announce successful canonical action before that action is accepted.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-415
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-334

### Title

Derived Event attribution invariant

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A derived Event **MUST** identify its producer and **MUST NOT** impersonate a Repository Event.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-416
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-335

### Title

Private metadata public-stream invariant

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

Private Event metadata **MUST NOT** be exposed through public Event Streams.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-417
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-336

### Title

Verified-state advancement invariant

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A synchronising client **MUST NOT** advance beyond its last verified canonical state.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-418
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-337

### Title

Fork interruption invariant

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Repository fork **MUST** interrupt ordinary linear Synchronisation until resolved.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-419
- `design-notes/10-event-and-synchronisation-model.md`, Section 123

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- No non-normative, unresolved or non-modal provisional REM entries occur in this extraction range.

Open design questions remain unresolved. Non-modal provisional decisions remain recorded as provisional editorial evidence and are not converted into settled normative catalogue entries. No illustrative value, payload, endpoint, transport binding or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every settled normative or explicitly modal provisional identifier in `REM-10-405–419` appears in a Source field. Every non-normative, unresolved or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions, qualifications and provisional markers remain source ordered.

---

# 6. Editorial QA

- Coverage: Section 123; `REM-10-405–419`.
- Numbering: `REL-EVT-323–337`, continuous after `REL-EVT-322`.
- Normative or explicitly modal provisional entries: 15; accounted non-normative, unresolved or non-modal provisional entries: 0.
- Statements preserve source modals, lists, conditions and qualifications.
- Explicitly modal provisional decisions remain visibly marked as provisional.
- Open questions and non-modal provisional decisions are not promoted to settled requirements.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 26 preserves verification and traceability while keeping unresolved and provisional material at its source-defined editorial strength.

This part is ready for founder review and later canonical assembly.

<!-- Part 27 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 27 — Compliance Scenario

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the normative obligations demonstrated by the end-to-end Event and Synchronisation compliance scenario.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Section 124 and `REM-10-420–440`. Sections 125–127 open questions, provisional decisions and core principle are deferred.

---

# 3. Requirements

---

## REL-EVT-338

### Title

Basic Event and Synchronisation compliance scenario

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A basic Event and Synchronisation implementation **SHOULD** pass the Section 124 compliance scenario.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-420
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-339

### Title

Initial verified Repository state

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** begin from a declared Repository Head that participating consumers can treat as the initial verified state.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-422
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-340

### Title

Distinct Application authority scopes

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate distinct Application authority scopes for public read and Event Subscription, and for Record update plus post and Permission Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-423
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-341

### Title

Scoped separate Subscription creation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate each Application creating a separate Subscription from a known Event Cursor, limited to its approved Event scope.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-424
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-342

### Title

Accepted Record update and Commit

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate an authorised Application update being accepted as a new canonical Commit.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-425
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-343

### Title

Commit-referenced update Event

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate the Repository publishing a Record-update Event referencing the accepted Commit and new Repository Head.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-426
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-344

### Title

Retry retains Event identity

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate a lost webhook Acknowledgement causing retry of the same Event with the same Event Identifier.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-427
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-345

### Title

Duplicate-safe Application processing

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate the Application recognising the retried Event and avoiding duplicate side effects.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-428
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-346

### Title

Offline cursor continuation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate an offline Application returning and requesting Events after its last acknowledged Event Cursor.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-429
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-347

### Title

Canonical refresh after offline period

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate the returning Application receiving intervening Events and refreshing the relevant canonical Records.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-430
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-348

### Title

Retention Gap reporting

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate an unavailable expired Event Cursor producing a reported Gap.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-431
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-349

### Title

Canonical recovery after retention Gap

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate recovery through a scoped Snapshot plus subsequent canonical Commits and verification of the resulting Repository Head.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-432
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-350

### Title

Immediate canonical Permission revocation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate the authorisation Service immediately enforcing Permission Grant revocation and emitting a revocation Event.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-433
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-351

### Title

Revoked Application capability termination

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that a revoked Application cannot obtain new tokens, submit Repository updates or receive protected Events.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-434
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-352

### Title

Revocation Event enforcement boundary

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that a revocation Event assists session cleanup but is not the only enforcement mechanism.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-435
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-353

### Title

Final source migration Event

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate the source Provider publishing a final Event containing the final Event Cursor, final Repository Head and destination Identity Document reference.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-436
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-354

### Title

Destination stream resubscription

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate an Application refreshing Identity resolution and subscribing to the destination Provider's Event Stream from the migration boundary.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-437
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-355

### Title

No migration-history replay as new activity

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that historical Events are not replayed as new activity after migration.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-438
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-356

### Title

Fork-safe Synchronisation pause

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that a non-descendant Repository Head causes Synchronisation to pause and a possible fork to be reported rather than silently applied.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-439
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-357

### Title

Basic Event and Synchronisation objective

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A basic implementation **SHOULD** complete the compliance scenario without duplicate side effects, silent Gaps, unauthorised delivery or confusion between Events and canonical state.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-440
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-10-421` — **Non-normative material:** **Non-normative Test Fixture:** Alice, Applications A and B, Providers A and B, the example Repository Heads, Event Cursors, Commit numbers, Record URI and Event Type strings illustrate roles and values only.

Open design questions remain unresolved. Non-modal provisional decisions remain recorded as provisional editorial evidence and are not converted into settled normative catalogue entries. No illustrative value, payload, endpoint, transport binding or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every settled normative or explicitly modal provisional identifier in `REM-10-420–440` appears in a Source field. Every non-normative, unresolved or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions, qualifications and provisional markers remain source ordered.

---

# 6. Editorial QA

- Coverage: Section 124; `REM-10-420–440`.
- Numbering: `REL-EVT-338–357`, continuous after `REL-EVT-337`.
- Normative or explicitly modal provisional entries: 20; accounted non-normative, unresolved or non-modal provisional entries: 1.
- Statements preserve source modals, lists, conditions and qualifications.
- Explicitly modal provisional decisions remain visibly marked as provisional.
- Open questions and non-modal provisional decisions are not promoted to settled requirements.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 27 preserves verification and traceability while keeping unresolved and provisional material at its source-defined editorial strength.

This part is ready for founder review and later canonical assembly.

<!-- Part 28 -->

# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 28 — Open Questions, Provisional Decisions and Core Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the final core Event principle while preserving unresolved questions and provisional v0.1 decisions without promoting them to settled protocol requirements.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 125–127 and `REM-10-441–472`. There are no later sections in the authoritative Event and Synchronisation design note.

---

# 3. Requirements

---

## REL-EVT-358

### Title

Additional signed webhooks

**Level:** Interoperability

**Normative Keyword:** **MAY**

**Editorial Status:** Provisional v0.1 decision; not settled permanent design

### Statement

**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Providers **MAY** additionally support signed webhooks.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-459
- `design-notes/10-event-and-synchronisation-model.md`, Sections 125–127

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-359

### Title

Deferrable encrypted private Event payloads

**Level:** Interoperability

**Normative Keyword:** **MAY**

**Editorial Status:** Provisional v0.1 decision; not settled permanent design

### Statement

**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that encrypted private Event payloads **MAY** be deferred beyond the first reference implementation.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-471
- `design-notes/10-event-and-synchronisation-model.md`, Sections 125–127

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-360

### Title

Event awareness with canonical proof

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Relay Events **MUST** tell authorised systems that canonical state has changed, while signed Repositories and Identity Documents **MUST** remain the authority that proves what changed.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-472
- `design-notes/10-event-and-synchronisation-model.md`, Sections 125–127

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-10-441` — **Unresolved open design question:** **Open Design Question:** Which Event transports SHOULD Relay v0.1 require?
- `REM-10-442` — **Unresolved open design question:** **Open Design Question:** Which representation SHOULD Event Cursors use?
- `REM-10-443` — **Unresolved open design question:** **Open Design Question:** What minimum Event retention SHOULD compliant Providers offer for public, Application and security Events?
- `REM-10-444` — **Unresolved open design question:** **Open Design Question:** SHOULD each Event be signed individually, or MAY a signed delivery batch be sufficient?
- `REM-10-445` — **Unresolved open design question:** **Open Design Question:** SHOULD encrypted Event payloads be included in Relay v0.1 or deferred?
- `REM-10-446` — **Unresolved open design question:** **Open Design Question:** How SHOULD partial clients verify collection completeness without downloading the full Repository State Root?
- `REM-10-447` — **Unresolved open design question:** **Open Design Question:** What exact mechanism SHOULD map a final source Event Stream position to a destination starting position?
- `REM-10-448` — **Unresolved open design question:** **Open Design Question:** SHOULD Relay define a standard public aggregation stream in v0.1?
- `REM-10-449` — **Unresolved open design question:** **Open Design Question:** Which Event Types SHOULD belong in the Relay core namespace?
- `REM-10-450` — **Unresolved open design question:** **Open Design Question:** Which Events MAY be safely coalesced, and which MUST always be delivered individually?
- `REM-10-451` — **Unresolved open design question:** **Open Design Question:** How SHOULD locally signed Pending Commits integrate with Event-driven multi-device Synchronisation?
- `REM-10-452` — **Unresolved open design question:** **Open Design Question:** SHOULD high-risk Relay Identity and revocation Events require delivery to an independently registered recovery channel?
- `REM-10-453` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that canonical Repository changes generate structured Events.
- `REM-10-454` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Events reference canonical Commits or objects.
- `REM-10-455` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Event Identifiers remain stable across retries.
- `REM-10-456` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes at-least-once Event delivery.
- `REM-10-457` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that receivers process Events idempotently.
- `REM-10-458` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Providers support a cursor-based pull interface.
- `REM-10-460` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Subscriptions are limited by Permission Grants.
- `REM-10-461` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that protected Subscriptions terminate after revocation.
- `REM-10-462` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Event Gaps are detectable.
- `REM-10-463` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that canonical Commit Synchronisation repairs missing Event history.
- `REM-10-464` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that one Event Stream has one ordered Event Cursor domain.
- `REM-10-465` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that cross-Repository Events have no universal total order.
- `REM-10-466` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that security-critical Events receive durable treatment.
- `REM-10-467` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that public and private Event Streams remain separate.
- `REM-10-468` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that migration establishes an explicit source and destination Event Stream boundary.
- `REM-10-469` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Repository Head remains the primary Synchronisation anchor.
- `REM-10-470` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that full public Firehose aggregation is optional.

Open design questions remain unresolved. Non-modal provisional decisions remain recorded as provisional editorial evidence and are not converted into settled normative catalogue entries. No illustrative value, payload, endpoint, transport binding or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every settled normative or explicitly modal provisional identifier in `REM-10-441–472` appears in a Source field. Every non-normative, unresolved or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions, qualifications and provisional markers remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 125–127; `REM-10-441–472`.
- Numbering: `REL-EVT-358–360`, continuous after `REL-EVT-357`.
- Normative or explicitly modal provisional entries: 3; accounted non-normative, unresolved or non-modal provisional entries: 29.
- Statements preserve source modals, lists, conditions and qualifications.
- Explicitly modal provisional decisions remain visibly marked as provisional.
- Open questions and non-modal provisional decisions are not promoted to settled requirements.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 28 preserves verification and traceability while keeping unresolved and provisional material at its source-defined editorial strength.

This part is ready for founder review and later canonical assembly.
