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
