# EA-05-12 — Provider Compliance Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Provider Compliance

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

---

## Abstract

This document is the canonical Provider Compliance Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-12 Parts 1–25 and preserves bidirectional traceability to REM-12 and the authoritative Provider Compliance Model.

All thirteen open questions remain explicitly unresolved. The Event-capability decision and all twenty-one Section 123 decisions remain visibly provisional. The seven non-compliant examples, Provider Alpha scenario and four non-requirement REM evidence entries remain outside unsupported normative promotion. Parts 22–24 preserve their zero-requirement source accounting.

## Catalogue Statistics

| Measure | Value |
|---|---:|
| Source sections | 124 |
| REM entries accounted for | 251 |
| Catalogue parts | 25 |
| Normative requirements | 247 |
| Requirement range | REL-PRV-001 through REL-PRV-247 |
| Non-requirement REM entries excluded | 4 |
| Open design questions carried forward | 13 |
| Provisional requirements carried forward | 22 |
| Zero-requirement accounting parts | 3 |

## Table of Contents

1. Provider Foundations, Profiles and Compliance Levels
2. Provider Manifest and Independent Identity Authority
3. Identity Continuity and Canonical Repository Authority
4. Repository Heads, History and Unknown-Data Preservation
5. Deletion Accuracy, Fork Safety and Standard Export
6. Export Availability, Verification and Encryption
7. Operational Migration Duties, Charges and Refusal
8. Recovery, Open Application Access and Permission Enforcement
9. Partial Approval, Revocation, Application Replacement and Event Availability
10. Event Correctness, Gap Recovery and Migration Boundaries
11. Blob Integrity, Portability, Access and Encryption
12. Transport, Key and Administrative Security
13. Incident Response, Recovery, Abuse Prevention and Role Separation
14. Data Minimisation, Confidentiality, Logging and Retention
15. Optional Processing, Availability, Backup and Data-Loss Disclosure
16. Provider Exit, Resilience, Policy and Rejection Transparency
17. Suspension, Moderation and Version Negotiation
18. Deprecation, Extensions and Conformance Environments
19. Conformance Reporting, Audit and Ownership Language
20. User Interfaces and Required Provider Operations
21. Provider Compliance Invariants
22. Non-Compliant Examples and Minimum-Profile Question
23. Recovery, Export, Pricing and Retention Questions
24. Encryption, Transparency, Certification and Suspension Questions
25. Provisional v0.1 Decisions and Core Provider Principle

---

<!-- Part 1 -->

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

<!-- Part 2 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 2 — Provider Manifest and Independent Identity Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider Manifest publication, Provider-independent Relay Identifiers, authorised Identity Document access, authority separation and an independent replacement-document authority path.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 6–10 and `REM-12-022–034`. Section 11 and later Identity-export requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-021

### Title

Signed versioned Provider Manifest

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Every compliant Provider **MUST** publish a signed, versioned Provider Manifest.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-022
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-022

### Title

Provider Manifest contents

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Provider Manifest **SHOULD** identify:

1. Provider Identity;
2. legal or accountable operator;
3. roles performed;
4. service endpoints;
5. supported Relay versions;
6. supported compliance profiles;
7. public keys;
8. jurisdictions;
9. data locations where relevant;
10. storage and size limits;
11. supported Schema behaviour;
12. migration capabilities;
13. recovery capabilities;
14. Event-retention policy;
15. export formats;
16. content-policy reference;
17. security contact;
18. incident endpoint;
19. service-status endpoint;
20. Manifest version; and
21. signature.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-023
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-023

### Title

Provider-independent Relay Identifier

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A compliant Provider **MUST NOT** make a Relay Identifier dependent on:

1. the Provider's domain;
2. an internal database key;
3. the Provider's account number;
4. the Provider's Application username;
5. a Provider-owned blockchain token; or
6. a proprietary Registry inaccessible to other implementations.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-026
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-024

### Title

Relay Identifier validity after Provider exit

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Identifier **MUST** remain valid after the Controller leaves the Provider.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-027
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-025

### Title

Authorised Identity Document access

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** allow authorised access to:

1. the current Identity Document;
2. required historical Identity Documents;
3. public keys;
4. service descriptors;
5. document version;
6. document integrity data;
7. migration status; and
8. identity state.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-028
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-026

### Title

No concealment of resolution or migration information

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** conceal information required for independent resolution or migration.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-029
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-027

### Title

Identity authority distinctions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish between:

1. Provider-account access;
2. ordinary authentication;
3. Repository signing;
4. root identity authority;
5. recovery authority; and
6. migration authority.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-030
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-028

### Title

Provider-account access authority limit

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Access to a Provider account **MUST NOT** automatically confer unrestricted identity authority.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-031
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-029

### Title

No sole Provider replacement-document authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** be the sole authority capable of publishing a replacement Identity Document.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-032
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-030

### Title

Provider-independent update path

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A compliant identity-hosting arrangement **MUST** support at least one Provider-independent authority path for publishing a replacement Identity Document.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-033
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

# 4. Non-Normative and Provisional Material Accounting

- `REM-12-024`: the Provider Manifest JSON object and its field names remain a non-normative serialisation example.
- `REM-12-025`: the exact Provider Manifest structure remains an unresolved **Provisional Design Boundary** and receives no ordinary requirement identifier.
- `REM-12-034`: Controller-held root authority, recovery key, trusted-device threshold, recovery quorum, independently controlled domain and external resolution authority remain non-normative examples of independent authority paths.

No Manifest encoding, Identifier syntax, update mechanism, recovery method or resolution topology is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-12-022–034` appears in a Source field. Both non-normative examples and the provisional structure boundary remain individually accounted for. All twenty-one recommended Manifest fields, six prohibited Identifier dependencies, eight authorised-access categories and six authority distinctions remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 6–10; `REM-12-022–034`.
- Numbering: `REL-PRV-021–030`.
- Normative entries: 10; non-normative entries: 2; provisional boundaries: 1.
- Manifest publication remains mandatory while Manifest contents retain recommendation strength.
- Relay Identifier continuity survives Provider departure.
- Provider-account access does not confer unrestricted Identity authority.
- At least one Provider-independent replacement-document authority path remains mandatory.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 2 preserves discoverable Provider capabilities and Provider-independent Identity authority without settling Manifest encoding or recovery topology.

This part is ready for founder review and later canonical assembly.

<!-- Part 3 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 3 — Identity Continuity and Canonical Repository Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Identity continuity export, secure key handling, Handle portability, protocol-level Identity termination, canonical Identifier preservation and authorised Repository changes.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 11–15 and `REM-12-035–048`. Section 16 and later Repository Head requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-031

### Title

Identity continuity export

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** allow the Controller to export identity metadata required for continuity, including:

1. Relay Identifier;
2. current Identity Document;
3. relevant document history;
4. public keys;
5. key-status metadata;
6. verified-Handle Records;
7. service descriptors;
8. recovery-configuration references;
9. identity-state information; and
10. verification data.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-035
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-032

### Title

Secure private-key export boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Private key material **MUST NOT** be exported insecurely.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-036
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-033

### Title

Handle and Identifier distinctions

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish between Provider-issued Handles, independently controlled Handles and the Relay Identifier.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-037
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-034

### Title

Provider-issued Handle departure behaviour

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A Provider-issued Handle **MAY** cease functioning after departure from the Provider.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-038
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-035

### Title

Handle loss is not identity loss

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** imply that loss of a Provider-issued Handle means loss of the Relay Identity.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-039
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-036

### Title

Temporary signed redirection

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Where policy permits, a Provider **SHOULD** support temporary signed redirection after migration.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-040
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-037

### Title

No identity termination from service events

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** terminate the underlying Relay Identity merely because:

1. the hosting account is closed;
2. payment ends;
3. the Provider suspends service;
4. the user changes Provider; or
5. the Provider discontinues a product.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-041
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-038

### Title

Provider service-relationship termination

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** terminate its service relationship.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-042
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-039

### Title

Protocol-level identity-termination authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Protocol-level identity termination **MUST** require valid Controller authority or another recognised legal and technical basis.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-043
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-040

### Title

Canonical Repository identifier preservation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** preserve:

1. Repository Identifier;
2. Record URIs;
3. collection names;
4. Record Keys;
5. Schema Identifiers; and
6. Commit Identifiers.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-044
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-041

### Title

No new canonical identifiers for migration

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Provider migration **MUST NOT** require new canonical identifiers.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-045
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-042

### Title

Authorised canonical changes only

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Repository Service **MUST** accept canonical changes only through valid authority.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-046
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-043

### Title

Commit and state validation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Repository Service **MUST** validate:

1. Commit structure;
2. expected Repository Head;
3. signatures;
4. key validity;
5. Permission Grant validity;
6. Schema validity; and
7. Repository-state constraints.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-047
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-044

### Title

No administrator changes outside authority path

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Provider administrators **MUST NOT** create or rewrite canonical user Records outside a recorded authority path.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-048
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

No export format, key-export mechanism, Handle syntax, redirect duration, legal termination rule, validation algorithm or administrator implementation is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-035–048` appears in a Source field. All ten Identity-export categories, three identity-reference categories, five service events that do not terminate Identity, six canonical Identifier categories and seven validation controls remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 11–15; `REM-12-035–048`.
- Numbering: `REL-PRV-031–044`.
- Normative entries: 14.
- Identity export preserves continuity without insecure private-key export.
- Provider-issued Handle loss remains distinct from Relay Identity loss.
- Provider service termination remains separate from protocol-level Identity termination.
- Migration preserves canonical Repository identifiers.
- Canonical changes and administrator actions require recorded valid authority.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 3 preserves replaceable Provider service without weakening Controller authority, Identifier continuity or canonical Repository acceptance.

