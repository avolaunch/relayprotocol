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
