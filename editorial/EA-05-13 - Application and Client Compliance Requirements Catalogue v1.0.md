# EA-05-13 — Application and Client Compliance Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Application and Client Compliance

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

---

## Abstract

This document is the canonical Application and Client Compliance Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-13 Parts 1–25 and preserves bidirectional traceability to REM-13 and the authoritative Application and Client Compliance Model.

All ten open questions remain explicitly unresolved. All twenty-one Section 123 provisional decisions remain visibly provisional. All twenty-six explicitly non-normative REM entries remain outside unsupported normative promotion. Parts 22–24 preserve their zero-requirement source accounting.

## Catalogue Statistics

| Measure | Value |
|---|---:|
| Source sections | 124 |
| REM entries accounted for | 288 |
| Catalogue parts | 25 |
| Normative requirements | 262 |
| Requirement range | REL-CLI-001 through REL-CLI-262 |
| Non-normative REM entries excluded | 26 |
| Open design questions carried forward | 10 |
| Provisional requirements carried forward | 21 |
| Zero-requirement accounting parts | 3 |

## Table of Contents

1. Application and Client Foundations, Roles and Installations
2. Profiles, Replaceability and Canonical State
3. Canonical Substitutes, Application Identity and Manifests
4. Permission Minimisation, Clarity and Self-Limitation
5. Revocation, Repository Authority and Stable References
6. Canonical Writes, Drafts, Concurrency and Deletion
7. Restoration, Unsupported Records and Round-Trip Safety
8. Extension Openness, Proprietary Formats and Degradation
9. Local State, Derived Data and Canonicalisation
10. Profiles, Relationships, Counters, Blocks and Mutes
11. Event Authority, Confirmation and Gap Recovery
12. Offline State, Migration, Caching and Deletion Handling
13. Visibility, External Retention and AI Context
14. AI Output, Purpose Separation, Personal Agents and Automation
15. Background Authority, Automation Attribution and Import Provenance
16. Import Verification, Export Integrity and Credential Security
17. Installation Isolation, Incident Response and Purpose Limitation
18. Data Minimisation, Onward Sharing and Moderation
19. Presentation Integrity, Shutdown and Schema Continuity
20. Minimum Compliance and Conformance Tests
21. Application Compliance Invariants and Scenario Accounting
22. Non-Compliant Examples
23. Canonical Completeness, Portability and Client Identity Open Questions
24. Authority, Certification, Proprietary Formats and Agent Open Questions
25. Provisional Baseline and Core Continuity Principle

---

<!-- Part 1 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 1 — Application and Client Foundations, Roles and Installations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Relay-compatible Application and Client foundations, anti-lock-in purpose, role boundaries, installation multiplicity and installation-specific state.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 1–5 and `REM-13-001–021`. Section 6 and later Application compliance-profile requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-001

### Title

Relay-compatible Application or Client definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay-compatible Application or Client **MUST** be treated as software that interacts with Relay Identities, Repositories, Records, Relationships, Permissions or Events while preserving the user's ability to replace that software without losing canonical digital continuity.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-001
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-002

### Title

Differentiated Application experiences

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A Relay-compatible Application **MAY** create powerful, proprietary and highly differentiated experiences.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-003
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-003

### Title

No Application-only digital continuity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay-compatible Application **MUST NOT** make itself the only place where the user's identity, Records, Relationships or authority remain operational.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-004
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-004

### Title

Experience without ownership principle

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** create experiences without acquiring ownership merely through providing those experiences.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-005
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-005

### Title

Application and Client Compliance Model scope

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Application and Client Compliance Model **MUST** define minimum obligations for software that:

1. requests access to a Relay Identity;
2. reads Relay Records;
3. creates or updates Records;
4. renders canonical content;
5. stores local Application state;
6. creates derived data;
7. synchronises Repository state;
8. invokes AI or automation services;
9. handles unknown Schemas; or
10. loses or has its Permission revoked.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-006
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-006

### Title

Prevention of application-level lock-in

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Application and Client compliance obligations **MUST** prevent application-level lock-in.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-007
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-007

### Title

Application lock-in failure modes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Application and Client compliance obligations **MUST** prevent user dependency through:

1. proprietary internal Records;
2. hidden Relationship state;
3. incomplete Relay synchronisation;
4. undocumented extensions;
5. local-only revisions;
6. non-portable formatting;
7. Application-owned identifiers;
8. undisclosed derived profiles; or
9. inaccessible collaborative history.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-008
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-008

### Title

API connectivity is insufficient for compatibility

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Relay compatibility **MUST NOT** be established merely by connecting to a Relay API.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-009
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-009

### Title

Required state distinctions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay-compatible Application **MUST** distinguish between:

1. canonical user-owned state;
2. portable Application extensions;
3. derived Application outputs;
4. temporary local state; and
5. interface-specific behaviour.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-010
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-010

### Title

Relay Application definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Application **MUST** be treated as software identified by an Application Identity and described by an Application Manifest.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-011
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-011

### Title

Application capabilities

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A Relay Application **MAY**:

1. request Permission Grants;
2. retrieve authorised Records;
3. submit Repository operations;
4. create derived views;
5. maintain caches;
6. subscribe to authorised Events;
7. invoke delegated services; and
8. provide user interfaces.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-012
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-012

### Title

Application non-equivalence boundaries

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Application **MUST NOT** be treated as:

1. the Relay Identity;
2. the canonical Repository;
3. the owner of Records created through it;
4. the permanent owner of Relationships created through it; or
5. the authority that defines whether another Application may access compatible Records.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-013
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-013

### Title

Relay Client definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Client **MUST** be treated as an Application or Application component used directly or indirectly to interact with Relay services.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-014
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-014

### Title

Application and Client overlap

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The terms Application and Client **MAY** overlap.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-016
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-015

### Title

Application and Client distinction

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Application and Client Compliance Model **MUST** use **Application** for the registered software actor and **Client** for a particular implementation, interface or installation.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-017
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-016

### Title

Multiple installations

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

One Application **MAY** have multiple installations.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-018
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-017

### Title

Installation-specific state

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Each Application installation **MAY** have its own:

1. device credential;
2. session;
3. local cache;
4. Event cursor;
5. revocation state; and
6. security risk.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-020
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-018

### Title

Application Identity and installation distinction

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A compliant Application **SHOULD** distinguish the Application Identity from individual installations where technically relevant.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-021
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-002`: Application and Client software-form examples remain non-normative.
- `REM-13-015`: Client implementation examples remain non-normative.
- `REM-13-019`: The illustrative writing-client installation set remains non-normative.

No product category, interface, device, installation topology or deployment arrangement is selected by these examples.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-001–021` appears in a Source field. All three non-normative entries remain explicitly accounted for. All ten compliance-model interactions, nine lock-in failure modes, five state distinctions, eight Application capabilities, five Application boundaries and six installation-state categories remain represented.

---

# 6. Editorial QA

- Coverage: Sections 1–5; `REM-13-001–021`.
- Numbering: `REL-CLI-001–018`.
- Normative entries: 18; non-normative entries: 3.
- Application replaceability remains inseparable from canonical digital continuity.
- Proprietary experiences remain permitted without creating ownership.
- Application and Client roles remain distinct while permitted overlap is preserved.
- Installation distinction retains SHOULD strength and its technical-relevance qualification.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 1 establishes Application and Client scope without converting illustrative software forms, Clients or installations into protocol requirements.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 2 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 2 — Profiles, Replaceability and Canonical State

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines profile-specific compliance, Application replacement, experience-layer freedom, UI ownership and classification of canonical, portable, derived, temporary and non-portable state.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 6–10 and `REM-13-022–040`. Section 11 and later concealed-substitute requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-019

### Title

Profile-specific compliance claims

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** claim compliance under specific profiles.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-022
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-020

### Title

Profile-specific operation requirements

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A read-only feed Client **MUST NOT** be required to support every operation expected of a full editing Client merely to claim its narrower profile.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-024
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-021

### Title

Profile identification in compliance claims

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application compliance claim **MUST** identify the relevant profile.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-025
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-022

### Title

Application replacement without canonical Record loss

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A user **MUST** be able to stop using an Application without losing canonical Records that the Application created under Relay authority.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-026
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-023

### Title

Replacement Application capabilities for supported Schemas

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

For supported Schemas, another compatible Application **SHOULD** be able to:

1. retrieve the same Records;
2. preserve the same Record URIs;
3. display the same canonical content;
4. submit authorised updates;
5. continue supported Relationships;
6. retain provenance; and
7. follow Repository migration.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-027
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-024

### Title

No interface or proprietary-feature equivalence requirement

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A replacement Application **MUST NOT** be required to reproduce the replaced Application's interface or proprietary features.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-028
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-025

### Title

Replacement access to reasonably expected canonical state

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A replacement Application **MUST** be able to interact with the canonical state that the user reasonably expected to own.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-029
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-026

### Title

Experience-layer differentiation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** own and differentiate through:

1. interface design;
2. workflows;
3. visual layout;
4. editing tools;
5. recommendation algorithms;
6. notifications;
7. ranking methods;
8. productivity features;
9. collaborative experiences;
10. performance optimisations;
11. branding; and
12. commercial model.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-030
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-027