This part is ready for founder review and later canonical assembly.

<!-- Part 4 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 4 — Repository Heads, History and Unknown-Data Preservation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines canonical Repository Head exposure, fork disclosure, Commit-history integrity, unknown Schema and extension preservation, and retained Record-version evidence.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 16–20 and `REM-12-049–060`. Section 21 and later deletion-accuracy requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-045

### Title

Canonical Repository Head exposure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** expose the current canonical Repository Head to authorised clients and verifiers.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-049
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-046

### Title

No incompatible canonical heads

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** serve multiple incompatible Repository Heads as one canonical state.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-050
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-047

### Title

Known fork disclosure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** disclose known fork conditions.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-051
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-048

### Title

Commit-history support for verification level

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** preserve enough Commit history and verification data to support its declared verification level.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-052
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-049

### Title

Commit-history integrity prohibitions

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT**:

1. reorder Commits;
2. silently remove accepted Commits;
3. rewrite Commit contents;
4. change signatures;
5. conceal known forks; or
6. fabricate historical ancestry.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-053
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-050

### Title

Unknown valid Schema preservation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Repository Provider **MUST** preserve unknown but structurally valid Schemas.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-054
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-051

### Title

Unknown Schema support classifications

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** classify an unknown Schema as fully supported, read-only, preserve-only or unsupported for rendering.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-055
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-052

### Title

No convenience-based unknown Schema discard

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** discard an unknown but structurally valid Schema merely because:

1. the Provider has no user interface for it;
2. the original Application is unavailable;
3. the Schema is commercially inconvenient; or
4. the Provider prefers another format.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-056
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-053

### Title

Unknown extension-field preservation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** preserve valid unknown extension fields during:

1. read and write operations;
2. export;
3. import;
4. backup;
5. migration; and
6. restoration.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-057
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-054

### Title

No silent extension removal

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** silently remove unsupported extensions when a Record is round-tripped through its API.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-058
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-055

### Title

Record-version preservation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** preserve Record-version information according to the declared history-retention profile.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-059
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-056

### Title

Minimum integrity evidence after erasure

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Where earlier content has been erased, a Provider **MUST** retain the minimum permitted integrity evidence, such as:

1. version number;
2. content hash;
3. deletion Commit;
4. Tombstone; and
5. authorising authority.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-060
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

The “such as” integrity-evidence items remain illustrative of permitted minimum evidence and do not select an exhaustive erasure format.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-049–060` appears in a Source field. Fork controls, declared verification levels, unknown-Schema support classification, round-trip extension preservation and minimum post-erasure integrity evidence remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-12-049–060`.
- Numbering: `REL-PRV-045–056`.
- Normative entries: 12.
- Canonical Repository Head exposure remains authorised-scope limited.
- Commit history remains adequate for the declared verification level.
- Unknown but structurally valid Schemas and fields survive operational round trips.
- Support classification permission does not weaken mandatory preservation.
- Post-erasure evidence remains minimum and permitted rather than a selected exhaustive format.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 4 preserves verifiable Repository continuity and lossless unknown-data handling without choosing support encodings, retention periods or erasure formats.

This part is ready for founder review and later canonical assembly.

<!-- Part 5 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 5 — Deletion Accuracy, Fork Safety and Standard Export

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines deletion-state accuracy, Repository-fork handling, independent-verification information, Provider-independent export and complete-export contents.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-12-061–070`. Section 26 and later export-completeness requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-057

### Title

Deletion-state distinction

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish between:

1. an active Record;
2. a hidden Record;
3. a logically deleted Record;
4. a content-erased Record;
5. a Provider-restricted Record;
6. a legally withheld Record; and
7. an unavailable Record.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-061
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-058

### Title

No display-based deletion claim

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** report content as deleted merely because the Provider has stopped displaying it.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-062
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-059

### Title

Repository-fork detection and reporting

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** detect and report Repository forks.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-063
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-060

### Title

No unsupported canonical-branch selection

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

During an unresolved fork, a Provider **MUST NOT** silently choose a canonical branch without a valid resolution basis.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-064
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-061

### Title

Fork-safety support

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** support:

1. read-only safety mode;
2. branch inspection;
3. Resolution Commit processing; and
4. Controller-authorised reconciliation.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-065
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-062

### Title

Independent-verification information exposure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** expose sufficient information for an independent verifier to check:

1. the Identity Document chain;
2. Commit ancestry;
3. Commit signatures;
4. Repository state;
5. Records;
6. Blobs;
7. export integrity; and
8. migration integrity.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-066
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-063

### Title

Provider-controlled dashboard insufficiency

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider-controlled dashboard alone **MUST NOT** be treated as independent verification.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-067
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-064

### Title

Provider-independent standard export

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** support a documented Provider-independent Relay export.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-068
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-065

### Title

No source-Provider dependency for export use

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A compliant Relay export **MUST NOT** require:

1. proprietary Provider software to read;
2. an active paid subscription to verify;
3. an Application-specific account;
4. access to undocumented internal APIs; or
5. continued operation of the source Provider.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-069
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-066

### Title

Complete-export contents

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A complete Relay export **MUST** include or validly reference:

1. the Relay Identifier;
2. the Repository Identifier;
3. Identity Document information;
4. Repository metadata;
5. the current Repository Head;
6. Commit history required by the declared profile;
7. Records;
8. Tombstones;
9. Blobs or a Blob manifest;
10. Schemas or verifiable Schema references;
11. Application Grant metadata required for continuity;
12. integrity data;
13. an export manifest; and
14. a completeness declaration.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-070
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

No deletion-state encoding, fork-resolution algorithm, verification interface, export serialisation or transport is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-061–070` appears in a Source field. All deletion states, fork controls, verifier inputs, prohibited export dependencies and complete-export content categories remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-12-061–070`.
- Numbering: `REL-PRV-057–066`.
- Normative entries: 10.
- Deletion remains distinct from display suppression.
- Unresolved forks cannot be silently canonicalised without valid resolution basis.
- Fork-safety capabilities retain recommendation strength.
- Provider-controlled dashboards alone do not establish independent verification.
- Complete exports retain declared-profile and continuity qualifications.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 5 makes deletion, canonicality and export completeness independently auditable without choosing fork resolution or export encoding.

This part is ready for founder review and later canonical assembly.

<!-- Part 6 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 6 — Export Availability, Verification and Encryption

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines export completeness declarations, request availability, proportionate controls, Provider Manifest disclosures, independent verification and secure encryption.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-12-071–081`. Section 31 and later operational-migration requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-067

### Title

Export completeness classification

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Every Relay export **MUST** state whether it is:

1. complete;
2. partial;
3. public-only;
4. metadata-only;
5. collection-limited;
6. date-limited; or
7. a recovery export.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-071
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-068

### Title

