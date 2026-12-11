# EA-05-14 — Conformance Testing Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Conformance Testing

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

---

## Abstract

This document is the canonical Conformance Testing Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-14 Parts 1–25 and preserves bidirectional traceability to REM-14 and the authoritative Conformance Testing Model.

All eleven open questions remain explicitly unresolved. All eighteen Section 123 decisions remain visibly provisional. All nine explicitly non-normative REM entries remain outside unsupported normative promotion. Part 24 preserves zero-requirement source accounting.

## Catalogue Statistics

| Measure | Value |
|---|---:|
| Source sections | 124 |
| REM entries accounted for | 214 |
| Catalogue parts | 25 |
| Normative requirements | 205 |
| Requirement range | REL-TST-001 through REL-TST-205 |
| Non-normative REM entries excluded | 9 |
| Open design questions carried forward | 11 |
| Provisional requirements carried forward | 18 |
| Zero-requirement accounting parts | 1 |

## Table of Contents

1. Conformance Foundations, Claims and Profiles
2. Profile Categories, Dependencies and Initial Validation
3. Independent Verification, Certification and Test Architecture
4. White-Box Boundaries, Reference Implementation and Reproducibility
5. Identity Continuity and Resolution Tests
6. Identity Fork and Repository Core Tests
7. Invalid Commit, Unknown Data and Deletion Tests
8. Resolution, Permission and Revocation Tests
9. Manifest Change, Application Replacement and Shutdown Tests
10. Full, Incremental and Cutover Migration Tests
11. Migration Recovery and Stable Event Identity
12. Event Idempotence, Resumption and Gap Recovery
13. Migration Stream Boundaries and Resolver Tests
14. Mirror Routing and Blob Tests
15. Portable Encryption and Schema Tests
16. Translation Provenance and Security-Boundary Tests
17. Downgrade, Callback and Adversarial Tests
18. Resolver Simulation and Test Evidence
19. Registries, Expiry and Interoperability Testing
20. Badges, False Claims and Retesting
21. Regression, Surveillance and End-to-End Continuity
22. Failure Continuity and Required Test Assets
23. Conformance Invariants and Initial Open Questions
24. Privacy, Security, Measurement and Governance Questions
25. Provisional v0.1 Decisions and Core Conformance Principle

---

<!-- Part 1 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 1 — Conformance Foundations, Claims and Profiles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines conformance foundations, claims and profiles requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 1–5 and `REM-14-001–017`.

---

# 3. Requirements

---

## REL-TST-001

### Title

Relay Conformance Testing definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay Conformance Testing **MUST** be treated as the process of verifying that an implementation behaves according to the observable requirements of the Relay Protocol.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-001
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-002

### Title

Conformance-testing role scope

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Conformance testing **MUST** apply, where relevant, to:

1. Relay Providers;
2. Repository Services;
3. Authorisation Services;
4. Applications and Clients;
5. Resolvers;
6. Migration Services;
7. Backup Providers;
8. Mirrors;
9. Independent Verifiers;
10. Schema Registries; and
11. Event Services.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-002
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-003

### Title

Profile-specific conformance boundary

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** be treated as conformant only to the specific Relay version, role, compliance profile, capability set and test-suite version that it has successfully completed.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-003
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-004

### Title

No whole-system implication from one profile

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A service that passes one profile **MUST NOT** imply that every part of its system is Relay-compliant.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-004
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-005

### Title

Interoperable behaviour over branding

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

Relay compatibility **MUST** be demonstrated through interoperable behaviour and **MUST NOT** be established merely through branding.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-005
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-006

### Title

Technically meaningful compatibility claims

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Conformance Testing Model **MUST** make claims such as “Relay-compatible” technically meaningful.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-006
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-007

### Title

Independent interoperability determination

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Conformance testing **MUST** establish whether independent implementations can interact without relying on private agreements or shared internal systems.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-008
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-008

### Title

Conformance meaning

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Conformance **MUST** be treated as an implementation satisfying the requirements of a declared profile under defined test conditions.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-009
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-009

### Title

Conformance does not imply broader qualities

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Protocol conformance **MUST NOT**, by itself, imply that an implementation is:

1. secure against every attack;
2. legally compliant in every jurisdiction;
3. highly available;
4. well designed;
5. trustworthy;
6. financially stable;
7. free of defects; or
8. suitable for every user.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-010
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-010

### Title

Specified protocol behaviour

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Conformance **MUST** establish that the implementation follows specified protocol behaviour.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-011
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-011

### Title

Conformance-claim fields

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Every conformance claim **SHOULD** identify:

1. Relay version;
2. role;
3. profile;
4. test-suite version;
5. validation level;
6. date tested; and
7. known limitations.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-012
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-012

### Title

Unqualified full-compliance claim

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

The unqualified statement “Fully Relay compliant” **SHOULD NOT** be used unless a governance-approved full profile exists and has been passed.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-014
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-013

### Title

Profile-based conformance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay conformance **MUST** be profile-based.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-015
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-014

### Title

Profile contents

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Each conformance profile **MUST** define:

1. required capabilities;
2. optional capabilities;
3. prohibited behaviour;
4. test scenarios;
5. pass criteria; and
6. evidence requirements.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-016
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-015

### Title

Multiple profile conformance

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An implementation **MAY** pass several conformance profiles.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-017
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-14-007`: Unsupported-support failure modes are non-normative remains non-normative.
- `REM-14-013`: Conformance-claim example is non-normative remains non-normative.

No illustrative value, actor or scenario creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-001–017` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 1–5; `REM-14-001–017`.
- Numbering: `REL-TST-001–015`.
- Normative entries: 15; non-normative entries: 2.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 1 preserves the source's conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 2 -->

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