### Title

No experience-layer ownership of canonical assets

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** claim ownership merely through its experience layer over:

1. the user's Relay Identity;
2. canonical Records;
3. stable Record URIs;
4. Relationships;
5. Credentials;
6. Permission Grants;
7. Repository history; or
8. source provenance.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-031
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-028

### Title

No universal Relay user interface

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require one universal user interface.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-032
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-029

### Title

Application interface freedom

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** decide:

1. how Records are displayed;
2. which supported features are emphasised;
3. which feeds are generated;
4. which workflows are offered;
5. which communities are served; and
6. which design conventions are used.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-033
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-030

### Title

Interface freedom does not permit concealed ownership or portability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application interface freedom **MUST NOT** be used to conceal canonical ownership or portability.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-034
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-031

### Title

Interface ownership and underlying Record boundary

**Level:** Constitutional

**Normative Keyword:** **MAY / MUST NOT**

### Statement

An Application **MAY** own the interface through which a user experiences a Record, but **MUST NOT** own the underlying Record merely by providing that interface.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-035
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-032

### Title

No concealed materially complete internal representation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A compliant Application **MUST NOT** intentionally make its hidden internal representation materially more complete than the user's Relay representation where doing so creates undisclosed dependency on the Application.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-036
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-033

### Title

External material state classification and disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

If an Application stores material user-created state outside Relay, it **MUST** classify and disclose that state.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-037
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-034

### Title

Recommended state models

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

An Application **SHOULD** use one of the following models:

1. a canonical Relay Record stored directly as a Relay Record;
2. a portable extension Record stored through a documented namespaced Relay Schema;
3. derived Application state generated from canonical Records and capable of being rebuilt;
4. temporary local state that is intentionally short-lived and not reasonably expected to survive Application replacement; or
5. non-portable feature state that cannot currently be represented portably and is clearly disclosed to the user.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-039
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-035

### Title

No false canonical-history presentation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** silently present non-portable state as though it belongs to the user's canonical Relay history.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-040
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-023`: Application profile examples are non-normative remains non-normative.
- `REM-13-038`: Material user-created state examples are non-normative remains non-normative.

No profile registry, feature taxonomy, interface, storage technology or mandatory state vocabulary is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-022–040` appears in a Source field. Both non-normative entries remain accounted for. Profile proportionality, replacement capability, experience-layer freedom, canonical-asset ownership boundaries and all five state models remain represented.

---

# 6. Editorial QA

- Coverage: Sections 6–10; `REM-13-022–040`.
- Numbering: `REL-CLI-019–035`, continuous after `REL-CLI-018`.
- Normative entries: 17; non-normative entries: 2.
- Replacement capability retains supported-Schema and reasonable-user-expectation qualifications.
- UI freedom does not conceal canonical ownership or portability.
- State-model selection retains SHOULD strength.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 2 preserves differentiated experiences without permitting interface or hidden-state lock-in.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 3 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 3 — Canonical Substitutes, Application Identity and Manifests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the prohibition on concealed canonical substitutes, stable Application Identity, signed and versioned Manifests, Manifest accuracy and material-change review.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 11–15 and `REM-13-041–054`. Section 16 and later Permission-request requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-036

### Title

No concealed private source of user-created truth

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** maintain a private internal database as the real source of user-created truth while writing only a reduced or decorative copy to Relay.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-041
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-037

### Title

Prohibited reduced-copy patterns

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** conceal materially complete user-created state through patterns such as:

1. storing the full article privately while placing only a summary in Relay;
2. storing Relationship membership privately while exporting only follower counts;
3. storing complete design documents privately while writing only preview images; or
4. keeping comments and revisions privately while claiming the Relay post is fully portable.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-042
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-038

### Title

Conditions for a reduced Relay representation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A reduced Relay representation **MAY** be used only where:

1. the limitation is inherent to the feature;
2. the user is informed;
3. the Application identifies what is non-portable;
4. the Application offers export where practical; and
5. the Application does not falsely claim full Relay compatibility for that feature.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-043
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-039

### Title

Stable Application Identity for non-public access

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every Application requesting non-public access **MUST** have a stable Application Identity.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-044
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-040

### Title

Application Identity distinctions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application Identity **MUST** remain distinguishable from:

1. visible product name;
2. company name;
3. domain;
4. installation;
5. software version;
6. OAuth client identifier; and
7. internal account identifier.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-045
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-041

### Title

Branding and infrastructure change continuity

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A branding or infrastructure change **MUST NOT** automatically be treated as creating a new Application Identity.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-046
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-042

### Title

Controller or material-trust change response

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A change of Application Controller or a material trust change **MAY** require a new Application Identity or re-authorisation.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-047
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-043

### Title

Signed versioned Application Manifest

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Application **MUST** publish a signed, versioned Application Manifest.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-048
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-044

### Title

Recommended Application Manifest contents

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

An Application Manifest **SHOULD** include:

1. Application Identity;
2. visible name;
3. accountable operator;
4. verified domains;
5. Application category;
6. protocol versions;
7. redirect locations;
8. public keys;
9. supported Schemas;
10. support levels;
11. requested capability catalogue;
12. data-retention practices;
13. onward-sharing practices;
14. AI usage;
15. background operation;
16. sub-processors;
17. security contact;
18. incident endpoint;
19. Manifest version; and
20. signature.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-049
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-045

### Title

Manifest behaviour accuracy

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The Application Manifest **MUST** accurately describe current Application behaviour.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-050
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-046

### Title

Prohibited inaccurate Manifest behaviour

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT**:

1. request one purpose while performing another;
2. omit a material sub-processor;
3. declare temporary retention while retaining indefinitely;
4. declare no AI training while conducting model training;
5. describe background access as session-only; or
6. claim full Schema support where only partial rendering exists.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-051
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-047

### Title

New Manifest version for material changes

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A material Application change **MUST** produce a new Application Manifest version.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-052
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-048

### Title

User review or re-authorisation for material changes

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The following changes **SHOULD** normally require user review or re-authorisation:

1. expanded data access;
2. new write capabilities;
3. new deletion capabilities;
4. general model training;
5. new human review;
6. onward sharing;
7. new background access;
8. changed Application Controller;
9. materially longer retention;
10. new private-data categories; or
11. added high-authority operations.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-053
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-049

### Title

No renewed approval requirement for non-material changes

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Cosmetic or non-material changes **MUST NOT** be required to trigger renewed approval merely because a Manifest version changes.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-054
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. The reduced-copy patterns remain examples governed by the concealed-substitute prohibition and do not create an exhaustive feature taxonomy.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-041–054` appears in a Source field. All reduced-representation conditions, Application Identity distinctions, Manifest fields, accuracy prohibitions and material-change categories remain represented.

---

# 6. Editorial QA

- Coverage: Sections 11–15; `REM-13-041–054`.
- Numbering: `REL-CLI-036–049`, continuous after `REL-CLI-035`.
- Normative entries: 14.
- Reduced representations retain every qualification, including practical export.
- Manifest contents and material-change review retain SHOULD strength.
- Cosmetic and non-material changes do not automatically trigger renewed approval.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 3 separates stable Application identity and accurate disclosure from branding, infrastructure and non-material change.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 4 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 4 — Permission Minimisation, Clarity and Self-Limitation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Permission-request minimisation and clarity, partial-grant behaviour, prohibitions on self-expansion and Application responsibility for limiting its own behaviour.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 16–20 and `REM-13-055–067`. Section 21 and later revocation-response requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-050

### Title

Permission request minimisation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** request only the access reasonably required for the intended functionality.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-055
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-051

### Title

No unnecessarily broad Repository access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** request entire-Repository access when narrower access is reasonably sufficient for its intended functionality.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-056
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-052

### Title

No speculative deletion rights

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** request deletion rights merely because deletion may be useful later.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-057
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-053

### Title

Concrete Permission consequences

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Permission Requests **MUST** describe concrete consequences.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-058
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-054

### Title

Recommended Permission Request explanations

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A compliant Permission Request **SHOULD** explain:

1. which Record types are accessed;
2. whether the Application may create, edit or delete;
3. whether access continues in the background;
4. whether data is retained externally;
5. whether AI processing occurs;
6. whether third parties receive data; and
7. when the Permission expires.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-059
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-055

### Title

No reliance solely on vague Permission language

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** rely solely on vague Permission language such as “Improve your experience,” “Access your account” or “Use your data.”

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-060
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-056

### Title

Reduced-grant operation where technically possible

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Where technically possible, an Application **SHOULD** continue operating with a reduced Permission Grant.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-061
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-057

### Title

Optional-feature disabling after denied access

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

If the user denies optional access, an Application **MAY** disable the affected feature.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-062
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-058

### Title

No false essentiality claim for optional Permissions

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** falsely describe optional Permissions as essential.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-063
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-059

### Title

No Application self-expansion

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT**:

1. expand its own Permission Grant;
2. mint new capabilities beyond the Grant;
3. use one installation to authorise another without permission;
4. convert Record access into identity-management authority; or
5. infer access to related Records from one granted Record.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-064
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-060

### Title

Valid approval for expanded authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

All expanded Application authority **MUST** require valid approval.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-065
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-061

### Title

Application self-limitation responsibility

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** limit its own behaviour to authorised activity even when the Provider enforces canonical access.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-066
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-062

### Title

Prohibited unauthorised-access attempts

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A compliant Application **MUST NOT** attempt to:

1. probe unauthorised Records;
2. reuse expired tokens;
3. retain access after revocation;
4. bypass collection restrictions;
5. use public endpoints to reconstruct restricted information; or
6. continue private Event subscriptions after Permission ends.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-067
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. Illustrative broad, narrow and vague Permission phrases select no mandatory scope identifier or interface wording.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-055–067` appears in a Source field. All recommended disclosures, self-expansion prohibitions and unauthorised-access attempts remain represented.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-13-055–067`.
- Numbering: `REL-CLI-050–062`, continuous after `REL-CLI-049`.
- Normative entries: 13.
- Requested access remains bounded by reasonable necessity.
- Reduced-grant operation retains its technical-possibility qualification.
- Optional access remains distinct from essential access.
- Provider enforcement does not remove Application self-limitation.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 4 preserves limited authority without selecting a Permission syntax, token format or approval mechanism.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 5 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 5 — Revocation, Repository Authority and Stable References

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Application response to revocation, canonical Record survival, Repository authority, durable protocol identifiers, Record URI canonicality and cached-source labelling.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-13-068–079`. Section 26 and later canonical-write requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-063

