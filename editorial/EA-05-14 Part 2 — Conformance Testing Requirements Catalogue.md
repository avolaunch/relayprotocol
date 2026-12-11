# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 2 — Profile Categories, Dependencies and Initial Validation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines profile categories, dependencies and initial validation requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 6–10 and `REM-14-018–029`.

---

# 3. Requirements

---

## REL-TST-016

### Title

Relay v0.1 profile categories

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay v0.1 **MAY** define:

1. Identity profiles for Identity Resolution Core, Identity Hosting Core, Identity Recovery and Handle Verification;
2. Repository profiles for Repository Read, Repository Write, Repository Verification, Repository Export and Repository Migration;
3. Application profiles for Read-only Client, Editing Client, Publishing Client, Local-first Client, AI Client and Automation Client;
4. Service profiles for Authorisation Service, Event Service, Blob Service, Resolver, Backup Provider, Mirror, Migration Service and Independent Verifier; and
5. combined profiles for Full Relay Provider and Full Relay Client.

### Rationale

This requirement preserves explicit profile scope, dependency transparency and distinct initial validation levels.

### Source

- REM-14-018
- `design-notes/14-conformance-testing-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-017

### Title

Initial minimum-core-profile priority

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

The first Relay reference implementation **SHOULD** prioritise:

1. Identity Resolution Core;
2. Repository Core;
3. Application Authorisation Core;
4. Repository Export;
5. Repository Migration;
6. Read-only Client;
7. Editing Client;
8. Event Synchronisation Core; and
9. Independent Verification.

### Rationale

This requirement preserves explicit profile scope, dependency transparency and distinct initial validation levels.

### Source

- REM-14-019
- `design-notes/14-conformance-testing-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-018

### Title

Central continuity test coverage

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The prioritised minimum core profiles **MUST** collectively test whether Identity, Records, Relationships and Application continuity survive replacement of both Provider and Application.

### Rationale

This requirement preserves explicit profile scope, dependency transparency and distinct initial validation levels.

### Source

- REM-14-020
- `design-notes/14-conformance-testing-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-019

### Title

Profile dependencies

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A conformance profile **MAY** depend on other conformance profiles.

### Rationale

This requirement preserves explicit profile scope, dependency transparency and distinct initial validation levels.

### Source

- REM-14-021
- `design-notes/14-conformance-testing-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-020

### Title

No migration claim without repository verification

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** claim migration conformance while failing repository-verification requirements.

### Rationale

This requirement preserves explicit profile scope, dependency transparency and distinct initial validation levels.

### Source

- REM-14-023
- `design-notes/14-conformance-testing-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-021

### Title

Machine-readable profile dependencies

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Profile dependencies **MUST** be machine-readable where possible.

### Rationale

This requirement preserves explicit profile scope, dependency transparency and distinct initial validation levels.

### Source

- REM-14-024
- `design-notes/14-conformance-testing-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-022

### Title

Self-tested validation level

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The Self-tested validation level **MUST** be treated as the operator running the official conformance suite and publishing the results.

### Rationale

This requirement preserves explicit profile scope, dependency transparency and distinct initial validation levels.

### Source

- REM-14-025
- `design-notes/14-conformance-testing-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-023

### Title

Self-testing is not independent verification

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Self-testing **MUST NOT** be treated as independent verification.

### Rationale

This requirement preserves explicit profile scope, dependency transparency and distinct initial validation levels.

### Source

- REM-14-027
- `design-notes/14-conformance-testing-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-024

### Title

Test-validated validation level

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The Test-validated validation level **MUST** require the implementation to pass the official automated suite in a reproducible environment.

### Rationale

This requirement preserves explicit profile scope, dependency transparency and distinct initial validation levels.

### Source

- REM-14-028
- `design-notes/14-conformance-testing-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-025

### Title

Test-validation evidence

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Test-validation evidence **MAY** include:

1. test logs;
2. a signed test report;
3. implementation version;
4. deployment fingerprint; and
5. test fixture versions.

### Rationale

This requirement preserves explicit profile scope, dependency transparency and distinct initial validation levels.

### Source

- REM-14-029
- `design-notes/14-conformance-testing-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-14-022`: Repository Migration dependency example is non-normative remains non-normative.
- `REM-14-026`: Self-testing uses are non-normative remains non-normative.

No illustrative value, actor or scenario creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-018–029` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 6–10; `REM-14-018–029`.
- Numbering: `REL-TST-016–025`, continuous after `REL-TST-015`.
- Normative entries: 10; non-normative entries: 2.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 2 preserves the source's conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