No false complete-export label

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** label a partial archive as a complete Relay export.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-072
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-069

### Title

Export request without unreasonable friction

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Controller **MUST** be able to request a Relay export without unreasonable friction.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-073
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-070

### Title

Proportionate export controls

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** apply proportionate export controls for:

1. fresh authentication;
2. private-data protection;
3. large-transfer preparation;
4. abuse prevention;
5. unpaid storage charges, where lawful; and
6. legal restrictions.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-074
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-071

### Title

No obstructive export delay or review

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** use artificial delay or unnecessary manual review to obstruct departure.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-075
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-072

### Title

Periodic export or backup support

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** support periodic exports or backup synchronisation.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-076
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-073

### Title

Provider Manifest export disclosure

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider Manifest **MUST** disclose:

1. whether on-demand export is supported;
2. rate limits;
3. the expected preparation method;
4. incremental-export support; and
5. recovery-export options.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-077
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-074

### Title

Independently verifiable export data

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Relay export **MUST** include enough data for an independent tool to verify:

1. Identity consistency;
2. Repository consistency;
3. Commit validity;
4. Record integrity;
5. Blob integrity;
6. export completeness; and
7. the declared Repository Head.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-078
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-075

### Title

Secure encryption support for sensitive exports

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Relay export containing restricted or private Records **MUST** support secure encryption.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-079
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-076

### Title

Prohibited sensitive-export delivery mechanisms

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** produce a sensitive Relay export through:

1. a publicly accessible URL;
2. an unencrypted email attachment;
3. a permanent reusable link; or
4. a weak shared password.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-080
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-077

### Title

Source-independent export decryption

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Controller **MUST** retain a usable way to decrypt a Relay export independently of the source Provider.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-081
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

No export transport, encryption algorithm, key format, rate limit, preparation interval or charging rule is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-071–081` appears in a Source field. All completeness classes, request controls, anti-obstruction rules, Manifest disclosures, verification inputs and prohibited sensitive-export delivery mechanisms remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-12-071–081`.
- Numbering: `REL-PRV-067–077`.
- Normative entries: 11.
- Partial archives cannot be labelled complete.
- Export controls remain proportionate, and unpaid-storage controls remain qualified by lawfulness.
- Periodic export and backup support retain recommendation strength.
- Sensitive exports require secure encryption and exclude all source-listed insecure delivery mechanisms.
- Controllers retain a source-Provider-independent decryption path.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 6 preserves practical export access and independent verification while leaving timing, transport, pricing and cryptographic mechanisms open.

This part is ready for founder review and later canonical assembly.

<!-- Part 7 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 7 — Operational Migration Duties, Charges and Refusal

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines operational migration, source and destination duties, migration charging boundaries and reasoned refusal.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-12-082–090`. Section 36 and later Migration Receipt requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-078

### Title

Operational migration support

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** support operational migration, not merely export, including:

1. destination authorisation;
2. Repository transfer;
3. Blob transfer or verified reference transfer;
4. integrity verification;
5. incremental synchronisation;
6. cutover;
7. Identity Document update;
8. source-write deactivation; and
9. transitional redirection, where supported.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-082
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-079

### Title

Source Provider migration duties

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Provider acting as a migration source **MUST**:

1. verify migration authority;
2. produce the required export;
3. expose the Migration Snapshot Head;
4. transfer or expose required data;
5. preserve changes created during transfer;
6. provide final synchronisation;
7. participate in final-head agreement;
8. stop accepting canonical writes after cutover; and
9. disclose residual-data retention.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-083
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-080

### Title

Destination Provider migration duties

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Provider acting as a migration destination **MUST**:

1. verify migration authority;
2. declare capabilities;
3. disclose unsupported features;
4. preserve unknown Schemas;
5. verify imported history;
6. verify Blobs;
7. confirm the final Repository Head;
8. avoid serving incomplete state as complete;
9. issue new operational credentials; and
10. activate only after valid cutover.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-084
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-081

### Title

No technical migration lock-in

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** make migration technically impossible as a retention mechanism.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-085
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-082

### Title

Permitted reasonable migration charges

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Reasonable migration charges **MAY** be permitted for:

1. very large data transfer;
2. physical media;
3. exceptional support; and
4. lawful outstanding obligations.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-086
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-083

### Title

Migration-charge disclosure

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** disclose migration charges.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-087
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-084

### Title

No artificial migration lock-in penalty

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

Migration charges **MUST NOT** function as an artificial lock-in penalty.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-088
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-085

### Title

Reasoned migration refusal

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Where a Provider cannot perform all or part of a migration, it **MUST** identify the reason.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-089
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-086

### Title

No avoidably generic migration refusal

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** give only a generic migration-refusal explanation where a more precise explanation can safely be provided.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-090
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

# 4. Non-Normative Material Accounting

Section 35’s legal prohibition, invalid authority, unresolved Identity compromise, destination incompatibility, active Repository fork, unavailable encryption key and temporary infrastructure failure remain illustrative possible refusal reasons.

The literal “Migration unavailable” text remains an example of an insufficient generic refusal, not a prescribed response string.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-082–090` appears in a Source field. Operational-migration components, source duties, destination duties, charging permission, charge disclosure, lock-in prohibition and refusal precision remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-12-082–090`.
- Numbering: `REL-PRV-078–086`.
- Normative entries: 9.
- Migration support remains operational rather than export-only.
- Source and destination duties retain their complete source-derived sets.
- Reasonable charges remain separate from mandatory disclosure and the lock-in-penalty prohibition.
- Refusal precision remains qualified by safe provision.
- No possible refusal reason becomes a mandatory or exhaustive ground.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 7 preserves operational cutover integrity and non-obstructive departure without choosing migration protocols, prices or refusal codes.

This part is ready for founder review and later canonical assembly.

<!-- Part 8 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 8 — Recovery, Open Application Access and Permission Enforcement

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Migration Receipt support, emergency restoration, recovery disclosure, compatible third-party Application access, first-party neutrality and Permission Grant enforcement.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-12-091–101`. Section 41 and later partial-approval requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-087

### Title

Migration Receipt support

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

The source and destination Providers **SHOULD** produce or support a Migration Receipt containing:

1. the source;
2. the destination;
3. migration scope;
4. the initial snapshot head;
5. the final Repository Head;
6. the verification result;
7. activation time;
8. the residual source-data policy;
9. Grant continuity status;
10. unsupported items; and
11. signatures.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-091
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-088

### Title

Emergency restoration support

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Full Relay Provider **MUST** support restoration from a verified recovery export or replica.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-092
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-089

### Title

Recovered-state disclosure

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Full Relay Provider **MUST** accurately disclose:

1. the last recovered Repository Head;
2. any missing Commit range;
3. any missing Blobs;
4. unresolved conflicts; and
5. the restored Identity state.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-093
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-090

### Title

No false continuity claim after loss

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** claim complete continuity where data was lost.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-094
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-091

### Title

Compatible third-party Application access

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** permit compatible third-party Applications to request access through documented interfaces.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-095
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-092

### Title

Permitted Application-access controls

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** require:

1. an Application Manifest;
2. security controls;
3. callback registration;
4. rate limits;
5. user approval;
6. abuse prevention; and
7. conformance with relevant protocol requirements.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-096
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-093

### Title

No first-party-only Application access

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** restrict Application access solely to its own first-party Applications.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-097
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-094

### Title

No undisclosed first-party protocol advantage

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider’s first-party Application **MUST NOT** receive hidden protocol access unavailable to equivalent third-party Applications, except for:

1. necessary Provider administration;
2. explicitly disclosed integrated-service features; and
3. security-sensitive internal operations that are not Application capabilities.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-098
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-095

### Title

Optional-feature distinction

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

Optional first-party features **MUST** remain distinguishable from mandatory hosting operations.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-099
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-096

### Title

Permission Grant enforcement dimensions

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** enforce Permission Grants according to:

1. resource;
2. action;
3. duration;
4. purpose, where technically enforceable;
5. installation;
6. user-present or background mode; and
7. revocation state.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-100
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-097

### Title

No broader access token than Grant

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** issue an access token broader than the approved Permission Grant.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-101
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

