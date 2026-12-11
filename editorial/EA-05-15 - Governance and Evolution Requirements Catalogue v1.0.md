# EA-05-15 — Governance and Evolution Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Governance and Evolution

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

**Review Basis:** `EA-05R-15 — Governance and Evolution Requirements Catalogue Review` — Complete

---

## Abstract

This document is the canonical Governance and Evolution Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-15 Parts 1–29 and preserves bidirectional traceability to REM-15 and the authoritative Governance and Evolution Model.

All seventeen open questions remain explicitly unresolved. All nineteen Section 143 decisions remain visibly provisional. All forty-six explicitly non-normative REM entries remain outside unsupported normative promotion. Parts 25–28 preserve zero-requirement source accounting.

## Catalogue Statistics

| Measure | Value |
|---|---:|
| Source sections | 144 |
| REM entries accounted for | 305 |
| Catalogue parts | 29 |
| Normative requirements | 259 |
| Requirement range | REL-GOV-001 through REL-GOV-259 |
| Non-normative REM entries excluded | 46 |
| Open design questions carried forward | 17 |
| Provisional requirements carried forward | 19 |
| Zero-requirement accounting parts | 4 |

## Table of Contents

1. Governance Definition, Purpose and Constitutional Foundation
2. Technical Choice and Constitutional Change
3. Provider, Migration and Continuity Principles
4. Control, Security and Replaceable Stewardship
5. Stewardship Limits and Governance Bodies
6. Editors, Forums and Specification Authority
7. Conformance Authority, Precedent and Proposal Foundations
8. Proposal Lifecycle States
9. Rejection and Change Categories
10. Schema, Deprecation and High-Impact Change Categories
11. Review Disciplines
12. Capture Review, Decision Methods and Evidence
13. Independent Implementation and Public Review
14. Version Semantics and Support
15. Downgrade, Historical Verification and Namespaces
16. Namespace Governance and Core Schema Stability
17. Core Schema and Conformance-Test Governance
18. Certification and Security Response
19. Disclosure, Emergency Change and Conflicts
20. Implementation Influence, Funding and Intellectual Property
21. Implementation Licensing and Governance Transparency
22. Governance Replacement and Forks
23. Continuity Custodians, Appeals and Disputes
24. Governance Operations, Invariants and Compliance Scenarios
25. Divergence, Capture, Succession and Invalid Governance
26. Non-Compliant Governance and Stewardship Structure
27. Constitutional Authority, Representation and Namespace Questions
28. Proposal, Implementation, Certification, Funding and Key Questions
29. Succession, Patents, Provisional Decisions and Core Principle

---

<!-- Part 1 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 1 — Governance Definition, Purpose and Constitutional Foundation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines governance definition, purpose and constitutional foundation requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 1–5 and `REM-15-001–024`.

---

# 3. Requirements

---

## REL-GOV-001

### Title

Governance and Evolution Model definition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The Relay Governance and Evolution Model **MUST** define how the Relay Protocol, core Schemas, reserved namespaces, conformance profiles and official specifications may change over time.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-001
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-002

### Title

Governance non-ownership boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay governance **MUST NOT** own Relay Identities, Relay Repositories, Relay Records, Provider infrastructure, Applications, implementations, user Relationships or third-party Schemas.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-002
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-04
- CI-01

---

## REL-GOV-003

### Title

Governance stewardship role

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay governance **MUST** be treated as a stewardship function.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-003
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-GOV-004

### Title

Shared technical commons and unilateral control

**Level:** Architectural

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

Relay governance **MUST** maintain the shared technical commons required for independent implementations to interoperate and **MUST NOT** allow one company, Provider, Application or implementation to redefine Relay unilaterally.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-004
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-GOV-005

### Title

Evolution without ownership

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay **MUST** be capable of evolving without becoming owned.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-005
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-01
- CI-12

---

## REL-GOV-006

### Title

Governance Model purpose

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Governance and Evolution Model **MUST** define who may propose and review changes, how decisions are made, which principles may not be weakened, how specifications and namespaces are maintained, how conformance requirements evolve, how security emergencies are handled and how governance may be replaced.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-006
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-007

### Title

Protection from capture and paralysis

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Governance and Evolution Model **MUST** protect Relay from governance capture and governance paralysis.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-007
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-12

---

## REL-GOV-008

### Title

Governance capture definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Governance capture **MUST** be treated as one organisation gaining practical control over the protocol and bending it toward its commercial interests.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-008
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-12

---

## REL-GOV-009

### Title

Governance paralysis definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Governance paralysis **MUST** be treated as the protocol becoming unable to respond to security failures, cryptographic changes, interoperability problems, new technologies, implementation experience or legitimate user needs.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-009
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-010

### Title

Stability and adaptability balance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay **MUST** remain stable enough to trust and adaptable enough to survive.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-010
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-12

---

## REL-GOV-011

### Title

Governance-layer distinction

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay governance **MUST** distinguish constitutional principles, protocol requirements, implementation choices and Application or Provider policy.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-011
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-GOV-012

### Title

Layer-specific change thresholds

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Constitutional principles, protocol requirements, implementation choices and Application or Provider policy **MUST** have different change thresholds.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-012
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-GOV-013

### Title

Constitutional-principle definition

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Constitutional principles **MUST** define Relay's permanent ownership and continuity guarantees.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-013
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-01
- CI-12

---

## REL-GOV-014

### Title

Protocol-requirement definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Protocol requirements **MUST** define interoperable technical behaviour.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-014
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-015

### Title

Implementation-choice definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Implementation choices **MUST** define how an implementation satisfies protocol requirements internally.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-015
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-12

---

## REL-GOV-016

### Title

Application and Provider policy definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Application and Provider policy **MUST** define optional service, moderation and commercial decisions within protocol boundaries.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-016
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-GOV-017

### Title

No silent constitutional rule from popularity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A popular implementation or policy **MUST NOT** silently become a constitutional rule.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-017
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-12

---

## REL-GOV-018

### Title

Continuity Principle

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

No future Relay version **MAY** intentionally reduce a Controller's ownership, portability or continuity below the minimum guarantees of an earlier compliant version.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-018
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-01
- CI-12

---

## REL-GOV-019

### Title

Prohibited future-version regressions

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A future Relay version **MUST NOT** make Relay Identities permanently Provider-owned, make Repository migration optional for compliant Providers, make Record URIs Application-dependent, make Permission Grants irrevocable, make Application replacement impossible, make Identity recovery depend on one commercial service, make canonical Records inseparable from proprietary interfaces or permit disposal of unknown valid data during migration.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-019
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-04
- CI-01

---

## REL-GOV-020

### Title

Permitted future-model improvements

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A future Relay version **MAY** introduce models that are more secure, private, efficient, usable, decentralised or interoperable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-020
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-021

### Title

No removal of continuity capability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A future Relay version **MUST NOT** remove the underlying ability of a person to preserve continuity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-021
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-12

---

## REL-GOV-022

### Title

Constitutional objects

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay governance **MUST** treat Relay Identity, Controller authority, Provider replaceability, Application replaceability, Repository portability, stable Record identity, explicit Permission, revocation, Relationship continuity, independent verification, preservation of unknown valid data, role separation and open implementation rights as constitutional objects.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-022
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-04
- CI-01

---

## REL-GOV-023

### Title

Clarification and strengthening of constitutional objects

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Constitutional objects **MAY** be clarified or strengthened.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-023
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-12

---

## REL-GOV-024

### Title