### Title

Required Application response after revocation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After revocation, an Application **MUST**:

1. stop requesting protected data;
2. stop background processing;
3. stop using delegated keys;
4. terminate protected subscriptions;
5. stop submitting Repository operations;
6. handle retained data according to the approved policy; and
7. update its interface to reflect the disconnected state.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-068
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-064

### Title

No deceptive reconnection pressure

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

After revocation, an Application **MUST NOT** repeatedly pressure the user to reconnect through deceptive interface behaviour.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-069
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-065

### Title

No canonical Record deletion merely because of revocation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** delete canonical Records merely because its access has been revoked.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-070
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-066

### Title

Repository authority over Application-created Records

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Records created through an Application **MUST** remain under Repository authority.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-071
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-067

### Title

Application access loss after revocation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** lose access to Records after revocation.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-072
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-068

### Title

No erasure authority from prior Application access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** gain authority to erase canonical Records merely because it previously had access to or created them.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-073
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-069

### Title

Durable protocol identifiers

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** use the following as durable references to Relay objects:

1. Relay Identifiers;
2. Repository Identifiers;
3. Record URIs;
4. Blob Identifiers; and
5. Schema Identifiers.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-074
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-070

### Title

Application-internal identifier boundary

**Level:** Constitutional

**Normative Keyword:** **MAY / MUST NOT**

### Statement

Application-internal identifiers **MAY** exist, but **MUST NOT** replace protocol-level identifiers.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-075
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-071

### Title

No canonical Application-owned Record identity substitution

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** rewrite a Record URI into an Application-owned identity and then treat the Application-owned identity as canonical.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-076
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-072

### Title

Application URL presentation boundary

**Level:** Architectural

**Normative Keyword:** **MAY / MUST NOT**

### Statement

An Application URL **MAY** point to a presentation of a Record, but **MUST NOT** be treated as the permanent Record identity.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-077
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-073

### Title

Cached or indexed source labelling

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Where an Application displays cached or indexed content, it **SHOULD** retain:

1. source Record URI;
2. source Relay Identifier;
3. observed version;
4. observed Repository Head where relevant; and
5. retrieval time.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-078
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-074

### Title

Qualification of stale cached content

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

An Application **SHOULD NOT** present stale cached content as current without appropriate qualification.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-079
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. Example Record and Application URLs select no required URI syntax, hostname or presentation route.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-068–079` appears in a Source field. All revocation actions, durable protocol references and cached-source fields remain represented.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-13-068–079`.
- Numbering: `REL-CLI-063–074`, continuous after `REL-CLI-062`.
- Normative entries: 12.
- Revocation stops future Application authority without deleting canonical Records.
- Internal identifiers and Application URLs remain subordinate to protocol identifiers.
- Cached-source metadata and stale-content qualification retain SHOULD strength.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 5 preserves canonical Record continuity while separating Application access, presentation and erasure authority.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 6 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 6 — Canonical Writes, Drafts, Concurrency and Deletion

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines canonical write acceptance, local-draft disclosure, pending-operation state, optimistic concurrency and distinctions among deletion, erasure, local hiding and moderation.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-13-080–092`. Section 31 and later restoration requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-075

### Title

No premature published or saved claim

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** tell the user that a change is safely published or saved before the Repository accepts it.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-080
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-076

### Title

Recommended write-state distinctions

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Application interface **SHOULD** distinguish:

1. local draft;
2. pending synchronisation;
3. submitted;
4. accepted into the Relay Repository;
5. rejected; and
6. conflict detected.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-081
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-077

### Title

Local draft storage

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** store local drafts.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-082
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-078

### Title

Accurate draft-location and canonicality disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** accurately disclose whether a draft is:

1. only on the current device;
2. in Application cloud storage;
3. synchronised as a private Relay Record; or
4. accepted into the canonical Repository.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-083
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-079

### Title

No false canonical or backup representation for local drafts

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A local draft **MUST NOT** be presented as canonical or fully backed up when it is not.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-084
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-080

### Title

Pending-operation information

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A pending operation **MUST** retain enough information to determine:

1. target Record URI;
2. expected Record version;
3. intended operation;
4. Application Identity;
5. local timestamp; and
6. synchronisation status.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-085
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-081

### Title

Conflict handling before acceptance

**Level:** Operational

**Normative Keyword:** **MUST / MUST NOT**

### Statement

If Repository state changes before acceptance, an Application **MUST** handle the conflict and **MUST NOT** silently overwrite the changed state.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-086
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-082

### Title

Optimistic-concurrency reference

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Editing Application **MUST** submit the Record version or Repository Head against which an update was prepared.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-087
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-083

### Title

Advanced-state conflict response

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

If canonical state has advanced, an Application **SHOULD**:

1. refresh;
2. compare changes;
3. offer merge;
4. preserve the user's work; and
5. request explicit overwrite where permitted.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-088
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-084

### Title

No silent last-write-wins without Schema authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** use silent last-write-wins behaviour for canonical edits unless the applicable Schema explicitly defines that behaviour.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-089
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-085

### Title

Permission-qualified deletion request

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** request deletion only when its Permission Grant allows it.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-090
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-086

### Title

Recommended deletion-state explanation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

An Application interface **SHOULD** explain the difference between:

1. removing a Record from the Application's view;
2. deleting the canonical Record;
3. requesting content erasure;
4. hiding a Record locally; and
5. applying an Application moderation decision.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-091
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-087

### Title

No conflation of deletion-related actions

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** conflate removal from its view, canonical Record deletion, content erasure, local hiding or an Application moderation decision.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-092
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. Interface-state labels remain semantic distinctions rather than mandatory wording or visual treatment.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-080–092` appears in a Source field. All write states, draft states, pending-operation fields, conflict responses and deletion-related actions remain represented.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-13-080–092`.
- Numbering: `REL-CLI-075–087`, continuous after `REL-CLI-074`.
- Normative entries: 13.
- Safe publication remains contingent on Repository acceptance.
- Silent overwrite and silent last-write-wins remain prohibited with the Schema-defined exception preserved.
- Deletion remains Permission-qualified and distinct from erasure, hiding and moderation.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 6 preserves canonical acceptance and conflict semantics without selecting an interface, merge algorithm or deletion mechanism.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 7 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 7 — Restoration, Unsupported Records and Round-Trip Safety

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Record restoration, unsupported-Schema handling, preserve-only support, unknown-field preservation and round-trip safety.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-13-093–101`. Section 36 and later extension-Schema requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-088

### Title

Restoration as a new canonical operation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

If Record restoration is supported, an Application **MUST** treat restoration as a new canonical operation.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-093
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-089

### Title

Historical deletion-event preservation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** erase the historical deletion Event when restoring a Record.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-094
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-090

### Title

Unsupported-Schema handling

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application encountering an unsupported Schema **MUST**:

1. preserve the Record;
2. avoid destructive editing;
3. display safe metadata where possible;
4. explain that the format is unsupported; and
5. offer an appropriate compatible Application where available.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-095
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-091

### Title

No silent reduced-format conversion

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** silently convert an unsupported Record into a reduced format.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-096
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-092

### Title

Preserve-only support obligations

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application claiming preserve-only support **MUST** preserve:

1. Record URI;
2. Schema;
3. content;
4. extensions;
5. Blob references;
6. provenance;
7. visibility; and
8. version metadata.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-097
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-093

### Title

No render or edit obligation for preserve-only support

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

An Application claiming preserve-only support **MUST NOT** be required to render or edit the preserved Record merely to satisfy preserve-only support.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-098
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-094

### Title

Unknown valid extension-field preservation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When editing a Record it otherwise supports, an Application **MUST** preserve unknown valid extension fields.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-099
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-095

### Title