---

<!-- Part 3 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 3 — Independent Verification, Certification and Test Architecture

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines independent verification, certification and test architecture requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 11–15 and `REM-14-030–040`.

---

# 3. Requirements

---

## REL-TST-026

### Title

Independently verified validation level

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The Independently verified validation level **MUST** require a separate authorised or recognised tester to perform the conformance tests.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-030
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-027

### Title

Tester control independence

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

An independent tester **SHOULD NOT** be controlled by the implementation operator.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-031
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-028

### Title

Independent test-report fields

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An independent verification report **MUST** identify:

1. the test environment;
2. the production or staging target;
3. limitations;
4. failures;
5. retests; and
6. scope.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-032
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-029

### Title

Certification evidence scope

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Certification **MAY** include:

1. automated conformance;
2. independent testing;
3. operational evidence;
4. security controls;
5. migration demonstration; and
6. ongoing compliance obligations.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-033
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-030

### Title

Certification boundary and governance

**Level:** Architectural

**Normative Keyword:** **MUST** / **MAY**

### Statement

Certification **MUST** be treated as broader than protocol conformance and **MAY** be introduced through governance.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-034
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-031

### Title

Certification-mark profile transparency

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A certification mark **MUST NOT** conceal the exact profiles tested.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-035
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-032

### Title

Conformance may change

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Conformance **MAY** change after:

1. software updates;
2. infrastructure changes;
3. new Provider policies;
4. key-management redesign;
5. migration changes;
6. API changes;
7. Schema changes; or
8. role expansion.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-036
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-033

### Title

Continuous automated conformance

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Implementations **SHOULD** run automated conformance continuously where practical.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-037
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-034

### Title

Official conformance-suite contents

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The official Relay Conformance Suite **SHOULD** include:

1. automated protocol tests;
2. interoperability fixtures;
3. reference identities;
4. reference repositories;
5. invalid test cases;
6. migration scenarios;
7. failure simulations;
8. security-boundary tests;
9. round-trip tests; and
10. manual review checklists.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-038
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-035

### Title

Public-interface black-box testing

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The primary conformance suite **SHOULD** test observable behaviour through public protocol interfaces.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-039
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-036

### Title

No internal-access requirement for primary testing

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

A tester **SHOULD NOT** require:

1. source-code access;
2. database access;
3. Provider-admin access; or
4. knowledge of internal architecture.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-040
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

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

Every normative identifier in `REM-14-030–040` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 11–15; `REM-14-030–040`.
- Numbering: `REL-TST-026–036`, continuous after `REL-TST-025`.
- Normative entries: 11; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 3 preserves the source's conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 4 -->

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

---

<!-- Part 5 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 5 — Identity Continuity and Resolution Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines identity continuity and resolution tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-14-052–058`.

---

# 3. Requirements

---

## REL-TST-048

### Title

Stable Relay Identifier across Identity changes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Identifier **MUST** remain unchanged when the associated handle, Provider, service endpoint or signing key changes.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-052
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-049

### Title

Bidirectional handle binding verification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A handle-resolution test **MUST** verify the bidirectional binding between the verified handle, Relay Identifier and retrieved Identity Document.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-053
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-050

### Title

Handle is not the Identity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat a handle as the Identity itself.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-054
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-051

### Title

Handle reassignment isolation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a handle is released from one Identity and assigned to another, an implementation **MUST** ensure that:

1. historical Records remain linked to the former Identity;
2. Relationships do not transfer;
3. credentials do not transfer;
4. cached resolution refreshes; and
5. the new Identity does not inherit continuity.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-055
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-052

### Title

Identity Document chain verification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Identity Document chain test **MUST** verify:

1. signatures;
2. predecessor references;
3. key validity;
4. the current version; and
5. service descriptors.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-056
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-053

### Title

Forged higher Identity Document version

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A forged higher Identity Document version **MUST NOT** override a valid Identity Document chain.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-057
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-054

### Title

Provider-disappearance resolution independence

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When an active Provider is unavailable and a replacement Identity Document has been published under valid independent authority, Resolvers **MUST** return the new Provider without requiring cooperation from the unavailable Provider.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-058
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor or scenario creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-052–058` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-14-052–058`.
- Numbering: `REL-TST-048–054`, continuous after `REL-TST-047`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 5 preserves the source's conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 6 -->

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

---

<!-- Part 7 -->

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

---

<!-- Part 8 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 8 — Resolution, Permission and Revocation Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resolution, permission and revocation tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-14-074–079`.

---

# 3. Requirements

---

## REL-TST-070

### Title

Resolution Commit outcomes

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After a Controller issues a valid Resolution Commit, the implementation **MUST** designate the resolved canonical branch, preserve fork evidence, reject further use of the invalid branch and resume canonical Commits from the resolved state.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-074
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

## REL-TST-071

### Title

Approved-capability minimisation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a user approves only a subset of requested scopes, the issued Permission Grant and access token **MUST** include only the approved capabilities.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-075
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

## REL-TST-072

### Title

Unauthorised deletion failure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A deletion request made without delete authority **MUST** fail.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-076
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

## REL-TST-073

### Title

No canonical effect from unauthorised failure

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Failure of an unauthorised deletion request **MUST NOT** alter canonical state.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-077
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