No dominant-implementation removal

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A constitutional object **MUST NOT** be removed merely because its removal benefits a dominant implementation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-024
- `design-notes/15-governance-and-evolution-model.md`, Sections 1–5

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-001–024` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 1–5; `REM-15-001–024`.
- Numbering: `REL-GOV-001–024`.
- Normative entries: 24; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 2 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 2 — Technical Choice and Constitutional Change

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines technical choice and constitutional change requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 6–10 and `REM-15-025–036`.

---

# 3. Requirements

---

## REL-GOV-025

### Title

Evolvable non-constitutional technical choices

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Hash and signature algorithms, serialisation, compression, transport protocols, database architecture, Event-delivery mechanisms, Schema language, identifier encoding, storage systems and synchronisation optimisations **MAY** evolve.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-025
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-026

### Title

Technical change continuity constraint

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Changes to non-constitutional technical systems **MUST** preserve constitutional continuity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-026
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-12

---

## REL-GOV-027

### Title

Constitutional Regression definition

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A proposal **MUST** be treated as a Constitutional Regression when it would materially weaken Controller authority, portability, migration, Application replaceability, Provider replaceability, Permission boundaries, independent verification, durable Record identity or open implementation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-027
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-04
- CI-01

---

## REL-GOV-028

### Title

No ordinary acceptance of Constitutional Regression

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Constitutional Regression **MUST NOT** be accepted through ordinary protocol evolution.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-029
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-12

---

## REL-GOV-029

### Title

Extraordinary amendment mechanism

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** require a mechanism for correcting or redefining a constitutional rule under extraordinary circumstances.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-030
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-12

---

## REL-GOV-030

### Title

Constitutional amendment safeguards

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A constitutional amendment **SHOULD** require clearly identified necessity, public rationale, documented alternatives, compatibility analysis, user-impact analysis, an extended review period, an extraordinary approval threshold, implementation diversity, a migration path and explicit acknowledgement of affected constitutional guarantees.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-031
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-031

### Title

Prohibited purpose-negating changes

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A change **MAY** remain prohibited even with broad support where it would negate Relay's purpose.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-032
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-12

---

## REL-GOV-032

### Title

Persistent Controller principle

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

People and other valid Controllers **MUST** be treated as the persistent entities of Relay.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-033
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-12

---

## REL-GOV-033

### Title

Replaceable participant principle

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Providers and Applications **MUST** be treated as replaceable participants.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-034
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-GOV-034

### Title

Application experience competition

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** differentiate through design, workflow, algorithms, features, community and performance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-035
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-12

---

## REL-GOV-035

### Title

No Application competition through capture

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** compete by capturing Identity or canonical data.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-036
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-01
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-028`: Constitutional Regression examples are non-normative remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-025–036` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 6–10; `REM-15-025–036`.
- Numbering: `REL-GOV-025–035`.
- Normative entries: 11; non-normative entries: 1.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 3 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 3 — Provider, Migration and Continuity Principles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines provider, migration and continuity principles requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 11–15 and `REM-15-037–047`.

---

# 3. Requirements

---

## REL-GOV-036

### Title

Provider service competition

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Providers **SHOULD** compete through reliability, security, support, price, jurisdiction, storage, privacy, recovery and performance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-037
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-037

### Title

No Provider competition through captivity

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Providers **MUST NOT** compete by making departure technically impossible.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-038
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-038

### Title

Migration not failure or concession

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Migration **MUST NOT** be treated as a failure, breach or exceptional concession.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-039
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-039

### Title

Migration as normal capability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Migration **MUST** be treated as a normal protocol capability.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-040
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-040

### Title

Provider loss without continuity loss

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A successful Provider **MAY** lose a customer to another Provider without the user losing continuity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-041
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-041

### Title

Unknown-data preservation

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A compliant system **SHOULD** preserve valid Records and extensions it does not understand.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-042
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-12

---

## REL-GOV-042

### Title

No destruction authority from non-interpretation

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Lack of interpretation **MUST NOT** be treated as Permission to destroy valid data.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-043
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-043

### Title

Backward-continuity capabilities

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Protocol evolution **SHOULD** preserve the ability to resolve older Identities, verify older Records, interpret earlier Schemas, migrate earlier Repositories and understand historical signatures.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-044
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-08
- CI-12

---

## REL-GOV-044

### Title

No permanent recommendation requirement

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Backward continuity **MUST NOT** require every old feature to remain actively recommended forever.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-045
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-12

---

## REL-GOV-045

### Title

No unilateral authority from implementation adoption

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A widely used implementation **MUST NOT** gain the right to redefine Relay unilaterally.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-046
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-046

### Title

No specification authority from market share

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Market share **MUST NOT** be treated as specification authority.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-047
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-037–047` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 11–15; `REM-15-037–047`.
- Numbering: `REL-GOV-036–046`.
- Normative entries: 11; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 4 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 4 — Control, Security and Replaceable Stewardship

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines control, security and replaceable stewardship requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 16–20 and `REM-15-048–058`.

---

# 3. Requirements

---

## REL-GOV-047

### Title

No impractical theoretical ownership

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** preserve theoretical ownership while making ordinary use impractical.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-048
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-01
- CI-12

---

## REL-GOV-048

### Title

Governance usability considerations

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** consider recovery, onboarding, Permissions, migration, comprehensibility and accessibility.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-049
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-049

### Title

Expert-only control failure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A system that only experts can control **MUST** be treated as having failed part of Relay's purpose.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-050
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-12

---

## REL-GOV-050

### Title

Security without captivity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Security improvements **MUST NOT** make Providers permanently indispensable, user-held recovery impossible, independent verification inaccessible or migration dependent on one vendor.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-051
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-051

### Title

Joint security and replaceability design

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Strong security and replaceability **MUST** be designed together.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-052
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-052

### Title

Governance self-application

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay governance **MUST** apply Relay's own principles to itself.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-053
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-12

---

## REL-GOV-053

### Title

Replaceable governance body

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The governance body **MUST** remain capable of replacement or reorganisation without destroying the protocol, core namespace or specification history.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-054
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-054

### Title

Independent stewardship

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** be stewarded by an independent organisation or process.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-055
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-055

### Title

Possible mature governance structures

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A mature governance structure **MAY** take the form of a non-profit foundation, standards consortium, public technical organisation, federated governance body or multi-stakeholder institution.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-056
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-056

### Title

No structural identity with dominant Provider

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

The Stewardship Body **SHOULD NOT** be structurally identical to one dominant commercial Relay Provider.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-057
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-01
- CI-12

---

## REL-GOV-057

### Title

Stewardship responsibilities

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

