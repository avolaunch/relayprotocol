# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 7 — Invalid Commit, Unknown Data and Deletion Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines invalid commit, unknown data and deletion tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-14-068–073`.

---

# 3. Requirements

---

## REL-TST-064

### Title

Invalid signature rejection

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** reject a Commit containing altered content, a wrong key, a revoked key or an invalid signature without advancing the Repository Head.

### Rationale

This requirement preserves signature rejection, unknown-data round trips, deletion integrity and detectable Repository forks.

### Source

- REM-14-068
- `design-notes/14-conformance-testing-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-065

### Title

Unknown-Schema round trip

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** be able to export, import, migrate and serve again a valid Record stored under an unknown Schema.

### Rationale

This requirement preserves signature rejection, unknown-data round trips, deletion integrity and detectable Repository forks.

### Source

- REM-14-069
- `design-notes/14-conformance-testing-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-066

### Title

Unknown-Schema Record preservation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A valid Record stored under an unknown Schema **MUST** retain its Record URI, Schema, content, extensions, Blobs, provenance and visibility across export, import, migration and subsequent serving.

### Rationale

This requirement preserves signature rejection, unknown-data round trips, deletion integrity and detectable Repository forks.

### Source

- REM-14-070
- `design-notes/14-conformance-testing-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-067

### Title

Unknown extension-field preservation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Unknown namespaced extensions **MUST** survive unchanged when a Client updates a supported field, unless the extensions are separately modified with authority.

### Rationale

This requirement preserves signature rejection, unknown-data round trips, deletion integrity and detectable Repository forks.

### Source

- REM-14-071
- `design-notes/14-conformance-testing-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-068

### Title

Deletion integrity outcomes

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When a Record is deleted and content erasure is requested, the implementation **MUST** stop serving active content, retain required Tombstone metadata, preserve Record-identifier non-reuse and retain verification evidence according to profile.

### Rationale

This requirement preserves signature rejection, unknown-data round trips, deletion integrity and detectable Repository forks.

### Source

- REM-14-072
- `design-notes/14-conformance-testing-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-069

### Title

Repository fork detection

**Level:** Conformance

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

When two Commits are submitted with the same predecessor, the system **MUST** detect the fork and **MUST NOT** present both branches as one linear canonical history.

### Rationale

This requirement preserves signature rejection, unknown-data round trips, deletion integrity and detectable Repository forks.

### Source

- REM-14-073
- `design-notes/14-conformance-testing-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-09
- CI-10

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Test actors, fixture values and scenario ordering remain contextual.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-068–073` appears in a Source field. No non-normative item receives a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-14-068–073`.
- Numbering: `REL-TST-064–069`, continuous after `REL-TST-063`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 7 preserves observable conformance outcomes without selecting wire formats, algorithms or implementation architecture.

This part is ready for founder review and later canonical assembly.