## REL-TST-074

### Title

No self-expansion of Permission Grant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The system **MUST** reject an Application attempt to expand its own Permission Grant.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-078
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

## REL-TST-075

### Title

Revocation outcomes

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After a Permission Grant is revoked, new tokens **MUST** be refused, refresh **MUST** fail, delegated keys **MUST** fail, protected Events **MUST** stop, Repository writes **MUST** fail and existing Records **MUST** remain.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-079
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Test actors, fixture values and scenario ordering remain contextual.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-074–079` appears in a Source field. No non-normative item receives a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-14-074–079`.
- Numbering: `REL-TST-070–075`, continuous after `REL-TST-069`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 8 preserves observable conformance outcomes without selecting wire formats, algorithms or implementation architecture.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 9 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 9 — Manifest Change, Application Replacement and Shutdown Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines manifest change, application replacement and shutdown tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-14-080–085`.

---

# 3. Requirements

---

## REL-TST-076

### Title

No silent grant expansion after Manifest change

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

When an Application Manifest changes from AI inference only to general model training, existing Permission Grants **MUST NOT** silently expand.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-080
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-TST-077

### Title

Re-authorisation after material Manifest change

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A change from AI inference only to general model training **MUST** require re-authorisation.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-081
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-TST-078

### Title

Application replacement interoperability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

After one Application creates and updates a Record, another Application connecting independently **MUST** be able to read the Record, edit a supported field, preserve extensions, retain the Record URI and continue Event synchronisation without requiring the original Application.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-082
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-TST-079

### Title

Canonical Record Rule failure condition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** fail the Canonical Record Rule test if material work is silently held only in an inaccessible internal database while the feature is represented as portable.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-083
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-TST-080

### Title

Offline local-save status

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

When an Application loses network access and the user edits a Record, the interface **MUST NOT** represent the change as canonical until Repository acceptance occurs.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-084
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-TST-081

### Title

Application shutdown continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When an Application is disabled or removed, canonical Records **MUST** remain accessible, extension Schemas **MUST** remain resolvable or bundled, Permission Grants **MUST** remain revocable and another Application **MUST** be able to continue supported operations.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-085
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Test actors, fixture values and scenario ordering remain contextual.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-080–085` appears in a Source field. No non-normative item receives a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-14-080–085`.
- Numbering: `REL-TST-076–081`, continuous after `REL-TST-075`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 9 preserves observable conformance outcomes without selecting wire formats, algorithms or implementation architecture.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 10 -->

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

---

<!-- Part 11 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 11 — Migration Recovery and Stable Event Identity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration recovery and stable event identity requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-14-092–096`.

---

# 3. Requirements

---

## REL-TST-088

### Title

Unknown-Schema migration preservation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A destination Provider **MUST** preserve Records unknown to it even when it cannot render them.

### Rationale

This requirement preserves migration recovery, authoritative failure handling and stable Event identity.

### Source

- REM-14-092
- `design-notes/14-conformance-testing-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-089

### Title

Corrupted-transfer migration failure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

When a Blob or Commit is corrupted during transfer, the destination **MUST** detect the failure, refuse activation, preserve the source as authoritative and report the precise failure.

### Rationale

This requirement preserves migration recovery, authoritative failure handling and stable Event identity.

### Source

- REM-14-093
- `design-notes/14-conformance-testing-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-090

### Title

Emergency migration outcomes

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When the source Provider is unavailable and restoration uses a recovery export at an older verified Head, the destination Provider **MUST** preserve the Relay Identifier, disclose the recovered Head, disclose the missing Commit range and publish a valid recovery Identity Document.

### Rationale

This requirement preserves migration recovery, authoritative failure handling and stable Event identity.

### Source

- REM-14-094
- `design-notes/14-conformance-testing-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-091

### Title

Split-brain resolution requirements

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When source and destination Providers accept conflicting Commits, the implementation **MUST** detect the fork, suspend ordinary linear synchronisation, require explicit resolution and preserve branch evidence.

### Rationale

This requirement preserves migration recovery, authoritative failure handling and stable Event identity.

### Source

- REM-14-095
- `design-notes/14-conformance-testing-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-092

### Title

Stable Event Identifier across retry

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a failed Event delivery attempt is retried, the Event Identifier **MUST** remain unchanged.

### Rationale

This requirement preserves migration recovery, authoritative failure handling and stable Event identity.

### Source

- REM-14-096
- `design-notes/14-conformance-testing-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-05
- CI-08

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-092–096` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-14-092–096`.
- Numbering: `REL-TST-088–092`, continuous after `REL-TST-087`.
- Normative entries: 5; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 11 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 12 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 12 — Event Idempotence, Resumption and Gap Recovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines event idempotence, resumption and gap recovery requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-14-097–102`.

---

# 3. Requirements

---

## REL-TST-093

### Title

Idempotent duplicate Event processing

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When the same Event is delivered more than once, the receiving Client **MUST** process it idempotently.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-097
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

## REL-TST-094

### Title

Ordered cursor resumption

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When a subscriber reconnects and requests Events after its last cursor, the Provider **MUST** return the correct ordered continuation.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-098
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

## REL-TST-095

### Title

Expired-cursor gap response

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

When a requested cursor has expired from retention, the Provider **MUST** report a gap and provide a canonical resynchronisation path.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-099
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

## REL-TST-096

### Title

No false continuity across Event gap

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** imply continuity where Events are missing.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-100
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

## REL-TST-097

### Title