No Migration Receipt encoding, recovery transport, Application protocol, access-token format or Permission Grant representation is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-091–101` appears in a Source field. All Receipt fields, recovered-state disclosures, access-control permissions, neutrality exceptions and Permission Grant dimensions remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-12-091–101`.
- Numbering: `REL-PRV-087–097`.
- Normative entries: 11.
- Migration Receipt production or support retains recommendation strength.
- Emergency restoration and accurate loss disclosure remain mandatory for the qualified Provider role.
- Compatible third-party Applications can request access through documented interfaces.
- First-party neutrality retains all source-listed exceptions.
- Purpose enforcement remains qualified by technical enforceability.
- Access tokens cannot exceed approved Permission Grants.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 8 preserves migration evidence and open Application interoperability without standardising Receipt, token or Permission encodings.

This part is ready for founder review and later canonical assembly.

<!-- Part 9 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 9 — Partial Approval, Revocation, Application Replacement and Event Availability

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines partial scope approval, revocation effects, Application activity visibility, replacement-Application continuity and durable Event or incremental synchronisation support.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-12-102–111`. Section 46 and later Event-correctness requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-098

### Title

Partial scope approval

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

Where the Application and protocol profile support partial approval, a Provider **MUST** allow the Controller to approve a subset of requested scopes.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-102
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-099

### Title

No unrelated optional all-or-nothing approval

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** force all-or-nothing approval for unrelated optional capabilities.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-103
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-100

### Title

Post-revocation access cessation

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

After revocation, a Provider **MUST** stop:

1. issuing new access tokens;
2. renewing access;
3. accepting delegated-key operations;
4. sending protected Events;
5. allowing background access; and
6. accepting operations under the revoked Permission Grant.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-104
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-101

### Title

No Record deletion by Grant revocation

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

Revocation of a Permission Grant **MUST NOT** delete Records previously created through the Application.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-105
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-102

### Title

Application activity visibility

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** allow the Controller to inspect:

1. connected Applications;
2. granted scopes;
3. recent access;
4. recent Record changes;
5. background subscriptions;
6. active installations;
7. exports;
8. revocations; and
9. failed high-risk attempts.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-106
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-103

### Title

No creator-Application binding for canonical Records

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** bind canonical Records to the Application that created them.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-107
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-104

### Title

Compatible replacement-Application continuity

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

Another authorised compatible Application **MUST** be able to:

1. read supported Records;
2. update supported Records;
3. preserve unsupported Records;
4. continue Relationships; and
5. use stable Record URIs.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-108
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-105

### Title

Durable Event or incremental synchronisation support

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** support at least one durable Event or incremental synchronisation method.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-109
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-106

### Title

Provisional Relay v0.1 Event capabilities

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A compliant Provider **MUST** support:

1. cursor-based pull Events or Commit retrieval;
2. gap detection;
3. resumption; and
4. canonical backfill.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-110
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-107

### Title

Profile-qualified optional signed webhooks

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Signed webhook support **MAY** be optional for profiles that permit it.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-111
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

# 4. Non-Normative and Provisional Material Accounting

No non-normative REM entry occurs in this range.

`REL-PRV-106`, sourced from `REM-12-110`, retains its explicit **Provisional — Relay v0.1:** marker. No cursor encoding, Event format or webhook protocol is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-102–111` appears in a Source field. Partial-approval conditions, revocation effects, visibility categories, replacement capabilities, general Event support, provisional v0.1 capabilities and profile-qualified webhook optionality remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-12-102–111`.
- Numbering: `REL-PRV-098–107`.
- Normative entries: 10; explicitly provisional entries: 1.
- Partial approval remains conditional on Application and protocol-profile support.
- Revocation stops future access without deleting prior Records.
- Replacement continuity remains limited to authorised compatible Applications.
- General durable Event support remains separate from provisional v0.1 capabilities.
- Signed webhook optionality remains profile-qualified.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 9 preserves Application replaceability and recoverable Event access without settling cursor, Event or webhook wire formats.

This part is ready for founder review and later canonical assembly.

<!-- Part 10 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 10 — Event Correctness, Gap Recovery and Migration Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Event acceptance ordering, reference information, duplicate-safe retry, gap recovery, protected Event access and migration stream boundaries.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-12-112–121`. Section 51 and later Blob requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-108

### Title

No premature successful canonical Event

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** emit a successful canonical Event before the underlying operation is accepted.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-112
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-109

### Title

Repository Event references

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Repository Event **SHOULD** reference:

1. the canonical Commit;
2. the Repository Head;
3. the affected Record or Collection; and
4. a stable Event Identifier.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-113
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-110

### Title

Stable Event Identifier on retry

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Where Event delivery is retried, a Provider **MUST** retain the same Event Identifier.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-114
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-111

### Title

At-least-once delivery documentation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** document that Event delivery is at least once.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-115
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-112

### Title

Event-gap response and resynchronisation path

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

If requested Events are no longer available, a Provider **MUST**:

1. return a clear gap response; and
2. offer a canonical resynchronisation path.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-116
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-113

### Title

No misleading latest-Event response

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** return only the latest Event while implying that no Events were missed.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-117
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-114

### Title

Active authority for protected Events

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Access to private or restricted Events **MUST** be limited by active authority.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-118
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-115

### Title

Grant revocation stops protected Event delivery

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Revocation of the underlying Permission Grant **MUST** stop protected Event delivery.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-119
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-116

### Title

Source migration stream boundary

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

After migration, the source Provider **MUST** expose a clear final Event-stream boundary where supported.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-120
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-117

### Title

No unsolicited historical replay as new Events

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A destination Provider **MUST NOT** replay historical Repository activity as new Events unless explicitly requested.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-121
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

No Event schema, transport, retry interval, gap-response encoding, resynchronisation algorithm or migration-stream representation is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-112–121` appears in a Source field. Acceptance ordering, recommended references, retry identity, delivery documentation, gap response, authority, revocation and migration-boundary controls remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-12-112–121`.
- Numbering: `REL-PRV-108–117`.
- Normative entries: 10.
- Successful canonical Events follow accepted operations.
- Retried delivery retains the same Event Identifier.
- Event gaps produce explicit disclosure and a canonical resynchronisation path.
- Protected delivery remains authority-limited and stops on revocation.
- Source boundaries remain support-qualified and historical replay remains request-qualified.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 10 preserves trustworthy Event delivery and migration boundaries without imposing exactly-once semantics or a mandatory transport.

This part is ready for founder review and later canonical assembly.

<!-- Part 11 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 11 — Blob Integrity, Portability, Access and Encryption

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for blob integrity, portability, access and encryption.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-12-122–131`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-118

### Title

Blob hash verification

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** verify stored and transferred Blobs against their declared content hashes.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-122
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-119

### Title

No metadata-only Blob integrity conclusion

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** treat a matching filename, media type or byte size alone as sufficient Blob-integrity verification.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-123
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-120

### Title

Active-Record Blob portability

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** support migration or export of Blobs required by active Records.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-124
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-121

### Title

No permanent Provider-URL Blob identifier

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider URL **MUST NOT** be the permanent identifier of a Blob.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-125
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-122

### Title

Blob access aligned with Records and Grants

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** enforce Blob access consistently with the associated Records and Permission Grants.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-126
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-123

### Title

No public access from known restricted-Blob URL

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** make a restricted Blob public merely because its storage URL is known.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-127
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-124

### Title

Blob-deletion state distinction

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish between:

1. removing a Blob reference;
2. deleting one physical copy;
3. deleting all unreferenced copies;
4. retaining a legal or backup copy; and
5. content-addressed deduplication.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-128
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-125

### Title

Accurate user-facing Blob status

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A user-facing Blob status **MUST** accurately describe what occurred.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-129
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-126

### Title

No Provider-only portable-Blob decryption authority

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** make private Blobs portable only as ciphertext while retaining the sole usable decryption authority.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-130
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-127

### Title

Authorised-decryption migration path

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Controller **MUST** retain a migration path that preserves authorised decryption of private Blobs.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-131
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

# 4. Non-Normative Material Accounting

No separate non-normative REM entry occurs in this range. Blob deletion categories remain source-defined distinctions rather than storage implementation prescriptions.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-122–131` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-12-122–131`.
- Numbering: `REL-PRV-118–127`.
- Normative entries: 10.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 11 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.

<!-- Part 12 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 12 — Transport, Key and Administrative Security

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for transport, key and administrative security.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-12-132–141`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-128

