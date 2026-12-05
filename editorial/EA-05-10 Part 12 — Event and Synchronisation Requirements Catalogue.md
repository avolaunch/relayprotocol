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