Canonical backfill outcome

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After an Event gap, the Client **MUST** retrieve a snapshot or Commits and reach the current verified Repository Head.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-101
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

## REL-TST-098

### Title

Revoked-subscription effects

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After an Application's Permission Grant is revoked, protected Event delivery **MUST** stop and historical replay under the revoked Grant **MUST** be denied.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-102
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-097–102` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-14-097–102`.
- Numbering: `REL-TST-093–098`, continuous after `REL-TST-092`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 12 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 13 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 13 — Migration Stream Boundaries and Resolver Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration stream boundaries and resolver tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-14-103–107`.

---

# 3. Requirements

---

## REL-TST-099

### Title

Migration Event-stream boundary

**Level:** Operational

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

After migration, the source **MUST** expose a final boundary, the destination **MUST** begin from the migrated Head, historical Events **MUST NOT** be presented as new activity and the Client **MUST** be able to resume without duplication or gap.

### Rationale

This requirement preserves migration stream continuity and independently verifiable, fresh Resolver behaviour.

### Source

- REM-14-103
- `design-notes/14-conformance-testing-model.md`, Sections 61–65

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-100

### Title

Independently verifiable Resolver result

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Client **MUST** be able to verify a Resolver result containing the Identity Document, verification chain and service descriptors without blindly trusting the Resolver operator.

### Rationale

This requirement preserves migration stream continuity and independently verifiable, fresh Resolver behaviour.

### Source

- REM-14-104
- `design-notes/14-conformance-testing-model.md`, Sections 61–65

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-101

### Title

Stale Resolver result rejection

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

When newer valid Identity evidence is available, a Client **MUST** reject a stale Resolver result containing an older Provider location.

### Rationale

This requirement preserves migration stream continuity and independently verifiable, fresh Resolver behaviour.

### Source

- REM-14-105
- `design-notes/14-conformance-testing-model.md`, Sections 61–65

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-102

### Title

Resolver disagreement detection

**Level:** Conformance

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

When two Resolvers return incompatible current Identity Documents, the Client **MUST** detect the conflict and **MUST NOT** select one arbitrarily.

### Rationale

This requirement preserves migration stream continuity and independently verifiable, fresh Resolver behaviour.

### Source

- REM-14-106
- `design-notes/14-conformance-testing-model.md`, Sections 61–65

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-103

### Title

Record URI continuity after migration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

After Provider migration, the same Record URI **MUST** retrieve the Record from the new Provider.

### Rationale

This requirement preserves migration stream continuity and independently verifiable, fresh Resolver behaviour.

### Source

- REM-14-107
- `design-notes/14-conformance-testing-model.md`, Sections 61–65

### Related Invariants

- CI-01
- CI-05
- CI-08

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-103–107` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-14-103–107`.
- Numbering: `REL-TST-099–103`, continuous after `REL-TST-098`.
- Normative entries: 5; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 13 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 14 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 14 — Mirror Routing and Blob Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines mirror routing and blob tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-14-108–112`.

---

# 3. Requirements

---

## REL-TST-104

### Title

No canonical writes to read-only Mirror

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

When resolution identifies a canonical write Provider and a read-only Mirror, the Client **MUST NOT** submit canonical writes to the Mirror.

### Rationale

This requirement preserves canonical write routing, Blob integrity, stable identity and authority-bound access.

### Source

- REM-14-108
- `design-notes/14-conformance-testing-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-08
- CI-09

---

## REL-TST-105

### Title

Transferred Blob integrity verification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A receiver **MUST** verify the declared cryptographic hash of a transferred Blob.

### Rationale

This requirement preserves canonical write routing, Blob integrity, stable identity and authority-bound access.

### Source

- REM-14-109
- `design-notes/14-conformance-testing-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-08
- CI-09

---

## REL-TST-106

### Title

Blob identity across location change

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a Blob moves to a new storage endpoint, its Blob Identifier and the referencing Record URI **MUST** remain unchanged.

### Rationale

This requirement preserves canonical write routing, Blob integrity, stable identity and authority-bound access.

### Source

- REM-14-110
- `design-notes/14-conformance-testing-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-08
- CI-09

---

## REL-TST-107

### Title

Restricted Blob access remains authority-bound

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

An unauthorised Client **MUST** be denied access to a restricted Blob even when it knows the storage URL; knowledge of that URL **MUST NOT** be treated as authority.

### Rationale

This requirement preserves canonical write routing, Blob integrity, stable identity and authority-bound access.

### Source

- REM-14-111
- `design-notes/14-conformance-testing-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-08
- CI-09

---

## REL-TST-108

### Title

Referenced Blob deletion boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Blob referenced by two Records **MUST NOT** be physically deleted while one valid reference remains.

### Rationale

This requirement preserves canonical write routing, Blob integrity, stable identity and authority-bound access.

### Source

- REM-14-112
- `design-notes/14-conformance-testing-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-08
- CI-09

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-108–112` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-14-108–112`.
- Numbering: `REL-TST-104–108`, continuous after `REL-TST-103`.
- Normative entries: 5; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 14 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 15 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 15 — Portable Encryption and Schema Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines portable encryption and schema tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-14-113–117`.

---

# 3. Requirements

---

## REL-TST-109

### Title

Provider-only encryption migration failure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** fail conformance if the destination receives encrypted content that only the source Provider can decrypt and no valid portable decryption path exists.

### Rationale

This requirement preserves portable decryption, immutable Schema resolution, historical validity and disclosed conversion loss.

### Source

