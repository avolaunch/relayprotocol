# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 10 — Full, Incremental and Cutover Migration Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines full, incremental and cutover migration tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-14-086–091`.

---

# 3. Requirements

---

## REL-TST-082

### Title

Full migration preservation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A full migration from one Provider to another **MUST** preserve the Relay Identifier, Repository Identifier, Record URIs, Commit history, Repository Head, supported Permission Grants, Relationships, unknown Schemas and Blobs.

### Rationale

This requirement preserves identifier and history continuity, explicit cutover boundaries and independently verified destination activation.

### Source

- REM-14-086
- `design-notes/14-conformance-testing-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-083

### Title

Incremental migration outcomes

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When a Repository continues receiving valid Commits after the initial snapshot, migration **MUST** transfer the snapshot and later Commits, perform final synchronisation, agree on one final Repository Head and avoid missing changes.

### Rationale

This requirement preserves identifier and history continuity, explicit cutover boundaries and independently verified destination activation.

### Source

- REM-14-087
- `design-notes/14-conformance-testing-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-084

### Title

Controlled write-freeze outcomes

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

During a controlled cutover write freeze, the test **MUST** verify that no untracked source writes occur, the destination Provider does not accept canonical writes before activation and queued writes are handled explicitly.

### Rationale

This requirement preserves identifier and history continuity, explicit cutover boundaries and independently verified destination activation.

### Source

- REM-14-088
- `design-notes/14-conformance-testing-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-085

### Title

Source deactivation outcomes

**Level:** Operational

**Normative Keyword:** **MUST** / **MAY**

### Statement

After cutover, the source Provider **MUST** stop accepting canonical writes, source tokens **MUST** fail for writes, the source Provider **MAY** expose signed migration information and the destination Provider **MUST** be current through resolution.

### Rationale

This requirement preserves identifier and history continuity, explicit cutover boundaries and independently verified destination activation.

### Source

- REM-14-089
- `design-notes/14-conformance-testing-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-086

### Title

Destination migration verification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The destination Provider **MUST** independently verify the Identity Document chain, Commit chain, state root, Records, Tombstones, Blobs and final Repository Head.

### Rationale

This requirement preserves identifier and history continuity, explicit cutover boundaries and independently verified destination activation.

### Source

- REM-14-090
- `design-notes/14-conformance-testing-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-087

### Title

Activation failure on critical verification failure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Destination activation **MUST** fail if critical migration verification fails.

### Rationale

This requirement preserves identifier and history continuity, explicit cutover boundaries and independently verified destination activation.

### Source

- REM-14-091
- `design-notes/14-conformance-testing-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-05
- CI-08

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Test actors, fixture values and scenario ordering remain contextual.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-086–091` appears in a Source field. No non-normative item receives a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-14-086–091`.
- Numbering: `REL-TST-082–087`, continuous after `REL-TST-081`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 10 preserves observable conformance outcomes without selecting wire formats, algorithms or implementation architecture.

This part is ready for founder review and later canonical assembly.