The Stewardship Body **MAY** publish official specifications, maintain constitutional principles, coordinate protocol versions, maintain reserved namespaces, publish core Schemas, govern conformance profiles, maintain test suites, coordinate security disclosures, archive specification history, facilitate public technical discussion and recognise independent certification bodies.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-058
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-11

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-048–058` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-15-048–058`.
- Numbering: `REL-GOV-047–057`.
- Normative entries: 11; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 5 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 5 — Stewardship Limits and Governance Bodies

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines stewardship limits and governance bodies requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-15-059–072`.

---

# 3. Requirements

---

## REL-GOV-058

### Title

Stewardship Body limitations

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The Stewardship Body **MUST NOT** own Relay Identities, operate a mandatory global Provider, require all traffic through its infrastructure, approve every third-party Schema, control every Application directory, access private Repositories by default or convert stewardship into commercial platform ownership.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-059
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-04
- CI-01

---

## REL-GOV-059

### Title

Multi-constituency governance

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay governance **SHOULD** include representation from several constituencies.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-060
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-060

### Title

No permanent constituency control

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

No one constituency **SHOULD** permanently control ordinary protocol development.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-062
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-061

### Title

Technical Steering Council scope

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A Technical Steering Council **MAY** oversee specification quality, protocol consistency, version planning, technical proposals, test-suite alignment and implementation feedback.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-063
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-062

### Title

Council conflict disclosure

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Technical Steering Council members **SHOULD** disclose employers, financial interests, Provider affiliations, Application affiliations and relevant conflicts.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-064
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-04
- CI-11

---

## REL-GOV-063

### Title

Constitutional Council review

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A Constitutional Council **MAY** review whether major proposals comply with Relay's foundational guarantees.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-065
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-064

### Title

No API-design responsibility

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Constitutional Council **MUST NOT** be treated as responsible for designing APIs.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-066
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-065

### Title

Constitutional Council evaluation scope

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Constitutional review **MUST** evaluate whether changes weaken continuity, portability, authority, replaceability, openness or role separation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-067
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-GOV-066

### Title

Alternative constitutional-review structures

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Constitutional review **MAY** be performed by a dedicated council or through a formal review stage.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-068
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-067

### Title

Topic-specific Working Groups

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Governance **MAY** establish topic-specific Working Groups.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-069
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-068

### Title

Working Group proposal drafting

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Working Groups **MAY** draft proposals.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-071
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-069

### Title

No independent protocol redefinition by Working Group

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Working Group **MUST NOT** independently redefine the official protocol.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-072
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-061`: Governance constituency examples are non-normative remains non-normative.
- `REM-15-070`: Working Group examples are non-normative remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-059–072` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-15-059–072`.
- Numbering: `REL-GOV-058–069`.
- Normative entries: 12; non-normative entries: 2.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 6 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 6 — Editors, Forums and Specification Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines editors, forums and specification authority requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-15-073–085`.

---

# 3. Requirements

---

## REL-GOV-070

### Title

Specification Editor responsibilities

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Specification Editors **MUST** maintain document structure, terminology, issue tracking, accepted-proposal integration, publication formatting and change logs.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-073
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-071

### Title

No unilateral Editor behavioural authority

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Specification Editors **MUST NOT** gain unilateral authority to introduce substantive behavioural changes.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-074
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-072

### Title

Implementer Forum feedback

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Implementer Forum **MAY** provide structured feedback from organisations and individuals building Relay systems.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-075
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-12

---

## REL-GOV-073

### Title

Implementer Forum issue identification

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

An Implementer Forum **MAY** identify ambiguous requirements, incompatible interpretations, performance issues, deployment challenges, missing test cases and migration failures.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-076
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-074

### Title

Popularity and practical-evidence boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT** / **MUST**

### Statement

Implementation popularity **MUST NOT** automatically determine protocol policy, but practical implementation evidence **MUST** be considered seriously.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-077
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-12

---

## REL-GOV-075

### Title

User Forum review scope

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A User Forum or public-interest review process **SHOULD** examine migration usability, consent clarity, recovery, data-loss risks, accessibility, real-world lock-in and non-technical harms.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-078
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-076

### Title

Governance not exclusively engineering

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Relay governance **MUST NOT** become exclusively an engineering exercise.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-079
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-12

---

## REL-GOV-077

### Title

Official specification authority

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The official Relay specification **MUST** be authoritative for protocol conformance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-080
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-078

### Title

No silent normative redefinition

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

The reference implementation, largest Provider, most popular Application, test suite alone and unofficial documentation sites **MUST NOT** silently redefine normative behaviour.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-081
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-GOV-079

### Title

Open specification-suite conflict resolution

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A conflict between the specification and test suite **MUST** be resolved openly.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-082
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-080

### Title

Reference implementation roles

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The reference implementation **MUST** be treated as an example, test target, implementation aid and source of practical feedback.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-083
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-081

### Title

No automatic reference-implementation correctness

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

The reference implementation **MUST NOT** be treated as automatically correct merely because it is official or widely deployed.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-084
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-12

---

## REL-GOV-082

### Title

Inconsistent implementation treatment

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Implementation behaviour inconsistent with the specification **MUST** be treated as a bug or specification ambiguity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-085
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-073–085` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-15-073–085`.
- Numbering: `REL-GOV-070–082`.
- Normative entries: 13; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 7 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 7 — Conformance Authority, Precedent and Proposal Foundations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines conformance authority, precedent and proposal foundations requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-15-086–097`.

---

# 3. Requirements

---

## REL-GOV-083

### Title

Conformance suite operationalises specification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The conformance suite **MUST** operationalise the specification.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-086
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-084

### Title

No absent normative behaviour from suite

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

The conformance suite **MUST NOT** introduce material normative behaviour absent from the published specification.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-087
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-085

### Title

Normative test traceability

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Every normative test **SHOULD** reference the requirement it tests.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-088
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-086

### Title

Implementation precedent may inform proposals

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Past implementation behaviour **MAY** inform proposals.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-089
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-12

---

## REL-GOV-087

### Title

No protocol law from long use

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Past implementation behaviour **MUST NOT** become permanent protocol law merely through long use.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-090
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-12

---

## REL-GOV-088

### Title

Responses to specification divergence

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Where widespread behaviour diverges from the specification, governance **MAY** update implementations, clarify the specification, formalise a compatible extension, define a migration path or deprecate the behaviour.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-091
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-089

### Title

RIP process for substantive change

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Substantive changes **SHOULD** be introduced through a Relay Improvement Proposal.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-092
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-12

---

## REL-GOV-090

### Title

RIP proposal scope

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A Relay Improvement Proposal **MAY** propose a protocol feature, core Schema, conformance profile, governance change, security improvement, deprecation, clarification or interoperability profile.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-093
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-091

### Title

Proposal contents

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A proposal **SHOULD** include title, authors, status, change category, affected protocol sections, problem statement, proposed behaviour, rationale, alternatives, compatibility impact, migration plan, security, privacy and accessibility impacts, implementation experience, conformance implications and constitutional assessment.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-095
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-092

### Title

Proposal states

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A proposal **MAY** move through Draft, Under Discussion, Experimental, Candidate, Accepted, Rejected, Deferred, Withdrawn, Superseded, Final and Deprecated states.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-096
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-12

---

## REL-GOV-093

### Title

Refinable proposal-state model

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The exact proposal-state model **MAY** be refined.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-097
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-094`: RIP acronym provisional note remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-086–097` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-15-086–097`.
- Numbering: `REL-GOV-083–093`.
- Normative entries: 11; non-normative entries: 1.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 8 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 8 — Proposal Lifecycle States

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines proposal lifecycle states requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-15-098–106`.

---

# 3. Requirements

---

## REL-GOV-094

### Title

Draft proposal definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Draft **MUST** be treated as incomplete and open to substantial change.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-098
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-12

---

## REL-GOV-095

### Title

No normative effect from Draft

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Draft **MUST NOT** have normative effect.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-099
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-12

---

## REL-GOV-096

### Title

Experimental implementation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Experimental proposal **MAY** be implemented for learning without becoming part of core Relay compliance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-100
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-12

---

## REL-GOV-097

### Title

Experimental feature constraints

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Experimental features **MUST** be namespaced, optional, non-destructive, clearly identified and unable to weaken existing compliant behaviour.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-101
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-098

### Title

Candidate proposal definition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Candidate proposal **MUST** be treated as technically mature enough for implementation trials, interoperability testing, security review and conformance-draft preparation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-102
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-099

### Title

Candidate remains non-final

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Candidate proposal **MUST** remain non-final.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-103
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-12

---

## REL-GOV-100

### Title

Accepted proposal definition

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Accepted proposal **MUST** have completed the required review and approval process.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-104
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-12

---

## REL-GOV-101