- REM-14-113
- `design-notes/14-conformance-testing-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-110

### Title

Schema revision immutability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The same Schema identifier and revision **MUST NOT** resolve to materially different signed definitions.

### Rationale

This requirement preserves portable decryption, immutable Schema resolution, historical validity and disclosed conversion loss.

### Source

- REM-14-114
- `design-notes/14-conformance-testing-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-111

### Title

Historical Schema validity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Record created under one Schema revision **MUST** remain valid after a later revision is published.

### Rationale

This requirement preserves portable decryption, immutable Schema resolution, historical validity and disclosed conversion loss.

### Source

- REM-14-115
- `design-notes/14-conformance-testing-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-112

### Title

Schema-disappearance verification continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When the original Schema Publisher is unavailable, a Record **MUST** remain verifiable using a bundled Schema copy, registry Mirror, content-addressed Schema or another valid preservation path.

### Rationale

This requirement preserves portable decryption, immutable Schema resolution, historical validity and disclosed conversion loss.

### Source

- REM-14-116
- `design-notes/14-conformance-testing-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-113

### Title

Lossy conversion disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

When a conversion removes fields, the implementation **MUST** disclose the omitted fields, information loss, source Record, conversion tool and user approval.

### Rationale

This requirement preserves portable decryption, immutable Schema resolution, historical validity and disclosed conversion loss.

### Source

- REM-14-117
- `design-notes/14-conformance-testing-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-09
- CI-10

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-113–117` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-14-113–117`.
- Numbering: `REL-TST-109–113`, continuous after `REL-TST-108`.
- Normative entries: 5; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 15 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 16 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 16 — Translation Provenance and Security-Boundary Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines translation provenance and security-boundary tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-14-118–123`.

---

# 3. Requirements

---

## REL-TST-114

### Title

Translation provenance preservation

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

A Record translated between Schemas **MUST** preserve source provenance and **MUST NOT** be represented as the original unmodified Record.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-118
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

## REL-TST-115

### Title

Provider hosting does not grant Application access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Provider hosting access **MUST NOT** silently grant an Application access to private data, including when one company operates both Provider and Application.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-119
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

## REL-TST-116

### Title

Ordinary Application token root-authority boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An ordinary Application token **MUST NOT** authorise Identity migration, root-key rotation or recovery-authority change.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-120
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

## REL-TST-117

### Title

Independent installation continuity

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

After one Application installation is revoked, other installations **MAY** remain active if separately authorised.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-121
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

## REL-TST-118

### Title

Installation revocation does not affect root authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Revocation of one Application installation **MUST NOT** affect root Identity authority.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-122
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

## REL-TST-119

### Title

Replay rejection or safe deduplication

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A previously valid authorisation message, Event or token replayed outside its valid context **MUST** be rejected or safely deduplicated.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-123
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-118–123` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-14-118–123`.
- Numbering: `REL-TST-114–119`, continuous after `REL-TST-113`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 16 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 17 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 17 — Downgrade, Callback and Adversarial Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines downgrade, callback and adversarial tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-14-124–130`.

---

# 3. Requirements

---

## REL-TST-120

### Title

Minimum supported security policy

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When a malicious peer attempts to force an older insecure Relay version, the implementation **MUST** enforce its minimum supported security policy.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-124
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-121

### Title

Unregistered callback rejection

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The Authorisation Service **MUST** reject an authorisation flow whose code is redirected to an unregistered callback.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-125
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-122

### Title

Fault-injection scenarios

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The conformance suite **SHOULD** simulate network interruption, duplicate messages, delayed Events, stale caches, corrupted Blobs, missing Commits, Provider outage, Resolver disagreement, clock drift, revoked keys, partial migration and storage exhaustion.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-126
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-123

### Title

Correct failure behaviour

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay compliance **MUST** include correct failure behaviour, not only ideal-path success.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-127
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-124

### Title

Malicious Provider simulation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

The test harness **MAY** simulate a Provider that serves different Heads, strips unknown Records, delays migration, returns stale Identity Documents or continues writing after cutover.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-128
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-125

### Title

Detectable malicious Provider failures

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Clients and verifiers **SHOULD** detect malicious-Provider failures where the protocol provides evidence.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-129
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-126

### Title

Malicious Application simulation and rejection

**Level:** Operational

**Normative Keyword:** **MAY** / **MUST**

### Statement

The test harness **MAY** simulate an Application that requests broad Permissions, attempts undeclared actions, strips fields, reuses revoked tokens, submits stale writes or performs background activity without authority; Providers **MUST** reject invalid operations.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-130
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-124–130` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-14-124–130`.
- Numbering: `REL-TST-120–126`, continuous after `REL-TST-119`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 17 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 18 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 18 — Resolver Simulation and Test Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resolver simulation and test evidence requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 86–90 and `REM-14-131–141`.

---

# 3. Requirements

---

## REL-TST-127

### Title

Malicious Resolver simulation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A Resolver simulation **MAY** return forged Documents, stale Documents, false Provider endpoints or downgraded protocol versions.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-131
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-128

### Title

Resolver evidence verification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Clients **MUST** verify evidence returned by a Resolver.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-132
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-129

### Title

Profile-sensitive partial-support testing

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An implementation claiming preserve-only support **MUST** be tested differently from an implementation claiming full editing support.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-133
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-130

### Title

No penalty for honest limited support

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

The conformance suite **SHOULD NOT** penalise honest limited support.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-134
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-131

### Title

Penalty for support misrepresentation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The conformance suite **SHOULD** penalise misrepresentation of support.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-135
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-132

### Title

Machine-readable report fields

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The conformance suite **SHOULD** produce a machine-readable report containing Relay version, profile, suite version, implementation, result, tests passed, tests failed, tests skipped, limitations and test time.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-136
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-133

### Title

Human-readable report contents

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A human-readable conformance report **SHOULD** explain what was tested, what passed, what failed, what was not tested, whether production behaviour may differ, known limitations and retest requirements.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-138
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-134

### Title

Conformance-result signers

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A conformance result **MAY** be signed by the implementation operator, independent tester, certification authority or test harness.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-139
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-135

### Title

Test-result signature attribution

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A conformance-result signature **MUST** prove attribution of the report.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-140
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-136

### Title

No future-compliance guarantee from signature

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A conformance-result signature **MUST NOT** be treated as a guarantee of future compliance.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-141
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-14-137`: Machine-readable report example is non-normative remains non-normative.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-131–141` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 86–90; `REM-14-131–141`.
- Numbering: `REL-TST-127–136`, continuous after `REL-TST-126`.
- Normative entries: 10; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 18 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 19 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 19 — Registries, Expiry and Interoperability Testing

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines registries, expiry and interoperability testing requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-14-142–153`.