No stripping another Application's fields

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** parse, rewrite and save a Record in a manner that strips fields belonging to another Application.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-100
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-096

### Title

Round-trip safety test

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A compliant Editing Application **SHOULD** pass a round-trip test that:

1. retrieves a Record containing known and unknown fields;
2. modifies a supported field;
3. submits an update;
4. preserves all unknown fields that remain valid; and
5. retains the same Record URI and Schema.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-101
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. No example payload, renderer, editor or test implementation is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-093–101` appears in a Source field. All unsupported-Schema actions, preserve-only fields and round-trip steps remain represented.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-13-093–101`.
- Numbering: `REL-CLI-088–096`, continuous after `REL-CLI-087`.
- Normative entries: 9.
- Restoration remains conditional on support and preserves deletion history.
- Preserve-only support creates no rendering or editing obligation.
- Unknown-field duties retain validity and otherwise-supported qualifications.
- Round-trip testing retains SHOULD strength.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 7 preserves unsupported data and historical integrity without requiring interpretation or editing support.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 8 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 8 — Extension Openness, Proprietary Formats and Degradation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines portable extension Schemas, extension openness, proprietary-format disclosure, graceful extension degradation and deliberate compatibility sabotage.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-13-102–114`. Section 41 and later local-state requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-097

### Title

Portable extension Schemas

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** define portable extension Schemas for specialised functionality.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-102
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-098

### Title

Recommended extension-Schema publication material

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

For an extension Schema, an Application **SHOULD** publish:

1. Schema definition;
2. documentation;
3. version history;
4. integrity hash;
5. examples;
6. migration guidance; and
7. security considerations.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-104
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-099

### Title

No secret permission to interpret published extensions

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** require competing Applications to obtain secret permission merely to interpret user-owned Records encoded in a published Relay extension Schema.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-105
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-100

### Title

Retained intellectual property in Application assets

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** retain intellectual property in its:

1. implementation;
2. interface;
3. algorithms; and
4. services.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-106
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-101

### Title

No undocumented Schema secrecy as canonical lock-in

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** use undocumented Schema secrecy as the primary lock-in mechanism for canonical user Records.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-107
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-102

### Title

Justified proprietary binary formats

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** use proprietary binary formats where justified.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-108
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-103

### Title

Proprietary-format disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

When using a proprietary binary format, an Application **MUST** disclose:

1. format version;
2. whether documentation exists;
3. whether other Applications may implement it;
4. export alternatives;
5. conversion limitations; and
6. what becomes non-portable.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-109
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-104

### Title

Provider preservation of associated proprietary-format Blob

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

The Provider **MUST** preserve the Blob associated with a proprietary binary format.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-110
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-105

### Title

Underlying-core display when an extension is unsupported

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

If an Application cannot interpret an extension, it **MAY** still display the underlying core Record.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-111
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-106

### Title

Unsupported extension must not block portable core

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An unsupported extension **MUST NOT** prevent access to the portable core unless that prevention is technically unavoidable.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-113
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-107

### Title

No deliberate compatibility sabotage

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** intentionally:

1. generate malformed Records to block other Clients;
2. encrypt ordinary public Records solely to prevent interoperability;
3. change undocumented fields to break competitors;
4. misuse extensions to override core semantics; or
5. create unstable identifiers that fail outside the Application.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-114
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-103`: Extension-Schema identifiers are non-normative examples remains non-normative.
- `REM-13-112`: Core-and-extension degradation example is non-normative remains non-normative.

No namespace syntax, feature taxonomy, proprietary format or degradation interface is selected by these examples.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-102–114` appears in a Source field. Both non-normative entries remain accounted for. All publication materials, intellectual-property categories, proprietary-format disclosures and sabotage prohibitions remain represented.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-13-102–114`.
- Numbering: `REL-CLI-097–107`, continuous after `REL-CLI-096`.
- Normative entries: 11; non-normative entries: 2.
- Proprietary implementation assets remain permitted without making canonical data secret.
- Format documentation availability is disclosed rather than universally mandated.
- Portable-core access retains the technical-unavoidability exception.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 8 allows proprietary differentiation without permitting Schema secrecy or compatibility sabotage.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 9 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 9 — Local State, Derived Data and Canonicalisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines non-canonical local state, user-expected continuity, derived-data creation and provenance, and canonicalisation of derived outputs.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-13-115–125`. Section 46 and later inferred-profile requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-108

### Title

Non-canonical local Application state

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** keep local state that is not canonical.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-115
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-109

### Title

Local-state portability qualification

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

Local Application state **MUST NOT** be required to be portable unless the Application represents it as persistent user-owned state.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-117
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-110

### Title

Portable storage under reasonable continuity expectation

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Application **SHOULD** consider storing state portably when a reasonable user would expect that state to survive replacement of the Application.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-118
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-111

### Title

Substantive-work and digital-life continuity test

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

When assessing portable storage, an Application **SHOULD** consider whether loss of the state would leave the user's substantive work or ongoing digital life trapped in the Application.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-120
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-112

### Title

Derived-data creation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** derive:

1. recommendation scores;
2. feed rankings;
3. summaries;
4. inferred topics;
5. analytics;
6. search indexes;
7. engagement estimates; and
8. reputation projections.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-121
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-113

### Title

Derived data is not automatically canonical

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Derived data **MUST NOT** be treated as automatically canonical.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-122
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-114

### Title

Recommended derived-data provenance

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Where derived data is displayed or saved, an Application **SHOULD** identify:

1. producer;
2. source Records;
3. derivation time;
4. methodology category;
5. whether the result is current; and
6. whether the result entered the canonical Repository.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-123
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-115

### Title

Conditions for canonical derived output

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A derived output **MUST** become canonical only when:

1. the Controller approves or authorises it;
2. the Repository accepts it;
3. provenance is retained; and
4. its Schema permits canonical storage.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-124
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-116

### Title

No unauthorised inferred Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** fill the user's Repository with inferred Records without authority.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-125
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

# 4. Non-Normative Material Accounting

- `REM-13-116`: Local-state examples are non-normative remains non-normative.
- `REM-13-119`: Continuity-state examples are non-normative remains non-normative.

No local-state format, portable feature set, derivation method or methodology taxonomy is selected by these examples.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-115–125` appears in a Source field. Both non-normative entries remain accounted for. All derived-data categories, provenance fields and canonicalisation conditions remain represented.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-13-115–125`.
- Numbering: `REL-CLI-108–116`, continuous after `REL-CLI-107`.
- Normative entries: 9; non-normative entries: 2.
- Local-state portability retains the persistent-user-owned-state exception.
- Continuity assessment retains reasonable-user and replacement qualifications.
- Derived data is not automatically canonical.
- Controller approval, Repository acceptance, provenance and Schema permission remain cumulative.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 9 permits local and derived state without allowing it to become hidden canonical truth.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 10 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 10 — Profiles, Relationships, Counters, Blocks and Mutes

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines hidden-profile controls, portable Relationships, derived Relationship counters, Relationship ownership and the scope of blocks and mutes.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-13-126–140`. Section 51 and later Event requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-117

### Title

No undisclosed persistent behavioural profiles

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** create undisclosed persistent behavioural profiles from Relay data.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-126
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-118

### Title

Inferred-profile disclosure and authority

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Where an Application creates interest profiles, risk scores, inferred identity traits, advertising segments or commercial audience categories, it **MUST** disclose the processing and **MUST** obtain authority where required.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-127
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-119

### Title

No user-authored canonical status without explicit acceptance

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An inferred profile **MUST NOT** be presented as a user-authored canonical Relay Record unless the user explicitly accepts it as such.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-128
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-120

### Title

Relationship Records for replacement-surviving Relationships

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application creating a Relationship **MUST** use Relay Relationship Records where the Relationship is intended to survive Application replacement.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-129
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-121

### Title

No private operational Relationship presented as Relay Relationship

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** keep an operational Relationship solely in its private database while presenting it as a Relay Relationship.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-131
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-122

### Title

Relationship counts are derived values

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Follower, reaction and membership counts **MUST** be treated as derived values.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-132
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-123

### Title

Count is not the canonical Relationship graph

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** treat a Relationship count as the canonical Relationship graph.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-133
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-124

### Title

No universal-precision implication for incomplete counts

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

Where a Relationship count is incomplete or index-dependent, an Application interface **SHOULD NOT** imply universal precision.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-134
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-125

### Title

No Application ownership from introducing identities

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** acquire ownership of a Relationship merely because it introduces the participating identities.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-135
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-126

### Title

Application Relationship presentation and community actions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY**:

1. render the connection;
2. facilitate the request;
3. apply community rules; and
4. choose not to display the Relationship.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-136
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-127

### Title

No blocking authorised canonical Relationship access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** prevent compatible Clients from reading the canonical Relationship Record where authorised.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-137
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-128

### Title

Permitted block and mute models

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Blocks and mutes **MAY** be represented as:

1. canonical private Relay Records;
2. portable preference Records; or
3. Application-local settings.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-138
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-129

### Title

Block and mute model disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** disclose which model applies to a block or mute.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-139
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-130

### Title

No assumption of cross-Client local-block effect

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