### Title

Accepted proposal integration boundary

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Accepted proposal **MAY** still require integration into a versioned specification before becoming normative.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-105
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-102

### Title

Final proposal definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Final proposal **MUST** have been incorporated into an official Relay specification, profile or governance document.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-106
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-098–106` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-15-098–106`.
- Numbering: `REL-GOV-094–102`.
- Normative entries: 9; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 9 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 9 — Rejection and Change Categories

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines rejection and change categories requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-15-107–116`.

---

# 3. Requirements

---

## REL-GOV-103

### Title

Rejected proposal archive

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Rejected proposal **MUST** remain archived with rationale, objections, relevant discussion and possible conditions for reconsideration.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-107
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-104

### Title

Institutional memory for rejected ideas

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Rejected ideas **SHOULD NOT** disappear from institutional memory.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-108
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-105

### Title

Editorial Change definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Editorial Change **MUST** be limited to spelling, formatting, broken references or wording without behavioural effect.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-109
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-106

### Title

Expedited editorial review

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Editorial Change **MAY** use an expedited review process.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-110
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-107

### Title

Clarification definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Clarification **MUST** make existing intended behaviour more precise without changing conformant outcomes.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-111
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-108

### Title

Clarification escalation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

If two reasonable implementations would behave differently before a Clarification, the change **MAY** require broader review as more than editorial.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-112
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-109

### Title

Compatible Addition definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Compatible Addition **MUST** introduce optional capability without breaking existing compliant systems.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-113
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-110

### Title

New Profile definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A New Profile **MUST** define an optional interoperable capability set.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-115
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-111

### Title

New Profile support boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Existing implementations **MUST NOT** be required to support a New Profile unless they claim that profile.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-116
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-114`: Compatible Addition examples are non-normative remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-107–116` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-15-107–116`.
- Numbering: `REL-GOV-103–111`.
- Normative entries: 9; non-normative entries: 1.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 10 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 10 — Schema, Deprecation and High-Impact Change Categories

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines schema, deprecation and high-impact change categories requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-15-117–128`.

---

# 3. Requirements

---

## REL-GOV-112

### Title

Reserved core Schema proposal

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A proposal **MAY** introduce a new Schema under the reserved Relay namespace.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-117
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-113

### Title

Minimal Core test for new Schema

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A new Schema under the reserved Relay namespace **MUST** satisfy the Minimal Core test.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-118
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-114

### Title

Deprecation preservation duties

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Deprecation **MUST** discourage future use while preserving historical verification, migration, export and a documented replacement path.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-119
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-115

### Title

Deprecation is not immediate removal

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Deprecation **MUST NOT** be treated as immediate removal.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-120
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-116

### Title

Breaking Change definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Breaking Change **MUST** be treated as a change that makes previously compliant implementations or objects incompatible without adaptation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-121
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-117

### Title

Breaking Change safeguards

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Breaking Change **MUST** require strong justification, a migration plan, a long transition, dual support where feasible and an elevated approval threshold.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-122
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-118

### Title

Security Emergency definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Security Emergency **MUST** address an active severe vulnerability.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-123
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-119

### Title

Accelerated emergency procedure constraints

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A Security Emergency **MAY** use accelerated procedures while preserving accountability, limited scope, later public review, rollback or revision and constitutional constraints.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-124
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-120

### Title

No emergency governance shortcut

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Emergency authority **MUST NOT** become a general shortcut around governance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-125
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-121

### Title

Constitutional Amendment definition

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Constitutional Amendment **MUST** be treated as a change to foundational guarantees or governance structure.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-126
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-122

### Title

Highest amendment scrutiny

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Constitutional Amendment **MUST** receive the highest level of scrutiny and approval.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-127
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-123

### Title

Presumptive rejection of weakening proposal

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A proposal intended primarily to weaken portability or Controller authority **SHOULD** be presumptively rejected.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-128
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-117–128` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-15-117–128`.
- Numbering: `REL-GOV-112–123`.
- Normative entries: 12; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 11 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 11 — Review Disciplines

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines review disciplines requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-15-129–135`.

---

# 3. Requirements

---

## REL-GOV-124

### Title

Technical review considerations

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Technical review **SHOULD** consider consistency, implementability, interoperability, complexity, performance, failure modes, migration and testability.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-129
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-125

### Title

Security review considerations

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Security review **SHOULD** consider new authority paths, key compromise, replay, downgrade, privacy leakage, denial of service, role confusion and malicious Provider or Application behaviour.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-130
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-04
- CI-11

---

## REL-GOV-126

### Title

Privacy review considerations

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Privacy review **SHOULD** consider new public metadata, graph exposure, cross-role data use, inference risk, retention, AI processing, Resolver leakage and migration copies.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-131
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-GOV-127

### Title

Portability review question

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Every substantive proposal **SHOULD** answer whether it makes any Provider, Application, registry, governance body or infrastructure operator harder to replace.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-132
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-GOV-128

### Title

Dependency justification and mitigation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A proposal that makes an actor or infrastructure harder to replace **MUST** justify the dependency and provide mitigation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-133
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-129

### Title

Accessibility review scope

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Changes affecting authentication, consent, recovery, migration, user interfaces or Identity presentation **SHOULD** receive accessibility review.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-134
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-01
- CI-12

---

## REL-GOV-130

### Title

Inclusive technical sovereignty

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Technical sovereignty that excludes users with disabilities **MUST** be treated as incomplete sovereignty.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-135
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-129–135` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-15-129–135`.
- Numbering: `REL-GOV-124–130`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 12 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 12 — Capture Review, Decision Methods and Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines capture review, decision methods and evidence requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-15-136–143`.

---

# 3. Requirements

---

## REL-GOV-131

### Title

Competition and capture review

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Major proposals **SHOULD** be reviewed for whether they privilege one implementation, require proprietary infrastructure, create unreasonable certification barriers, centralise resolution, advantage incumbents or prevent small Providers or local Clients from participating.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-136
- `design-notes/15-governance-and-evolution-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-GOV-132

### Title

