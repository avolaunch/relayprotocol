# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 4 — White-Box Boundaries, Reference Implementation and Reproducibility

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines white-box boundaries, reference implementation and reproducibility requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 16–20 and `REM-14-041–051`.

---

# 3. Requirements

---

## REL-TST-037

### Title

Optional white-box certification assessment

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A certification level **MAY** include optional white-box assessment of:

1. key handling;
2. internal role separation;
3. data retention;
4. access controls;
5. administrative tooling; and
6. incident processes.

### Rationale

This requirement preserves implementation diversity, isolated testing and reproducible evidence without creating a reference monoculture.

### Source

- REM-14-041
- `design-notes/14-conformance-testing-model.md`, Sections 16–20

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-038

### Title

Basic-conformance white-box boundary

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

White-box review **MUST NOT** be required for basic protocol conformance unless the applicable profile specifically includes it.

### Rationale

This requirement preserves implementation diversity, isolated testing and reproducible evidence without creating a reference monoculture.

### Source

- REM-14-042
- `design-notes/14-conformance-testing-model.md`, Sections 16–20

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-039

### Title

Reference implementation availability

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** maintain at least one reference implementation.

### Rationale

This requirement preserves implementation diversity, isolated testing and reproducible evidence without creating a reference monoculture.

### Source

- REM-14-043
- `design-notes/14-conformance-testing-model.md`, Sections 16–20

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-040

### Title

Reference implementation purposes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relay reference implementation **MUST** serve as:

1. an executable-specification aid;
2. a test-harness target;
3. an example implementation; and
4. an interoperability baseline.

### Rationale

This requirement preserves implementation diversity, isolated testing and reproducible evidence without creating a reference monoculture.

### Source

- REM-14-044
- `design-notes/14-conformance-testing-model.md`, Sections 16–20

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-041

### Title

No reference-implementation monoculture

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The Relay reference implementation **MUST NOT** become the only implementation against which other implementations can work.

### Rationale

This requirement preserves implementation diversity, isolated testing and reproducible evidence without creating a reference monoculture.

### Source

- REM-14-045
- `design-notes/14-conformance-testing-model.md`, Sections 16–20

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-042

### Title

Specification-and-test conformance authority

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

Conformance **MUST** be determined by the specification and official tests and **MUST NOT** require reproducing every internal choice of the reference server.

### Rationale

This requirement preserves implementation diversity, isolated testing and reproducible evidence without creating a reference monoculture.

### Source

- REM-14-046
- `design-notes/14-conformance-testing-model.md`, Sections 16–20

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-043

### Title

Test-harness actor roles

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

The test harness **SHOULD** be able to act as:

1. Controller;
2. Relay Identity;
3. Application;
4. source Provider;
5. destination Provider;
6. Resolver;
7. Event subscriber;
8. verifier; and
9. malicious or faulty peer.

### Rationale

This requirement preserves implementation diversity, isolated testing and reproducible evidence without creating a reference monoculture.

### Source

- REM-14-047
- `design-notes/14-conformance-testing-model.md`, Sections 16–20

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-044

### Title

Disposable test resources

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Conformance tests **SHOULD** use disposable:

1. Identities;
2. Repositories;
3. Applications;
4. handles;
5. keys;
6. Permission Grants;
7. Event subscriptions; and
8. Blobs.

### Rationale

This requirement preserves implementation diversity, isolated testing and reproducible evidence without creating a reference monoculture.

### Source

- REM-14-048
- `design-notes/14-conformance-testing-model.md`, Sections 16–20

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-045

### Title

No risk to real user data

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Conformance testing **MUST NOT** risk real user data.

### Rationale

This requirement preserves implementation diversity, isolated testing and reproducible evidence without creating a reference monoculture.

### Source

- REM-14-049
- `design-notes/14-conformance-testing-model.md`, Sections 16–20

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-046

### Title

Reproducible test-result inputs

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A test result **SHOULD** be reproducible from:

1. implementation version;
2. test-suite version;
3. profile;
4. configuration;
5. fixture set; and
6. environment assumptions.

### Rationale

This requirement preserves implementation diversity, isolated testing and reproducible evidence without creating a reference monoculture.

### Source

- REM-14-050
- `design-notes/14-conformance-testing-model.md`, Sections 16–20

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-047

### Title

Non-standard passing configuration disclosure

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A conformance report **SHOULD** identify any non-standard configuration used to pass.

### Rationale

This requirement preserves implementation diversity, isolated testing and reproducible evidence without creating a reference monoculture.

### Source

- REM-14-051
- `design-notes/14-conformance-testing-model.md`, Sections 16–20

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor or scenario creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-041–051` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-14-041–051`.
- Numbering: `REL-TST-037–047`, continuous after `REL-TST-036`.
- Normative entries: 11; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 4 preserves the source's conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