### Title

Current secure transport for sensitive communications

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

All sensitive Relay service communications **MUST** use current secure transport.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-132
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-129

### Title

Transport-threat protection

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** protect against:

1. credential interception;
2. callback substitution;
3. replay;
4. session fixation;
5. unauthorised endpoint redirection; and
6. downgrade attacks.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-133
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-130

### Title

Provider key and secret protection

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** protect:

1. Repository signing keys;
2. Provider signing keys;
3. delegated Application keys;
4. token-signing keys;
5. encryption keys; and
6. recovery-related secrets.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-134
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-131

### Title

Key-custody disclosure

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

The Provider Manifest or Provider security documentation **SHOULD** describe whether keys are:

1. software-held;
2. hardware-backed;
3. user-held; or
4. Provider-held under delegation.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-135
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-132

### Title

Secure operational-key rotation

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** support secure rotation of its operational keys.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-136
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-133

### Title

Key-rotation continuity

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

Operational-key rotation **MUST** preserve:

1. historical verification;
2. Provider Manifest continuity;
3. valid transition periods; and
4. revocation information.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-137
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-134

### Title

Internal least privilege

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Internal Provider systems and personnel **SHOULD** receive only the access necessary for their role.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-138
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-135

### Title

No automatic high-authority support access

**Level:** Security

**Normative Keyword:** **SHOULD NOT**

### Statement

A customer-support account **SHOULD NOT** automatically possess:

1. raw private-vault access;
2. root Identity authority;
3. unrestricted Repository signing; or
4. migration authority.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-139
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-136

### Title

Attributable material administrative actions

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

A material Provider administrative action affecting a user’s Relay service **SHOULD** be attributable.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-140
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-137

### Title

Internal administrative audit trail

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** retain an internal audit trail of material administrative actions.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-141
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

# 4. Non-Normative Material Accounting

Provider suspension, legal restriction, manual Record removal, migration override, recovery intervention and account-access reset remain non-normative examples of material administrative actions.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-132–141` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-12-132–141`.
- Numbering: `REL-PRV-128–137`.
- Normative entries: 10.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 12 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.

<!-- Part 13 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 13 — Incident Response, Recovery, Abuse Prevention and Role Separation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for incident response, recovery, abuse prevention and role separation.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-12-142–151`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-138

### Title

Published security contact and incident process

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** publish a security contact and incident process.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-142
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-139

### Title

Material-incident disclosure

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Where a material incident affects Relay users, a Provider **SHOULD** disclose:

1. affected services;
2. the affected time period;
3. affected authority;
4. likely impact;
5. required user action;
6. key rotation or revocation; and
7. migration implications.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-143
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-140

### Title

Role-separated compromise containment

**Level:** Security

**Normative Keyword:** **SHOULD NOT**

### Statement

Compromise of one Provider or ecosystem role **SHOULD NOT** automatically compromise every role.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-144
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-141

### Title

Stronger identity-authority recovery controls

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

Provider-assisted recovery **MUST** use stronger controls than ordinary password reset where recovery can affect Identity authority.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-145
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-142

### Title

Recovery safeguard support

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Provider-assisted recovery **SHOULD** support:

1. delay;
2. device notification;
3. secondary approval;
4. an audit Event;
5. key replacement; and
6. emergency revocation.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-146
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-143

### Title

Permitted reasonable abuse controls

**Level:** Security

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** apply reasonable controls against:

1. spam;
2. malware;
3. denial of service;
4. automated scraping abuse;
5. fraudulent Identities;
6. illegal content; and
7. excessive resource use.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-147
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-144

### Title

No identity-ownership disguise for abuse controls

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider’s abuse controls **MUST NOT** be disguised as Provider ownership of an Identity.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-148
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-145

### Title

Suspension portability for unaffected lawful data

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Where lawful and possible, a Provider suspension **SHOULD** preserve export or migration capability for unaffected lawful data.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-149
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-146

### Title

Multi-role processing separation

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A multi-role Provider **MUST** separate processing performed as:

1. host;
2. Application;
3. Indexer;
4. AI Service;
5. Backup Provider; and
6. analytics provider.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-150
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-147

### Title

No silent secondary-use authority from hosting access

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

Hosting access **MUST NOT** silently authorise optional secondary uses.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-151
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

# 4. Non-Normative Material Accounting

First-party Application, Blob Service, Resolver and support-system compromise scenarios remain non-normative containment examples.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-142–151` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-12-142–151`.
- Numbering: `REL-PRV-138–147`.
- Normative entries: 10.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 13 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.

<!-- Part 14 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 14 — Data Minimisation, Confidentiality, Logging and Retention

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for data minimisation, confidentiality, logging and retention.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-12-152–159`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-148

### Title

Provider data minimisation

**Level:** Privacy

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** collect only information necessary for:

1. operating the service;
2. security;
3. billing;
4. legal compliance; and
5. explicitly approved optional features.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-152
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-149

### Title

No unlimited Provider surveillance entitlement

**Level:** Privacy

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** treat Relay compliance as permission for unlimited Provider surveillance.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-153
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-150

### Title

Restricted and private Record confidentiality

**Level:** Privacy

**Normative Keyword:** **MUST NOT**

### Statement

Restricted and private Records **MUST NOT** be exposed to:

1. unauthorised Applications;
2. public Indexers;
3. unrelated Provider roles;
4. other customers; or
5. logs without appropriate controls.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-154
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-151

### Title

Practical sensitive-access logging

**Level:** Privacy

**Normative Keyword:** **SHOULD**

### Statement

Sensitive-data access by Provider personnel or privileged systems **SHOULD** be logged where practical.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-155
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-152

### Title

Access-log category distinction

**Level:** Privacy

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** distinguish:

1. ordinary automated storage access;
2. Application access;
3. administrative access;
4. emergency access; and
5. legal access.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-156
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-153

### Title

Retention disclosure

**Level:** Privacy

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** disclose retention for:

1. active Repository data;
2. deleted Records;
3. Blobs;
4. backups;
5. Events;
6. audit logs;
7. migration copies;
8. suspended accounts; and
9. closed accounts.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-157
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-154

### Title

Operational and legal retention distinction

**Level:** Privacy

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish operational retention from legal retention.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-158
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-155

### Title

Residual-data disclosure

**Level:** Privacy

**Normative Keyword:** **MUST**

### Statement

After migration or account closure, a Provider **MUST** disclose:

1. what data remains;
2. why it remains;
3. where it remains;
4. whether it remains accessible;
5. the planned deletion time; and
6. legal exceptions.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-159
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

No separate non-normative REM entry occurs in this range. Source-listed purposes, access categories and retention contexts do not prescribe implementation mechanisms.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-152–159` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-12-152–159`.
- Numbering: `REL-PRV-148–155`.
- Normative entries: 8.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 14 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.

<!-- Part 15 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 15 — Optional Processing, Availability, Backup and Data-Loss Disclosure

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for optional processing, availability, backup and data-loss disclosure.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-12-160–169`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-156

### Title

Optional-processing declaration and authorisation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An optional Provider service **MUST** be separately declared and authorised where required.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-160
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-157

### Title

Meaningful declared-role service status

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** expose meaningful service status for its declared roles.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-161
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-158

### Title

No unavailable-Repository Identity erasure

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** represent an unavailable Repository as a nonexistent Identity.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-162
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-159

### Title

Read-only preference during partial failure

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

When possible, a Provider experiencing partial failure **SHOULD** prefer read-only operation over serving inconsistent writes.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-163
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-160

### Title

Clearly identified Repository Head during read-only operation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

During read-only operation, the Repository Head **MUST** remain clearly identified.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-164
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-161

### Title

Full Relay Provider backup and recovery process

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Full Relay Provider **MUST** maintain a documented backup and recovery process.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-165
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-162

### Title

Backup and recovery process content

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Full Relay Provider’s backup and recovery process **SHOULD** define:

1. backup frequency;
2. verification;
3. geographic or infrastructure separation;
4. recovery-point objectives;
5. recovery-time objectives;
6. user-held recovery-export support; and
7. test frequency.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-166
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-163

### Title

Profile-specific recovery performance thresholds

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Exact backup and recovery performance thresholds **MAY** be profile-specific.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-167
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-164

### Title

Accepted-data loss disclosure

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

If a Provider loses accepted Repository data, it **MUST** disclose:

1. the last verified Repository Head;
2. the affected Commit range;
3. affected Blobs;
4. the recovery source;
5. restoration status; and
6. possible migration consequences.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-168
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-165

### Title

No silent incomplete rollback presentation

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** silently restore an older Repository state and present it as complete.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-169
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

Recommendations, advertising, analytics, AI assistance, public indexing, training and cross-service personalisation remain illustrative optional services. Available, degraded, read-only, migrating, suspended, unavailable, retiring and terminated remain illustrative service states.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-160–169` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-12-160–169`.
- Numbering: `REL-PRV-156–165`.
- Normative entries: 10.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 15 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.

<!-- Part 16 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 16 — Provider Exit, Resilience, Policy and Rejection Transparency

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for provider exit, resilience, policy and rejection transparency.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-12-170–178`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-166