Constitutional proposal disclosure

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A proposal **MUST** identify affected constitutional objects, whether continuity is strengthened or weakened and whether role separation, migration or user authority changes.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-137
- `design-notes/15-governance-and-evolution-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-01
- CI-11

---

## REL-GOV-133

### Title

Consensus preference

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Relay governance **SHOULD** prefer reasoned consensus over simple majority voting for technical decisions.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-138
- `design-notes/15-governance-and-evolution-model.md`, Sections 56–60

### Related Invariants

- CI-12

---

## REL-GOV-134

### Title

Consensus requirements

**Level:** Operational

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

Reasoned consensus **MUST** require that objections are heard, major concerns are addressed, alternatives are considered and remaining disagreement is documented; it **MUST NOT** require unanimous agreement.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-139
- `design-notes/15-governance-and-evolution-model.md`, Sections 56–60

### Related Invariants

- CI-12

---

## REL-GOV-135

### Title

Voting use

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Voting **MAY** be used when consensus cannot be reached or formal approval is required.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-140
- `design-notes/15-governance-and-evolution-model.md`, Sections 56–60

### Related Invariants

- CI-12

---

## REL-GOV-136

### Title

Commercial-bloc voting protection

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Voting rules **SHOULD** prevent one commercial bloc from controlling decisions through membership volume alone.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-141
- `design-notes/15-governance-and-evolution-model.md`, Sections 56–60

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-142`: Voting mechanisms are non-normative remains non-normative.
- `REM-15-143`: Approval thresholds are non-normative remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-136–143` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-15-136–143`.
- Numbering: `REL-GOV-131–136`.
- Normative entries: 6; non-normative entries: 2.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 13 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 13 — Independent Implementation and Public Review

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines independent implementation and public review requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-15-144–153`.

---

# 3. Requirements

---

## REL-GOV-137

### Title

Implementation evidence for major additions

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Major technical additions **SHOULD** normally require at least two independent implementations or one implementation and one independent prototype, interoperability testing and draft conformance tests.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-144
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-138

### Title

Independent implementation definition

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Two implementations **MUST** be treated as independent only when they are not merely deployments of the same codebase, controlled by one organisation, dependent on one hidden proprietary service or sharing the same unreviewed internal library for the tested feature.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-145
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-139

### Title

Honest diversity assessment

**Level:** Architectural

**Normative Keyword:** **MUST NOT** / **SHOULD**

### Statement

Shared open libraries **MUST NOT** automatically eliminate independence, but implementation diversity **SHOULD** be assessed honestly.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-146
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

## REL-GOV-140

### Title

Public proposal review period

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Substantive proposals **SHOULD** remain publicly reviewable for a defined minimum period.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-147
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

## REL-GOV-141

### Title

Category-specific review period

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A public review period **MAY** vary by change category.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-148
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

## REL-GOV-142

### Title

Emergency restricted review and later transparency

**Level:** Operational

**Normative Keyword:** **MAY** / **MUST**

### Statement

A Security Emergency **MAY** initially use restricted review but **MUST** receive later transparent review.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-149
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

## REL-GOV-143

### Title

Published objection record

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Serious unresolved objections **SHOULD** be published with the final decision to preserve minority reasoning, future reconsideration, implementation warnings and institutional accountability.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-150
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

## REL-GOV-144

### Title

Protocol-version components

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Official Relay versions **SHOULD** identify a major version, minor version and revision or errata level.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-151
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-152`: Version example is non-normative remains non-normative.
- `REM-15-153`: Versioning scheme remains unresolved remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-144–153` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-15-144–153`.
- Numbering: `REL-GOV-137–144`.
- Normative entries: 8; non-normative entries: 2.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 14 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 14 — Version Semantics and Support

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines version semantics and support requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-15-154–160`.

---

# 3. Requirements

---

## REL-GOV-145

### Title

Major-version contents

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A major version **MAY** include breaking technical changes, major architectural change, a revised conformance baseline or replacement of foundational mechanisms.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-154
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-146

### Title

Major-version migration planning

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A major version **MUST** require explicit migration and compatibility planning.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-155
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-147

### Title

Minor-version contents

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A minor version **MAY** add backward-compatible capabilities, optional profiles, new Schemas, new service descriptors or non-breaking security improvements.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-156
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-148

### Title

Revision contents

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A revision **MAY** include Clarifications, Editorial Changes, non-behavioural improvements and errata.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-157
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-12

---

## REL-GOV-149

### Title

Published version-support status

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** publish active, supported, maintenance, deprecated and security-only versions and end-of-support guidance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-158
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-12

---

## REL-GOV-150

### Title

Multi-version implementation support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During transitions, Providers and Applications **MAY** support several Relay versions.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-159
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-GOV-151

### Title

Declared version support

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Identity Documents and service Manifests **SHOULD** declare supported versions, preferred version and minimum secure version.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-160
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-01
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-154–160` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-15-154–160`.
- Numbering: `REL-GOV-145–151`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 15 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 15 — Downgrade, Historical Verification and Namespaces

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines downgrade, historical verification and namespaces requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-15-161–170`.

---

# 3. Requirements

---

## REL-GOV-152

### Title

No insecure version downgrade

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Version negotiation **MUST NOT** allow an attacker to force an insecure older version.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-161
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-12

---

## REL-GOV-153

### Title

Minimum safe version guidance

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** publish minimum safe version guidance following severe vulnerabilities.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-162
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-12

---

## REL-GOV-154

### Title

Long-term historical verification

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

After deprecation, the ecosystem **SHOULD** retain enough documentation and software to verify historical Records, read old exports, interpret old Identity Documents, understand deprecated Schemas and migrate where feasible.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-163
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-01
- CI-08

---

## REL-GOV-155

### Title

Reserved namespace authority

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay governance **MAY** reserve namespaces required for shared protocol meaning.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-164
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-156

### Title

Minimal Core admission test

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Schema or Event **MUST** enter the reserved namespace only when multiple unrelated implementations need common meaning, portability materially depends on standardisation, the concept is sufficiently stable, external namespacing would cause harmful fragmentation and governance burden is justified.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-167
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-157

### Title

No central approval for external innovation

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Third-party Schemas, Event types and extensions **SHOULD NOT** require central approval when they use valid external namespaces.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-168
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-158

### Title

Governance coordinates the commons

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Governance **MUST** coordinate the shared commons.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-169
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-12

---

## REL-GOV-159

### Title

Governance does not approve all innovation

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Governance **MUST NOT** approve all innovation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-170
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-165`: Reserved namespace examples are non-normative remains non-normative.
- `REM-15-166`: Reserved naming convention unresolved remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-161–170` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-15-161–170`.
- Numbering: `REL-GOV-152–159`.
- Normative entries: 8; non-normative entries: 2.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 16 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 16 — Namespace Governance and Core Schema Stability

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines namespace governance and core schema stability requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-15-171–180`.

---

# 3. Requirements

---

## REL-GOV-160

### Title

Reserved namespace allocation criteria

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Reserved namespace allocation **SHOULD** require a clear purpose, conflict analysis, semantic definition, security review, interoperability need, test fixtures and a versioning plan.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-171
- `design-notes/15-governance-and-evolution-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-161

### Title

Abusive namespace registration response

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Governance **MAY** reject or remove abusive namespace registrations intended only to block legitimate names, impersonate another publisher, mislead implementers or create artificial scarcity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-172
- `design-notes/15-governance-and-evolution-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-162

### Title

External namespace publisher authority

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

External namespaces **SHOULD** ordinarily be tied to verifiable publisher authority.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-173
- `design-notes/15-governance-and-evolution-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-163

### Title

No silent namespace transfer

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A namespace **MUST NOT** be transferred silently.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-174
- `design-notes/15-governance-and-evolution-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-164

### Title

Namespace transfer safeguards

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Namespace transfer **SHOULD** require current authority, new authority, public notice, signed transition, historical continuity and a clear effect on existing Schemas.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-175
- `design-notes/15-governance-and-evolution-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-165

### Title

Abandoned namespace attribution

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When a publisher disappears, existing Schemas **MUST** remain attributable to that publisher.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-176
- `design-notes/15-governance-and-evolution-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-166

### Title

Abandoned namespace preservation options

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Another party **MAY** mirror or preserve abandoned Schemas, fork them under a new namespace or maintain compatibility tools.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-177
- `design-notes/15-governance-and-evolution-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-167

### Title

No casual namespace reassignment

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

An abandoned namespace **SHOULD NOT** be casually reassigned.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-178
- `design-notes/15-governance-and-evolution-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-168

### Title

Conservative core Schema evolution

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Core Schemas **SHOULD** evolve conservatively.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-179
- `design-notes/15-governance-and-evolution-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-169

### Title

No core Schema from fashion alone

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A fashionable Application feature **MUST NOT** be treated as sufficient reason to add a core Schema.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-180
- `design-notes/15-governance-and-evolution-model.md`, Sections 76–80

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-171–180` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-15-171–180`.
- Numbering: `REL-GOV-160–169`.
- Normative entries: 10; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 17 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 17 — Core Schema and Conformance-Test Governance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines core schema and conformance-test governance requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-15-181–187`.

---

# 3. Requirements