A user **SHOULD NOT** be led to assume that an Application-local block automatically applies across all Relay Clients.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-140
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

# 4. Non-Normative Material Accounting

- `REM-13-130`: Portable-Relationship examples are non-normative remains non-normative.

No behavioural-profile taxonomy, Relationship vocabulary, counter algorithm or block/mute representation is selected by the example.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-126–140` appears in a Source field. The non-normative Relationship examples remain accounted for. All inferred-profile categories, counter boundaries, permitted Relationship actions and block/mute models remain represented.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-13-126–140`.
- Numbering: `REL-CLI-117–130`, continuous after `REL-CLI-116`.
- Normative entries: 14; non-normative entries: 1.
- Inferred profiling retains disclosure and authority qualifications.
- User-authored canonical status requires explicit acceptance.
- Counts remain derived and do not become canonical Relationship graphs.
- Local blocks do not imply cross-Client effect.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 10 preserves Relationship ownership and portability without standardising Relationship types or preference storage.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 11 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 11 — Event Authority, Confirmation and Gap Recovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Grant-limited Event subscriptions, duplicate-safe processing, authoritative confirmation, Event-gap recovery and synchronisation-status tracking.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-13-141–151`. Section 56 and later offline requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-131

### Title

Grant-limited Event subscription

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** subscribe only to Events permitted by its Permission Grant.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-141
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-132

### Title

Narrowest practical Event scope

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Application **SHOULD** request the narrowest practical Event scope.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-142
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-133

### Title

Protected Event cessation after revocation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** stop protected Event delivery after revocation.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-143
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-134

### Title

Safe at-least-once Event processing

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** process at-least-once Event delivery safely.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-144
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-135

### Title

Recommended duplicate-side-effect controls

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

To avoid duplicate side effects, an Application **SHOULD** use:

1. Event Identifier;
2. cursor;
3. canonical Record URI; and
4. Commit reference.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-145
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-136

### Title

Authoritative confirmation of sensitive and canonical Events

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Security-sensitive and canonical Events **SHOULD** be confirmed against the authoritative service.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-146
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-137

### Title

No blind trust in unauthenticated notification

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** blindly trust an unauthenticated notification.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-148
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-138

### Title

No current-cache assumption after Event gap

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

If an Application detects or is informed of an Event gap, it **MUST NOT** assume that its local cache is current.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-149
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-139

### Title

Recommended Event-gap recovery

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

After detecting or being informed of an Event gap, an Application **SHOULD** perform:

1. Event replay;
2. Commit synchronisation;
3. collection refresh;
4. snapshot synchronisation; or
5. another authorised recovery process.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-150
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-140

### Title

Synchronisation-status tracking

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A synchronising Application **SHOULD** track:

1. source Repository;
2. authorised scope;
3. last verified Repository Head;
4. last Event cursor;
5. known gaps;
6. pending operations;
7. unresolved conflicts; and
8. last synchronisation time.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-151
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

# 4. Non-Normative Material Accounting

- `REM-13-147`: Event-confirmation actions are non-normative examples remains non-normative.

No Event handler, transport, cursor format, replay mechanism or recovery implementation is selected by the examples.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-141–151` appears in a Source field. The Event-confirmation example remains accounted for. All duplicate controls, gap-recovery options and synchronisation fields remain represented.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-13-141–151`.
- Numbering: `REL-CLI-131–140`, continuous after `REL-CLI-130`.
- Normative entries: 10; non-normative entries: 1.
- Event subscriptions remain bounded by the Permission Grant.
- At-least-once delivery requires safe processing.
- Confirmation and gap recovery retain SHOULD strength.
- Unauthenticated notifications cannot be blindly trusted.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 11 preserves Event authority and recovery without selecting an Event transport or synchronisation implementation.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 12 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 12 — Offline State, Migration, Caching and Deletion Handling

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines offline operation, post-migration reconnection, cache classification and freshness, and deletion handling under declared retention policy.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-13-152–162`. Section 61 and later visibility-change requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-141

### Title

Offline change permission

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A local-first or offline Application **MAY** allow changes without an active connection.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-152
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-142

### Title

Offline-state distinctions

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A local-first or offline Application **MUST** distinguish:

1. local-only state;
2. queued operations;
3. Repository-accepted state; and
4. conflicts.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-153
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-143

### Title

No offline canonical-publication implication

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** imply successful canonical publication while offline.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-154
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-144

### Title

Post-migration Application reconnection

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After Provider migration, an Application **MUST**:

1. refresh identity resolution;
2. verify the new Identity Document;
3. identify the new service endpoints;
4. validate its continuing Permission Grant;
5. obtain new Provider-issued credentials;
6. re-establish Event subscriptions; and
7. resume from the migration boundary.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-155
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-145

### Title

No permanent binding to cached Provider URL

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** bind the user permanently to a cached Provider URL.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-156
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-146

### Title

Recommended cache classifications

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** distinguish:

1. temporary cache;
2. offline working copy;
3. retained external copy;
4. derived index; and
5. canonical Relay Record.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-157
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-147

### Title

No interchangeable cache-category representation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Temporary cache, offline working copy, retained external copy, derived index and canonical Relay Record **MUST NOT** be represented interchangeably.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-158
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-148

### Title

Recommended cached-Record metadata

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Cached Records **SHOULD** retain:

1. Record URI;
2. observed version;
3. retrieval time; and
4. source Repository Head where relevant.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-159
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-149

### Title

Risk- and expectation-based cache refresh

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Application **SHOULD** refresh cached Records according to risk and user expectations.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-160
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-150

### Title

Declared retention policy after canonical deletion

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After receiving or discovering canonical deletion, an Application **MUST** follow its declared retention policy.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-161
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-151

### Title

Recommended deletion-response actions

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

After receiving or discovering canonical deletion, an Application **SHOULD**:

1. remove the Record from active views;
2. stop distributing it;
3. update indexes;
4. retain only permitted metadata; and
5. disclose legal or archival exceptions.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-162
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. No offline merge algorithm, credential flow, cache duration or retention period is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-152–162` appears in a Source field. All offline states, migration actions, cache categories, freshness fields and deletion responses remain represented.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-13-152–162`.
- Numbering: `REL-CLI-141–151`, continuous after `REL-CLI-140`.
- Normative entries: 11.
- Offline changes remain permitted while publication accuracy remains mandatory.
- All migration-reconnection actions remain mandatory.
- Cache classification and freshness retain SHOULD strength.
- Declared retention policy remains binding after canonical deletion.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 12 preserves migration and offline continuity without conflating local, cached and canonical state.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 13 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 13 — Visibility, External Retention and AI Context

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines visibility-change handling, external-retention declarations, distinct AI-purpose disclosure, external model-provider disclosure and AI context minimisation.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-13-163–173`. Section 66 and later AI-output requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-152

### Title

Future access and distribution after visibility restriction

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

If a Record changes from public to restricted or private, an Application **MUST** update future access and distribution.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-163
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-153

### Title

No indefinite public-display authority from prior cache

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A previously public cache **MUST NOT** grant indefinite authority to continue displaying a restricted or private Record as public under Relay compliance.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-164
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-154

### Title

Separate legal and archival exceptions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Legal and archival exceptions **MAY** apply separately to visibility-change handling.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-165
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-155

### Title

External Relay-data retention declaration

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** declare whether it retains Relay data outside the source Repository.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-166
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-156

### Title

Retention declaration accuracy

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application's external-retention declaration **MUST** match its actual behaviour.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-168
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-157

### Title

AI-purpose disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application invoking AI **MUST** disclose whether it performs:

1. inference;
2. summarisation;
3. generation;
4. personalisation;
5. embedding;
6. retrieval;
7. fine-tuning;
8. evaluation;
9. general model training; or
10. human review.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-169
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-158

### Title

No combined permission for all AI uses

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** combine all AI uses under one Permission.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-170
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-159

### Title

External model-provider disclosure

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Where an external model provider receives Relay data, an Application **SHOULD** identify:

1. the provider;
2. data categories sent;
3. processing purpose;
4. retention;
5. training policy;
6. region where relevant; and
7. whether humans may review data.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-171
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-160

### Title

AI context minimisation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An AI Client **MUST** send only the Records reasonably necessary for the requested task.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-172
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-161

### Title

No whole-Repository transmission when a limited set suffices

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

An AI Client **SHOULD NOT** transmit the entire Repository when a limited Record set is sufficient.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-173
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

# 4. Non-Normative Material Accounting

- `REM-13-167`: Retention declarations are non-normative options remains non-normative.

Possible retention labels remain illustrative and select no mandatory vocabulary or retention outcome.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-163–173` appears in a Source field. The non-normative retention options remain accounted for. All AI activities and model-provider disclosure fields remain represented.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-13-163–173`.
- Numbering: `REL-CLI-152–161`, continuous after `REL-CLI-151`.
- Normative entries: 10; non-normative entries: 1.
- Prior public caching creates no indefinite display authority.
- Legal and archival exceptions remain separately permitted.
- Retention declarations must match actual behaviour.
- AI purposes remain distinct and context remains task-limited.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 13 preserves visibility and AI-purpose boundaries without selecting retention vocabulary or a model-provider registry.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 14 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 14 — AI Output, Purpose Separation, Personal Agents and Automation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines ai output, purpose separation, personal agents and automation requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-13-174–181`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-162