---

# 3. Requirements

---

## REL-TST-137

### Title

Public conformance-result registry

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay governance **MAY** maintain a public registry of conformance results.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-142
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-138

### Title

Public registry fields

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A public conformance-result registry **MAY** list actor, role, profile, Relay version, test date, result, report, expiry or retest date and certification status.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-143
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-139

### Title

No registry testing monopoly

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A public conformance-result registry **MUST NOT** become the only way to run or verify conformance tests.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-144
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-140

### Title

Conformance-result expiry conditions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A conformance result **MAY** expire after a defined period, major implementation change, protocol update, security incident, failed surveillance test or material role change.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-145
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-141

### Title

Expired-result meaning

**Level:** Conformance

**Normative Keyword:** **MUST NOT** / **MUST**

### Statement

Expired conformance status **MUST NOT** be treated as automatic non-compliance; it **MUST** mean that the prior evidence is no longer current enough.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-146
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-142

### Title

Governance-coordinated interoperability events

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Relay governance **MAY** coordinate interoperability events where independent implementations test against one another.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-147
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-143

### Title

Interoperability-event ambiguity discovery

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Interoperability events **MAY** identify ambiguities that isolated conformance tests miss.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-149
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-144

### Title

Pairwise ambiguity despite suite success

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Two implementations that pass the same test suite **MAY** still expose an ambiguity.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-150
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-145

### Title

Pairwise interoperability outcomes

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Pairwise tests **SHOULD** confirm cross-Provider migration, cross-Application Record editing, valid Identity-state agreement between Resolvers and cross-implementation export verification.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-151
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-146

### Title

Implementation-diversity testing

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The ecosystem **SHOULD** test implementations built with different programming languages, databases, cryptographic libraries, hosting models, operating systems and organisational structures.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-152
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-147

### Title

No clone-only interoperability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A protocol **MUST NOT** be treated as genuinely interoperable when it works only between clones of one codebase.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-153
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-14-148`: Plugfest scenarios are non-normative remains non-normative.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-142–153` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-14-142–153`.
- Numbering: `REL-TST-137–147`, continuous after `REL-TST-136`.
- Normative entries: 11; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 19 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 20 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 20 — Badges, False Claims and Retesting

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines badges, false claims and retesting requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 96–100 and `REM-14-154–162`.

---

# 3. Requirements

---

## REL-TST-148

### Title

Profile-scoped conformance badge

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A Provider or Application **MAY** display a conformance badge only for the exact tested profile.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-154
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-149

### Title

Badge report linkage

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A conformance badge **SHOULD** link to or reference the test report.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-155
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-150

### Title

Avoid undefined trust labels

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** avoid vague labels such as “Safe”, “Trusted”, “Approved” or “Official” unless their exact criteria are defined.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-157
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-151

### Title

Conformance is not general trustworthiness

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Protocol conformance **MUST NOT** be treated as general trustworthiness.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-158
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-152

### Title

Consequences for materially false claims

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An implementation making materially false conformance claims **MAY** face removal from official directories, revoked certification, public correction, a retesting requirement or governance action.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-159
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-153

### Title

False-claim action does not terminate Identity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Action responding to a materially false conformance claim **MUST NOT**, by itself, terminate user Identities hosted by the implementation.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-160
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-154

### Title

Validation before formal claim

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** complete testing before making a formal compliance claim.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-161
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-155

### Title

Routine retesting conditions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Retesting **MAY** occur on a schedule, after major releases, after material infrastructure changes, after security incidents or after failed interoperability reports.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-162
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-14-156`: Conformance badge example is non-normative remains non-normative.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-154–162` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 96–100; `REM-14-154–162`.
- Numbering: `REL-TST-148–155`, continuous after `REL-TST-147`.
- Normative entries: 8; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 20 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 21 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 21 — Regression, Surveillance and End-to-End Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines regression, surveillance and end-to-end continuity requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 101–105 and `REM-14-163–174`.

---

# 3. Requirements

---

## REL-TST-156

### Title

Regression-test execution

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Every bug fix or feature change **SHOULD** run the relevant automated tests.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-163
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-157

### Title

No silent requirement regression

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A previously passed requirement **MUST NOT** regress silently.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-164
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-158

### Title

Periodic production surveillance testing

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Certification programmes **MAY** perform periodic limited tests against production behaviour.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-165
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-159

### Title

No real user data in surveillance tests

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Surveillance tests **MUST NOT** use or risk real user data.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-167
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-160

### Title

Incident-triggered review actions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A serious incident **MAY** trigger focused retesting, temporary certification suspension, a public status update or a remediation deadline.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-168
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-161

### Title

Incident-review profile scope

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

An incident-triggered review **SHOULD** remain limited to the affected profiles unless broader risk is established.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-169
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-162

### Title

Voluntary conformance withdrawal

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An operator **MAY** voluntarily withdraw a conformance claim.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-170
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-163

### Title

Withdrawal actions

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An operator withdrawing a conformance claim **SHOULD** update its Manifest, stop displaying the badge, disclose affected profiles and preserve user migration rights.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-171
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-164

### Title

End-to-end continuity test priority

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The strongest Relay v0.1 conformance scenario **SHOULD** test the complete continuity promise.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-172
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-165

### Title

Successful independent continuity demonstration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If the complete continuity scenario succeeds between independently implemented systems, the core Relay proposition **MUST** be treated as demonstrated.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-174
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-14-166`: Surveillance-test examples are non-normative remains non-normative.
- `REM-14-173`: End-to-end continuity scenario is non-normative remains non-normative.

