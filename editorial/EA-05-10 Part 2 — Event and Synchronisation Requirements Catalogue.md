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
