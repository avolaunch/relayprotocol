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
