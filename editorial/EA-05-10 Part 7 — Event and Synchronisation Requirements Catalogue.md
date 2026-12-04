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

A valid Provider signature ****MUST** NOT** be treated as automatically proving that the referenced canonical Record exists.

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

A duplicate Event ****SHOULD** NOT** cause duplicate canonical actions.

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

A positive transport Acknowledgement ****MUST** NOT** be treated as necessarily proving that the Application completed every downstream action.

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
