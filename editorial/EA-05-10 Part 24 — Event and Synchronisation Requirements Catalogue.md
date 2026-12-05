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