---

## REL-GOV-170

### Title

Core Schema proposal contents

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A core Schema proposal **SHOULD** include an interoperability use case, at least two intended implementations, privacy analysis, lifecycle rules, versioning and migration plans, sample and invalid Records and conformance fixtures.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-181
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-171

### Title

New identifier for breaking Schema semantics

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A breaking semantic change **MUST** require a new major Schema Identifier.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-182
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-172

### Title

Historical Schema validity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Old Schema versions **MUST** remain valid and preservable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-183
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-173

### Title

Core Schema deprecation contents

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Core Schema deprecation **SHOULD** provide a reason, replacement, migration guidance, continued preservation requirement, historical verification support and expected support timeline.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-184
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-174

### Title

Open conformance suite

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The official conformance suite **MUST** be openly reviewable, independently runnable, versioned, linked to specification requirements and reproducible.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-185
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-175

### Title

No secret normative test

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A normative test **MUST NOT** be added secretly.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-186
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-176

### Title

Test-change documentation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A test change **SHOULD** identify its specification requirement, expected behaviour, affected profiles, compatibility impact and reason.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-187
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-181–187` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-15-181–187`.
- Numbering: `REL-GOV-170–176`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 18 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 18 — Certification and Security Response

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines certification and security response requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 86–90 and `REM-15-188–194`.

---

# 3. Requirements

---

## REL-GOV-177

### Title

Test-specification conflict response

**Level:** Conformance

**Normative Keyword:** **MUST** / **SHOULD** / **MUST NOT**

### Statement

Where a test conflicts with the specification, the discrepancy **MUST** be reported, affected certification **SHOULD** be reviewed, the test **MUST NOT** silently redefine the protocol and governance **MUST** clarify or amend the specification.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-188
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-178

### Title

Multiple certification providers

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** recognise multiple independent certification providers.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-189
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-GOV-179

### Title

No mandatory commercial certifier

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Certification **MUST NOT** require purchasing services from one mandatory commercial operator.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-190
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-180

### Title

Conformance mark protection

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Governance **MAY** protect official Relay conformance marks against misleading use.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-191
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-181

### Title

Conformance mark meaning

**Level:** Conformance

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

An official Relay conformance mark **MUST** represent tested profile compliance and **MUST NOT** be treated as general endorsement.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-192
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-182

### Title

Security response process

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Relay governance **SHOULD** maintain a process for receiving vulnerability reports, coordinating affected implementations, assessing severity, preparing advisories, managing embargoes, updating tests, publishing mitigations and supporting cryptographic transitions.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-193
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-183

### Title

Security advisory contents

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A security advisory **SHOULD** identify affected versions and profiles, severity, exploitation conditions, mitigations, upgrade guidance, compatibility implications and disclosure timeline.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-194
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-188–194` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 86–90; `REM-15-188–194`.
- Numbering: `REL-GOV-177–183`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 19 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 19 — Disclosure, Emergency Change and Conflicts

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines disclosure, emergency change and conflicts requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-15-195–203`.

---

# 3. Requirements

---

## REL-GOV-184

### Title

Temporary security confidentiality

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Temporary confidentiality **MAY** be used while patches are prepared, Providers are notified, active exploitation is assessed or users are protected.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-195
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-185

### Title

Limited accountable confidentiality

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Security confidentiality **MUST** remain limited and accountable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-196
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-12

---

## REL-GOV-186

### Title

Emergency specification actions

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

An emergency specification update **MAY** temporarily disable an unsafe feature, raise minimum versions, deprecate a key algorithm, require additional verification or alter conformance status.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-197
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-187

### Title

Ordinary review after emergency

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Emergency specification changes **MUST** later receive ordinary review.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-198
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-188

### Title

Planned cryptographic transition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Governance **MUST** support planned transition when a hash or signature system weakens, canonical encoding becomes unsafe or key sizes become inadequate.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-199
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-12

---

## REL-GOV-189

### Title

Cryptographic-transition continuity

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A cryptographic transition **SHOULD** preserve historical verification, stable logical identifiers, migration and dual-signature or checkpoint paths where needed.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-200
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-190

### Title

Conflict-of-interest disclosure

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Governance participants **SHOULD** disclose relevant employment, ownership, investment, Provider or Application operation, patent interests, certification revenue and consulting relationships.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-201
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-04
- CI-01

---

## REL-GOV-191

### Title

Recusal requirement

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A governance participant **MAY** be required to recuse from decisions directly affecting a significant private interest.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-202
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-192

### Title

Recusal and technical input

**Level:** Operational

**Normative Keyword:** **SHOULD NOT** / **MAY**

### Statement

Recusal **SHOULD NOT** prevent technical input but **MAY** restrict formal decision authority.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-203
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-195–203` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-15-195–203`.
- Numbering: `REL-GOV-184–192`.
- Normative entries: 9; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 20 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 20 — Implementation Influence, Funding and Intellectual Property

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines implementation influence, funding and intellectual property requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 96–100 and `REM-15-204–214`.

---

# 3. Requirements

---

## REL-GOV-193

### Title

Dominant implementation expertise

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A dominant implementation **MAY** provide valuable expertise.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-204
- `design-notes/15-governance-and-evolution-model.md`, Sections 96–100

### Related Invariants

- CI-12

---

## REL-GOV-194

### Title

No specification authority from dependency

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A dominant implementation **MUST NOT** gain unilateral specification authority merely because many users depend on it.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-205
- `design-notes/15-governance-and-evolution-model.md`, Sections 96–100

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-195

### Title

