# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 1 — Provider Foundations, Profiles and Compliance Levels

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Relay-compatible Provider foundations, behavioural compliance, profile scope, Full Relay Provider responsibilities and recognised compliance levels.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 1–5 and `REM-12-001–021`. Section 6 and later Provider Manifest requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-001

### Title

Relay-compatible Provider definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay-compatible Provider **MUST** be treated as a service operator that hosts or operates one or more Relay services while preserving the Controller's ability to replace that Provider without losing identity, Repository or Relationship continuity.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-001
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-002

### Title

Nominal indicators do not establish compliance

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Provider compliance **MUST NOT** be established merely by:

1. offering data export;
2. using Relay terminology;
3. publishing an API;
4. allowing third-party Applications;
5. claiming that users own their data; or
6. releasing some source code.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-002
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-003

### Title

Behavioural compliance condition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** be described as Relay-compatible only when its technical and operational behaviour satisfies the Provider Compliance Model.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-003
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-004

### Title

Provider usefulness and replaceability principle

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Provider **MUST** be useful while remaining replaceable.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-004
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-005

### Title

Provider Compliance Model purpose

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Provider Compliance Model **MUST** define the minimum obligations a service must satisfy before describing itself as Relay-compatible, Relay-compliant, a Relay Provider, a compatible Relay host or a portable Relay service.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-005
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-006

### Title

Nominal-portability failure modes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Provider compliance obligations **MUST** prevent nominal portability in which a Provider:

1. offers files but not operational migration;
2. retains exclusive identity authority;
3. uses proprietary identifiers;
4. strips unsupported Records;
5. blocks competing Applications;
6. prevents independent verification; or
7. continues controlling the identity after departure.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-006
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-007

### Title

Observable compliance evidence

**Level:** Conformance

**Normative Keyword:** **MUST NOT / MUST**

### Statement

Provider compliance **MUST** be demonstrated through observable behaviour and **MUST NOT** be established only through policy statements.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-007
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-008

### Title

Role-specific compliance profiles

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Provider compliance **MAY** apply to one or more declared service roles.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-008
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-009

### Title

Implemented-profile declaration

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** declare which compliance profiles it implements.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-010
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-010

### Title

No cross-profile compliance claim

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A service compliant only as a Blob Provider **MUST NOT** claim compliance with Repository or identity-hosting requirements.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-011
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-011

### Title

Full Relay Provider definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Full Relay Provider **MUST** be treated as a Provider that operates the minimum bundled service set required for the first reference implementation.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-012
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-012

### Title

Full Relay Provider bundled services

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Full Relay Provider **MUST** include:

1. Identity Document hosting;
2. Repository Service;
3. Authorisation Service;
4. Event Service;
5. Blob Service;
6. export;
7. migration; and
8. recovery support.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-013
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-013

### Title

Full Provider subcontractor permission

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A Full Relay Provider **MAY** use subcontractors.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-014
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-014

### Title

Full Provider retained compliance responsibility

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Full Relay Provider **MUST** remain responsible for compliance across its declared service when it uses subcontractors.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-015
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-02
- CI-03
- CI-08

---

## REL-PRV-015

### Title

Recognised compliance levels

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Relay v0.1 **MAY** recognise Self-declared, Test-validated, Independently verified and Certified compliance levels.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-016
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-PRV-016

### Title

Self-declared compliance definition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Self-declared compliance **MUST** mean that the Provider states it follows the specification but has not completed independent testing.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-017
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-PRV-017

### Title

Test-validated compliance definition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Test-validated compliance **MUST** mean that the Provider has passed the relevant automated conformance suite.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-018
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-PRV-018

### Title

Independently verified compliance definition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Independently verified compliance **MUST** mean that an approved independent party has tested the Provider's implementation.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-019
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-PRV-019

### Title

Certified compliance definition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Certified compliance **MUST** mean that the Provider has passed technical, operational and portability requirements defined by Relay governance.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-020
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-PRV-020

### Title

Compliance-level non-interchangeability

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Compliance-level labels **MUST NOT** be represented as interchangeable.

### Rationale

This requirement preserves observable, profile-accurate Provider compliance while maintaining Provider replaceability, Controller authority and independently verifiable behaviour.

### Source

- REM-12-021
- `design-notes/12-provider-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-12-009`: Identity Provider, Repository Provider, Authorisation Provider, Event Provider, Blob Provider, Migration Provider, Recovery Provider and Full Relay Provider remain illustrative possible compliance profiles.

The examples do not establish a final mandatory profile taxonomy beyond the separately defined Full Relay Provider requirements.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-12-001–021` appears in a Source field. The non-normative profile list remains accounted for outside catalogue numbering. Provider definition, observable compliance, replaceability, profile declarations, Full Relay Provider services, subcontractor responsibility and all four compliance levels remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 1–5; `REM-12-001–021`.
- Numbering: `REL-PRV-001–020`.
- Normative entries: 20; non-normative entries: 1.
- Observable technical and operational behaviour remains the basis of compliance.
- Compliance claims remain limited to declared profiles.
- Full Relay Providers retain compliance responsibility when using subcontractors.
- Compliance-level definitions remain distinct and non-interchangeable.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 1 establishes Provider usefulness and replaceability as complementary requirements without converting illustrative profile names into a settled mandatory taxonomy.

This part is ready for founder review and later canonical assembly.
