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
