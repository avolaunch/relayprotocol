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