### Title

Published Provider service-exit plan

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** publish a service-exit plan.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-170
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-167

### Title

Service-exit plan coverage

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Provider service-exit plan **SHOULD** cover:

1. user notice;
2. exports;
3. migrations;
4. API availability;
5. billing closure;
6. recovery copies;
7. transitional resolution;
8. residual deletion; and
9. support channels.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-171
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-168

### Title

Reasonable service-retirement notice

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** give reasonable notice before discontinuing a service, except where notice is impossible because of:

1. insolvency;
2. an emergency;
3. a legal order; or
4. a severe security Event.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-172
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-169

### Title

Migration-access priority during retirement notice

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** prioritise migration access during a service-retirement notice period.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-173
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-170

### Title

Provider-disappearance resilience

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Full Relay Provider **SHOULD** support at least one mechanism that reduces catastrophic dependence on the Provider’s continued existence.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-174
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-171

### Title

Provider policy definition and enforcement

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** define and enforce:

1. acceptable-use rules;
2. content restrictions;
3. storage limits;
4. rate limits;
5. legal requirements;
6. payment terms; and
7. regional availability.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-175
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-172

### Title

No universal hosting obligation

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

Relay compliance **MUST NOT** be interpreted as requiring every Provider to host every user or Record.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-176
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-173

### Title

Rejection-reason distinction

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish between:

1. a protocol-invalid operation;
2. Permission failure;
3. security rejection;
4. Provider policy rejection;
5. legal restriction; and
6. service-limit rejection.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-177
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-174

### Title

No generic protocol error for distinct rejections

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

Distinct rejection categories **SHOULD NOT** all appear as a generic protocol error.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-178
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

User-held recovery exports, independent backup, mirrored Identity Documents, external recovery authority and replicated signed state remain non-normative resilience examples.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-170–178` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-12-170–178`.
- Numbering: `REL-PRV-166–174`.
- Normative entries: 9.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 16 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.

<!-- Part 17 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 17 — Suspension, Moderation and Version Negotiation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for suspension, moderation and version negotiation.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-12-179–186`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-175

### Title

Accurate Provider-suspension representation

**Level:** Version

**Normative Keyword:** **MUST NOT**

### Statement

A Provider suspension **MUST NOT** be represented as:

1. Identity deletion;
2. cryptographic invalidity;
3. user revocation; or
4. Repository termination,

unless the represented state separately applies.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-179
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-176

### Title

Qualified portability during suspension

**Level:** Version

**Normative Keyword:** **SHOULD**

### Statement

Where technically and legally possible, a suspended Controller **SHOULD** retain access to:

1. Identity metadata;
2. Repository export;
3. migration;
4. lawful Records; and
5. recovery configuration.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-180
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-177

### Title

Lawful and secure suspension restrictions

**Level:** Version

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** restrict Records or operations that would violate law or security requirements.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-181
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-178

### Title

Provider Record-service refusal

**Level:** Version

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** refuse to serve a Record.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-182
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-179

### Title

No silent canonical-Record alteration for presentation policy

**Level:** Version

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** silently alter a canonical Record to enforce presentation policy.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-183
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-180

### Title

Provider Manifest version disclosure

**Level:** Version

**Normative Keyword:** **MUST**

### Statement

A Provider Manifest **MUST** list:

1. supported Relay versions;
2. the preferred version;
3. deprecated versions;
4. the minimum security version; and
5. planned end-of-support dates.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-184
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-181

### Title

Safe mutually supported version negotiation

**Level:** Version

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** negotiate mutually supported Relay versions without unsafe downgrade.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-185
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-182

### Title

No incompatible older interpretation of newer object

**Level:** Version

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** silently interpret a newer Relay object using older incompatible semantics.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-186
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

# 4. Non-Normative Material Accounting

Withholding service, attaching Provider status, requiring migration, limiting public distribution and preserving a Record for lawful export remain non-normative moderation examples.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-179–186` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-12-179–186`.
- Numbering: `REL-PRV-175–182`.
- Normative entries: 8.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 17 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.

<!-- Part 18 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 18 — Deprecation, Extensions and Conformance Environments

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for deprecation, extensions and conformance environments.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 86–90 and `REM-12-187–195`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-183

### Title

Version-deprecation transition measures

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Before ending support for a Relay version, a Provider **SHOULD**:

1. publish notice;
2. provide migration guidance;
3. maintain export access;
4. identify affected Schemas and Applications; and
5. provide a reasonable transition path.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-187
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-184

### Title

No deletion justification from ended active support

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Ending active support for an old Schema or Relay version **MUST NOT** justify deleting valid user Records.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-188
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-185

### Title

Preserve or export unsupported valid Records

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** preserve or export valid Records even where it can no longer fully operate them.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-189
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-186

### Title

Provider-extension properties

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Provider-specific extension **MUST** be:

1. namespaced;
2. documented;
3. optional where possible;
4. preserved during export; and
5. distinguishable from core Relay behaviour.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-190
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-187

### Title

No proprietary extension represented as Relay core

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** represent a proprietary extension as part of Relay core.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-191
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-188

### Title

Relevant conformance-suite participation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Provider claiming Relay compliance **MUST** run or submit to the relevant conformance suite.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-192
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-189

### Title

Practical Provider test environment

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** expose a test or sandbox environment where practical.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-193
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-190

### Title

Test-environment capability support

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Provider test environment **SHOULD** support:

1. disposable Identities;
2. test migrations;
3. test Applications;
4. test Events;
5. failure simulation; and
6. Schema fixtures.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-194
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-191

### Title

No sandbox-only proof of production compliance

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Sandbox behaviour **MUST NOT** be represented as proof that production is Relay-compliant without production-relevant validation.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-195
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

Identifier preservation, unknown-Schema preservation, Record round-trip, Commit verification, export completeness, migration, revocation enforcement, Event-gap recovery, fork detection, Application replacement and source-token invalidation remain non-normative examples of possible tests.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-187–195` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 86–90; `REM-12-187–195`.
- Numbering: `REL-PRV-183–191`.
- Normative entries: 9.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 18 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.