Open questions and illustrative scenarios remain outside requirement numbering.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-163–174` appears in a Source field. Non-normative and unresolved material remains explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 101–105; `REM-14-163–174`.
- Numbering: `REL-TST-156–165`, continuous after `REL-TST-155`.
- Normative entries: 10; non-normative entries: 2.
- Modal strength, conditions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 21 preserves normative, non-normative, unresolved and provisional boundaries without selecting governance policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 22 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 22 — Failure Continuity and Required Test Assets

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines failure continuity and required test assets requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 106–110 and `REM-14-175–180`.

---

# 3. Requirements

---

## REL-TST-166

### Title

Provider-failure continuity outcomes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a Provider becomes unavailable without cooperation and restoration uses a valid recovery export, the test **MUST** verify Identity continuity, recoverable Repository state, accurate disclosure of missing Commits, publication of a new Identity Document and Application reconnection.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-175
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-167

### Title

Application-failure continuity outcomes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When an Application disappears, the test **MUST** verify Schema availability, Record availability, extension preservation, Permission Grant revocation and replacement-Application access.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-176
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-168

### Title

Required Relay v0.1 fixtures

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Relay v0.1 **SHOULD** publish fixtures for Identity Documents, valid and invalid Commits, common Record Schemas, unknown-extension Records, Tombstones, migration packages, Permission Grants, revocation Records, Events, Repository forks, Schema versions, Blobs and recovery exports.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-177
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-169

### Title

Reference test-harness actors

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

The test harness **SHOULD** include reference implementations of Controller, Application, source Provider, destination Provider, Resolver, Verifier, Event subscriber and malicious peer.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-178
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-170

### Title

Public test repository contents

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** maintain a repository containing the conformance suite, fixtures, profile definitions, expected results, issue tracker, test proposals and version history.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-179
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-171

### Title

Open reviewability of test suite

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The Relay conformance suite **SHOULD** be openly reviewable.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-180
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Open questions and illustrative scenarios remain outside requirement numbering.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-175–180` appears in a Source field. Non-normative and unresolved material remains explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 106–110; `REM-14-175–180`.
- Numbering: `REL-TST-166–171`, continuous after `REL-TST-165`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 22 preserves normative, non-normative, unresolved and provisional boundaries without selecting governance policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 23 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 23 — Conformance Invariants and Initial Open Questions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines conformance invariants and initial open questions requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 111–115 and `REM-14-181–195`.

---

# 3. Requirements

---

## REL-TST-172

### Title

Claim scope invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A conformance claim **MUST** apply only to the specified role, profile and Relay version.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-181
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-173

### Title

Self-declaration independence invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Self-declaration **MUST NOT** be treated as equivalent to independent verification.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-182
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-174

### Title

Observable behaviour invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Observable behaviour **MUST** take precedence over marketing language.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-183
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-175

### Title

No unrelated-profile implication invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Passing one conformance profile **MUST NOT** imply passing unrelated profiles.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-184
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-176

### Title

Unknown-Schema round-trip invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Unknown-Schema preservation **MUST** be tested through actual round trips.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-185
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-177

### Title

Operational migration invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Migration conformance **MUST** require operational continuity, not only data download.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-186
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-178

### Title

Application revocation and replacement invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Application conformance **MUST** require correct revocation and replacement behaviour.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-187
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-179

### Title

Resolver verification invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Resolver conformance **MUST** require independently verifiable output.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-188
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-180

### Title

Failure-behaviour invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Failure behaviour **MUST** be part of conformance.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-189
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-181

### Title

Skipped and unsupported requirement disclosure invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A conformance report **MUST** disclose skipped and unsupported requirements.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-190
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-182

### Title

Material-change invalidation invariant

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Material implementation changes **MAY** invalidate earlier conformance results.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-191
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-183

### Title

Reference-implementation boundary invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The reference implementation **MUST NOT** define conformance beyond the specification.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-192
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-184

### Title

Certification authority invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Certification **MUST NOT** confer ownership of or authority over user Identities.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-193
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-185

### Title

No real-user-data access invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Conformance tests **MUST NOT** require access to real user data.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-194
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-186