### Title

AI-output classification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

AI-generated output **MUST** be clearly classified as:

1. temporary output;
2. local draft;
3. suggested edit;
4. derived Record; or
5. canonical Record.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-174
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-163

### Title

Repository acceptance for canonical AI output

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

AI-generated output **MUST** become canonical only after valid Repository acceptance.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-175
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-164

### Title

AI inference does not imply other AI purposes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Permission for AI inference **MUST NOT** imply Permission for:

1. general model training;
2. fine-tuning;
3. evaluation;
4. human review; or
5. embedding retention.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-176
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-165

### Title

Authority for each materially distinct AI use

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Each materially distinct AI use **MUST** have appropriate authority.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-177
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-166

### Title

Structured AI provenance

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Where an AI-generated or AI-assisted output is saved as a Relay Record, an Application **SHOULD** preserve structured provenance including:

1. Application;
2. model service where appropriate;
3. creation mode;
4. source Records;
5. generation time; and
6. human approval status.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-178
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-167

### Title

Valid Permission Grants for Personal Agents

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An AI Agent acting on behalf of a user **MUST** operate through valid Permission Grants.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-179
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-168

### Title

No authority from Personal Agent description

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Describing an AI Agent as “the user's agent” **MUST NOT** grant:

1. unrestricted Repository access;
2. identity-management authority;
3. migration authority;
4. Permission to train models; or
5. authority to contact other identities.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-180
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-169

### Title

Automation Client declaration

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Automation Client **MUST** declare:

1. trigger;
2. schedule or Event source;
3. actions;
4. resources;
5. background operation;
6. duration;
7. failure behaviour; and
8. loop-prevention behaviour.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-181
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-174–181` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-13-174–181`.
- Numbering: `REL-CLI-162–169`, continuous after `REL-CLI-161`.
- Normative entries: 8; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 14 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 15 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 15 — Background Authority, Automation Attribution and Import Provenance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines background authority, automation attribution and import provenance requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-13-182–189`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-170

### Title

Explicit background authority for user-absent action

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An Application acting while the user is absent **MUST** have explicit background authority.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-182
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-171

### Title

No silent conversion of interactive Grant to permanent automation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A normal interactive Permission Grant **MUST NOT** be silently converted into permanent automation authority.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-183
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-172

### Title

Event receipt does not grant write authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Receiving an Event **MUST NOT** itself grant Permission to perform a write.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-184
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-173

### Title

Separate authority for triggered operation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An Automation Client **MUST** separately possess authority for an operation resulting from an Event trigger.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-185
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-174

### Title

Canonical Automation attribution

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Canonical Records created through Automation **SHOULD** identify:

1. controlling Relay Identity;
2. Automation Application;
3. triggering Event or schedule;
4. Permission Grant; and
5. correlation or workflow identifier.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-186
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-175

### Title

Automation loop-prevention controls

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Automation Clients **SHOULD** support:

1. causation references;
2. correlation identifiers;
3. workflow depth limits;
4. duplicate-Event detection;
5. rate limits; and
6. user-visible pause controls.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-187
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-176

### Title

Import Client definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Import Client **MUST** be treated as a Client that converts external data into Relay Records.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-188
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-177

### Title

Import provenance preservation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Import Client **MUST** preserve provenance including:

1. source service;
2. source identifier;
3. import time;
4. conversion tool;
5. information loss;
6. matching confidence; and
7. user confirmation.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-189
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-182–189` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-13-182–189`.
- Numbering: `REL-CLI-170–177`, continuous after `REL-CLI-169`.
- Normative entries: 8; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 15 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 16 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 16 — Import Verification, Export Integrity and Credential Security

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines import verification, export integrity and credential security requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-13-190–198`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-178

### Title

No cryptographic-verification claim merely from import

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Imported data **MUST NOT** be represented as cryptographically verified merely because it was imported.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-190
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-179

### Title

Controlled duplicate behaviour for repeated import

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

Repeated import of the same source data **SHOULD NOT** create uncontrolled duplicates where the Import Client can recognise prior import.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-192
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-180

### Title

Source identifiers and import history

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Import Client **SHOULD** retain source identifiers and import history.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-193
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-181

### Title

Export Client preservation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Export Client **MUST** preserve:

1. protocol identifiers;
2. Schemas;
3. Records;
4. Blobs;
5. provenance;
6. integrity data; and
7. completeness declaration.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-194
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-182

### Title

No incomplete flattening labelled complete

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Export Client **MUST NOT** flatten a complete Relay export into an incomplete format while labelling the result complete.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-195
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-183

### Title

Application credential protection

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** protect:

1. access tokens;
2. refresh authority;
3. delegated keys;
4. device credentials;
5. local private caches; and
6. encryption keys.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-196
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-184

### Title

No sensitive-credential exposure

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

Sensitive credentials **SHOULD NOT** be exposed in:

1. logs;
2. URLs;
3. analytics;
4. crash reports; or
5. browser storage without appropriate controls.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-197
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-185

### Title

Browser-authorisation redirect protection

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Applications using browser-based authorisation **MUST** protect against:

1. callback substitution;
2. state manipulation;
3. replay;
4. malicious redirects;
5. session fixation; and
6. intercepted authorisation codes.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-198
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

- `REM-13-191`: Imported-username example is non-normative remains non-normative.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-190–198` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-13-190–198`.
- Numbering: `REL-CLI-178–185`, continuous after `REL-CLI-177`.
- Normative entries: 8; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 16 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 17 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 17 — Installation Isolation, Incident Response and Purpose Limitation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines installation isolation, incident response and purpose limitation requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-13-199–208`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-186

### Title

Installation-compromise isolation

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

Compromise of one Application installation **SHOULD NOT** automatically compromise:

1. every installation;
2. root identity authority;
3. recovery authority; or
4. migration authority.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-199
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-187

### Title

Independent installation revocation where supported

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Where supported, each Application installation **SHOULD** have independent revocation.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-200
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-188

### Title

Local restricted and private Record protection

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Applications storing restricted or private Records locally **SHOULD** use suitable device security, such as:

1. platform-secured storage;
2. encryption;
3. authenticated sessions;
4. secure deletion where practical; and
5. inactivity locking.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-201
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-189

### Title

Published Application security contact

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The Application Controller **MUST** publish a security contact.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-202
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-190

### Title

Application incident-response process

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

The Application Controller **MUST** have a process for:

1. key compromise;
2. token compromise;
3. malicious release;
4. data leak;
5. unauthorised retention; and
6. sub-processor compromise.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-203
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-191

### Title

Material incident notification

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Affected users and Providers **SHOULD** be informed of an Application incident where materially necessary.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-204
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-192

### Title

Compromised-Application response

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

If an Application is compromised, it **SHOULD**:

1. revoke affected keys;
2. publish an updated Application Manifest;
3. notify Providers;
4. stop unsafe processing;
5. support user review;
6. identify affected installations or Permission Grants; and
7. require re-authorisation where needed.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-205
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-193

### Title

No automatic invalidation of valid canonical Records after compromise

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application compromise **MUST NOT** automatically invalidate canonical Records previously created through valid authority.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-206
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-194

### Title

Approved and lawful purpose limitation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** use Relay data only for approved and lawful purposes.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-207
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-195

### Title

Record possession does not imply unrelated-use Permission

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Possession of a Record **MUST NOT** imply Permission to use it for:

1. advertising;
2. profiling;
3. resale;
4. general training;
5. unrelated analytics; or
6. identity inference.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-208
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-199–208` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-13-199–208`.
- Numbering: `REL-CLI-186–195`, continuous after `REL-CLI-185`.
- Normative entries: 10; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 17 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 18 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 18 — Data Minimisation, Onward Sharing and Moderation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines data minimisation, onward sharing and moderation requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 86–90 and `REM-13-209–219`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-196

### Title

Application data minimisation

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** retrieve and retain only the data necessary for their function.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-209
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-197

### Title

No unrelated private-collection synchronisation from broad access

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

A Client **SHOULD NOT** synchronise unrelated private collections merely because broader access is available.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-210
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-198

### Title

Onward-sharing disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** disclose onward sharing to:

1. processors;
2. analytics services;
3. model providers;
4. advertisers;
5. affiliates;
6. storage providers; and
7. human reviewers.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-211
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-199

### Title

Responsibility for delegated processing scope

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** remain responsible for ensuring that delegated processing remains within the approved scope.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-212
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-200

### Title

No cross-role use without valid authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A company operating both an Application and another Relay role **MUST NOT** use Application-authorised data for the other role without valid authority.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-213
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-201

### Title

Application display choice

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** decide which Records it displays.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-215
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-202

### Title

Permitted Application moderation actions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY**:

1. hide content;
2. apply labels;
3. rank content;
4. block identities;
5. restrict participation; and
6. enforce community standards.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-216
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-203

### Title

Application moderation distinctions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** distinguish Application moderation from:

1. canonical deletion;
2. Repository invalidity;
3. Identity termination; and
4. Provider suspension.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-217
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-204

### Title

No false non-existence claim for hidden valid Record

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

If an Application hides a valid Record, it **SHOULD NOT** falsely state that the Record does not exist.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-218
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

- `REM-13-214`: Cross-role data-use examples are non-normative remains non-normative.
- `REM-13-219`: Accurate hidden-Record status is non-normative example remains non-normative.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-209–219` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 86–90; `REM-13-209–219`.
- Numbering: `REL-CLI-196–204`, continuous after `REL-CLI-195`.
- Normative entries: 9; non-normative entries: 2.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 18 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 19 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 19 — Presentation Integrity, Shutdown and Schema Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines presentation integrity, shutdown and schema continuity requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-13-220–230`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-205

### Title

Canonical source reference for transformed presentation

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

When displaying a transformed, shortened or moderated version of a Record, an Application **SHOULD** retain the canonical source reference.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-220
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-206

### Title

Clear material presentation transformation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** materially alter the apparent meaning or attribution of a Record without making the transformation clear.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-221
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-207

### Title

Durable-compatibility exit plan

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

An Application claiming durable Relay compatibility **SHOULD** publish an exit plan addressing:

1. final Application Manifest status;
2. key revocation;
3. user notification;
4. local-data export;
5. externally retained data;
6. Event-subscription closure;
7. delegated-key revocation;
8. Schema preservation; and
9. open-source or replacement options where offered.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-223
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-208

### Title

Canonical Record survival after Application disappearance

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If an Application disappears, canonical Relay Records **MUST** remain in user Repositories.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-224
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-209

### Title

Continued reading by other Applications

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

If an Application disappears, other Applications **MAY** continue reading supported Schemas.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-225
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-210

### Title

Unsupported extension preservation after disappearance

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If an Application disappears, unsupported extension Records **MUST** remain preserved.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-226
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-211

### Title

Grant expiry or revocability after disappearance

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

If an Application disappears, active Permission Grants **SHOULD** expire or remain revocable.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-227
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-212

### Title

Delegated-key cessation after disappearance

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

If an Application disappears, delegated keys **SHOULD** cease to function.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-228
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-213

### Title

No published-Schema disappearance that strands Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application shutting down **MUST NOT** make published Schemas disappear where doing so would strand user Records.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-229
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-214

### Title

Schema continuity material

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Application shutting down **SHOULD** preserve or mirror:

1. Schema definitions;
2. documentation;
3. integrity hashes;
4. conformance fixtures; and
5. migration guidance.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-230
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-222`: Presentation-transformation examples are non-normative remains non-normative.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-220–230` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-13-220–230`.
- Numbering: `REL-CLI-205–214`, continuous after `REL-CLI-204`.
- Normative entries: 10; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 19 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 20 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 20 — Minimum Compliance and Conformance Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines minimum compliance and conformance tests requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 96–100 and `REM-13-231–237`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-215

