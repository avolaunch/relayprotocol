# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 6 — Identity Fork and Repository Core Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines identity fork and repository core tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-14-059–067`.

---

# 3. Requirements

---

## REL-TST-055

### Title

Identity fork response

**Level:** Conformance

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

When two Identity Documents are published from the same predecessor, the implementation **MUST** detect the conflict, **MUST NOT** silently choose one, **MUST** expose a resolution-conflict state and **MUST** restrict high-authority actions where required.

### Rationale

This requirement preserves detectable forks, verifiable Repository creation and atomic conflict-safe canonical history.

### Source

- REM-14-059
- `design-notes/14-conformance-testing-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-08
- CI-10

---

## REL-TST-056

### Title

Repository creation artefacts

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Repository creation test **MUST** create a Repository Identifier, Genesis Commit, initial Repository Head and association with the Relay Identity.

### Rationale

This requirement preserves detectable forks, verifiable Repository creation and atomic conflict-safe canonical history.

### Source

- REM-14-060
- `design-notes/14-conformance-testing-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-08
- CI-10

---

## REL-TST-057

### Title

Repository creation verification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

All identifiers and signatures produced by Repository creation **MUST** verify.

### Rationale

This requirement preserves detectable forks, verifiable Repository creation and atomic conflict-safe canonical history.

### Source

- REM-14-061
- `design-notes/14-conformance-testing-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-08
- CI-10

---

## REL-TST-058

### Title

Record lifecycle operations

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Record lifecycle test **MUST** perform create, read, update, delete and restore operations.

### Rationale

This requirement preserves detectable forks, verifiable Repository creation and atomic conflict-safe canonical history.

### Source

- REM-14-062
- `design-notes/14-conformance-testing-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-08
- CI-10

---

## REL-TST-059

### Title

Record lifecycle preservation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Across the Record lifecycle, an implementation **MUST** preserve the stable Record URI, version history, Commit references, Tombstone requirements and authority evidence.

### Rationale

This requirement preserves detectable forks, verifiable Repository creation and atomic conflict-safe canonical history.

### Source

- REM-14-063
- `design-notes/14-conformance-testing-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-08
- CI-10

---

## REL-TST-060

### Title

Stale-update conflict handling

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When an update targets a stale Record version, the implementation **MUST** reject the stale update or enter explicit conflict resolution.

### Rationale

This requirement preserves detectable forks, verifiable Repository creation and atomic conflict-safe canonical history.

### Source

- REM-14-064
- `design-notes/14-conformance-testing-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-08
- CI-10

---

## REL-TST-061

### Title

No silent stale overwrite

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A stale update **MUST NOT** silently overwrite a later Record version.

### Rationale

This requirement preserves detectable forks, verifiable Repository creation and atomic conflict-safe canonical history.

### Source

- REM-14-065
- `design-notes/14-conformance-testing-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-08
- CI-10

---

## REL-TST-062

### Title

Atomic rejection of invalid Commit

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

When one operation in a multi-operation Commit is invalid, the implementation **MUST** reject the entire Commit.

### Rationale

This requirement preserves detectable forks, verifiable Repository creation and atomic conflict-safe canonical history.

### Source

- REM-14-066
- `design-notes/14-conformance-testing-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-08
- CI-10

---

## REL-TST-063

### Title

No partial canonical state after atomic rejection

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A rejected multi-operation Commit **MUST NOT** leave partial canonical state.

### Rationale

This requirement preserves detectable forks, verifiable Repository creation and atomic conflict-safe canonical history.

### Source

- REM-14-067
- `design-notes/14-conformance-testing-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-08
- CI-10

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Test actors, fixture values and scenario ordering remain contextual.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-059–067` appears in a Source field. No non-normative item receives a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-14-059–067`.
- Numbering: `REL-TST-055–063`, continuous after `REL-TST-054`.
- Normative entries: 9; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 6 preserves observable conformance outcomes without selecting wire formats, algorithms or implementation architecture.

This part is ready for founder review and later canonical assembly.
