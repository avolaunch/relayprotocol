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