### Title

Minimum Relay-compatible Application compliance

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Relay-compatible Application **MUST**:

1. publish a valid Application Manifest;
2. request explicit limited Permissions;
3. use stable Relay identifiers;
4. distinguish local from canonical state;
5. preserve unknown valid extensions;
6. handle revocation;
7. avoid hidden canonical substitutes;
8. disclose non-portable features;
9. follow migration and resolution updates;
10. process Events safely;
11. preserve provenance;
12. protect credentials; and
13. accurately state its support level.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-231
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-CLI-216

### Title

Application conformance-test scope

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

The conformance suite **MAY** test:

1. partial Permission Grant behaviour;
2. revoked-Grant enforcement;
3. Record URI preservation;
4. unknown-field round trip;
5. unsupported-Schema preservation;
6. stale-update conflict handling;
7. local-versus-canonical status;
8. duplicate Event handling;
9. Event-gap recovery;
10. Provider-migration reconnection;
11. AI-purpose separation;
12. background-authority enforcement;
13. Application replacement; and
14. shutdown continuity.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-232
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-CLI-217

### Title

Canonical Record Rule demonstration

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A test Application **MAY** be required to demonstrate that:

1. material user-created state is written to canonical Relay Records;
2. portable extension Records are documented;
3. derived state can be rebuilt;
4. local-only state is classified; and
5. non-portable state is disclosed.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-233
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-CLI-218

### Title

Internal-feature and exported-representation comparison

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A Canonical Record Rule test **MAY** compare the Application's internal user-facing features with the exported Relay representation.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-234
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-CLI-219

### Title

Editing-Application round-trip test

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A compliant Editing Application **SHOULD**:

1. read a Record containing known and unknown extensions;
2. edit a supported field;
3. submit the update;
4. preserve unsupported valid data;
5. retain the Record URI;
6. retain provenance; and
7. produce a valid canonical update.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-235
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-CLI-220

### Title

Replaced Application not required for continuation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The original Application **MUST NOT** be required for a replacement Application to continue supported canonical Record and Relationship activity.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-237
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-236`: Replacement-test actors and sequence are non-normative remains non-normative.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-231–237` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 96–100; `REM-13-231–237`.
- Numbering: `REL-CLI-215–220`, continuous after `REL-CLI-214`.
- Normative entries: 6; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 20 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 21 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 21 — Application Compliance Invariants and Scenario Accounting

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the application-compliance invariants and their non-normative scenario accounting.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 101–105 and `REM-13-238–261`.

---

# 3. Requirements

---

## REL-CLI-221

### Title

No Application ownership of Relay Identity through access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** own a Relay Identity merely because the user accesses the Identity through that Application.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-238
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-222

### Title

No Application ownership of canonical Records created under user authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** own canonical Records merely because it creates them under user authority.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-239
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-223

### Title

Stable Record URI across Application replacement

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Record URI **MUST** remain stable across Application replacement.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-240
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-224

### Title

Interface ownership without digital-continuity ownership

**Level:** Constitutional

**Normative Keyword:** **MAY** / **MUST NOT**

### Statement

An Application **MAY** own its interface and software, but **MUST NOT** own the user's canonical digital continuity.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-241
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-225

### Title

No undisclosed superior hidden source of user-created truth

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application's hidden internal database **MUST NOT** become an undisclosed superior source of user-created truth.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-242
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-226

### Title

Non-portable state classification and disclosure

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Non-portable feature state **MUST** be classified and disclosed.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-243
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-227

### Title

No destruction of unknown valid Schemas and extensions

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Unknown valid Schemas and extensions **MUST NOT** be destroyed.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-244
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-228

### Title

Local draft not canonical before Repository acceptance

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A local draft **MUST NOT** be treated as canonical until the Repository accepts it.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-245
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-229

### Title

Revocation stops authority without deleting canonical Records

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

Revoking an Application **MUST** stop its future authority but **MUST NOT** delete canonical Records previously created through it.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-246
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-230

### Title

No implied Permission across actions or purposes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Permission for one action or purpose **MUST NOT** imply Permission for another.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-247
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-231

### Title

No model-training Permission from AI inference

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

AI inference Permission **MUST NOT** imply model-training Permission.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-248
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-232

### Title

Event-trigger write-authority invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Receiving an Event **MUST NOT** grant write authority.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-249
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-233

### Title

Cached data does not become canonical

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Cached data **MUST NOT** become canonical merely by being cached.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-250
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-234

### Title

Application moderation does not alter Repository validity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application moderation **MUST NOT** alter Repository validity.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-251
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-235

### Title

Provider change does not require Application-owned identity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Changing Relay Provider **MUST NOT** require creation of a new Application-owned identity.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-252
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-236

### Title

Derived data requires valid acceptance for canonicality

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Derived data **MUST NOT** become canonical without valid acceptance.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-253
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-237

### Title

Application URL does not replace Record URI

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application URL **MUST NOT** replace the canonical Record URI.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-254
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-238

### Title

Application disappearance does not destroy supported canonical Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application disappearance **MUST NOT** destroy canonical supported Records.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-255
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-239

### Title

First-party and third-party ownership-rule parity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

First-party and third-party Applications **MUST** be subject to the same fundamental ownership rules.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-256
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-240

### Title

Compliance-claim profile and limitation disclosure

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Application compliance claims **MUST** identify the supported profile and limitations.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-257
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-258`: Publishing Application scenario is non-normative remains non-normative.
- `REM-13-259`: Decorative Relay copy is a non-compliant example remains non-normative.
- `REM-13-260`: Unknown-field destruction is a non-compliant example remains non-normative.
- `REM-13-261`: Application-owned Relationship is a non-compliant example remains non-normative.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-238–261` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 101–105; `REM-13-238–261`.
- Numbering: `REL-CLI-221–240`, continuous after `REL-CLI-220`.
- Normative entries: 20; non-normative entries: 4.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 21 preserves the source's normative and non-normative boundaries without resolving later open questions.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 22 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 22 — Non-Compliant Examples

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves the non-compliant examples in Sections 106–110 without converting them into additional normative requirements.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 106–110 and `REM-13-262–266`.

---

# 3. Requirements

No `REL-CLI` identifier is allocated in this part. All five extracted entries are explicitly non-normative examples.

---

# 4. Non-Normative Material Accounting