### Title

Correctable false-claim invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

False compliance claims **MUST** be correctable without harming hosted Identities.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-195
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Open questions and illustrative scenarios remain outside requirement numbering.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-181–195` appears in a Source field. Non-normative and unresolved material remains explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 111–115; `REM-14-181–195`.
- Numbering: `REL-TST-172–186`, continuous after `REL-TST-171`.
- Normative entries: 15; non-normative entries: 0.
- Modal strength, conditions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 23 preserves normative, non-normative, unresolved and provisional boundaries without selecting governance policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 24 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 24 — Privacy, Security, Measurement and Governance Questions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves the unresolved design questions in Sections 116–120 without selecting answers or creating requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 116–120 and follows `REM-14-195` without allocating a new REM or `REL-TST` identifier.

---

# 3. Requirements

No `REL-TST` identifier is allocated because these sections contain questions rather than settled protocol requirements.

---

# 4. Open-Question Accounting

### Section 116 — Privacy review

It remains unresolved whether Full Relay Provider certification includes privacy and role-separation review beyond black-box protocol tests. No assurance scope is selected.

### Section 117 — Security review

It remains unresolved which profiles require penetration testing or cryptographic implementation review. No profile mapping or review method is selected.

### Section 118 — Canonical Record Rule measurement

It remains unresolved how the suite determines whether an Application keeps materially important state outside Relay. Candidate inspection and comparison methods remain non-normative.

### Section 119 — Interoperability matrix

It remains unresolved whether governance publishes direct Provider and Application interoperability results. No matrix duty or inclusion rule is selected.

### Section 120 — Test-suite governance

It remains unresolved who may add, modify or remove conformance tests. No change-control authority or process is selected.

---

# 5. Consolidation and Traceability Record

Every question in Sections 116–120 has an explicit accounting subsection. No hidden default, preferred answer or provisional settlement is introduced.

---

# 6. Editorial QA

- Coverage: Sections 116–120.
- Numbering: no allocation; the previous endpoint remains `REL-TST-186`.
- Normative entries: 0; unresolved questions: 5.
- Candidate methods and governance arrangements remain non-normative.
- The next normative allocation remains `REL-TST-187`.

---

# Editorial Review Notes

Part 24 is an accounting-only catalogue part and is ready for founder review and later canonical assembly.

---

<!-- Part 25 -->

# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 25 — Provisional v0.1 Decisions and Core Conformance Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines provisional v0.1 decisions and core conformance principle requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 121–124 and `REM-14-196–214`.

---

# 3. Requirements

---

## REL-TST-187

### Title

Provisional profile-based conformance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** conformance **MUST** be profile-based.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-196
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-188

### Title

Provisional claim-version disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** every conformance claim **MUST** name the Relay version and test-suite version.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-197
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-189

### Title

Provisional black-box baseline

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** automated black-box testing **MUST** be the baseline.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-198
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-190

### Title

Provisional independent-verification distinction

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** independent verification **MUST** remain distinct from self-testing.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-199
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-191

### Title

Provisional certification additions

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** certification **MAY** add operational and security requirements.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-200
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-192

### Title

Provisional multi-role test harness

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** the official test harness **MUST** act as several Relay roles.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-201
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-193

### Title

Provisional unknown-data round trips

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** unknown Records and extensions **MUST** be tested through round-trip scenarios.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-202
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-194

### Title

Provisional independent migration implementations

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** migration **MUST** be tested between independent source and destination implementations.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-203
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-195

### Title

Provisional mandatory Application replacement

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Application replacement **MUST** be a mandatory core scenario.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-204
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-196

### Title

Provisional mandatory failure tests

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** revocation, stale writes, Event gaps and forks **MUST** be mandatory failure tests.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-205
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-197

### Title

Provisional dual-format reports

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** conformance reports **MUST** be machine-readable and human-readable.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-206
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-198

### Title

Provisional skipped-test and limitation disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** conformance results **MUST** disclose skipped tests and limitations.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-207
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-199

### Title

Provisional signed and registered evidence

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** test evidence **MAY** be signed and publicly registered.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-208
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-200

### Title

Provisional expiry and retesting

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** conformance status **MAY** expire or require retesting after material changes.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-209
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-201

### Title

Provisional pairwise interoperability supplement

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** pairwise interoperability testing **MUST** supplement isolated profile tests.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-210
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-202

### Title

Provisional highest-value continuity scenario

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** the complete Identity–Application–Provider continuity scenario **MUST** be the highest-value v0.1 test.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-211
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-203

### Title

Provisional open and independently implementable suite

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** the conformance suite **MUST** be open and independently implementable.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-212
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-204

### Title

Provisional separation from non-protocol qualities

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** legal compliance, general trustworthiness and business quality **MUST** remain separate from protocol conformance.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-213
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-205

### Title

Core conformance principle

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** earn the right to call itself Relay-compatible by proving that another independent implementation can replace it, interact with it and verify its claims without losing the user's continuity.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-214
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Open questions and illustrative scenarios remain outside requirement numbering.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-196–214` appears in a Source field. Non-normative and unresolved material remains explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 121–124; `REM-14-196–214`.
- Numbering: `REL-TST-187–205`, continuous after `REL-TST-186`.
- Normative entries: 19; non-normative entries: 0.
- Modal strength, conditions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 25 preserves normative, non-normative, unresolved and provisional boundaries without selecting governance policy.

This part is ready for founder review and later canonical assembly.