<!-- Part 19 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 19 — Conformance Reporting, Audit and Ownership Language

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates conformance reporting, audit and ownership language from the verified Provider Compliance extraction.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-12-196–203`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-192

### Title

Conformance-report identification

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A conformance report **SHOULD** identify:

1. the Provider;
2. the Provider Manifest version;
3. the tested Relay version;
4. tested profiles;
5. the test-suite version;
6. pass and failure results;
7. the test date;
8. the tester;
9. known limitations; and
10. certification status.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-196
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-193

### Title

No permanent-compliance inference from one test

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** treat passage of one test as a guarantee of permanent Relay compliance.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-197
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-194

### Title

Material-change retesting

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A material Provider change **MAY** require conformance retesting.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-198
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-195

### Title

Independent-audit support

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** support independent audit through:

1. signed Provider Manifests;
2. Migration Receipts;
3. verification receipts;
4. export samples;
5. conformance logs;
6. security reports;
7. incident history; and
8. availability history.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-199
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-196

### Title

No customer-data exposure merely for audit

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Sensitive customer data **MUST NOT** be exposed merely for audit.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-200
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-197

### Title

No full-compliance claim for selected features

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

An operator **MUST NOT** claim full Relay compliance when it supports only selected features.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-201
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-198

### Title

Profile and level in compliance claims

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Relay compliance claim **MUST** identify the relevant profile and level.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-202
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-199

### Title

Accurate Relay-ownership interface language

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Provider interface **SHOULD** accurately explain that:

1. the Provider hosts the Relay;
2. the Controller retains the Relay Identity;
3. Applications receive limited access;
4. migration is available;
5. Provider-issued handles may not be permanent; and
6. public visibility does not equal unlimited usage permission.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-203
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

Repository-engine replacement, migration-flow changes, authorisation redesign, key-management changes, new private-data processing, Manifest-role expansion and major protocol upgrades remain non-normative examples of material changes. Example claim strings remain illustrative.

No illustrative actor, Identifier, implementation, operation name or test fixture becomes normative.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-196–203` appears in a Source field. Source qualifications and complete lists remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-12-196–203`.
- Numbering: `REL-PRV-192–199`.
- Normative entries: 8.
- Normative keyword strength remains source-faithful.
- Non-normative scenarios and examples remain outside catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 19 consolidates its source block without importing later sections or resolving open questions.

This part is ready for founder review and later canonical assembly.

<!-- Part 20 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 20 — User Interfaces and Required Provider Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates user interfaces and required provider operations from the verified Provider Compliance extraction.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 96–100 and `REM-12-204–209`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-200

### Title

Connected-service dashboard content

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Full Relay Provider **SHOULD** offer a user-accessible view of:

1. the Relay Identifier;
2. current handles;
3. current Provider services;
4. connected Applications;
5. Permission Grants;
6. Event subscriptions;
7. recovery authorities;
8. backups;
9. Mirrors;
10. exports;
11. migration status; and
12. recent high-authority activity.

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-204
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-201

### Title

Export-interface disclosure

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Provider export interface **SHOULD** state:

1. export scope;
2. included Records;
3. included Blobs;
4. the Repository Head;
5. encryption status;
6. the verification method; and
7. whether the export is complete.

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-205
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-202

### Title

Migration-interface disclosure

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Provider migration interface **SHOULD** show:

1. the source and destination;
2. compatibility;
3. unsupported Records;
4. data size;
5. private-data handling;
6. expected service interruption;
7. Application continuity;
8. the residual source-data policy; and
9. the activation step.

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-206
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-203

### Title

Suspension-interface disclosure

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Where a service is suspended, a Provider **SHOULD** state:

1. which service is suspended;
2. whether the Identity remains active;
3. whether export is available;
4. whether migration is available;
5. whether appeal is available; and
6. whether legal restrictions apply.

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-207
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-204

### Title

Full Relay Provider required operations

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Full Relay Provider **MUST** support operations equivalent to:

1. create Relay Identity;
2. publish Identity Document;
3. read Identity Document;
4. update service descriptors;
5. create Repository;
6. read Repository Head;
7. submit authorised Commit;
8. verify Commit;
9. read Record;
10. create Record;
11. update Record;
12. delete Record;
13. preserve unknown Record;
14. upload Blob;
15. retrieve Blob;
16. issue Permission Grant;
17. issue short-lived access token;
18. revoke Permission Grant;
19. list connected Applications;
20. create Event subscription;
21. read Events after cursor;
22. report Event gap;
23. create complete export;
24. verify export;
25. initiate migration;
26. transfer Repository;
27. transfer Blobs;
28. synchronise final Commits;
29. activate destination;
30. deactivate source writes;
31. publish migration notice;
32. produce Migration Receipt;
33. create recovery export;
34. restore recovery export;
35. report service status; and
36. publish Provider Manifest.

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-208
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-205

### Title

Specialised-profile operation limitation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A specialised Provider profile **MUST** be responsible only for operations relevant to that profile.

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-209
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

Source operation labels remain equivalence targets rather than prescribed API or wire-level operation names.

No illustrative actor, Identifier, implementation, operation name or test fixture becomes normative.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-204–209` appears in a Source field. Source qualifications and complete lists remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 96–100; `REM-12-204–209`.
- Numbering: `REL-PRV-200–205`.
- Normative entries: 6.
- Normative keyword strength remains source-faithful.
- Non-normative scenarios and examples remain outside catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 20 consolidates its source block without importing later sections or resolving open questions.

This part is ready for founder review and later canonical assembly.

<!-- Part 21 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 21 — Provider Compliance Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates provider compliance invariants from the verified Provider Compliance extraction.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 101–105 and `REM-12-210–229`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-206

### Title

No Provider ownership from hosting

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Hosting a Relay Identity **MUST NOT** give the Provider ownership of that Identity.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-210
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-207

### Title

Provider replacement with stable Relay Identifier

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Controller **MUST** be able to replace the Provider without changing the Relay Identifier.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-211
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-208

### Title

Migration preserves Repository Identifiers and Record URIs

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Migration **MUST NOT** change Repository Identifiers or Record URIs.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-212
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-209

### Title

No default sole Provider root authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** become the sole root authority by default.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-213
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-210

### Title

Authorised Commits only alter canonical Repository state

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Canonical Repository state **MUST** be altered only by authorised Commits.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-214
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-211

### Title

Unknown valid Schema and extension survival

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Unknown valid Schemas and extensions **MUST** survive storage, export and migration.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-215
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-212

### Title

Independently readable and verifiable standard export

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A standard Relay export **MUST** be independently readable and verifiable.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-216
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-213

### Title

No export-only operational-migration claim

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An export alone **MUST NOT** be represented as completed operational migration.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-217
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-214

### Title

Canonical writes stop after migration cutover

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A source Provider **MUST** stop canonical writes after migration cutover.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-218
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-215

### Title

No portable Identity authority from Provider token

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider-specific token **MUST NOT** constitute portable Identity authority.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-219
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-216

### Title

Application revocation preserves prior canonical Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT / MUST**

### Statement

Revoking an Application **MUST** stop future access and **MUST NOT** delete the Application’s previous canonical Records.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-220
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-217

### Title

First-party Application and Provider-infrastructure distinction

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

First-party Applications **MUST** remain distinguishable from Provider infrastructure.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-221
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-218

### Title

No unrelated optional use from private hosting access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Private hosting access **MUST NOT** authorise unrelated indexing, advertising or model training.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-222
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-219

### Title

No protocol-invalidity representation for Provider policy

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider policy decision **MUST NOT** be misrepresented as protocol invalidity.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-223
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-220

### Title

Suspension does not automatically terminate Relay Identity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Suspension of a hosting service **MUST NOT** automatically terminate the Relay Identity.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-224
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-221

### Title

Independent verification of Repository and export claims

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Independent tools **MUST** be able to verify a Provider’s Repository and export claims.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-225
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-222

### Title

No canonical Backup or Mirror without activation authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Backup or Mirror **MUST NOT** become canonical without valid activation authority.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-226
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-223

### Title

Incomplete, lost or unsupported migration-data disclosure

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** disclose incomplete, lost or unsupported migration data.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-227
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-224

### Title

No unusable lawful migration from Provider-only encryption

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Provider-only encryption **MUST NOT** make lawful migration unusable.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-228
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-225

### Title

Exact compliance profile and validation level

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay compliance claim **MUST** identify its exact profile and validation level.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-229
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

The Provider Alpha scenario remains non-normative. Download-only portability, Provider-owned Identity and proprietary-Record loss remain non-compliant examples rather than additional requirements.