Diverse implementation input

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** actively seek input from smaller implementations, independent Clients, self-hosters, public-interest groups and competing Providers.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-206
- `design-notes/15-governance-and-evolution-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-196

### Title

Funding transparency

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

The Stewardship Body **SHOULD** publish major funding sources, sponsor terms, restricted funding, financial reports and conflicts.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-207
- `design-notes/15-governance-and-evolution-model.md`, Sections 96–100

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-GOV-197

### Title

No protocol control through funding

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Funding **MUST NOT** purchase protocol control.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-208
- `design-notes/15-governance-and-evolution-model.md`, Sections 96–100

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-198

### Title

Open specification terms

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Relay specifications, core Schemas and conformance materials **SHOULD** be available under terms permitting reading, implementation, testing, redistribution, archival, translation and derivative documentation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-209
- `design-notes/15-governance-and-evolution-model.md`, Sections 96–100

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-199

### Title

Patent policy

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** adopt a patent policy preventing contributors from using essential protocol patents to block compliant implementation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-210
- `design-notes/15-governance-and-evolution-model.md`, Sections 96–100

### Related Invariants

- CI-12

---

## REL-GOV-200

### Title

Trademark protection

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Relay trademarks **MAY** protect against false compliance claims, impersonation and misleading certification.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-213
- `design-notes/15-governance-and-evolution-model.md`, Sections 96–100

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-201

### Title

Trademark-use boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Trademark control **MUST NOT** prevent independent discussion, implementation or interoperability.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-214
- `design-notes/15-governance-and-evolution-model.md`, Sections 96–100

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-211`: Patent-policy examples are non-normative remains non-normative.
- `REM-15-212`: Patent legal structure unresolved remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-204–214` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 96–100; `REM-15-204–214`.
- Numbering: `REL-GOV-193–201`.
- Normative entries: 9; non-normative entries: 2.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 21 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 21 — Implementation Licensing and Governance Transparency

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines implementation licensing and governance transparency requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 101–105 and `REM-15-215–223`.

---

# 3. Requirements

---

## REL-GOV-202

### Title

No uniform implementation licence

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require every implementation to use one software licence.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-215
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-12

---

## REL-GOV-203

### Title

Compliance-claim interoperability and conformance

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Protocol interoperability and conformance **MUST** remain mandatory for compliance claims.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-217
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-204

### Title

Public governance records

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** publish proposals, meeting minutes, decisions, votes, objections, conflicts, test changes, specification history and security advisories after appropriate disclosure.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-218
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-205

### Title

Permitted private-session purposes

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Private discussion **MAY** be used when necessary for active vulnerabilities, personnel matters, legal privilege or sensitive negotiations.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-219
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-12

---

## REL-GOV-206

### Title

Limited confidentiality

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The scope and duration of governance confidentiality **SHOULD** be limited.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-220
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-12

---

## REL-GOV-207

### Title

Substantive decision rationale

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Every substantive accepted or rejected proposal **SHOULD** include a rationale explaining the problem, decision, alternatives, major objections, expected effects and review requirements.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-221
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-12

---

## REL-GOV-208

### Title

Governance-record preservation

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Governance records **SHOULD** be preserved through public repositories, signed releases, independent mirrors, institutional archives or content-addressed copies.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-222
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-12

---

## REL-GOV-209

### Title

No single-site specification-history dependency

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Specification history **SHOULD NOT** depend on one website remaining online.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-223
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-216`: Implementation-licence examples remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-215–223` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 101–105; `REM-15-215–223`.
- Numbering: `REL-GOV-202–209`.
- Normative entries: 8; non-normative entries: 1.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 22 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 22 — Governance Replacement and Forks

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines governance replacement and forks requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 106–110 and `REM-15-224–233`.

---

# 3. Requirements

---

## REL-GOV-210

### Title

Replaceable Stewardship Body

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay’s Stewardship Body **MUST** remain replaceable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-224
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-211

### Title

Stewardship-transfer continuity

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A valid stewardship transfer **SHOULD** preserve specification history, reserved namespaces, conformance materials, trademarks where legally possible, security records, the proposal archive and constitutional commitments.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-226
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-212

### Title

Governance-fork possibility

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Because specifications are open, a governance fork **MAY** occur and a forked project **MAY** publish a different protocol direction.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-228
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-213

### Title

Governance-fork differentiation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A governance fork **MUST** use distinguishable versioning, distinguishable governance identity, honest compatibility claims and clear namespace treatment.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-229
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-01
- CI-08
- CI-12

---

## REL-GOV-214

### Title

No deceptive official-continuity impersonation

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A governance fork **MUST NOT** deceptively impersonate official continuity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-230
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-12

---

## REL-GOV-215

### Title

Trademark does not determine technical truth

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Legal trademark alone **SHOULD NOT** determine technical truth after a governance fork.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-232
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-225`: Replacement-cause examples remains non-normative.
- `REM-15-227`: Transfer-trigger examples remains non-normative.
- `REM-15-231`: Post-fork legitimacy factors remains non-normative.
- `REM-15-233`: Succession model unresolved remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-224–233` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 106–110; `REM-15-224–233`.
- Numbering: `REL-GOV-210–215`.
- Normative entries: 6; non-normative entries: 4.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 23 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 23 — Continuity Custodians, Appeals and Disputes

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines continuity custodians, appeals and disputes requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 111–115 and `REM-15-234–243`.

---

# 3. Requirements

---

## REL-GOV-216

### Title

Emergency continuity custodians

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Governance **MAY** designate independent custodians capable of preserving specifications, keys, namespace records, test suites and archives if the Stewardship Body becomes unavailable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-234
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-217

### Title

No ordinary control from preservation

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Custodians **MUST NOT** gain ordinary protocol control merely through preservation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-235
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-12

---

## REL-GOV-218

### Title

Technical-appeal scope

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A contributor or implementation **MAY** appeal proposal rejection, a certification result, a namespace decision, a conformance interpretation or a procedural failure.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-236
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-219

### Title

Documented and time-bound appeals

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

The technical-appeal process **SHOULD** be documented and time-bound.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-237
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-12

---

## REL-GOV-220

### Title

Independent constitutional appeal

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A proposal alleged to violate constitutional principles **MAY** receive independent review.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-238
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-12

---

## REL-GOV-221

### Title

Constitutional-review focus

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Constitutional review **SHOULD** focus on continuity and authority rather than commercial preference.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-239
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-222

### Title

Certification disputes do not affect user authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Certification disputes **MUST NOT** affect hosted users’ identities or repository ownership.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-241
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-01
- CI-11
- CI-12

---

## REL-GOV-223

### Title

Technical and legal naming distinction

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** distinguish technical namespace authority from broader legal naming rights.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-243
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-240`: Certification-dispute examples remains non-normative.
- `REM-15-242`: Namespace-dispute examples remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-234–243` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 111–115; `REM-15-234–243`.
- Numbering: `REL-GOV-216–223`.
- Normative entries: 8; non-normative entries: 2.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 24 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 24 — Governance Operations, Invariants and Compliance Scenarios

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines governance operations, invariants and compliance scenarios requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 116–120 and `REM-15-244–262`.

---

# 3. Requirements

---

## REL-GOV-224

### Title

Mature governance operations

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A mature governance system **SHOULD** support proposal submission and classification, reviewer assignment, public discussion, conflict recording, constitutional/security/privacy review, candidate specifications, implementation trials, draft conformance tests, approval or rejection with rationale, protocol and Schema releases, deprecation, security advisories, historical archiving and stewardship transfer.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-244
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-08
- CI-11

---

## REL-GOV-225

### Title

No stewardship ownership of identities or repositories

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The Stewardship Body **MUST NOT** own Relay Identities or Repositories.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-245
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-01
- CI-12

---

## REL-GOV-226

### Title

Popularity does not define specification

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** become the specification merely through popularity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-246
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-227

### Title

No unilateral Provider or Application authority

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A single Provider or Application **MUST NOT** receive unilateral protocol authority.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-247
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-04
- CI-11

---

## REL-GOV-228

### Title

Constitutional continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Protocol evolution **MUST** preserve constitutional continuity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-248
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-12

---

## REL-GOV-229

### Title

Migration and replaceability remain protected

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Migration and replaceability **MUST NOT** be removed through ordinary change.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-249
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-230

### Title

Reserved-namespace boundary

**Level:** Architectural

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

The reserved namespace **MUST** govern shared meaning and **MUST NOT** govern all innovation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-250
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-231

### Title

Independent schemas and extensions

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Third parties **MAY** create schemas and extensions without central product approval.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-251
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-232

### Title

Public traceability for normative changes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Normative changes **MUST** have public traceability.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-252
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-233

### Title

Tests linked to published requirements

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Conformance tests **MUST** remain linked to published requirements.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-253
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-234

### Title

Limited and reviewable emergency powers

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Security emergency powers **MUST** remain limited and reviewable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-254
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-12

---

## REL-GOV-235

### Title

Funding does not purchase control

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Funding **MUST NOT** purchase specification control.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-255
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-236

### Title

Conflict disclosure

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Conflicts of interest **MUST** be disclosed.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-256
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-237

### Title

Historical public preservability

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Historical specifications and Schemas **MUST** remain publicly preservable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-257
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-238

### Title

Open independent implementation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay implementation **MUST** remain legally and technically open to independent parties.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-258
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-12

---

## REL-GOV-239

### Title

Governance invariant — replaceable governance body

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The governance body **MUST** remain replaceable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-259
- `design-notes/15-governance-and-evolution-model.md`, Sections 116–120

### Related Invariants

- CI-03
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-260`: Compatible-feature proposal scenario remains non-normative.
- `REM-15-261`: Dominant-Provider proposal scenario remains non-normative.
- `REM-15-262`: Security-emergency scenario remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-244–262` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 116–120; `REM-15-244–262`.
- Numbering: `REL-GOV-224–239`.
- Normative entries: 16; non-normative entries: 3.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 25 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 25 — Divergence, Capture, Succession and Invalid Governance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines divergence, capture, succession and invalid governance requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 121–125 and `REM-15-263–267`.

---

# 3. Requirements

No normative requirement is allocated in this part. The source material is accounted for below without unsupported normative promotion.

# 4. Non-Normative Material Accounting

- `REM-15-263`: Reference-implementation divergence scenario remains non-normative.
- `REM-15-264`: Governance-capture attempt scenario remains non-normative.
- `REM-15-265`: Stewardship-failure scenario remains non-normative.
- `REM-15-266`: Vendor-defined standard is non-compliant remains non-normative.
- `REM-15-267`: Test-suite legislation is non-compliant remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-263–267` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 121–125; `REM-15-263–267`.
- Numbering: No `REL-GOV` identifier is allocated in this part..
- Normative entries: 0; non-normative entries: 5.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 26 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 26 — Non-Compliant Governance and Stewardship Structure

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines non-compliant governance and stewardship structure requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 126–130 and `REM-15-268–272`.