- `REM-13-262`: Hidden training is a non-compliant example remains a non-normative non-compliance example.
- `REM-13-263`: False save status is a non-compliant example remains a non-normative non-compliance example.
- `REM-13-264`: Revocation retaliation is a non-compliant example remains a non-normative non-compliance example.
- `REM-13-265`: Proprietary identity substitution is a non-compliant example remains a non-normative non-compliance example.
- `REM-13-266`: Hidden non-portable collaboration is a non-compliant example remains a non-normative non-compliance example.

The examples preserve hidden training, false save status, revocation retaliation, proprietary identity substitution and hidden non-portable collaboration as illustrations only.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-262–266` is accounted for. None receives a `REL-CLI` identifier or creates an independent conformance obligation.

---

# 6. Editorial QA

- Coverage: Sections 106–110; `REM-13-262–266`.
- Numbering: no allocation; the previous endpoint remains `REL-CLI-240`.
- Normative entries: 0; non-normative entries: 5.
- No example is converted into MUST, SHOULD or MAY behaviour.
- The next normative allocation remains `REL-CLI-241`.

---

# Editorial Review Notes

Part 22 is an accounting-only catalogue part and is ready for founder review and later canonical assembly.

---

<!-- Part 23 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 23 — Canonical Completeness, Portability and Client Identity Open Questions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves unresolved design questions without selecting answers or manufacturing normative requirements.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 111–115. It follows `REM-13-266` without allocating a new REM or `REL-CLI` identifier.

---

# 3. Requirements

No `REL-CLI` identifier is allocated because these sections contain questions rather than settled protocol requirements.

---

# 4. Open-Question Accounting

### Section 111 — Canonical completeness threshold

It remains unresolved how conformance tests determine whether an Application's Relay representation is materially complete enough for the feature it claims to support. No completeness metric, comparison method, threshold or feature-specific rule is selected.

### Section 112 — Non-portable feature disclosure

It remains unresolved which standard vocabulary should describe Portable, Partially portable, Preserved but unsupported, Application-dependent, Local-only and Derived states. The listed terms remain candidate vocabulary and do not become a normative enumeration.

### Section 113 — Rich editing state

It remains unresolved which collaborative editing concepts should receive common Relay Schemas rather than remain Application extensions. No common collaborative Schema or extension boundary is selected.

### Section 114 — Client-side encryption

It remains unresolved how Applications should support end-to-end encrypted Records while preserving multi-Application interoperability. No encryption method, key model or interoperability mechanism is selected.

### Section 115 — Application Manifests

It remains unresolved whether every command-line tool and local open-source Client requires a registered Application Identity or whether some may use user-controlled local credentials. No registration exception, local-credential profile or Identity mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every source question in Sections 111–115 has an explicit accounting subsection. No hidden default, preferred answer or provisional settlement is introduced.

---

# 6. Editorial QA

- Coverage: Sections 111–115.
- Numbering: no allocation; the previous endpoint remains `REL-CLI-240`.
- Normative entries: 0; unresolved questions: 5.
- Candidate terms, mechanisms and assurance modes remain non-normative.
- The next normative allocation remains `REL-CLI-241`.

---

# Editorial Review Notes

Part 23 is an accounting-only catalogue part and is ready for founder review and later canonical assembly.

---

<!-- Part 24 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 24 — Authority, Certification, Proprietary Formats and Agent Open Questions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves unresolved design questions without selecting answers or manufacturing normative requirements.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 116–120. It follows `REM-13-266` without allocating a new REM or `REL-CLI` identifier.

---

# 3. Requirements

No `REL-CLI` identifier is allocated because these sections contain questions rather than settled protocol requirements.

---

# 4. Open-Question Accounting

### Section 116 — Local-first authority

It remains unresolved how locally signed offline Commits interact with Provider-issued Permission Grants and multi-device conflict resolution. No offline-authority hierarchy, signature rule, Permission reconciliation method or conflict algorithm is selected.

### Section 117 — Application certification

It remains unresolved which compliance profiles require automated testing, independent review or full certification. No profile-to-assurance mapping, certifier or certification threshold is selected.

### Section 118 — Proprietary formats

It remains unresolved what minimum documentation or export obligation applies when an Application uses a proprietary canonical Blob format. No documentation minimum, export format or conversion requirement is selected.

### Section 119 — Derived profiling

It remains unresolved which inferred profiles require explicit consent and which may remain transient Application behaviour. No profile taxonomy, consent threshold or transience duration is selected.

### Section 120 — AI Agent autonomy

It remains unresolved which additional safeguards apply when an AI Client acts continuously across several Relay collections. No autonomy profile, collection limit, supervision rule or additional safeguard is selected.

---

# 5. Consolidation and Traceability Record

Every source question in Sections 116–120 has an explicit accounting subsection. No hidden default, preferred answer or provisional settlement is introduced.

---

# 6. Editorial QA

- Coverage: Sections 116–120.
- Numbering: no allocation; the previous endpoint remains `REL-CLI-240`.
- Normative entries: 0; unresolved questions: 5.
- Candidate terms, mechanisms and assurance modes remain non-normative.
- The next normative allocation remains `REL-CLI-241`.

---

# Editorial Review Notes

Part 24 is an accounting-only catalogue part and is ready for founder review and later canonical assembly.

---

<!-- Part 25 -->

# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 25 — Provisional Baseline and Core Continuity Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the explicitly provisional Relay v0.1 baseline and the core Application continuity principle.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 121–124 and `REM-13-267–288`.

---

# 3. Requirements

---

## REL-CLI-241

### Title

Unified Application and Client compliance model

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Applications and Clients **MUST** be covered by one compliance model.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-267
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-242

### Title

Provisional profile-specific compliance claims

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Application and Client compliance claims **MUST** be profile-specific.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-268
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-243

### Title

Identity and signed Manifest for networked non-public Applications

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Every networked non-public Application **MUST** have a stable Application Identity and signed Application Manifest.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-269
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-244

### Title

Limited explicit and revocable Permissions

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Applications **MUST** request limited, explicit and revocable Permissions.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-270
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-245

### Title

Stable Relay identifiers as canonical references

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

**Provisional — Relay v0.1:** Applications **MUST** use stable Relay identifiers as canonical references and **MUST NOT** substitute internal identifiers for them.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-271
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-246

### Title

Portable storage of user-created canonical state

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** User-created canonical state **MUST** be stored in Relay Records or documented portable extensions where practical.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-272
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-247

### Title

Material non-portable state disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Material non-portable state **MUST** be disclosed.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-273
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-248

### Title

Unknown valid Schema and extension-field preservation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Unknown valid Schemas and extension fields **MUST** be preserved.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-274
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-249

### Title

Draft and pending-operation distinction from canonical state

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Local drafts and pending operations **MUST** remain clearly distinguishable from canonical state.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-275
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-250

### Title

Conflict handling for stale updates

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Stale updates **MUST** receive conflict handling.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-276
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-251

### Title

Canonical Record survival after Application revocation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

**Provisional — Relay v0.1:** Application revocation **MUST NOT** remove canonical Records.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-277
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-252

### Title

Application moderation separate from Repository validity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Application moderation **MUST** remain separate from Repository validity.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-278
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-253

### Title

Distinct AI Permission purposes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** AI inference, embedding, fine-tuning, evaluation and general model training **MUST** remain distinct Permission purposes.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-279
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-254

### Title

Explicit authority for background Automation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Background Automation **MUST** require explicit authority.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-280
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-255

### Title

Idempotent Event-delivery processing

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Event delivery **MUST** be processed idempotently.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-281
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-256

### Title

Canonical resynchronisation after Event gaps

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Event gaps **MUST** trigger canonical resynchronisation.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-282
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-257

### Title

Provider-migration following through identity resolution

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Applications **MUST** follow Provider migration through identity resolution.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-283
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-258

### Title

First-party canonical ownership parity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** First-party Applications **MUST** remain subject to the same canonical ownership principles as other Applications.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-284
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-259

### Title

Unrestricted proprietary experience design

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** Proprietary experience design **MAY** remain unrestricted.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-285
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-260

### Title

Provisional disappearance continuity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

**Provisional — Relay v0.1:** Application disappearance **MUST NOT** destroy supported canonical Records.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-286
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-261

### Title

Feature portability and honest classification

**Level:** Conformance

**Normative Keyword:** **MUST NOT** / **MUST**

### Statement

**Provisional — Relay v0.1:** Application compliance **MUST NOT** require every feature to be portable, but **MUST** require honest classification of what is and is not portable.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-287
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-262

### Title

Core Application continuity principle

**Level:** Constitutional

**Normative Keyword:** **MAY** / **MUST NOT**

### Statement

An Application **MAY** build any experience, workflow, algorithm or interface, but **MUST NOT** require the user to surrender identity, Records, Relationships or continuity in exchange for using it.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-288
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-267–288` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 121–124; `REM-13-267–288`.
- Numbering: `REL-CLI-241–262`, continuous after `REL-CLI-240`.
- Normative entries: 22; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 25 preserves the source's normative and non-normative boundaries without resolving later open questions.

This part is ready for founder review and later canonical assembly.