No illustrative actor, Identifier, implementation, operation name or test fixture becomes normative.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-210–229` appears in a Source field. Source qualifications and complete lists remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 101–105; `REM-12-210–229`.
- Numbering: `REL-PRV-206–225`.
- Normative entries: 20.
- Normative keyword strength remains source-faithful.
- Non-normative scenarios and examples remain outside catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 21 consolidates its source block without importing later sections or resolving open questions.

This part is ready for founder review and later canonical assembly.

<!-- Part 22 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 22 — Non-Compliant Examples and Minimum-Profile Question

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part accounts for non-normative and unresolved material in Sections 106–110 without inventing normative Provider requirements.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 106–110 and the corresponding verified REM-12 source-accounting part.

---

# 3. Requirements

No ordinary catalogue requirement is allocated in this part.

The next available catalogue identifier remains `REL-PRV-226`.

---

# 4. Non-Normative and Open-Question Accounting

Sections 106–109 remain non-compliant examples covering first-party lock-in, hidden AI processing, migration without cutover integrity and unverifiable export.

Section 110 remains an unresolved question concerning the minimum service set required before using the unqualified term “Relay Provider”.

No example is converted into a duplicate requirement, and no minimum profile is selected.

---

# 5. Consolidation and Traceability Record

Every source section in this block remains explicitly accounted for. Non-compliant examples remain examples, and open questions remain unresolved.

---

# 6. Editorial QA

- Coverage: Sections 106–110.
- Numbering: no catalogue identifiers allocated.
- Next available identifier: `REL-PRV-226`.
- No normative language is created from examples or questions.
- No founder decision, numerical threshold, governance body or implementation is inferred.
- The authoritative design source and verified REM accounting remain unchanged.

---

# Editorial Review Notes

Part 22 preserves source traceability without manufacturing a requirement where the design note makes no normative decision.

This part is ready for founder review and later canonical assembly.

<!-- Part 23 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 23 — Recovery, Export, Pricing and Retention Questions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part accounts for non-normative and unresolved material in Sections 111–115 without inventing normative Provider requirements.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 111–115 and the corresponding verified REM-12 source-accounting part.

---

# 3. Requirements

No ordinary catalogue requirement is allocated in this part.

The next available catalogue identifier remains `REL-PRV-226`.

---

# 4. Non-Normative and Open-Question Accounting

Sections 111–115 remain unresolved questions concerning Provider-independent recovery from account creation, export-generation timing, migration-pricing boundaries, Event-retention periods and Commit/Tombstone history retention.

No recovery requirement, time limit, pricing test, retention period or full-compliance threshold is selected.

---

# 5. Consolidation and Traceability Record

Every source section in this block remains explicitly accounted for. Non-compliant examples remain examples, and open questions remain unresolved.

---

# 6. Editorial QA

- Coverage: Sections 111–115.
- Numbering: no catalogue identifiers allocated.
- Next available identifier: `REL-PRV-226`.
- No normative language is created from examples or questions.
- No founder decision, numerical threshold, governance body or implementation is inferred.
- The authoritative design source and verified REM accounting remain unchanged.

---

# Editorial Review Notes

Part 23 preserves source traceability without manufacturing a requirement where the design note makes no normative decision.

This part is ready for founder review and later canonical assembly.

<!-- Part 24 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 24 — Encryption, Transparency, Certification and Suspension Questions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part accounts for non-normative and unresolved material in Sections 116–120 without inventing normative Provider requirements.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 116–120 and the corresponding verified REM-12 source-accounting part.

---

# 3. Requirements

No ordinary catalogue requirement is allocated in this part.

The next available catalogue identifier remains `REL-PRV-226`.

---

# 4. Non-Normative and Open-Question Accounting

Sections 116–120 remain unresolved questions concerning private-Record encryption, Provider transparency metrics, certification governance, first-party operational advantages and suspension portability.

Possible transparency metrics and suspension categories remain illustrative. No encryption model, metric set, certifier, first-party exception or suspension-access minimum is selected.

---

# 5. Consolidation and Traceability Record

Every source section in this block remains explicitly accounted for. Non-compliant examples remain examples, and open questions remain unresolved.

---

# 6. Editorial QA

- Coverage: Sections 116–120.
- Numbering: no catalogue identifiers allocated.
- Next available identifier: `REL-PRV-226`.
- No normative language is created from examples or questions.
- No founder decision, numerical threshold, governance body or implementation is inferred.
- The authoritative design source and verified REM accounting remain unchanged.

---

# Editorial Review Notes

Part 24 preserves source traceability without manufacturing a requirement where the design note makes no normative decision.

This part is ready for founder review and later canonical assembly.

<!-- Part 25 -->

# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 25 — Provisional v0.1 Decisions and Core Provider Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part records the final provisional Relay v0.1 Provider decisions and the core rule against technical Provider indispensability while preserving the remaining jurisdiction and source-code questions.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 121–124 and `REM-12-230–251`.

---

# 3. Requirements

---

## REL-PRV-226

### Title

Profile-based compliance

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Provider compliance **MUST** be profile-based.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-230
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-227

### Title

Full Relay Provider role coverage

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Full Relay Provider **MUST** operate Identity, Repository, authorisation, Event, Blob, export and migration services.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-231
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-228

### Title

Signed Provider Manifest publication

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Provider **MUST** publish a signed Provider Manifest.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-232
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-229

### Title

Provider-independent Relay Identifiers

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Relay Identifiers **MUST** remain Provider-independent.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-233
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-230

### Title

Provider-independent Controller authority path

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Controller **MUST** retain a Provider-independent Identity authority path.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-234
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-231

### Title

Unknown Schema and extension preservation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Provider **MUST** preserve unknown Schemas and extensions.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-235
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-232

### Title

Complete and independently verifiable standard export

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A standard export **MUST** be complete, documented and independently verifiable.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-236
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-233

### Title

Operational migration for Full Provider compliance

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Operational migration **MUST** be supported for Full Relay Provider compliance.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-237
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-234

### Title

Acceptable short cutover write freeze

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** A short write freeze **MAY** be used during migration cutover.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-238
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-235

### Title

Source canonical-write cessation after activation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A source Provider **MUST** stop canonical writes after destination activation.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-239
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-236

### Title

Third-party Application access requests

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** Third-party Applications **MAY** request access through documented interfaces.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-240
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-237

### Title

First-party Applications subject to Permission Model

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** First-party Applications **MUST** remain subject to the Permission Model.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-241
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-238

### Title

Prompt revocation enforcement

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Provider **MUST** enforce revocation promptly.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-242
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-239

### Title

Cursor-based incremental synchronisation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Provider **MUST** support cursor-based incremental synchronisation.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-243
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-240

### Title

Protected Event cessation after revocation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Delivery of private and restricted Events **MUST** stop after revocation.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-244
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-241

### Title

Retention and residual-copy disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Provider **MUST** disclose retention, residual copies and legal restrictions.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-245
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-242

### Title

Suspension distinct from Identity termination

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Provider suspension **MUST** remain distinct from Identity termination.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-246
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-243

### Title

Tested profile and level in conformance claims

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A conformance claim **MUST** identify the tested profile and level.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-247
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-244

### Title

Independent verification for higher compliance labels

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A higher compliance label **MUST** require independent verification.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-248
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-245

### Title

Open implementation optional; interoperability mandatory

**Level:** Conformance

**Normative Keyword:** **MUST / MAY**

### Statement

**Provisional — Relay v0.1:** A Provider implementation **MAY** be closed source, but its formats **MUST** be open and its behaviour **MUST** be interoperable.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-249
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-246

### Title

Deferred certification and time-based thresholds

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Detailed certification and time-based service thresholds **MUST** be defined in the Conformance Testing Model.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-250
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-247

### Title

No technical Provider indispensability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT / MAY**

### Statement

A Provider **MAY** charge for operating, securing and supporting a Relay and **MAY** enforce lawful hosting rules, but **MUST NOT** make itself technically indispensable to the Identity it serves.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-251
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

# 4. Open-Question and Provisional Material Accounting

- Section 121’s required jurisdiction-disclosure detail remains unresolved.
- Section 122’s long-term open-source governance question remains unresolved.
- The current Relay v0.1 open-source position is consolidated once at `REL-PRV-245`, sourced from `REM-12-249`.
- `REL-PRV-226–246` retain explicit **Provisional — Relay v0.1:** markers.
- Detailed certification and time-based service thresholds remain assigned to the Conformance Testing Model.

No disclosure granularity, certifier, threshold, jurisdiction vocabulary or long-term source-code rule is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-230–251` appears in a Source field. Every Section 123 provisional decision remains individually represented, and the Section 124 core Provider principle retains both its operating permissions and prohibition on technical indispensability.

---

# 6. Editorial QA

- Coverage: Sections 121–124; `REM-12-230–251`.
- Numbering: `REL-PRV-226–247`.
- Normative entries: 22; explicitly provisional entries: 21.
- Jurisdiction and long-term source-code questions remain unresolved.
- The repeated Sections 122–123 open-source position is represented once.
- Open-source implementation remains optional while open formats and interoperable behaviour remain mandatory.
- Lawful charging and hosting permissions do not weaken Identity independence.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 25 completes the draft catalogue while retaining all provisional markers and unresolved governance boundaries.

This part is ready for founder review and later canonical assembly.