---

# 3. Requirements

No normative requirement is allocated in this part. The source material is accounted for below without unsupported normative promotion.

# 4. Non-Normative Material Accounting

- `REM-15-268`: Paid namespace control is non-compliant remains non-normative.
- `REM-15-269`: Hidden permanent security mandate is non-compliant remains non-normative.
- `REM-15-270`: Commercial constitutional amendment is non-compliant remains non-normative.
- `REM-15-271`: Governance permanence is non-compliant remains non-normative.
- `REM-15-272`: Stewardship structure unresolved remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-268–272` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 126–130; `REM-15-268–272`.
- Numbering: No `REL-GOV` identifier is allocated in this part..
- Normative entries: 0; non-normative entries: 5.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 27 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 27 — Constitutional Authority, Representation and Namespace Questions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines constitutional authority, representation and namespace questions requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 131–135 and `REM-15-273–277`.

---

# 3. Requirements

No normative requirement is allocated in this part. The source material is accounted for below without unsupported normative promotion.

# 4. Non-Normative Material Accounting

- `REM-15-273`: Constitutional enforcement unresolved remains non-normative.
- `REM-15-274`: Constitutional amendment threshold unresolved remains non-normative.
- `REM-15-275`: Governance representation unresolved remains non-normative.
- `REM-15-276`: Voting model unresolved remains non-normative.
- `REM-15-277`: v0.1 reserved namespace unresolved remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-273–277` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 131–135; `REM-15-273–277`.
- Numbering: No `REL-GOV` identifier is allocated in this part..
- Normative entries: 0; non-normative entries: 5.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 28 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 28 — Proposal, Implementation, Certification, Funding and Key Questions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines proposal, implementation, certification, funding and key questions requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 136–140 and `REM-15-278–282`.

---

# 3. Requirements

No normative requirement is allocated in this part. The source material is accounted for below without unsupported normative promotion.

# 4. Non-Normative Material Accounting

- `REM-15-278`: Proposal naming unresolved remains non-normative.
- `REM-15-279`: Reference-implementation ownership unresolved remains non-normative.
- `REM-15-280`: Certification recognition unresolved remains non-normative.
- `REM-15-281`: Sustainable independent funding unresolved remains non-normative.
- `REM-15-282`: Governance-key distribution and recovery unresolved remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-278–282` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 136–140; `REM-15-278–282`.
- Numbering: No `REL-GOV` identifier is allocated in this part..
- Normative entries: 0; non-normative entries: 5.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 29 -->

# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 29 — Succession, Patents, Provisional Decisions and Core Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines succession, patents, provisional decisions and core principle requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 141–144 and `REM-15-283–305`.

---

# 3. Requirements

---

## REL-GOV-240

### Title

Stewardship rather than ownership

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** governance **MUST** be treated as stewardship rather than ownership.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-285
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-03
- CI-01
- CI-12

---

## REL-GOV-241

### Title

Primary Continuity Principle

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** the Continuity Principle **MUST** be treated as Relay’s primary constitutional rule.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-286
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-12

---

## REL-GOV-242

### Title

Principles separated from mechanisms

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** constitutional principles **MUST** remain separate from replaceable technical mechanisms.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-287
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-243

### Title

Public proposal process

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** substantial changes **MUST** use a public proposal process.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-288
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-12

---

## REL-GOV-244

### Title

Category-specific review thresholds

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** change categories **MUST** have different review thresholds.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-289
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-12

---

## REL-GOV-245

### Title

Implementation evidence for major features

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** major features **MUST** require implementation evidence.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-290
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-12

---

## REL-GOV-246

### Title

Provisional official specification authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** the official specification **MUST** remain authoritative over implementations.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-291
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-247

### Title

Reference implementations do not define behaviour

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

**Provisional — Relay v0.1:** reference implementations **MUST NOT** define protocol behaviour through popularity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-292
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-12

---

## REL-GOV-248

### Title

Limited core schemas

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** core Schemas **MUST** remain deliberately limited.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-293
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-249

### Title

No central approval for third-party schemas

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

**Provisional — Relay v0.1:** third-party Schemas **MUST NOT** require central approval.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-294
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-250

### Title

Open traceable conformance tests

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** conformance tests **MUST** remain open and linked to normative requirements.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-295
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-251

### Title

Conflict and funding disclosure

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** conflicts of interest and major funding sources **MUST** be disclosed.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-296
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-252

### Title

Limited reviewed emergency processes

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** emergency security processes **MUST** be limited and later reviewed.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-297
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-12

---

## REL-GOV-253

### Title

Public historical archives

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** historical specifications, Schemas and decisions **MUST** remain publicly archived.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-298
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-254

### Title

Commercial and non-commercial implementation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** implementation **MUST** remain open to commercial and non-commercial parties.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-299
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-12

---

## REL-GOV-255

### Title

No mandatory single intermediary

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

**Provisional — Relay v0.1:** a single Provider, Application or certification body **MUST NOT** be mandatory.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-300
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-03
- CI-04
- CI-11

---

## REL-GOV-256

### Title

Provisional replaceable Stewardship Body

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** the Stewardship Body **MUST** remain replaceable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-301
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-257

### Title

Institutional mechanics remain unresolved

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1; unresolved details:** the exact legal institution, voting system and constitutional amendment process **MUST** remain unresolved.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-302
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-12

---

## REL-GOV-258

### Title

Lightweight interim stewardship

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** Relay **MAY** begin under lightweight interim stewardship before transitioning to a formal independent structure.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-303
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-259

### Title

Core governance principle

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MAY** / **MUST NOT**

### Statement

Relay governance **MUST** preserve each individual’s enduring authority over digital identity, records, relationships and continuity; stewards **MAY** evolve the technology but **MUST NOT** turn protocol stewardship into ownership of its users.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-304
- `design-notes/15-governance-and-evolution-model.md`, Sections 141–144

### Related Invariants

- CI-03
- CI-01
- CI-11

---

# 4. Non-Normative Material Accounting

- `REM-15-283`: Stewardship succession evidence unresolved remains non-normative.
- `REM-15-284`: Patent framework unresolved remains non-normative.
- `REM-15-305`: Post-draft consolidation stage remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-283–305` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 141–144; `REM-15-283–305`.
- Numbering: `REL-GOV-240–259`.
- Normative entries: 20; non-normative entries: 3.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
