# EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Schema and Interoperability

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

---

## Abstract

This document is the canonical Schema and Interoperability Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-09 Parts 1–23 and preserves bidirectional traceability to REM-09 and the authoritative Schema and Interoperability Model.

All fifteen unresolved or deferred items remain explicitly open and generate no ordinary normative identifiers. All eighteen non-modal Section 104 provisional assumptions remain unnumbered and visibly provisional. Non-normative examples, options, considerations, contexts and fixtures remain outside the normative requirement set.

## Catalogue Statistics

| Measure | Value |
|---|---:|
| Source sections | 105 |
| REM entries accounted for | 432 |
| Catalogue parts | 23 |
| Normative requirements | 315 |
| Requirement range | REL-SCH-001 through REL-SCH-315 |
| Non-normative entries excluded | 71 |
| Open or deferred items carried forward | 15 |
| Non-modal provisional assumptions carried forward | 18 |

## Table of Contents

1. Schema Foundations, Extensibility, Identifiers and Namespaces
2. Namespace Authority, Core Scope, Application Schemas and Major Versioning
3. Compatible Revisions, Immutability, Integrity and Schema-Language Capability
4. Semantic Meaning, Presentation Independence and Unknown Field Preservation
5. Extensions, Field Ownership and Validation Boundaries
6. Security-Sensitive Fields, Safe Rendering and Schema Support Levels
7. Unknown Record Preservation, Schema Publication and Registry Boundaries
8. Registry Decentralisation, Publisher Continuity and Deprecation
9. Withdrawal, Security Advisories, Core Governance and Minimal Profiles
10. Posts, Articles, Portable Rich Text, Relationships and Authority Schemas
11. Credentials, Moderation, Inheritance and Schema Composition
12. Record Granularity, Uniqueness, Lifecycle and Defaults
13. Enumerations, Schema Migration and Record Conversion Modes
14. Automatic Migration, Loss Disclosure and Translation Trust
15. Translation State, Interoperability Profiles and Format Negotiation
16. Safe Fallback, Open-With Discovery, Encryption, Blobs and Executable Records
17. Permission Scope, Visibility, Rights, Provenance and Creation Methods
18. Localisation, Accessibility, Deletion, History and Record Transfer
19. Test Suites, Fixtures, Round Trips and Interoperability Failures
20. Schema Conflict, Aliases, Forks, Core Amendment and Required Operations
21. Schema Invariants
22. Compliance Scenario
23. Open Questions, Provisional Decisions and Core Principle

---

<!-- Part 1 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 1 — Schema Foundations, Extensibility, Identifiers and Namespaces

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the foundation of Relay Schemas, the model's interoperability and anti-lock-in responsibilities, open Record-type extensibility, the required Schema architecture, stable Schema identification and Schema Namespace authority.

It preserves the distinction between authorship of a Schema definition and ownership of Records created using that Schema.

This catalogue part is generated from the completed, remediated and verified REM-09 extraction series. The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers source Sections 1–5 and verified REM-09 requirements `REM-09-001` through `REM-09-022`.

It defines normative requirements governing:

- the Relay Schema definition and representation role;
- the Schema and Interoperability Model's responsibilities;
- Schema and Schema-Namespace Record-ownership boundaries;
- decentralised introduction of new Record types;
- Application understanding and preservation responsibilities;
- required Schema-model components;
- stable, globally unique Schema Identifiers; and
- Schema Namespace authority, authorship and Publisher association.

Section 6 and later namespace-ownership requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-SCH-001

### Title

Relay Schema Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Schema **MUST** be treated as a versioned, machine-readable definition that describes how information in a Relay Record is represented, including its structure, meaning and validation rules.

### Rationale

A shared machine-readable definition enables independent Applications and Providers to interpret and validate the same Record representation.

### Source

- REM-09-001
- REM-09-003
- `design-notes/09-schema-and-interoperability-model.md`, Section 1

### Related Invariants

- CI-09
- CI-10
- AI-09

---

## REL-SCH-002

### Title

Schema and Interoperability Model Responsibilities

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Schema and Interoperability Model **MUST** define how Applications:

1. understand shared Record types;
2. create compatible Records;
3. preserve Records they do not understand;
4. extend existing Records safely;
5. translate between formats;
6. evolve Record structures over time; and
7. avoid making one Application the permanent owner of a data format.

### Rationale

These responsibilities establish the complete interoperability lifecycle from shared creation through preservation, extension, translation and evolution without format capture.

### Source

- REM-09-002
- `design-notes/09-schema-and-interoperability-model.md`, Section 1

### Related Invariants

- CI-04
- CI-09
- CI-10
- CI-12
- AI-09

---

## REL-SCH-003

### Title

Schema Record-Ownership Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Schema **MUST NOT** be treated as owning Relay Records created using its representation.

### Rationale

A format definition supplies shared meaning and validation; it does not transfer user Record ownership to the Schema or its Publisher.

### Source

- REM-09-004
- `design-notes/09-schema-and-interoperability-model.md`, Section 1

### Related Invariants

- CI-04
- CI-11
- AI-07

---

## REL-SCH-004

### Title

Universal Record-Type Approval Prohibition

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require every future Relay Record type to be approved by one company or standards body.

### Rationale

Universal prior approval would create a central product gatekeeper and prevent independent ecosystem extension.

### Source

- REM-09-006
- `design-notes/09-schema-and-interoperability-model.md`, Section 2

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-005

### Title

Portable Developer-Defined Record Types

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Developers **MUST** be able to introduce new Relay Record types without breaking portability or requiring every Provider to understand those types immediately.

### Rationale

Open extension is interoperable only when new formats remain portable and unfamiliar Providers can preserve them without immediate semantic support.

### Source

- REM-09-007
- `design-notes/09-schema-and-interoperability-model.md`, Section 2

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-006

### Title

Application Format Understanding, Preservation and Non-Ownership

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD**:

1. understand the Relay Record formats they support;
2. preserve Relay Records whose formats they do not understand; and
3. extend the Relay ecosystem without taking ownership of the user's Relay Records.

### Rationale

Applications can provide rich format-specific behaviour while retaining opaque data and remaining replaceable.

### Source

- REM-09-008
- REM-09-009
- REM-09-010
- `design-notes/09-schema-and-interoperability-model.md`, Section 2

### Related Invariants

- CI-04
- CI-09
- CI-11

---

## REL-SCH-007

### Title

Required Schema Model Components

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Schema and Interoperability Model **MUST** contain:

1. Schema Identifier;
2. Schema Namespace;
3. Schema Version;
4. Schema Definition;
5. Validation Rules;
6. Semantic Definition;
7. Compatibility Declaration;
8. Extension Mechanism;
9. Schema Registry;
10. Schema Publisher;
11. Translation Profile;
12. Preservation Rules;
13. Core Relay Schemas; and
14. Application Schemas.

### Rationale

The complete component set provides identity, meaning, validation, authority, evolution, extension, discovery, translation and preservation functions.

### Source

- REM-09-011
- `design-notes/09-schema-and-interoperability-model.md`, Section 3

### Related Invariants

- CI-09
- CI-10
- CI-12
- AI-09

---

## REL-SCH-008

### Title

Stable Globally Unique Schema Identifier

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Every Relay Schema **MUST** have a stable, globally unique Schema Identifier.

### Rationale

Stable global identity allows independent systems to refer to the same Schema without depending on local database keys or current hosting locations.

### Source

- REM-09-012
- `design-notes/09-schema-and-interoperability-model.md`, Section 4

### Related Invariants

- CI-05
- CI-08
- AI-09

---

## REL-SCH-009

### Title

Schema Identifier Information

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Schema Identifier **SHOULD** identify the Schema Namespace, Relay Record concept and major Schema version.

### Rationale

These components make the identifier informative enough to distinguish defining authority, semantic concept and compatibility boundary without selecting an exact syntax.

### Source

- REM-09-014
- `design-notes/09-schema-and-interoperability-model.md`, Section 4

### Related Invariants

- CI-05
- AI-09

---

## REL-SCH-010

### Title

Schema Namespace Authority and Authorship

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Schema Namespace **MUST** identify the authority responsible for defining the associated Relay Schema and **MUST** define authorship of that Schema definition.

### Rationale

Namespace authority makes Schema authorship attributable while remaining separate from ownership of Records using the Schema.

### Source

- REM-09-017
- REM-09-021
- `design-notes/09-schema-and-interoperability-model.md`, Section 5

### Related Invariants

- CI-02
- CI-08
- CI-11

---

## REL-SCH-011

### Title

Schema Namespace Publisher Association

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Schema Namespace **SHOULD** be uniquely associated with one Schema Publisher.

### Rationale

A unique Publisher association reduces ambiguity about the authority responsible for the namespace and its Schema definitions.

### Source

- REM-09-019
- `design-notes/09-schema-and-interoperability-model.md`, Section 5

### Related Invariants

- CI-02
- CI-08
- AI-09

---

## REL-SCH-012

### Title

Schema Namespace Record-Ownership Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Namespace **MUST NOT** be treated as defining ownership of Relay Records created using its associated Schema.

### Rationale

Namespace authorship identifies who defines the format; it does not transfer ownership or control of user Records to the namespace authority.

### Source

- REM-09-022
- `design-notes/09-schema-and-interoperability-model.md`, Section 5

### Related Invariants

- CI-02
- CI-04
- CI-11
- AI-07

---

# 4. Non-Normative and Provisional Material Accounting

## REM-09-005 — Illustrative Shared Concepts

Profiles, posts, articles, projects, relationships, credentials, permissions, media and moderation labels remain examples of concepts that may use shared Schemas. They do not require this catalogue part to define those Record types.

## REM-09-013 and REM-09-015 — Illustrative Schema Identifier Syntax

The domain-like identifier strings and the possible `<namespace>.<record-type>.v<major-version>` structure remain non-normative. They do not standardise a grammar or encoding.

## REM-09-016 — Provisional Schema Identifier Syntax Boundary

The exact Schema Identifier syntax remains provisional and unresolved. This catalogue part selects no dotted form, namespace encoding or version-marker format.

## REM-09-018 — Illustrative Schema Namespace Syntax

The domain-like namespace strings remain examples and do not standardise Namespace syntax.

## REM-09-020 — Namespace-Control Design Options

Verified domain ownership, signed namespace registration, Relay Identity ownership and Registry-issued allocation remain possible control mechanisms. This catalogue part selects none of them.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-SCH-001 | REM-09-001, 003 | Definition and representation role consolidated without narrowing structure, meaning or validation |
| REL-SCH-002 | REM-09-002 | Seven model responsibilities retained as one complete set |
| REL-SCH-003 | REM-09-004 | Schema ownership prohibition retained one-to-one |
| REL-SCH-004 | REM-09-006 | Universal-approval prohibition retained one-to-one |
| REL-SCH-005 | REM-09-007 | Developer extensibility, portability and Provider-understanding boundary retained together |
| REL-SCH-006 | REM-09-008–010 | Three Application recommendations consolidated at shared SHOULD strength |
| REL-SCH-007 | REM-09-011 | All fourteen required model components retained |
| REL-SCH-008 | REM-09-012 | Identifier stability and global uniqueness retained one-to-one |
| REL-SCH-009 | REM-09-014 | Identifier-information recommendation retained without selecting syntax |
| REL-SCH-010 | REM-09-017, 021 | Namespace authority and authorship consolidated at shared MUST strength |
| REL-SCH-011 | REM-09-019 | Unique Publisher association retained at SHOULD strength |
| REL-SCH-012 | REM-09-022 | Namespace Record-ownership prohibition retained one-to-one |

`REM-09-005`, `REM-09-013`, `REM-09-015`, `REM-09-018` and `REM-09-020` are explicitly accounted for as non-normative material. `REM-09-016` remains explicitly provisional and unresolved. Every other identifier from `REM-09-001` through `REM-09-022` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 1–5 are covered.
- REM coverage begins at `REM-09-001` and ends at `REM-09-022`.
- No Section 6 namespace-ownership requirement is included.
- All 22 REM identifiers are normatively represented or explicitly accounted for.

### Numbering verification

- First catalogue identifier: `REL-SCH-001`.
- Final catalogue identifier in this part: `REL-SCH-012`.
- The sequence is continuous and unique.

### Normative-strength verification

- Schema definition, model responsibilities, component completeness, identifier stability and namespace authority remain `MUST`.
- Schema and Namespace Record ownership remain prohibited.
- Universal Record-type approval remains prohibited.
- Developer-defined portable Record types remain mandatory.
- Application format responsibilities, identifier information and unique Publisher association remain `SHOULD`.

### Status verification

- The exact Schema Identifier syntax remains provisional and unresolved.
- Illustrative concepts, identifier strings, identifier structure, Namespace strings and control mechanisms remain non-normative.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-09 identifiers and the authoritative design-note section.

---

# Editorial Review Notes

Part 1 establishes the subsystem's controlling boundary: Schemas define shared representation and meaning without owning Records, and ecosystem extension remains possible without central product approval or immediate universal Provider support.

The Sections 1–5 boundary is coherent and ends before Section 6 introduces namespace-ownership transfer, disputes and Publisher disappearance.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 2 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 2 — Namespace Authority, Core Scope, Application Schemas and Major Versioning

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part protects Schema Namespace authority, constrains the Relay core to interoperability needs, permits Application-defined Schemas, requires preservation of uninterpreted Records and establishes explicit major-version compatibility boundaries.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers source Sections 6–10 and verified REM-09 requirements `REM-09-023` through `REM-09-042`.

It defines normative requirements governing namespace proof and isolation, the reserved and minimal core namespace, Application Schema extension, Provider preservation, explicit versioning, change categories, major-version identifiers, compatible revisions and historical validity.

Section 11 and later minor-revision requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-SCH-013

### Title

Schema Namespace Authority Proof

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Schema Publisher **SHOULD** be able to prove authority over its Schema Namespace.

### Rationale

Provable namespace authority lets independent systems distinguish an authorised Schema definition from namespace impersonation.

### Source

- REM-09-023
- `design-notes/09-schema-and-interoperability-model.md`, Section 6

### Related Invariants

- CI-02
- CI-08

---

## REL-SCH-014

### Title

Cross-Publisher Namespace Replacement Prohibition

**Level:** Provider

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** allow one Schema Publisher to silently define or replace Schemas under another Schema Publisher's Namespace.

### Rationale

Namespace isolation prevents a Provider or competing Publisher from silently usurping Schema authorship.

### Source

- REM-09-025
- `design-notes/09-schema-and-interoperability-model.md`, Section 6

### Related Invariants

- CI-02
- CI-08
- CI-11

---

## REL-SCH-015

### Title

Relay Core Schema Namespace Reservation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The `com.relay` Schema Namespace **MUST** be reserved for core Relay protocol Schemas.

### Rationale

A reserved core namespace separates protocol-defined Schemas from Application and community definitions.

### Source

- REM-09-026
- `design-notes/09-schema-and-interoperability-model.md`, Section 7

### Related Invariants

- CI-12
- AI-09

---

## REL-SCH-016

### Title

Minimal Core Schema Scope

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Core Relay Schemas **SHOULD** be limited to concepts necessary for interoperability.

### Rationale

A minimal core supplies broadly shared meaning without turning Relay into a central product-design authority.

### Source

- REM-09-027
- `design-notes/09-schema-and-interoperability-model.md`, Section 7

### Related Invariants

- CI-12
- AI-09

---

## REL-SCH-017

### Title

Universal Feature Standardisation Avoidance

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

The Relay core Schema Namespace **SHOULD NOT** attempt to standardise every possible Application feature.

### Rationale

Application innovation and independent extension require space outside the protocol core.

### Source

- REM-09-029
- `design-notes/09-schema-and-interoperability-model.md`, Section 7

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-018

### Title

Application-Defined Schema Permission

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** define their own Relay Schemas.

### Rationale

Application-defined Schemas permit specialised formats without requiring promotion into the Relay core.

### Source

- REM-09-031
- `design-notes/09-schema-and-interoperability-model.md`, Section 8

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-019

### Title

Provider Preservation of Uninterpreted Application Records

**Level:** Provider

**Normative Keyword:** **MUST**

### Statement

A Relay Provider **MUST** be able to preserve Records using Application-defined Schemas even when the Provider cannot fully interpret those Records.

### Rationale

Opaque preservation prevents Provider capabilities from becoming a portability boundary for Application-defined data.

### Source

- REM-09-033
- `design-notes/09-schema-and-interoperability-model.md`, Section 8

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-020

### Title

Explicit Schema Version

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Relay Schema **MUST** declare an explicit version.

### Rationale

Explicit versioning makes the applicable structure and semantics identifiable across implementations and over time.

### Source

- REM-09-034
- `design-notes/09-schema-and-interoperability-model.md`, Section 9

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-021

### Title

Schema Version Category Distinction

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** distinguish Schema major versions, minor revisions and editorial revisions.

### Rationale

Distinct change categories let implementations reason about compatibility and editorial change without treating every update as a breaking version.

### Source

- REM-09-035
- `design-notes/09-schema-and-interoperability-model.md`, Section 9

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-022

### Title

Major Version Schema Identifier Change

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A new Schema major version **MUST** change the Schema Identifier.

### Rationale

A distinct identifier prevents breaking semantic versions from being mistaken for compatible revisions.

### Source

- REM-09-036
- `design-notes/09-schema-and-interoperability-model.md`, Section 9

### Related Invariants

- CI-05
- CI-10
- AI-09

---

## REL-SCH-023

### Title

Compatible Revision Identifier Retention

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A minor or editorial Schema update **MAY** retain the same major Schema Identifier only where the update does not break compatibility.

### Rationale

The compatibility qualification permits non-breaking evolution while preserving the major identifier as a semantic boundary.

### Source

- REM-09-038
- `design-notes/09-schema-and-interoperability-model.md`, Section 9

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-024

### Title

Misinterpretation Requires New Major Version

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Schema Publisher **MUST** issue a new major Schema version when a change may cause an existing compliant Application to misinterpret a Record.

### Rationale

Potential misinterpretation is a breaking compatibility boundary and must be visible through the major version.

### Source

- REM-09-039
- `design-notes/09-schema-and-interoperability-model.md`, Section 10

### Related Invariants

- CI-04
- CI-10
- AI-09

---

## REL-SCH-025

### Title

Major Version Coexistence and Prior Record Validity

**Level:** Interoperability

**Normative Keyword:** **MUST / MUST NOT**

### Statement

Major versions of a Relay Schema **MUST** coexist, and publishing a new major version **MUST NOT** make Records valid under a prior major version invalid.

### Rationale

Coexistence and continuing validity preserve historical Records and let Applications migrate support without retroactively changing accepted meaning.

### Source

- REM-09-041
- REM-09-042
- `design-notes/09-schema-and-interoperability-model.md`, Section 10

### Related Invariants

- CI-09
- CI-10
- CI-12
- AI-09

---

# 4. Non-Normative Material Accounting

## REM-09-024 — Illustrative Namespace-Proof Methods

DNS, a well-known file, a signed namespace declaration and Relay Identity verification remain examples. No proof mechanism is selected.

## REM-09-028 and REM-09-030 — Core Schema Examples and Risk Analysis

The candidate core Schemas remain illustrative. The central-product-design-authority warning remains non-normative risk analysis supporting the minimal-core boundary.

## REM-09-032 — Illustrative Application Schemas

Design documents, game saves, musical projects, preferences, workflows and industry Records remain examples of Application-defined formats.

## REM-09-037 — Illustrative Major-Version Syntax

The `com.relay.post.v1` and `com.relay.post.v2` strings do not standardise Schema Identifier syntax.

## REM-09-040 — Illustrative Breaking Changes

The listed field-removal and semantic-change cases remain examples rather than an exhaustive breaking-change taxonomy.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-SCH-013 | REM-09-023 | Normative source effect retained at its original strength |
| REL-SCH-014 | REM-09-025 | Normative source effect retained at its original strength |
| REL-SCH-015 | REM-09-026 | Normative source effect retained at its original strength |
| REL-SCH-016 | REM-09-027 | Normative source effect retained at its original strength |
| REL-SCH-017 | REM-09-029 | Normative source effect retained at its original strength |
| REL-SCH-018 | REM-09-031 | Normative source effect retained at its original strength |
| REL-SCH-019 | REM-09-033 | Normative source effect retained at its original strength |
| REL-SCH-020 | REM-09-034 | Normative source effect retained at its original strength |
| REL-SCH-021 | REM-09-035 | Normative source effect retained at its original strength |
| REL-SCH-022 | REM-09-036 | Normative source effect retained at its original strength |
| REL-SCH-023 | REM-09-038 | Normative source effect retained at its original strength |
| REL-SCH-024 | REM-09-039 | Normative source effect retained at its original strength |
| REL-SCH-025 | REM-09-041–REM-09-042 | Coexistence and prior-version validity combined without weakening either effect |

All six non-normative REM entries are explicitly accounted for above. Every other identifier from `REM-09-023` through `REM-09-042` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 6–10 are covered.
- REM coverage begins at `REM-09-023` and ends at `REM-09-042`.
- No Section 11 minor-revision requirement is included.
- All 20 REM identifiers are normatively represented or explicitly accounted for.

### Numbering verification

- Previous catalogue endpoint: `REL-SCH-012`.
- Current range: `REL-SCH-013` through `REL-SCH-025`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Namespace proof, minimal core scope and version-category distinction remain `SHOULD`.
- Cross-Publisher namespace replacement remains prohibited.
- Application-defined Schemas remain permitted and Provider preservation remains mandatory.
- Explicit versions, major-identifier changes, breaking-change versioning and coexistence remain mandatory.
- Compatible identifier retention remains qualified by non-breaking compatibility.
- Publishing a new major version does not invalidate prior valid Records.

### Status verification

All examples, proof methods, candidate core Schemas, Application formats, identifier strings and breaking-change cases remain non-normative.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-09 identifiers and the authoritative design-note section.

---

# Editorial Review Notes

Part 2 protects decentralised Schema authorship while preserving an intentionally small protocol core and explicit historical version boundaries.

The Sections 6–10 boundary is coherent and ends before Section 11 defines minor-revision conditions.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 3 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 3 — Compatible Revisions, Immutability, Integrity and Schema-Language Capability

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines compatible minor revision behaviour, protects published and historical Schema definitions from silent replacement, establishes integrity references and content expectations, and specifies the capabilities required from a machine-readable Schema language.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers source Sections 11–15 and verified REM-09 requirements `REM-09-043` through `REM-09-057`.

Section 16 and later semantic-definition requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-SCH-026

### Title

Permitted Minor Schema Revision Changes

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A minor Schema revision **MAY** add optional fields, clarify constraints, add non-breaking enumerated values, improve documentation or add optional extension points.

### Rationale

These changes permit compatible evolution without crossing the major-version boundary.

### Source

- REM-09-043
- `design-notes/09-schema-and-interoperability-model.md`, Section 11

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-027

### Title

Unknown Optional Field Handling

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

An Application supporting a Schema **SHOULD** ignore unknown optional fields unless the Schema marks those fields as security-critical.

### Rationale

Ignoring ordinary unknown optional fields supports forward compatibility, while the security-critical exception prevents unsafe omission.

### Source

- REM-09-044
- `design-notes/09-schema-and-interoperability-model.md`, Section 11

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-028

### Title

Published Schema Version Immutability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A published Schema version **MUST NOT** be silently rewritten.

### Rationale

Silent rewriting would make historical interpretation depend on mutable Publisher infrastructure and undermine independent verification.

### Source

- REM-09-045
- `design-notes/09-schema-and-interoperability-model.md`, Section 12

### Related Invariants

- CI-08
- CI-10
- CI-12
- AI-09

---

## REL-SCH-029

### Title

Material Schema Change Versioning

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

If a Schema's meaning or validation rules change materially, the Schema Publisher **MUST** issue a new Schema revision or new major version.

### Rationale

A new version boundary makes material semantic or validation change explicit and traceable.

### Source

- REM-09-046
- `design-notes/09-schema-and-interoperability-model.md`, Section 12

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-030

### Title

Historical Schema Verification and Publisher Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

Historical Relay Records **MUST** remain verifiable against the Schema definition that applied when they were accepted, and a Schema Publisher **MUST NOT** invalidate those Records by replacing the online definition with different rules.

### Rationale

Historical validity must depend on the applicable accepted definition rather than the Publisher's current online content.

### Source

- REM-09-047
- REM-09-048
- `design-notes/09-schema-and-interoperability-model.md`, Section 12

### Related Invariants

- CI-08
- CI-10
- AI-09

---

## REL-SCH-031

### Title

Schema Definition Integrity Hash

**Level:** Verification

**Normative Keyword:** **SHOULD**

### Statement

Every Schema definition **SHOULD** have a cryptographic integrity hash.

### Rationale

An integrity hash enables independent identification and comparison of the exact Schema definition.

### Source

- REM-09-049
- `design-notes/09-schema-and-interoperability-model.md`, Section 13

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-032

### Title

Record and Commit Schema References

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Record or Commit **MAY** reference the Schema Identifier, Schema revision and Schema integrity hash.

### Rationale

Explicit references can retain the precise interpretation context needed for later validation.

### Source

- REM-09-051
- `design-notes/09-schema-and-interoperability-model.md`, Section 13

### Related Invariants

- CI-08
- CI-10
- AI-02

---

## REL-SCH-033

### Title

Schema Definition Content Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Schema definition **SHOULD** contain:

1. Schema Identifier;
2. title;
3. description;
4. Schema Publisher;
5. version;
6. publication date;
7. field definitions;
8. required fields;
9. allowed data types;
10. validation constraints;
11. default visibility rules;
12. mutability rules;
13. uniqueness rules;
14. reference rules;
15. Blob rules;
16. compatibility declaration;
17. extension points;
18. security considerations;
19. human-readable documentation;
20. integrity hash; and
21. Publisher signature.

### Rationale

The full baseline combines identity, meaning, validation, lifecycle, compatibility, security, documentation and verification information.

### Source

- REM-09-053
- `design-notes/09-schema-and-interoperability-model.md`, Section 14

### Related Invariants

- CI-08
- CI-10
- AI-09

---

## REL-SCH-034

### Title

Machine-Readable Schema Language

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay v0.1 **SHOULD** use a machine-readable Schema language.

### Rationale

Machine readability enables consistent validation and tooling across independent implementations without selecting the final language.

### Source

- REM-09-054
- `design-notes/09-schema-and-interoperability-model.md`, Section 15

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-035

### Title

Required Schema-Language Capabilities

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

The Relay Schema language **MUST** support:

1. objects;
2. arrays;
3. strings;
4. numbers;
5. booleans;
6. nullability;
7. enumerated values;
8. pattern constraints;
9. length constraints;
10. date and time types;
11. Relay Identifiers;
12. Record URIs;
13. Blob Identifiers;
14. references; and
15. extensions.

### Rationale

The capability set covers common data structures, validation constraints and Relay-specific reference types needed for interoperable Records.

### Source

- REM-09-055
- `design-notes/09-schema-and-interoperability-model.md`, Section 15

### Related Invariants

- CI-05
- CI-09
- CI-12

---

# 4. Non-Normative and Unresolved Material Accounting

## REM-09-050 — Illustrative Integrity Hash and JSON

The SHA-256-form value and structured metadata example remain non-normative. This part selects no hash algorithm or Schema-reference encoding.

## REM-09-052 — Historical Validation Rationale

The benefit of retaining Identifier, revision and hash references after Registry or Publisher infrastructure changes remains explanatory rationale rather than an additional obligation.

## REM-09-056 — Final Schema Language

The final Relay Schema language remains an **Open Question / Deferred Design**. No JSON Schema profile, CDDL variant or custom language is selected.

## REM-09-057 — JSON-Compatible Starting Point

A JSON-compatible Schema system remains a non-normative likely starting point, not a settled v0.1 selection.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-SCH-026 | REM-09-043 | Source effect retained at its original modal strength |
| REL-SCH-027 | REM-09-044 | Source effect retained at its original modal strength |
| REL-SCH-028 | REM-09-045 | Source effect retained at its original modal strength |
| REL-SCH-029 | REM-09-046 | Source effect retained at its original modal strength |
| REL-SCH-030 | REM-09-047, REM-09-048 | Historical verification and the Publisher invalidation prohibition retained together |
| REL-SCH-031 | REM-09-049 | Source effect retained at its original modal strength |
| REL-SCH-032 | REM-09-051 | Source effect retained at its original modal strength |
| REL-SCH-033 | REM-09-053 | Source effect retained at its original modal strength |
| REL-SCH-034 | REM-09-054 | Source effect retained at its original modal strength |
| REL-SCH-035 | REM-09-055 | Source effect retained at its original modal strength |

`REM-09-050`, `REM-09-052` and `REM-09-057` remain non-normative. `REM-09-056` remains unresolved. Every other identifier from `REM-09-043` through `REM-09-055` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 11–15 are covered.
- REM coverage begins at `REM-09-043` and ends at `REM-09-057`.
- No Section 16 semantic-definition requirement is included.
- All 15 REM identifiers are normatively represented or explicitly accounted for.

### Numbering verification

- Previous catalogue endpoint: `REL-SCH-025`.
- Current range: `REL-SCH-026` through `REL-SCH-035`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Minor-revision changes and Schema references remain permissions.
- Unknown optional fields retain the security-critical exception.
- Silent rewriting and historical invalidation remain prohibited.
- Material changes retain mandatory new-version treatment.
- Integrity hashes, definition content and machine-readable language retain recommendation strength.
- All fifteen required Schema-language capabilities remain mandatory.

### Status verification

- The final Schema language remains unresolved.
- Hash syntax, metadata encoding and the JSON-compatible starting direction remain non-normative.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-09 identifiers and the authoritative design-note section.

---

# Editorial Review Notes

Part 3 protects historical interpretation from Publisher-side rewriting while allowing compatible revision and leaving the final Schema language unresolved.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 4 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 4 — Semantic Meaning, Presentation Independence and Unknown Field Preservation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates structural validity from semantic meaning, protects presentation independence, minimises required fields and establishes preservation and integrity duties for unrecognised optional fields.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers source Sections 16–20 and verified REM-09 requirements `REM-09-058` through `REM-09-076`.

Section 21 and later extension-container requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-SCH-036

### Title

Structural Validation Semantic Boundary

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** treat structural validation alone as sufficient to establish the semantics of a Relay Record.

### Rationale

A structurally valid value can remain ambiguous about protocol meaning, authority or behaviour.

### Source

- REM-09-058
- `design-notes/09-schema-and-interoperability-model.md`, Section 16

### Related Invariants

- CI-10
- AI-07

---

## REL-SCH-037

### Title

Schema Semantic Definition

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Each Relay Schema **SHOULD** contain a semantic definition explaining the meaning of the Record and its fields.

### Rationale

Shared structure is interoperable only when independent implementations can also determine shared meaning.

### Source

- REM-09-060
- `design-notes/09-schema-and-interoperability-model.md`, Section 16

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-038

### Title

Field Meaning Definition

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** define the meaning of a field.

### Rationale

Field semantics can support consistent interpretation while remaining separate from presentation.

### Source

- REM-09-061
- `design-notes/09-schema-and-interoperability-model.md`, Section 17

### Related Invariants

- CI-10

---

## REL-SCH-039

### Title

Single Interface Non-Prescription

**Level:** Application

**Normative Keyword:** **SHOULD NOT**

### Statement

A Relay Schema **SHOULD NOT** prescribe a single Application interface.

### Rationale

Schemas standardise meaning and validation, not one product's presentation or interaction design.

### Source

- REM-09-062
- `design-notes/09-schema-and-interoperability-model.md`, Section 17

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-040

### Title

Shared Meaning and Presentation Independence

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

Relay interoperability **MUST** preserve shared Record meaning and **MUST NOT** require identical presentation across Applications.

### Rationale

Independent Applications need semantic compatibility without losing freedom to provide different user experiences.

### Source

- REM-09-064
- `design-notes/09-schema-and-interoperability-model.md`, Section 17

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-041

### Title

Required Field Identification

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Relay Schema **MUST** identify the fields required for a valid Record.

### Rationale

Explicit required fields let implementations determine the minimum structurally valid representation.

### Source

- REM-09-065
- `design-notes/09-schema-and-interoperability-model.md`, Section 18

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-042

### Title

Required Field Minimisation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Required Schema fields **SHOULD** be limited to information genuinely necessary for shared understanding.

### Rationale

A minimal required set improves adoption and extension while retaining the meaning needed for interoperability.

### Source

- REM-09-067
- `design-notes/09-schema-and-interoperability-model.md`, Section 18

### Related Invariants

- CI-12

---

## REL-SCH-043

### Title

Compatible Optional Fields

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** define optional fields that support richer Application behaviour without breaking basic interoperability.

### Rationale

Optional enrichment allows specialised behaviour without making every implementation support every field.

### Source

- REM-09-069
- `design-notes/09-schema-and-interoperability-model.md`, Section 19

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-044

### Title

Unrecognised Optional Field Preservation and Integrity

**Level:** Application

**Normative Keyword:** **MUST / MUST NOT**

### Statement

An Application that does not understand an optional field **MUST** preserve that field, **MUST NOT** modify it accidentally and **MUST NOT** misrepresent its meaning.

### Rationale

Opaque preservation protects forward compatibility and prevents unfamiliar data from being corrupted or semantically rewritten.

### Source

- REM-09-071
- REM-09-072
- REM-09-073
- `design-notes/09-schema-and-interoperability-model.md`, Section 19

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-045

### Title

Unknown Field Policy Definition

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** define whether unknown fields are permitted, prohibited or permitted only inside extension containers.

### Rationale

An explicit policy is needed for consistent validation and preservation across implementations.

### Source

- REM-09-074
- `design-notes/09-schema-and-interoperability-model.md`, Section 20

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-046

### Title

Preferred Core and Extension Field Model

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

For portability, Relay **SHOULD** use strict validation for core fields and namespaced extensions for unknown Application-specific data.

### Rationale

The preferred model protects core semantics while giving independent Applications collision-resistant extension space.

### Source

- REM-09-075
- `design-notes/09-schema-and-interoperability-model.md`, Section 20

### Related Invariants

- CI-09
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-09-059`: relationship-semantics questions remain an illustrative example.
- `REM-09-063`: feed, blog, timeline, notification and audio presentations remain illustrative.
- `REM-09-066`: the required-field JSON remains non-normative.
- `REM-09-068`: excessive-required-field adoption risk remains explanatory analysis.
- `REM-09-070`: language, warnings, location, attachments and reading time remain optional-field examples.
- `REM-09-076`: collision prevention remains rationale for the preferred model rather than a selected syntax.

No relationship semantics, presentation, required-field encoding, optional-field vocabulary or extension-container grammar is standardised.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-SCH-036 | REM-09-058 | Source effect retained at its original modal strength |
| REL-SCH-037 | REM-09-060 | Source effect retained at its original modal strength |
| REL-SCH-038 | REM-09-061 | Source effect retained at its original modal strength |
| REL-SCH-039 | REM-09-062 | Source effect retained at its original modal strength |
| REL-SCH-040 | REM-09-064 | Source effect retained at its original modal strength |
| REL-SCH-041 | REM-09-065 | Source effect retained at its original modal strength |
| REL-SCH-042 | REM-09-067 | Source effect retained at its original modal strength |
| REL-SCH-043 | REM-09-069 | Source effect retained at its original modal strength |
| REL-SCH-044 | REM-09-071, REM-09-072, REM-09-073 | Preservation and two prohibitions consolidated without weakening any effect |
| REL-SCH-045 | REM-09-074 | Source effect retained at its original modal strength |
| REL-SCH-046 | REM-09-075 | Source effect retained at its original modal strength |

All six non-normative entries are explicitly accounted for above. Every other identifier from `REM-09-058` through `REM-09-075` appears in a Source field.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-09-058–076`.
- Numbering: `REL-SCH-036–046`, continuous after `REL-SCH-035`.
- Structural validation remains insufficient to establish semantics.
- Shared meaning remains mandatory without identical presentation.
- Required-field identification remains mandatory and minimisation remains recommended.
- Optional fields remain permitted.
- Unrecognised optional fields remain preserved, unmodified and not misrepresented.
- Unknown-field policy and the strict-core/namespaced-extension model remain recommendations.
- All examples and rationale remain non-normative.
- Every normative requirement cites verified REM evidence and the authoritative design-note section.

---

# Editorial Review Notes

Part 4 preserves the central interoperability distinction between shared meaning and identical presentation while protecting unknown optional data from loss or semantic corruption.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 5 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 5 — Extensions, Field Ownership and Validation Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part governs namespaced Record extensions, protects core and security-sensitive fields, preserves Application replaceability and defines the distinct levels and boundaries of Schema validation.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers source Sections 21–25 and verified REM-09 requirements `REM-09-077` through `REM-09-098`.

Section 26 and later security-sensitive-field requirements are intentionally deferred.

---

# 3. Requirements

---

## REL-SCH-047

### Title

Extension Container Permission

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Record **MAY** include an extension container.

### Rationale

Extension containers provide a defined location for Application-specific data without changing core fields.

### Source

- REM-09-077
- `design-notes/09-schema-and-interoperability-model.md`, Section 21

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-048

### Title

Controlled Extension Namespace

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Each Record extension **MUST** use a controlled Schema Namespace.

### Rationale

Controlled namespaces make extension authorship attributable and reduce field-name collisions.

### Source

- REM-09-079
- `design-notes/09-schema-and-interoperability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-09

---

## REL-SCH-049

### Title

Ignored Extension Preservation

**Level:** Application

**Normative Keyword:** **MAY / MUST**

### Statement

An Application **MAY** ignore an unknown extension but **MUST** preserve every extension it ignores.

### Rationale

Interpretation remains optional while preservation prevents unfamiliar data from being destroyed.

### Source

- REM-09-080
- `design-notes/09-schema-and-interoperability-model.md`, Section 21

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-050

### Title

Core Field Override Prohibition

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Record extension **MUST NOT** redefine or override a core field.

### Rationale

Extensions may add namespaced meaning but cannot change protocol-level semantics.

### Source

- REM-09-081
- `design-notes/09-schema-and-interoperability-model.md`, Section 22

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-051

### Title

Security-Sensitive Field Governance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Security-sensitive protocol fields **MUST** remain governed by the Relay Record Model.

### Rationale

Schema extension cannot displace the Record Model's authority over protocol security fields.

### Source

- REM-09-083
- `design-notes/09-schema-and-interoperability-model.md`, Section 22

### Related Invariants

- CI-06
- CI-12

---

## REL-SCH-052

### Title

Field Introduction Ownership Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** be treated as owning a stored field value merely because it introduced that field.

### Rationale

Defining an extension does not transfer ownership of user-controlled Record data.

### Source

- REM-09-084
- `design-notes/09-schema-and-interoperability-model.md`, Section 23

### Related Invariants

- CI-04
- CI-11
- AI-07

---

## REL-SCH-053

### Title

Authorised Cross-Application Field Update

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

A compatible Application **MAY** update a supported field where the update is authorised.

### Rationale

Compatible clients may remain replaceable editors, but only within valid delegated authority.

### Source

- REM-09-085
- `design-notes/09-schema-and-interoperability-model.md`, Section 23

### Related Invariants

- CI-04
- CI-06

---

## REL-SCH-054

### Title

Unsupported Extension Field Preservation

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

Unsupported extension fields **SHOULD** normally be preserved unchanged.

### Rationale

The normal-preservation qualification protects unknown data without inventing an absolute rule beyond the source.

### Source

- REM-09-086
- `design-notes/09-schema-and-interoperability-model.md`, Section 23

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-055

### Title

Multiple Schema Validation Levels

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Schema validation **MAY** occur at multiple validation levels.

### Rationale

Separate levels distinguish structure, constraints, references, semantics and external information.

### Source

- REM-09-087
- `design-notes/09-schema-and-interoperability-model.md`, Section 24

### Related Invariants

- CI-10

---

## REL-SCH-056

### Title

Structural Validation Scope

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Structural validation **MUST** be treated as checking field presence and data types.

### Rationale

A stable scope makes structural results comparable across implementations.

### Source

- REM-09-088
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.1

### Related Invariants

- CI-10

---

## REL-SCH-057

### Title

Constraint Validation Scope

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Constraint validation **MUST** be treated as checking lengths, ranges, patterns, enumerated values and uniqueness.

### Rationale

Constraint validation applies declared field rules beyond basic type and presence checks.

### Source

- REM-09-089
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.2

### Related Invariants

- CI-10

---

## REL-SCH-058

### Title

Reference Validation Scope

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Reference validation **MUST** be treated as checking whether referenced identifiers and Record forms are syntactically valid.

### Rationale

Reference validation verifies reference form without silently promoting it into authority or external truth.

### Source

- REM-09-090
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.3

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-059

### Title

Semantic Validation Scope

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Semantic validation **MUST** be treated as checking Schema-defined state rules.

### Rationale

Semantic validation applies meaning-dependent rules that structural checks cannot establish.

### Source

- REM-09-091
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.4

### Related Invariants

- CI-10

---

## REL-SCH-060

### Title

External Validation Scope

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

External validation **MUST** be treated as checking information outside the Relay Record.

### Rationale

External validation depends on state or evidence beyond the Record itself.

### Source

- REM-09-093
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.5

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-061

### Title

External and Core Schema Validity Separation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

External validation **MUST NOT** be treated as core Schema validity.

### Rationale

A changing external condition must not redefine whether a Record satisfies the core Schema.

### Source

- REM-09-095
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.5

### Related Invariants

- CI-10
- AI-07

---

## REL-SCH-062

### Title

Deterministic Validation Convergence

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Protocol-level Schema validation **SHOULD** be deterministic, and compliant implementations given the same Record, Schema, Repository state and protocol version **SHOULD** reach the same validity result.

### Rationale

Deterministic convergence makes conformance observable while retaining every source input qualification.

### Source

- REM-09-096
- REM-09-097
- `design-notes/09-schema-and-interoperability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-063

### Title

Application Policy and Core Validity Separation

**Level:** Application

**Normative Keyword:** **SHOULD NOT**

### Statement

Application-specific moderation or business rules **SHOULD NOT** alter core protocol validity.

### Rationale

Application policy may affect presentation or service behaviour without rewriting protocol validity.

### Source

- REM-09-098
- `design-notes/09-schema-and-interoperability-model.md`, Section 25

### Related Invariants

- CI-11
- AI-07

---

# 4. Non-Normative Material Accounting

- `REM-09-078`: extension-container JSON remains illustrative.
- `REM-09-082`: protected core-field names remain examples rather than an exhaustive vocabulary.
- `REM-09-092`: reply-target, singleton-profile and immutable-credential rules remain semantic-validation examples.
- `REM-09-094`: domain, credential-issuer and Blob checks remain external-validation examples.

No extension encoding, protected-field vocabulary, semantic-rule set or external-check set is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-077–098` appears in a Source field. The four non-normative entries are explicitly accounted for above. `REL-SCH-062` consolidates the common deterministic-validation recommendation while retaining all four fixed validation inputs.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-09-077–098`.
- Numbering: `REL-SCH-047–063`, continuous after `REL-SCH-046`.
- Ignored and unsupported extensions retain their preservation qualifications.
- Extensions cannot redefine core fields.
- Introducing a field does not confer value ownership.
- Cross-Application update remains conditioned on authorisation.
- All five validation scopes remain independently defined.
- External validation remains separate from core Schema validity.
- Determinism and same-input convergence remain recommendations.
- Application moderation and business rules remain separate from core validity.
- Every normative requirement cites verified REM evidence and the authoritative design-note section.

---

# Editorial Review Notes

Part 5 allows extensibility without allowing extension ownership, core-field capture or validation-category conflation.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 6 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 6 — Security-Sensitive Fields, Safe Rendering and Schema Support Levels

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines safe handling of security-sensitive and potentially unsafe content, preserves the boundary between Schema validity and rendering security, and gives Application and Provider support claims testable meanings.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-09-099–120`. Section 31 and later general preservation requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-064

### Title

Security-Sensitive Field Identification

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay Schemas **SHOULD** identify security-sensitive fields.

### Rationale

Implementations need an explicit signal when unfamiliar data affects security-sensitive interpretation.

### Source

- REM-09-099
- `design-notes/09-schema-and-interoperability-model.md`, Section 26

### Related Invariants

- CI-06
- CI-10

---

## REL-SCH-065

### Title

Unknown Security-Sensitive Field Support Claim

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** ignore an unknown security-sensitive field while presenting the Relay Record as fully supported.

### Rationale

A full-support claim cannot conceal an unprocessed field that may change security behaviour.

### Source

- REM-09-101
- `design-notes/09-schema-and-interoperability-model.md`, Section 26

### Related Invariants

- CI-09
- CI-11

---

## REL-SCH-066

### Title

Safe Unknown Security-Sensitive Field Responses

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

When encountering an unknown security-sensitive field, an Application **MAY** reject Record creation, preserve the Record without rendering it, display it in a safe reduced mode or require a newer implementation.

### Rationale

The source permits multiple safe degradation paths without requiring unsafe rendering or false support claims.

### Source

- REM-09-102
- `design-notes/09-schema-and-interoperability-model.md`, Section 26

### Related Invariants

- CI-09
- CI-11

---

## REL-SCH-067

### Title

Structural Validity and Unsafe Content

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A structurally valid Relay Record **MAY** contain unsafe content.

### Rationale

Structural conformance does not establish content safety.

### Source

- REM-09-103
- `design-notes/09-schema-and-interoperability-model.md`, Section 27

### Related Invariants

- CI-10
- AI-07

---

## REL-SCH-068

### Title

Safe Application Content Handling

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** safely handle HTML, scripts, embedded resources, file attachments, links, rich text and executable document formats.

### Rationale

Schema-valid content still requires format-appropriate security handling.

### Source

- REM-09-104
- `design-notes/09-schema-and-interoperability-model.md`, Section 27

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-069

### Title

Schema Content Description

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** describe Record content.

### Rationale

Schemas may describe content semantics without becoming rendering engines.

### Source

- REM-09-105
- `design-notes/09-schema-and-interoperability-model.md`, Section 27

### Related Invariants

- CI-10

---

## REL-SCH-070

### Title

Secure Rendering and Sanitisation

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** perform secure rendering and content sanitisation where required, even when the Relay Schema describes the content.

### Rationale

A Schema description cannot substitute for secure rendering controls.

### Source

- REM-09-106
- `design-notes/09-schema-and-interoperability-model.md`, Section 27

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-071

### Title

Schema Compatibility Declaration

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Relay Schema **SHOULD** declare compatibility information.

### Rationale

Compatibility metadata helps implementations choose safe read, write, preservation and conversion behaviour.

### Source

- REM-09-107
- `design-notes/09-schema-and-interoperability-model.md`, Section 28

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-072

### Title

Multiple Application Schema Support Levels

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** support a Relay Schema at one of multiple support levels.

### Rationale

Multiple support levels let Applications describe real capabilities without claiming universal editing support.

### Source

- REM-09-109
- `design-notes/09-schema-and-interoperability-model.md`, Section 28

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-073

### Title

Application Support-Level Declaration

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

A Relay Application **SHOULD** be able to declare its support level for a Relay Schema.

### Rationale

Explicit declarations make compatibility claims inspectable.

### Source

- REM-09-110
- `design-notes/09-schema-and-interoperability-model.md`, Section 29

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-074

### Title

Full Schema Support Claim

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

An Application claiming full support for a Schema **MUST** be able to read, create, update, preserve and validate its Records and render them correctly.

### Rationale

Full support requires the complete declared capability set.

### Source

- REM-09-111
- `design-notes/09-schema-and-interoperability-model.md`, Section 29

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-075

### Title

Read-Only Schema Support Claim

**Level:** Application

**Normative Keyword:** **MUST / MUST NOT**

### Statement

An Application claiming read-only support for a Schema **MUST** be able to interpret and display its Records and **MUST NOT** claim safe editing support.

### Rationale

Read-only support permits interpretation while preserving the editing boundary.

### Source

- REM-09-112
- `design-notes/09-schema-and-interoperability-model.md`, Section 29

### Related Invariants

- CI-04
- CI-11

---

## REL-SCH-076

### Title

Preserve-Only Schema Support Claim

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

An Application claiming preserve-only support for a Schema **MUST** be able to store and migrate its Records without alteration even when it does not understand the Schema.

### Rationale

Preserve-only support protects opaque data and migration continuity.

### Source

- REM-09-113
- `design-notes/09-schema-and-interoperability-model.md`, Section 29

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-077

### Title

Converted Schema Support Claim

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

An Application claiming converted support for a Schema **MUST** be able to transform its Records into another supported representation.

### Rationale

Converted support describes an actual transformation capability.

### Source

- REM-09-114
- `design-notes/09-schema-and-interoperability-model.md`, Section 29

### Related Invariants

- CI-10

---

## REL-SCH-078

### Title

Unsupported Schema Classification

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** classify a Schema as unsupported when it cannot safely process Records using that Schema.

### Rationale

Unsafe processing cannot be presented as partial support.

### Source

- REM-09-115
- `design-notes/09-schema-and-interoperability-model.md`, Section 29

### Related Invariants

- CI-09
- CI-11

---

## REL-SCH-079

### Title

Unsupported Record Preservation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Unsupported Relay Records **MUST NOT** be discarded from the Repository.

### Rationale

Lack of Application support cannot erase canonical Repository data.

### Source

- REM-09-116
- `design-notes/09-schema-and-interoperability-model.md`, Section 29

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-080

### Title

Provider Schema Support-Level Declaration

**Level:** Provider

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY** declare its support level for a Relay Schema.

### Rationale

Providers may expose their actual Schema capabilities.

### Source

- REM-09-117
- `design-notes/09-schema-and-interoperability-model.md`, Section 30

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-081

### Title

Provider Preservation Without User Interface

**Level:** Provider

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY** preserve Records without presenting a user interface for those Records.

### Rationale

Preservation is independent of whether the Provider offers a format-specific interface.

### Source

- REM-09-119
- `design-notes/09-schema-and-interoperability-model.md`, Section 30

### Related Invariants

- CI-09
- CI-11

---

## REL-SCH-082

### Title

Provider Unknown-Schema Portability

**Level:** Provider

**Normative Keyword:** **MUST**

### Statement

A Relay Provider **MUST** be able to preserve Records using unknown Schemas to satisfy Relay portability requirements.

### Rationale

Unknown-Schema preservation is a portability condition rather than an optional presentation feature.

### Source

- REM-09-120
- `design-notes/09-schema-and-interoperability-model.md`, Section 30

### Related Invariants

- CI-03
- CI-09

---

# 4. Non-Normative Material Accounting

- `REM-09-100`: security-sensitive field categories remain illustrative.
- `REM-09-108`: compatibility relationship labels remain examples.
- `REM-09-118`: Provider support-level labels remain examples.

No security-field vocabulary, compatibility vocabulary or Provider support vocabulary is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-099–120` appears in a Source field. The three non-normative identifiers are explicitly accounted for above. Full, read-only, preserve-only, converted and unsupported Application levels remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-09-099–120`.
- Numbering: `REL-SCH-064–082`, continuous after `REL-SCH-063`.
- Schema security and compatibility declarations retain recommendation strength.
- Unknown security-sensitive fields cannot be ignored under a full-support claim.
- Structural validity remains distinct from content safety.
- Safe rendering and sanitisation remain mandatory.
- Every Application support level retains its complete source semantics.
- Unsupported Records cannot be discarded.
- Provider UI absence does not weaken preservation.
- Unknown-Schema preservation remains mandatory for portability compliance.
- All three vocabularies remain non-normative.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 6 makes capability claims testable without converting examples into a fixed vocabulary or allowing structural validity to stand in for safe content handling.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 7 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 7 — Unknown Record Preservation, Schema Publication and Registry Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part makes preservation without understanding operational across Repository lifecycles, constrains editing of unknown Records, establishes Schema publication expectations and defines Schema Registries as directories without Record ownership.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-09-121–134`. Section 36 and later Registry decentralisation requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-083

### Title

Unknown Record Lifecycle Preservation

**Level:** Repository

**Normative Keyword:** **MUST**

### Statement

A compliant Repository **MUST** preserve every unknown but structurally valid Record during ordinary storage, export, migration, backup and restoration, retaining its Record URI, collection, Schema Identifier, Schema reference, content, extensions, Blob references, visibility, provenance and version history.

### Rationale

Complete preservation across the full portability lifecycle prevents unknown formats from being lost or stripped.

### Source

- REM-09-121
- REM-09-122
- `design-notes/09-schema-and-interoperability-model.md`, Section 31

### Related Invariants

- CI-03
- CI-09
- CI-10

---

## REL-SCH-084

### Title

Opaque Unknown Record Preservation

**Level:** Provider

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** preserve an unknown Record as an opaque object.

### Rationale

Opaque storage permits preservation without format-specific behaviour.

### Source

- REM-09-123
- `design-notes/09-schema-and-interoperability-model.md`, Section 32

### Related Invariants

- CI-09

---

## REL-SCH-085

### Title

Opaque Preservation Metadata Sufficiency

**Level:** Provider

**Normative Keyword:** **MUST**

### Statement

Opaque preservation **MUST** retain enough protocol metadata to verify the Record, maintain its identifier, enforce basic access controls, migrate it and restore it.

### Rationale

Opaque status cannot remove the protocol information needed for continuity, authority and recovery.

### Source

- REM-09-124
- `design-notes/09-schema-and-interoperability-model.md`, Section 32

### Related Invariants

- CI-05
- CI-06
- CI-08
- CI-09

---

## REL-SCH-086

### Title

Opaque Preservation Semantic-Understanding Boundary

**Level:** Provider

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** require semantic understanding of a Record as a condition of opaque preservation.

### Rationale

Semantic support is not a prerequisite for preservation.

### Source

- REM-09-125
- `design-notes/09-schema-and-interoperability-model.md`, Section 32

### Related Invariants

- CI-09

---

## REL-SCH-087

### Title

Unknown Record Rewrite Prohibition

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** rewrite a Record it does not understand.

### Rationale

Unknown semantics must not be silently transformed by a client.

### Source

- REM-09-126
- `design-notes/09-schema-and-interoperability-model.md`, Section 33

### Related Invariants

- CI-04
- CI-09
- CI-10

---

## REL-SCH-088

### Title

Qualified Unknown Record Metadata Update

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** update protocol-level metadata for a Record it does not understand only where the operation does not risk invalidating unknown semantics.

### Rationale

The qualification permits safe protocol maintenance without granting general editing authority.

### Source

- REM-09-127
- `design-notes/09-schema-and-interoperability-model.md`, Section 33

### Related Invariants

- CI-06
- CI-09
- CI-10

---

## REL-SCH-089

### Title

Unknown Record Unchanged Fallback

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

Where a safe qualified protocol-metadata update cannot be established, a Record the Application does not understand **SHOULD** remain unchanged.

### Rationale

When safety cannot be established, preservation takes priority over mutation.

### Source

- REM-09-129
- `design-notes/09-schema-and-interoperability-model.md`, Section 33

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-090

### Title

Schema Publisher Publication Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Schema Publisher **SHOULD** publish:

1. the machine-readable Schema definition;
2. human-readable documentation;
3. namespace proof;
4. version history;
5. integrity hash;
6. compatibility information;
7. migration guidance;
8. security considerations;
9. deprecation status; and
10. contact details.

### Rationale

The baseline makes Schema meaning, authority, evolution, security and support discoverable.

### Source

- REM-09-130
- `design-notes/09-schema-and-interoperability-model.md`, Section 34

### Related Invariants

- CI-08
- CI-10
- AI-09

---

## REL-SCH-091

### Title

Application-Independent Schema Retrieval

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A published Schema **SHOULD** remain retrievable independently of the Schema Publisher's Application interface.

### Rationale

A Schema must not become unavailable merely because one product interface disappears.

### Source

- REM-09-131
- `design-notes/09-schema-and-interoperability-model.md`, Section 34

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-SCH-092

### Title

Schema Registry Directory Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Schema Registry **MUST** be treated as a searchable directory of Schema definitions and metadata.

### Rationale

A Registry is a directory, not an authority that owns Schemas or Records by listing them.

### Source

- REM-09-132
- `design-notes/09-schema-and-interoperability-model.md`, Section 35

### Related Invariants

- CI-08
- CI-11

---

## REL-SCH-093

### Title

Schema Registry Directory Functions

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Schema Registry **MAY** provide Schema lookup, namespace verification, version history, integrity hashes, compatibility declarations, Schema Publisher information, deprecation status and security advisories.

### Rationale

The listed services support discovery and verification without making any one function mandatory.

### Source

- REM-09-133
- `design-notes/09-schema-and-interoperability-model.md`, Section 35

### Related Invariants

- CI-08
- CI-11

---

## REL-SCH-094

### Title

Schema Registry Record-Ownership Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Registry **MUST NOT** be treated as owning user Records.

### Rationale

Directory operation does not confer ownership of data using listed Schemas.

### Source

- REM-09-134
- `design-notes/09-schema-and-interoperability-model.md`, Section 35

### Related Invariants

- CI-02
- CI-11
- AI-07

---

# 4. Non-Normative Material Accounting

`REM-09-128` remains a non-normative visibility-change example. It does not establish a general visibility-update policy or weaken the qualified safety rule in `REL-SCH-088`.

No Schema publication transport or Registry interface is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-121–134` appears in a Source field. `REL-SCH-083` consolidates the preservation lifecycle and complete retained-material list. The sole non-normative entry is explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-09-121–134`.
- Numbering: `REL-SCH-083–094`, continuous after `REL-SCH-082`.
- All five preservation contexts and ten retained Record elements remain explicit.
- Opaque preservation retains verification, identifier, access-control, migration and restoration metadata.
- Semantic understanding is not required for preservation.
- Unknown Records cannot be rewritten.
- Metadata updates retain the “only where” safety qualification.
- Publisher material and independent retrieval remain recommendations.
- Registry functions remain permissions.
- Registry listing does not confer Record ownership.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 7 operationalises the constitutional preservation-without-understanding guarantee while keeping Schema publication and Registry discovery separate from user Record ownership.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 8 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 8 — Registry Decentralisation, Publisher Continuity and Deprecation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part prevents permanent Registry dependence, makes conflicts independently assessable, preserves Publisher identity and data after infrastructure or Publisher disappearance, and defines non-destructive Schema deprecation.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-09-135–157`. Section 41 and later Schema-withdrawal requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-095

### Title

Permanent Global Registry Dependency Avoidance

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** require one permanent global Schema Registry.

### Rationale

No single Registry should become a permanent verification or availability gatekeeper.

### Source

- REM-09-135
- `design-notes/09-schema-and-interoperability-model.md`, Section 36

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-096

### Title

Registry-Independent Schema Verification

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** be able to verify Schemas independently of the Schema Registry that delivered them.

### Rationale

Verification must remain portable across delivery sources.

### Source

- REM-09-137
- `design-notes/09-schema-and-interoperability-model.md`, Section 36

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-097

### Title

Schema Registry Disagreement

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Two Schema Registries **MAY** return different definitions for the same Schema Identifier.

### Rationale

The model explicitly permits observable disagreement rather than assuming one infallible directory.

### Source

- REM-09-138
- `design-notes/09-schema-and-interoperability-model.md`, Section 37

### Related Invariants

- CI-08

---

## REL-SCH-098

### Title

Schema Conflict Comparison Evidence

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

When Schema Registries disagree, an Application **SHOULD** compare the Schema hash, Schema Publisher signature, revision, Namespace authority and publication history.

### Rationale

The five evidence categories support independent conflict assessment.

### Source

- REM-09-139
- `design-notes/09-schema-and-interoperability-model.md`, Section 37

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-099

### Title

Silent Conflicting Schema Acceptance Prohibition

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A conflicting Schema definition **MUST NOT** be silently accepted.

### Rationale

A conflict must remain visible until safely resolved.

### Source

- REM-09-140
- `design-notes/09-schema-and-interoperability-model.md`, Section 37

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-100

### Title

Stable Schema Publisher Identity

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Schema Publisher **SHOULD** have a stable identity.

### Rationale

Stable Publisher identity preserves attribution across operational change.

### Source

- REM-09-141
- `design-notes/09-schema-and-interoperability-model.md`, Section 38

### Related Invariants

- CI-02
- CI-08

---

## REL-SCH-101

### Title

Signed Schema Releases

**Level:** Verification

**Normative Keyword:** **SHOULD**

### Statement

The Schema Publisher identity **SHOULD** sign Schema releases.

### Rationale

Publisher signatures bind releases to attributable authority.

### Source

- REM-09-143
- `design-notes/09-schema-and-interoperability-model.md`, Section 38

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-102

### Title

Publisher Identity Infrastructure Independence

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Changing infrastructure **SHOULD NOT** change the Schema Publisher identity.

### Rationale

Publisher continuity must not depend on current hosting infrastructure.

### Source

- REM-09-144
- `design-notes/09-schema-and-interoperability-model.md`, Section 38

### Related Invariants

- CI-01
- CI-03
- CI-08

---

## REL-SCH-103

### Title

Publisher Disappearance Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If a Schema Publisher disappears, existing Schemas **MUST** remain valid, historical Schema copies **MUST** remain usable and Records using those Schemas **MUST** continue to be preserved.

### Rationale

Publisher disappearance cannot retroactively erase meaning, usability or portability.

### Source

- REM-09-145
- REM-09-146
- REM-09-147
- `design-notes/09-schema-and-interoperability-model.md`, Section 39

### Related Invariants

- CI-09
- CI-10
- CI-12

---

## REL-SCH-104

### Title

Post-Disappearance Schema Fork

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

If a Schema Publisher disappears, another party **MAY** fork or adopt the Schema under a new controlled Namespace.

### Rationale

A new controlled Namespace permits continued evolution without impersonating the original Publisher.

### Source

- REM-09-148
- `design-notes/09-schema-and-interoperability-model.md`, Section 39

### Related Invariants

- CI-12
- AI-09

---

## REL-SCH-105

### Title

Disappeared Publisher Namespace Non-Reassignment

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A disappeared Schema Publisher's original Namespace **MUST NOT** be silently reassigned.

### Rationale

Silent reassignment would rewrite authorship and historical authority.

### Source

- REM-09-149
- `design-notes/09-schema-and-interoperability-model.md`, Section 39

### Related Invariants

- CI-08
- CI-12
- AI-09

---

## REL-SCH-106

### Title

Vanished Application Data Readability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A vanished Application **MUST NOT** make user data unreadable by design.

### Rationale

Application disappearance must not create deliberate format lock-in.

### Source

- REM-09-150
- `design-notes/09-schema-and-interoperability-model.md`, Section 39

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-107

### Title

Schema Deprecation Permission

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema Publisher **MAY** mark a Schema as deprecated.

### Rationale

Deprecation is a lifecycle signal, not deletion.

### Source

- REM-09-151
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-108

### Title

Deprecated Schema Replacement Preference

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

After Schema deprecation, new Records **SHOULD** preferably use a replacement Schema.

### Rationale

New creation should normally move to the replacement while preserving old data.

### Source

- REM-09-152
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-109

### Title

Deprecation Existing Record Validity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Schema deprecation **MUST NOT** invalidate existing Records.

### Rationale

Deprecation cannot retroactively invalidate accepted Records.

### Source

- REM-09-153
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-09
- CI-10
- AI-09

---

## REL-SCH-110

### Title

Deprecated Schema Record Preservation

**Level:** Provider

**Normative Keyword:** **MUST**

### Statement

Providers **MUST** continue preserving Records using a deprecated Schema.

### Rationale

Provider preservation continues despite lifecycle status.

### Source

- REM-09-154
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-03
- CI-09

---

## REL-SCH-111

### Title

Schema Deprecation Warning

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** warn users that a Schema is deprecated.

### Rationale

Applications may communicate deprecation without changing protocol validity.

### Source

- REM-09-155
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-11

---

## REL-SCH-112

### Title

Deprecation Migration Guidance

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Schema Publisher **SHOULD** provide migration guidance for a deprecated Schema.

### Rationale

Migration guidance supports compatible transition.

### Source

- REM-09-156
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-113

### Title

Deprecation Automatic Mutation Prohibition

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Schema deprecation **MUST NOT** automatically delete or rewrite Records.

### Rationale

Deprecation alone is not authority to mutate user Records.

### Source

- REM-09-157
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-09
- CI-10

---

# 4. Non-Normative Material Accounting

- `REM-09-136`: reference Registries, mirrors, Publisher hosting, content addressing, signed indexes and bundled copies remain Registry-topology options.
- `REM-09-142`: Relay Identity, domain authority, organisation identity and standards body remain Publisher-identity options.

No Registry topology, Publisher-identity form or conflict-resolution algorithm is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-135–157` appears in a Source field. `REL-SCH-103` consolidates the three mandatory Publisher-disappearance continuity effects without weakening any of them. The two design-option entries remain explicitly non-normative.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-09-135–157`.
- Numbering: `REL-SCH-095–113`, continuous after `REL-SCH-094`.
- Permanent global Registry dependence remains discouraged.
- All five Registry-conflict evidence inputs remain explicit.
- Conflicting definitions cannot be silently accepted.
- Publisher identity remains stable across infrastructure change.
- Publisher disappearance preserves validity, usability and Records.
- Forking requires a new controlled Namespace.
- Original Namespaces cannot be silently reassigned.
- Deprecation remains permitted but cannot invalidate, delete or rewrite existing Records.
- Provider preservation and Publisher migration guidance retain their source strength.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 8 preserves decentralised verification and non-destructive evolution without silently resolving Registry topology or Publisher-identity design choices.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 9 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 9 — Withdrawal, Security Advisories, Core Governance and Minimal Profiles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines non-destructive Schema withdrawal, permits attributable security advisories, requires transparent core governance and limits the core Schema set and profile data to genuine interoperability needs.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-09-158–173`. Section 46 and later post-Schema requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-114

### Title

Severe Schema Withdrawal

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema Publisher **MAY** withdraw a Schema for a severe reason.

### Rationale

Withdrawal permits an explicit safety or legality response without erasing history.

### Source

- REM-09-158
- `design-notes/09-schema-and-interoperability-model.md`, Section 41

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-115

### Title

Withdrawal Historical Integrity

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Schema withdrawal **SHOULD** preserve historical integrity.

### Rationale

Lifecycle withdrawal must not rewrite the evidence needed to interpret past Records.

### Source

- REM-09-160
- `design-notes/09-schema-and-interoperability-model.md`, Section 41

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-116

### Title

Withdrawn Schema Application Handling

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

For a withdrawn Schema, Applications **MAY** refuse to render or create affected Records while retaining existing Records for export or forensic review where lawful.

### Rationale

The lawful-retention qualification preserves export and forensic access without requiring unsafe use.

### Source

- REM-09-161
- `design-notes/09-schema-and-interoperability-model.md`, Section 41

### Related Invariants

- CI-09
- CI-10
- CI-11

---

## REL-SCH-117

### Title

Schema Security Advisory

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema Registry or Schema Publisher **MAY** issue a security advisory containing the affected Schema, affected versions, risk description, recommended handling, replacement Schema, mitigation, publication time and signature.

### Rationale

The complete advisory content set supports attributable, version-specific mitigation.

### Source

- REM-09-162
- `design-notes/09-schema-and-interoperability-model.md`, Section 42

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-118

### Title

Advisory-Based Unsafe Behaviour Restriction

**Level:** Provider / Application

**Normative Keyword:** **MAY**

### Statement

Providers and Applications **MAY** use Schema security advisories to restrict unsafe behaviour.

### Rationale

Advisories may inform service safety controls without changing historical Schema identity.

### Source

- REM-09-163
- `design-notes/09-schema-and-interoperability-model.md`, Section 42

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-119

### Title

Core Schema Governance Process

**Level:** Governance

**Normative Keyword:** **MUST**

### Statement

Core Relay Schemas **MUST** have a governance process.

### Rationale

Core Schemas require an accountable evolution mechanism.

### Source

- REM-09-164
- `design-notes/09-schema-and-interoperability-model.md`, Section 43

### Related Invariants

- CI-12

---

## REL-SCH-120

### Title

Core Schema Governance Controls

**Level:** Governance

**Normative Keyword:** **SHOULD**

### Statement

The core Schema governance process **SHOULD** define:

1. who may propose changes;
2. the review period;
3. compatibility requirements;
4. security review;
5. public discussion;
6. approval threshold;
7. release procedure; and
8. deprecation process.

### Rationale

The eight controls make proposal, review, compatibility, security, decision and lifecycle handling visible.

### Source

- REM-09-165
- `design-notes/09-schema-and-interoperability-model.md`, Section 43

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-121

### Title

Transparent and Commercially Independent Core Governance

**Level:** Governance

**Normative Keyword:** **SHOULD**

### Statement

Core Schema governance **SHOULD** be transparent and **SHOULD** remain separate from any one commercial client.

### Rationale

Transparency and separation from one client reduce product capture of protocol meaning.

### Source

- REM-09-166
- REM-09-167
- `design-notes/09-schema-and-interoperability-model.md`, Section 43

### Related Invariants

- CI-12

---

## REL-SCH-122

### Title

Deliberately Small Core Schema Set

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** keep the core Schema set deliberately small.

### Rationale

A small core avoids turning Relay into a universal product taxonomy.

### Source

- REM-09-168
- `design-notes/09-schema-and-interoperability-model.md`, Section 44

### Related Invariants

- CI-12
- AI-09

---

## REL-SCH-123

### Title

Core Schema Inclusion Conditions

**Level:** Governance

**Normative Keyword:** **MUST NOT**

### Statement

A Schema **MUST NOT** be included in the Relay core unless:

1. several unrelated Applications need shared meaning;
2. portability materially depends on standardisation;
3. the concept is stable enough to define; and
4. failure to standardise would create ecosystem fragmentation.

### Rationale

All four conditions protect the core from unstable or commercially narrow additions.

### Source

- REM-09-169
- `design-notes/09-schema-and-interoperability-model.md`, Section 44

### Related Invariants

- CI-04
- CI-12
- AI-09

---

## REL-SCH-124

### Title

External Namespace for Specialised Records

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Specialised Record Schemas **SHOULD** remain in external Schema Namespaces.

### Rationale

External Namespaces preserve innovation and specialised meaning outside the universal core.

### Source

- REM-09-170
- `design-notes/09-schema-and-interoperability-model.md`, Section 44

### Related Invariants

- CI-12

---

## REL-SCH-125

### Title

Sensitive Core Profile Field Minimisation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A core profile Schema **SHOULD** avoid requiring legal name, date of birth, gender, address, employer or government identifier.

### Rationale

The core profile should not make sensitive identity attributes prerequisites for interoperability.

### Source

- REM-09-172
- `design-notes/09-schema-and-interoperability-model.md`, Section 45

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-126

### Title

Necessary Additional Profile Records

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** request or define additional profile Records where necessary.

### Rationale

The necessity qualification permits specialised profiles without expanding the core.

### Source

- REM-09-173
- `design-notes/09-schema-and-interoperability-model.md`, Section 45

### Related Invariants

- CI-04
- CI-06

---

# 4. Non-Normative Material Accounting

- `REM-09-159`: security flaw, executable behaviour, legal prohibition and namespace compromise remain illustrative withdrawal reasons.
- `REM-09-171`: display name, description, avatar, Handle, links and languages remain illustrative profile fields.

No exhaustive withdrawal taxonomy, advisory schema or core profile vocabulary is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-158–173` appears in a Source field. `REL-SCH-121` consolidates the two shared-strength governance safeguards. Both example entries remain explicitly non-normative.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-09-158–173`.
- Numbering: `REL-SCH-114–126`, continuous after `REL-SCH-113`.
- Withdrawal and advisory actions remain permissions.
- Historical-integrity preservation remains a recommendation.
- The lawful-retention qualification remains explicit.
- All eight governance controls and all four core-inclusion conditions remain present.
- Core governance remains transparent and commercially independent.
- Sensitive profile minimisation remains recommended rather than absolutely prohibited.
- Additional profile Records retain the necessity qualification.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 9 protects history and open governance while leaving withdrawal reasons, advisory encoding and profile-field vocabulary non-normative.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 10 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 10 — Posts, Articles, Portable Rich Text, Relationships and Authority Schemas

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part keeps core publishing Schemas product-independent, separates portable article content from proprietary editor state, preserves the open rich-text decision, and requires explicit Relationship and authority semantics.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-09-174–188`. Section 51 and later credential-Schema requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-127

### Title

Core Post Product Independence

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

A core post Schema **SHOULD NOT** assume one maximum character length, feed algorithm, visual layout or business model.

### Rationale

The core format must remain independent of one product's content limits, ranking, presentation or monetisation.

### Source

- REM-09-175
- `design-notes/09-schema-and-interoperability-model.md`, Section 46

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-128

### Title

Application-Specific Post Extension

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Application-specific post features **MAY** use Record extensions or specialised Schemas.

### Rationale

Specialised behaviour can evolve outside the minimal core.

### Source

- REM-09-176
- `design-notes/09-schema-and-interoperability-model.md`, Section 46

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-129

### Title

Portable Article Rich Text

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A core article body **MAY** use a defined portable rich-text format rather than proprietary editor state.

### Rationale

Portable article content can remain independent of proprietary editor state.

### Source

- REM-09-178
- `design-notes/09-schema-and-interoperability-model.md`, Section 47

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-130

### Title

Separate Application Editing History

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Application-specific article editing history **MAY** be stored separately from the portable article Record.

### Rationale

Application-local authoring history need not redefine the portable canonical article.

### Source

- REM-09-179
- `design-notes/09-schema-and-interoperability-model.md`, Section 47

### Related Invariants

- CI-04
- CI-07

---

## REL-SCH-131

### Title

Application-Specific HTML Portability Avoidance

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** avoid making raw Application-specific HTML the only portable rich-text representation.

### Rationale

A sole proprietary HTML representation would make rendering and editing portability depend on one Application.

### Source

- REM-09-180
- `design-notes/09-schema-and-interoperability-model.md`, Section 48

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-132

### Title

Portable Rich-Text Capability Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A portable rich-text model **SHOULD** support paragraphs, headings, emphasis, links, lists, quotations, code, media references and semantic annotations.

### Rationale

The nine capabilities provide useful semantic richness without selecting an exact encoding.

### Source

- REM-09-181
- `design-notes/09-schema-and-interoperability-model.md`, Section 48

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-133

### Title

Unsafe Executable Rich-Text Exclusion

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A portable rich-text model **SHOULD** exclude unsafe executable content.

### Rationale

Portable content should not transport unsafe executable behaviour.

### Source

- REM-09-182
- `design-notes/09-schema-and-interoperability-model.md`, Section 48

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-134

### Title

Relationship Schema Semantic Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relationship Schemas **SHOULD** define direction, reciprocity, consent, visibility, context, expiration, authority and uniqueness.

### Rationale

Relationship meaning requires explicit semantic properties rather than labels alone.

### Source

- REM-09-184
- `design-notes/09-schema-and-interoperability-model.md`, Section 49

### Related Invariants

- CI-06
- CI-10
- AI-08

---

## REL-SCH-135

### Title

Relationship Label Inference Prohibition

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** infer Relationship direction, reciprocity, consent, visibility, context, expiration, authority or uniqueness merely from a Relationship label.

### Rationale

A label cannot safely establish consent, reciprocity, authority or other consequential semantics.

### Source

- REM-09-185
- `design-notes/09-schema-and-interoperability-model.md`, Section 49

### Related Invariants

- CI-06
- CI-10
- AI-08

---

## REL-SCH-136

### Title

Authority Schema Stronger Review

**Level:** Governance

**Normative Keyword:** **MUST**

### Statement

Schemas involving authority **MUST** receive stronger review.

### Rationale

Authority-bearing formats require additional scrutiny because mistakes can delegate or revoke power.

### Source

- REM-09-186
- `design-notes/09-schema-and-interoperability-model.md`, Section 50

### Related Invariants

- CI-06
- CI-08

---

## REL-SCH-137

### Title

Authority Schema Required Semantics

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An authority Schema **MUST** define precise capabilities, scope, revocation, expiration, signing requirements and security consequences.

### Rationale

The complete semantics make authority bounded, attributable and reviewable.

### Source

- REM-09-188
- `design-notes/09-schema-and-interoperability-model.md`, Section 50

### Related Invariants

- CI-06
- CI-08

---

# 4. Non-Normative and Unresolved Material Accounting

- `REM-09-174`: post fields remain illustrative.
- `REM-09-177`: article fields remain illustrative.
- `REM-09-183`: the exact portable rich-text representation remains an **Open Question** and generates no ordinary REL-SCH identifier.
- `REM-09-187`: authority-Schema categories remain illustrative.

No post vocabulary, article vocabulary, authority-Schema set or portable rich-text encoding is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-174–188` appears in a Source field. All three examples and the unresolved representation decision are explicitly accounted for outside ordinary catalogue numbering.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-09-174–188`.
- Numbering: `REL-SCH-127–137`, continuous after `REL-SCH-126`.
- Post Schemas remain independent of feed, layout and business-model choices.
- Application-specific extensions and editing history remain permissions.
- Rich-text capabilities and executable-content exclusion remain recommendations.
- The exact rich-text representation remains unresolved.
- All eight Relationship properties remain explicit.
- Relationship semantics cannot be inferred from labels.
- Authority Schemas retain stronger review and all six required semantics.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 10 preserves portable publishing and explicit authority semantics without selecting a rich-text representation or promoting illustrative field vocabularies.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 11 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 11 — Credentials, Moderation, Inheritance and Schema Composition

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part supports established credential formats, keeps moderation assertions separate from target Records, limits inheritance and defines safe reusable composition and object-representation boundaries.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-09-189–207`. Section 56 and later Record-granularity requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-138

### Title

External Credential Reference

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** reference externally issued credentials.

### Rationale

External credential ecosystems can interoperate with Relay without being redefined as Relay-native formats.

### Source

- REM-09-189
- `design-notes/09-schema-and-interoperability-model.md`, Section 51

### Related Invariants

- CI-08
- CI-11

---

## REL-SCH-139

### Title

Credential Schema Semantic Distinctions

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A credential Schema **SHOULD** distinguish credential content, issuer, subject, holder, issuance, expiration, revocation and verification method.

### Rationale

The eight distinctions prevent credential content, roles and lifecycle status from being conflated.

### Source

- REM-09-190
- `design-notes/09-schema-and-interoperability-model.md`, Section 51

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-140

### Title

Established Credential Format Reuse

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** avoid inventing a separate incompatible credential system where an established credential format can be referenced safely.

### Rationale

Safe reuse avoids unnecessary incompatibility and competing credential semantics.

### Source

- REM-09-191
- `design-notes/09-schema-and-interoperability-model.md`, Section 51

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-141

### Title

Separate Moderation Label Records

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Moderation labels **SHOULD** remain separate Relay Records.

### Rationale

Separate Records preserve provenance and prevent moderation state from rewriting the subject.

### Source

- REM-09-192
- `design-notes/09-schema-and-interoperability-model.md`, Section 52

### Related Invariants

- CI-10
- AI-07

---

## REL-SCH-142

### Title

Moderation Target Record Mutation Prohibition

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A moderation Record **MUST NOT** modify its target Record.

### Rationale

Moderation is an assertion about a target, not authority to mutate it.

### Source

- REM-09-194
- `design-notes/09-schema-and-interoperability-model.md`, Section 52

### Related Invariants

- CI-10
- AI-07

---

## REL-SCH-143

### Title

Application Moderation Trust Choice

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** choose which moderation Schemas and issuers they trust.

### Rationale

Application trust policy remains distinct from protocol validity.

### Source

- REM-09-195
- `design-notes/09-schema-and-interoperability-model.md`, Section 52

### Related Invariants

- CI-11
- AI-07

---

## REL-SCH-144

### Title

Limited Schema Inheritance

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support limited Schema inheritance.

### Rationale

The source permits inheritance only in a limited form.

### Source

- REM-09-196
- `design-notes/09-schema-and-interoperability-model.md`, Section 53

### Related Invariants

- CI-12
- AI-09

---

## REL-SCH-145

### Title

Compatible Inherited Field Addition

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Schema inheritance **MAY** allow an Application to add fields while retaining compatibility with the base Schema type.

### Rationale

Compatible field addition may reuse a base type without changing its meaning.

### Source

- REM-09-198
- `design-notes/09-schema-and-interoperability-model.md`, Section 53

### Related Invariants

- CI-04
- CI-12
- AI-09

---

## REL-SCH-146

### Title

v0.1 Composition Preference

**Level:** Provisional

**Normative Keyword:** **MAY**

### Statement

Relay v0.1 **MAY** prefer Schema composition and extensions over unrestricted inheritance.

### Rationale

The explicit v0.1 permission preserves the source's cautious preference without banning inheritance.

### Source

- REM-09-200
- `design-notes/09-schema-and-interoperability-model.md`, Section 53

### Related Invariants

- CI-12
- AI-09

---

## REL-SCH-147

### Title

Reusable Schema Component Reference

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Record **MAY** reference reusable Schema components.

### Rationale

Component references permit reuse without copying every shared structure.

### Source

- REM-09-201
- `design-notes/09-schema-and-interoperability-model.md`, Section 54

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-148

### Title

Reusable Component Version and Integrity

**Level:** Verification

**Normative Keyword:** **MUST**

### Statement

Reusable Schema components **MUST** be versioned and integrity-addressed.

### Rationale

Versioning and integrity addressing make reused components historically identifiable and verifiable.

### Source

- REM-09-204
- `design-notes/09-schema-and-interoperability-model.md`, Section 54

### Related Invariants

- CI-08
- CI-10
- AI-09

---

## REL-SCH-149

### Title

Related Information Representation Declaration

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Relay Schema **SHOULD** define whether related information is embedded in the Record, referenced as another Record, represented as a Blob or represented as a Relationship.

### Rationale

The four representations must be distinguished so implementations know the intended object boundary.

### Source

- REM-09-205
- `design-notes/09-schema-and-interoperability-model.md`, Section 55

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-150

### Title

Unnecessary Shared Object Duplication Avoidance

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Shared objects **SHOULD NOT** be duplicated unnecessarily.

### Rationale

Avoiding needless duplication reduces inconsistent copies while retaining the source qualification.

### Source

- REM-09-207
- `design-notes/09-schema-and-interoperability-model.md`, Section 55

### Related Invariants

- CI-05
- CI-10

---

# 4. Non-Normative Material Accounting

- `REM-09-193`: moderation fields remain illustrative.
- `REM-09-197`: inheritance syntax remains illustrative.
- `REM-09-199`: inheritance complexity remains risk analysis.
- `REM-09-202`: reusable component categories remain illustrative.
- `REM-09-203`: component-reuse benefits remain rationale.
- `REM-09-206`: project embedding and references remain an example.

No credential format, moderation vocabulary, inheritance syntax, component vocabulary or composition pattern is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-189–207` appears in a Source field. Six example or rationale entries remain explicitly non-normative. The v0.1 composition preference retains its explicit MAY and limited scope.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-09-189–207`.
- Numbering: `REL-SCH-138–150`, continuous after `REL-SCH-137`.
- All eight credential distinctions remain explicit.
- Established credential formats retain the safe-reference qualification.
- Moderation labels remain separate and cannot modify targets.
- Application issuer trust remains a permission.
- Inheritance remains limited; composition preference remains a v0.1 permission.
- Reusable components remain versioned and integrity-addressed.
- All four related-information representations remain explicit.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 11 enables reuse across credentials and Schema components without conflating moderation with mutation or selecting unrestricted inheritance.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 12 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 12 — Record Granularity, Uniqueness, Lifecycle and Defaults

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part establishes useful Record boundaries, deterministic uniqueness, declared lifecycle and state-transition behaviour, and safe deterministic defaults.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-09-208–225`. Section 61 and later enumeration requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-151

### Title

Balanced Record Granularity

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay Schemas **SHOULD** avoid both one enormous Record containing an entire digital presence and excessive fragmentation into many tiny Records.

### Rationale

Both extremes undermine manageable permissions, updates, verification or transaction efficiency.

### Source

- REM-09-208
- `design-notes/09-schema-and-interoperability-model.md`, Section 56

### Related Invariants

- CI-05
- CI-12

---

## REL-SCH-152

### Title

Meaningful Independently Addressable Object

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Relay Schema **SHOULD** define a meaningful, independently addressable object.

### Rationale

The Record boundary should correspond to a coherent object that can be referenced and governed independently.

### Source

- REM-09-211
- `design-notes/09-schema-and-interoperability-model.md`, Section 56

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-153

### Title

Schema Uniqueness Constraints

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** define uniqueness constraints.

### Rationale

Schemas may express domain-specific singleton or pairwise constraints.

### Source

- REM-09-212
- `design-notes/09-schema-and-interoperability-model.md`, Section 57

### Related Invariants

- CI-10

---

## REL-SCH-154

### Title

Deterministic Repository-Enforceable Uniqueness

**Level:** Repository

**Normative Keyword:** **MUST**

### Statement

Schema uniqueness rules **MUST** be deterministic and enforceable by the Repository.

### Rationale

Uniqueness cannot depend on subjective interpretation or unenforceable client behaviour.

### Source

- REM-09-214
- `design-notes/09-schema-and-interoperability-model.md`, Section 57

### Related Invariants

- CI-07
- CI-10

---

## REL-SCH-155

### Title

Schema Record Lifecycle Declaration

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Relay Schema **SHOULD** declare whether its Records are mutable, immutable, append-only, superseding or state-machine-controlled.

### Rationale

Explicit lifecycle semantics tell implementations which mutations and transitions are valid.

### Source

- REM-09-215
- `design-notes/09-schema-and-interoperability-model.md`, Section 58

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-156

### Title

Application Schema Lifecycle Conformance

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** follow the Record lifecycle declared by the Schema.

### Rationale

Application behaviour cannot override the declared shared lifecycle.

### Source

- REM-09-217
- `design-notes/09-schema-and-interoperability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-10

---

## REL-SCH-157

### Title

Schema State Transition Definition

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** define allowed Record-state transitions.

### Rationale

State machines may make shared lifecycle transitions explicit.

### Source

- REM-09-218
- `design-notes/09-schema-and-interoperability-model.md`, Section 59

### Related Invariants

- CI-10

---

## REL-SCH-158

### Title

Shared-Semantic Invalid Transition Rejection

**Level:** Repository

**Normative Keyword:** **MUST**

### Statement

Invalid Schema state transitions **MUST** be rejected at the Repository-validation level where they affect shared semantics.

### Rationale

Repository rejection protects shared state semantics while retaining the source's qualification.

### Source

- REM-09-220
- `design-notes/09-schema-and-interoperability-model.md`, Section 59

### Related Invariants

- CI-07
- CI-10

---

## REL-SCH-159

### Title

Schema Default Values

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Relay Schemas **MAY** define default values.

### Rationale

Defaults can reduce redundant values where their meaning is unambiguous.

### Source

- REM-09-221
- `design-notes/09-schema-and-interoperability-model.md`, Section 60

### Related Invariants

- CI-10

---

## REL-SCH-160

### Title

Deterministic Schema Defaults

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Schema default values **MUST** be deterministic.

### Rationale

Identical inputs must not yield implementation-dependent defaults.

### Source

- REM-09-222
- `design-notes/09-schema-and-interoperability-model.md`, Section 60

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-161

### Title

Conservative Security-Sensitive Defaults

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Security-sensitive Schema defaults **SHOULD** be conservative.

### Rationale

Security and privacy should fail toward safer behaviour.

### Source

- REM-09-223
- `design-notes/09-schema-and-interoperability-model.md`, Section 60

### Related Invariants

- CI-06
- CI-10

---

## REL-SCH-162

### Title

Explicit Visibility for Private-Capable Schemas

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** require an explicit visibility value for Schemas capable of containing private information.

### Rationale

Private-capable Schemas may require an explicit choice rather than relying on a risky implicit value.

### Source

- REM-09-225
- `design-notes/09-schema-and-interoperability-model.md`, Section 60

### Related Invariants

- CI-06
- AI-07

---

# 4. Non-Normative Material Accounting

- `REM-09-209` and `REM-09-210`: monolithic and fragmented Record drawbacks remain risk analysis.
- `REM-09-213`: uniqueness cases remain examples.
- `REM-09-216`: lifecycle categories in use remain examples rather than a closed vocabulary.
- `REM-09-219`: transition graphs remain illustrative.
- `REM-09-224`: missing-visibility behaviour remains a security example, not a selected universal default.

No Record-size threshold, fragmentation limit, uniqueness vocabulary, transition graph or visibility default is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-208–225` appears in a Source field. All six analysis or example entries remain explicitly non-normative.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-09-208–225`.
- Numbering: `REL-SCH-151–162`, continuous after `REL-SCH-150`.
- Both Record-granularity extremes remain discouraged.
- Meaningful independent addressability remains recommended.
- Uniqueness constraints remain optional but deterministic and Repository-enforceable when used.
- Applications remain bound to declared Schema lifecycle.
- Transition rejection retains the shared-semantics qualification.
- Defaults remain optional but deterministic.
- Security-sensitive defaults remain conservative.
- Explicit visibility retains the private-capable-Schema qualification.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 12 makes lifecycle and validation behaviour predictable without standardising one universal Record size, state graph or visibility default.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 13 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 13 — Enumerations, Schema Migration and Record Conversion Modes

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines safe enumeration evolution and fallback, distinguishes Schema Migration from ordinary editing, preserves conversion provenance and separates in-place upgrades from new-Record conversion.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-09-226–246`. Section 66 and later automatic-migration requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-163

### Title

Controlled Schema Enumeration

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Relay Schemas **MAY** define controlled enumerated values.

### Rationale

Controlled values can express stable shared categories.

### Source

- REM-09-226
- `design-notes/09-schema-and-interoperability-model.md`, Section 61

### Related Invariants

- CI-10

---

## REL-SCH-164

### Title

Existing Enumeration Meaning Stability

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Schema Publishers **SHOULD** avoid changing the meaning of existing enumerated values.

### Rationale

Changing an existing value's meaning would silently reinterpret historical Records.

### Source

- REM-09-228
- `design-notes/09-schema-and-interoperability-model.md`, Section 61

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-165

### Title

New Enumeration Value Compatibility Handling

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A new enumerated value **MAY** require optional handling, Application fallback behaviour or a compatibility declaration.

### Rationale

Explicit compatibility handling lets older Applications preserve or safely degrade new values.

### Source

- REM-09-229
- `design-notes/09-schema-and-interoperability-model.md`, Section 61

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-166

### Title

Unfamiliar Enumeration Value Condition

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** encounter an unfamiliar enumerated value in a Relay Record.

### Rationale

Forward evolution means Applications cannot assume every value is known.

### Source

- REM-09-230
- `design-notes/09-schema-and-interoperability-model.md`, Section 62

### Related Invariants

- CI-09

---

## REL-SCH-167

### Title

Schema-Defined Enumeration Fallback

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

Applications encountering an unfamiliar enumerated value **SHOULD** follow Schema-defined fallback rules.

### Rationale

Schema-defined fallback preserves the Publisher's declared semantics.

### Source

- REM-09-231
- `design-notes/09-schema-and-interoperability-model.md`, Section 62

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-168

### Title

Least-Restrictive Unknown Value Mapping Avoidance

**Level:** Application

**Normative Keyword:** **SHOULD NOT**

### Statement

An Application **SHOULD NOT** automatically map an unknown enumerated value to the least restrictive known value.

### Rationale

A permissive automatic mapping can weaken privacy or security.

### Source

- REM-09-233
- `design-notes/09-schema-and-interoperability-model.md`, Section 62

### Related Invariants

- CI-06
- CI-09

---

## REL-SCH-169

### Title

Schema Migration Definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Schema Migration **MUST** be treated as conversion of a Record from one Schema version to another.

### Rationale

The definition distinguishes Schema-version conversion from Provider migration or ordinary editing.

### Source

- REM-09-234
- `design-notes/09-schema-and-interoperability-model.md`, Section 63

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-170

### Title

Schema Migration Properties

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema Migration **MAY** be lossless, lossy, reversible, irreversible, automatic or user-approved.

### Rationale

The properties capture loss, reversibility and approval dimensions without selecting one mode.

### Source

- REM-09-236
- `design-notes/09-schema-and-interoperability-model.md`, Section 63

### Related Invariants

- CI-06
- CI-10

---

## REL-SCH-171

### Title

Schema Migration Property Declaration

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Schema Migration definition **SHOULD** declare which migration properties apply.

### Rationale

Explicit properties let users and implementations assess conversion consequences.

### Source

- REM-09-237
- `design-notes/09-schema-and-interoperability-model.md`, Section 63

### Related Invariants

- CI-06
- CI-10

---

## REL-SCH-172

### Title

Record Conversion Provenance and Result Material

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Record conversion operation **SHOULD** preserve the source Record URI, source Schema, source version, conversion tool, conversion time, resulting Record, omitted fields, warnings and provenance.

### Rationale

All nine items preserve traceability, loss disclosure and the resulting output.

### Source

- REM-09-238
- `design-notes/09-schema-and-interoperability-model.md`, Section 64

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-173

### Title

Original Record Availability After Conversion

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The original Record **SHOULD** remain available after conversion unless its deletion or replacement is explicitly authorised.

### Rationale

The authorisation exception prevents conversion from becoming implicit deletion authority.

### Source

- REM-09-239
- `design-notes/09-schema-and-interoperability-model.md`, Section 64

### Related Invariants

- CI-06
- CI-10

---

## REL-SCH-174

### Title

In-Place Schema Upgrade

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema Migration **MAY** update the existing logical Record in place.

### Rationale

In-place conversion is permitted where logical identity remains appropriate.

### Source

- REM-09-240
- `design-notes/09-schema-and-interoperability-model.md`, Section 65

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-175

### Title

In-Place Upgrade Record URI Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An in-place Schema upgrade **MUST** preserve the Record URI.

### Rationale

The same logical Record retains its stable canonical identifier.

### Source

- REM-09-241
- `design-notes/09-schema-and-interoperability-model.md`, Section 65

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-176

### Title

New-Record Schema Migration

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema Migration **MAY** create a new Record.

### Rationale

A materially distinct conversion result may receive a new Record identity.

### Source

- REM-09-243
- `design-notes/09-schema-and-interoperability-model.md`, Section 65

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-177

### Title

Migrated New Record Source Reference

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A new Record created by Schema Migration **MUST** reference the old Record as its source.

### Rationale

The source reference preserves derivation and provenance.

### Source

- REM-09-244
- `design-notes/09-schema-and-interoperability-model.md`, Section 65

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-178

### Title

Schema Migration Preferred Mode

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Schema Migration profile **SHOULD** specify whether in-place upgrade or new-Record creation is preferred.

### Rationale

The profile should make the intended identity treatment explicit.

### Source

- REM-09-246
- `design-notes/09-schema-and-interoperability-model.md`, Section 65

### Related Invariants

- CI-10
- AI-09

---

# 4. Non-Normative Material Accounting

- `REM-09-227`: visibility enumeration values remain examples.
- `REM-09-232`: security-sensitive unknown-value responses remain design options.
- `REM-09-235`: v1-to-v2 conversion remains illustrative.
- `REM-09-242`: in-place suitability remains guidance.
- `REM-09-245`: new-Record suitability remains guidance.

No enumeration vocabulary, fallback algorithm, migration format or conversion mode is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-226–246` appears in a Source field. All five examples, options or guidance entries remain explicitly non-normative. All six migration properties and nine conversion-preservation items remain present.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-09-226–246`.
- Numbering: `REL-SCH-163–178`, continuous after `REL-SCH-162`.
- Existing enumeration meaning remains stable.
- Unknown values follow Schema-defined fallback and are not mapped automatically to the least restrictive value.
- Schema Migration remains explicitly version-to-version Record conversion.
- All loss, reversibility and approval properties remain represented.
- Conversion retains all nine provenance and result items.
- Original availability retains the explicit-authorisation exception.
- In-place upgrade preserves Record URI.
- A new converted Record references its source.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 13 permits controlled evolution and conversion without hiding information loss, changing logical identity implicitly or deleting the source without authority.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 14 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 14 — Automatic Migration, Loss Disclosure and Translation Trust

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part limits automatic and lossy migration, requires user approval and disclosure where safety conditions fail, and establishes Translation Profiles as explicit, provenance-bearing interpretations rather than original Records.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-09-247–259`. Section 71 and later canonical-versus-derived translation requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-179

### Title

Automatic Schema Migration Conditions

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Automatic Schema Migration **SHOULD** be allowed only when compatibility is well defined, conversion is deterministic, no information is lost, no user-visible meaning changes, no permissions are broadened and no security classification is weakened.

### Rationale

All six conditions protect meaning, information, authority and security from silent automated change.

### Source

- REM-09-247
- `design-notes/09-schema-and-interoperability-model.md`, Section 66

### Related Invariants

- CI-06
- CI-10

---

## REL-SCH-180

### Title

Automatic Migration Fallback Approval

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

User approval **MUST** be obtained when the conditions for automatic Schema Migration are not satisfied.

### Rationale

When safe automation cannot be established, the user controls whether conversion proceeds.

### Source

- REM-09-248
- `design-notes/09-schema-and-interoperability-model.md`, Section 66

### Related Invariants

- CI-06
- CI-10

---

## REL-SCH-181

### Title

Lossy Migration Disclosure

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A lossy Schema Migration **MUST** disclose which fields are omitted, which meanings cannot be preserved, whether original Records remain available and whether reversal is possible.

### Rationale

All four disclosures make the consequences and reversibility of loss visible.

### Source

- REM-09-249
- `design-notes/09-schema-and-interoperability-model.md`, Section 67

### Related Invariants

- CI-06
- CI-10

---

## REL-SCH-182

### Title

Convenience-Only Lossy Conversion Prohibition

**Level:** Provider

**Normative Keyword:** **MUST NOT**

### Statement

A Destination Provider **MUST NOT** perform lossy conversion merely to make migration easier without explicit approval.

### Rationale

Operational convenience is not authority to discard meaning.

### Source

- REM-09-250
- `design-notes/09-schema-and-interoperability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-06
- CI-10

---

## REL-SCH-183

### Title

Similar Concepts Across Schemas

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Different Relay Schemas **MAY** represent similar concepts.

### Rationale

Semantic overlap does not establish identity or equivalence.

### Source

- REM-09-251
- `design-notes/09-schema-and-interoperability-model.md`, Section 68

### Related Invariants

- CI-12

---

## REL-SCH-184

### Title

Cross-Schema Translation Profile

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Translation Profile **MAY** define how to convert between different Schemas.

### Rationale

Explicit mappings can support controlled conversion.

### Source

- REM-09-253
- `design-notes/09-schema-and-interoperability-model.md`, Section 68

### Related Invariants

- CI-10
- CI-12

---

## REL-SCH-185

### Title

Translation Without Universal Schema

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Schema translation **MAY** support interoperability without requiring one universal Schema.

### Rationale

Interoperability can coexist with plural format ecosystems.

### Source

- REM-09-254
- `design-notes/09-schema-and-interoperability-model.md`, Section 68

### Related Invariants

- CI-12

---

## REL-SCH-186

### Title

Translation Profile Content Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Translation Profile **SHOULD** contain the source Schema, target Schema, field mappings, semantic differences, default handling, omitted information, reversibility, transformation Publisher, version, integrity hash and signature.

### Rationale

The eleven fields make mapping semantics, loss, authority, version and integrity inspectable.

### Source

- REM-09-255
- `design-notes/09-schema-and-interoperability-model.md`, Section 69

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-187

### Title

Translation as Interpretation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Schema translation **MUST** be treated as an interpretation of its source Record.

### Rationale

Translation is derived interpretation rather than identity-preserving equivalence by default.

### Source

- REM-09-256
- `design-notes/09-schema-and-interoperability-model.md`, Section 70

### Related Invariants

- CI-10

---

## REL-SCH-188

### Title

Translator Result Variability

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Different Schema translators **MAY** produce different results.

### Rationale

Translator choice can affect derived results.

### Source

- REM-09-257
- `design-notes/09-schema-and-interoperability-model.md`, Section 70

### Related Invariants

- CI-10

---

## REL-SCH-189

### Title

Translation Provenance and Loss Record

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** record which translator was used, whether the source remains available, whether the output is canonical and whether information was lost.

### Rationale

The four properties distinguish source, tool, canonical status and loss.

### Source

- REM-09-258
- `design-notes/09-schema-and-interoperability-model.md`, Section 70

### Related Invariants

- CI-07
- CI-10

---

## REL-SCH-190

### Title

Translated Output Originality Prohibition

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A translation Service **MUST NOT** present translated output as the original Record.

### Rationale

Derived output cannot impersonate its provenance source.

### Source

- REM-09-259
- `design-notes/09-schema-and-interoperability-model.md`, Section 70

### Related Invariants

- CI-07
- CI-10

---

# 4. Non-Normative Material Accounting

`REM-09-252` remains a non-normative cross-Schema example. No universal Schema, mapping, translator implementation or Translation Profile encoding is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-247–259` appears in a Source field. The sole example remains non-normative. All six automatic-migration conditions, four loss disclosures and eleven Translation Profile fields remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-09-247–259`.
- Numbering: `REL-SCH-179–190`, continuous after `REL-SCH-178`.
- Automatic migration retains all six safety conditions.
- User approval remains mandatory when those conditions fail.
- Lossy conversion retains all four disclosures and the explicit-approval boundary.
- Translation remains permission-based and does not require a universal Schema.
- Translation is treated as interpretation.
- Provenance records translator, source availability, canonical status and loss.
- Translated output cannot be presented as the original Record.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 14 permits translation and migration without hiding loss, broadening authority or collapsing derived output into its source.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 15 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 15 — Translation State, Interoperability Profiles and Format Negotiation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part distinguishes temporary, cached-derived and canonical translation results, makes Interoperability Profile claims testable, and governs shared-format negotiation and new-Record Schema selection.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-09-260–276`. Section 76 and later read-fallback requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-191

### Title

Translated Representation Forms

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A translated representation **MAY** be a temporary projection, cached derived Record or canonical converted Record.

### Rationale

The three forms distinguish transient display, derived cache and accepted canonical state.

### Source

- REM-09-260
- `design-notes/09-schema-and-interoperability-model.md`, Section 71

### Related Invariants

- CI-07
- CI-10

---

## REL-SCH-192

### Title

Temporary Translation Projection Boundary

**Level:** Application

**Normative Keyword:** **MUST / MUST NOT**

### Statement

A temporary translation projection **MUST** be used only for display and **MUST NOT** enter the Repository.

### Rationale

Display projections remain non-canonical and cannot silently change Repository state.

### Source

- REM-09-261
- `design-notes/09-schema-and-interoperability-model.md`, Section 71

### Related Invariants

- CI-07
- CI-10

---

## REL-SCH-193

### Title

Cached Derived Translation Record

**Level:** Application

**Normative Keyword:** **MAY / MUST**

### Statement

A cached derived Record **MAY** be stored for performance and **MUST** retain provenance.

### Rationale

Performance storage is permitted only with retained derivation evidence.

### Source

- REM-09-262
- `design-notes/09-schema-and-interoperability-model.md`, Section 71

### Related Invariants

- CI-07
- CI-10

---

## REL-SCH-194

### Title

Controller Acceptance of Canonical Conversion

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A canonical converted Record **MUST** be explicitly accepted into the Repository by the Controller.

### Rationale

Translation becomes canonical only through valid Controller acceptance.

### Source

- REM-09-263
- `design-notes/09-schema-and-interoperability-model.md`, Section 71

### Related Invariants

- CI-02
- CI-07
- CI-10

---

## REL-SCH-195

### Title

Canonical Translation History Boundary

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Only a Controller-accepted canonical converted Record **MAY** become part of canonical Repository history.

### Rationale

Canonical history excludes temporary and merely cached translation output.

### Source

- REM-09-264
- `design-notes/09-schema-and-interoperability-model.md`, Section 71

### Related Invariants

- CI-02
- CI-07
- CI-10

---

## REL-SCH-196

### Title

Interoperability Profile

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A group of Schemas **MAY** form an Interoperability Profile.

### Rationale

Profiles can describe meaningful groups of compatible Schema capabilities.

### Source

- REM-09-265
- `design-notes/09-schema-and-interoperability-model.md`, Section 72

### Related Invariants

- CI-12

---

## REL-SCH-197

### Title

Interoperability Profile Schema Requirements

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An Interoperability Profile **MAY** require support for specified Schemas.

### Rationale

A Profile may define the concrete Schema support expected from conforming implementations.

### Source

- REM-09-267
- `design-notes/09-schema-and-interoperability-model.md`, Section 72

### Related Invariants

- CI-12

---

## REL-SCH-198

### Title

Interoperability Profile Compliance Disclosure

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

An Application claiming compliance with an Interoperability Profile **MUST** identify its supported Schemas, support level, protocol version, known limitations and unsupported optional features.

### Rationale

All five disclosures make Profile claims precise and testable.

### Source

- REM-09-270
- `design-notes/09-schema-and-interoperability-model.md`, Section 73

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-199

### Title

Plain-Text Import Compatibility Claim Prohibition

**Level:** Provider / Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider or Application **MUST NOT** claim full compatibility merely because it can import plain text.

### Rationale

Lowest-common-denominator import is not equivalent to full semantic compatibility.

### Source

- REM-09-271
- `design-notes/09-schema-and-interoperability-model.md`, Section 73

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-200

### Title

Shared Schema Format Negotiation

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

When two Applications interact, they **MAY** negotiate shared Schema formats.

### Rationale

Negotiation can select a mutually supported representation without requiring universal version support.

### Source

- REM-09-272
- `design-notes/09-schema-and-interoperability-model.md`, Section 74

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-201

### Title

Lossy Negotiated Downgrade Prohibition

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

Schema negotiation **MUST NOT** downgrade a Record in a way that loses information without approval.

### Rationale

Format negotiation is not authority to discard information.

### Source

- REM-09-274
- `design-notes/09-schema-and-interoperability-model.md`, Section 74

### Related Invariants

- CI-06
- CI-10

---

## REL-SCH-202

### Title

New Record Write-Format Selection

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

An Application creating a new Record **SHOULD** choose a Schema supported by the Repository, the Application, expected interoperating clients and the user's selected compatibility preference.

### Rationale

All four inputs balance Repository capability, current Application support, ecosystem compatibility and user preference.

### Source

- REM-09-275
- `design-notes/09-schema-and-interoperability-model.md`, Section 75

### Related Invariants

- CI-04
- CI-06
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-09-266` and `REM-09-268`: social and professional Profile contents remain examples.
- `REM-09-269`: Profile compatibility benefits remain explanatory rationale.
- `REM-09-273`: post-version negotiation remains illustrative.
- `REM-09-276`: latest-Schema selection remains non-normative guidance.

No Profile vocabulary, Schema bundle, negotiation algorithm or universal latest-version preference is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-260–276` appears in a Source field. All five examples, rationale or guidance entries remain explicitly non-normative. All three translation representation forms, five compliance disclosures and four write-format inputs remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-09-260–276`.
- Numbering: `REL-SCH-191–202`, continuous after `REL-SCH-190`.
- Temporary projections remain display-only and outside the Repository.
- Cached derived Records retain provenance.
- Canonical conversion requires Controller acceptance.
- Only canonical conversion enters canonical history.
- Profile claims retain all five disclosure categories.
- Plain-text import does not establish full compatibility.
- Lossy negotiated downgrade requires approval.
- Write-format selection retains all four support and preference inputs.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 15 preserves canonical-state authority and meaningful compatibility claims without standardising one Profile bundle, negotiation algorithm or latest-version rule.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 16 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 16 — Safe Fallback, Open-With Discovery, Encryption, Blobs and Executable Records

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part governs safe handling of unsupported Records, prevents Application-support and encryption lock-in, preserves specialised Blobs and establishes security boundaries for executable Records.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-09-277–293`. Section 81 and later permission-Schema requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-203

### Title

Safe Unsupported Record Read Fallback

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

An Application that cannot understand a Record fully **MAY** provide a safe read fallback.

### Rationale

A safe fallback gives users intelligible handling without pretending full semantic support.

### Source

- REM-09-277
- `design-notes/09-schema-and-interoperability-model.md`, Section 76

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-204

### Title

Safe Fallback Metadata

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

A safe read fallback **MAY** show the Schema name, Schema Publisher, creation time, safe metadata and an option to open a supporting Application.

### Rationale

The permitted metadata supports identification and safe handoff to a capable Application.

### Source

- REM-09-279
- `design-notes/09-schema-and-interoperability-model.md`, Section 76

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-205

### Title

Corrupted or Misleading Fallback Prohibition

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A read fallback **MUST NOT** display corrupted or misleading content.

### Rationale

Fallback mode cannot justify false or corrupted presentation.

### Source

- REM-09-280
- `design-notes/09-schema-and-interoperability-model.md`, Section 76

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-206

### Title

Open-With Application Discovery

**Level:** Provider

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** help a user discover Applications that support a Schema.

### Rationale

Discovery may improve usability without making the Provider or Publisher an exclusive gatekeeper.

### Source

- REM-09-281
- `design-notes/09-schema-and-interoperability-model.md`, Section 77

### Related Invariants

- CI-04
- CI-11

---

## REL-SCH-207

### Title

Optional Application-Support Directory

**Level:** Provider

**Normative Keyword:** **MAY**

### Statement

An Application-support directory **MAY** be omitted.

### Rationale

The directory remains optional infrastructure.

### Source

- REM-09-283
- `design-notes/09-schema-and-interoperability-model.md`, Section 77

### Related Invariants

- CI-11

---

## REL-SCH-208

### Title

Schema Publisher Application Exclusivity Prohibition

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Publisher **MUST NOT** have exclusive control over which Applications may support the Schema format.

### Rationale

Open implementation requires independent Applications to support a format without Publisher permission.

### Source

- REM-09-284
- `design-notes/09-schema-and-interoperability-model.md`, Section 77

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-209

### Title

Client-Lock-In Encryption Prohibition

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** deliberately encrypt ordinary user Records solely to prevent other compatible clients from reading them.

### Rationale

The sole-purpose qualification targets deliberate format lock-in rather than legitimate confidentiality.

### Source

- REM-09-285
- `design-notes/09-schema-and-interoperability-model.md`, Section 78

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-210

### Title

Qualified Record Encryption

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Encryption **MAY** be used where required for privacy, user security, protected intellectual property or legal restrictions.

### Rationale

The four purposes preserve legitimate privacy, security, intellectual-property and legal uses.

### Source

- REM-09-286
- `design-notes/09-schema-and-interoperability-model.md`, Section 78

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-211

### Title

Portable Application-Specific Decryption or Transfer

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Where Application-specific encryption is used, the user **MUST** retain a portable way to decrypt or transfer the Record.

### Rationale

Application-specific encryption cannot remove the user's ability to move or recover data.

### Source

- REM-09-287
- `design-notes/09-schema-and-interoperability-model.md`, Section 78

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-212

### Title

Specialised Binary Schema Reference

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** reference specialised binary formats.

### Rationale

Specialised content remains possible without universal native support.

### Source

- REM-09-288
- `design-notes/09-schema-and-interoperability-model.md`, Section 79

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-213

### Title

Binary Format Documentation Disclosure

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Schema documentation **SHOULD** disclose the file format, version, media type, whether the format is documented, required software, conversion options and licensing restrictions.

### Rationale

All seven disclosures expose interoperability, software and licensing dependencies.

### Source

- REM-09-289
- `design-notes/09-schema-and-interoperability-model.md`, Section 79

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-214

### Title

Unsupported Blob Preservation

**Level:** Provider

**Normative Keyword:** **MUST**

### Statement

Providers **MUST** preserve a referenced Blob even when they cannot open it.

### Rationale

Interpretation failure does not permit data loss.

### Source

- REM-09-290
- `design-notes/09-schema-and-interoperability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-09

---

## REL-SCH-215

### Title

Executable Schema Heightened Safeguards

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

Schemas containing executable code or automation **MUST** receive heightened safeguards.

### Rationale

Executable content can exercise authority or create side effects and therefore requires stronger controls.

### Source

- REM-09-291
- `design-notes/09-schema-and-interoperability-model.md`, Section 80

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-216

### Title

Executable Schema Security Declarations

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

A Schema containing executable code or automation **SHOULD** declare the execution environment, permissions, network access, filesystem access, side effects, signature requirements and sandbox expectations.

### Rationale

The seven declarations expose the execution and containment model.

### Source

- REM-09-292
- `design-notes/09-schema-and-interoperability-model.md`, Section 80

### Related Invariants

- CI-06
- CI-08

---

## REL-SCH-217

### Title

Schema Validity Execution Boundary

**Level:** Provider

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** execute an unknown Record merely because it is Schema-valid.

### Rationale

Structural validity alone never grants execution authority or establishes safety.

### Source

- REM-09-293
- `design-notes/09-schema-and-interoperability-model.md`, Section 80

### Related Invariants

- CI-06
- CI-10

---

# 4. Non-Normative Material Accounting

- `REM-09-278`: fallback wording remains illustrative.
- `REM-09-282`: Application-directory listings remain illustrative.

No fallback text, directory interface, encryption method, binary format or executable environment is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-277–293` appears in a Source field. The two examples remain explicitly non-normative. All five fallback metadata items, seven binary-format disclosures and seven executable-Schema declarations remain present.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-09-277–293`.
- Numbering: `REL-SCH-203–217`, continuous after `REL-SCH-202`.
- Safe fallback remains optional but cannot show corrupted or misleading content.
- Application-support directories remain optional.
- Publishers cannot control supporting Applications exclusively.
- Encryption preserves the “solely” and “where required” qualifications.
- Users retain portable decryption or transfer.
- Unsupported Blobs remain preserved.
- Executable Schemas receive heightened safeguards and all seven declarations.
- Schema validity alone cannot authorise execution.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 16 protects open client support and preservation while separating legitimate encryption and Schema validity from lock-in and executable authority.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 17 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 17 — Permission Scope, Visibility, Rights, Provenance and Creation Methods

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part scopes Permission Grants to Schemas or collections, separates visibility from usage rights, defines provenance modes and preserves evidence boundaries for creation-method declarations.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-09-294–308`. Section 86 and later localisation requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-218

### Title

Schema- or Collection-Scoped Permission Grants

**Level:** Permissions

**Normative Keyword:** **SHOULD**

### Statement

Permission Grants **SHOULD** reference Schemas or collections.

### Rationale

Schema or collection references make delegated access boundaries explicit.

### Source

- REM-09-294
- `design-notes/09-schema-and-interoperability-model.md`, Section 81

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-219

### Title

Unrelated Schema Permission Isolation

**Level:** Permissions

**Normative Keyword:** **MUST NOT**

### Statement

Permission to access one Schema **MUST NOT** automatically grant access to unrelated Schemas in the same Repository.

### Rationale

Authority for one format cannot silently expand to unrelated data.

### Source

- REM-09-296
- `design-notes/09-schema-and-interoperability-model.md`, Section 81

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-220

### Title

Schema Visibility Classifications

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Relay Schemas **MAY** define allowed visibility classifications.

### Rationale

Schemas may constrain which visibility states are semantically valid.

### Source

- REM-09-297
- `design-notes/09-schema-and-interoperability-model.md`, Section 82

### Related Invariants

- CI-06
- AI-07

---

## REL-SCH-221

### Title

Forbidden Visibility State Rejection

**Level:** Repository

**Normative Keyword:** **MUST**

### Statement

The Repository **MUST** reject a visibility state forbidden by the Schema.

### Rationale

Repository enforcement prevents clients from committing a forbidden visibility state.

### Source

- REM-09-299
- `design-notes/09-schema-and-interoperability-model.md`, Section 82

### Related Invariants

- CI-06
- CI-07
- AI-07

---

## REL-SCH-222

### Title

Structured Usage-Rights Fields

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** support structured usage-rights fields.

### Rationale

Structured rights can travel with Records without being conflated with visibility.

### Source

- REM-09-300
- `design-notes/09-schema-and-interoperability-model.md`, Section 83

### Related Invariants

- CI-11
- AI-07

---

## REL-SCH-223

### Title

Usage-Rights Schema Semantics

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Schema supporting usage rights **SHOULD** define the allowed rights vocabulary, inheritance rules, whether rights apply to Blobs, whether rights may be changed and how external licences are referenced.

### Rationale

All five properties make the rights model, Blob scope, mutability and external references interpretable.

### Source

- REM-09-301
- `design-notes/09-schema-and-interoperability-model.md`, Section 83

### Related Invariants

- CI-11
- AI-07

---

## REL-SCH-224

### Title

Visibility and Usage-Rights Separation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Visibility and usage rights **MUST** be treated as separate concepts.

### Rationale

Being visible does not itself grant usage rights, and rights do not determine visibility.

### Source

- REM-09-302
- `design-notes/09-schema-and-interoperability-model.md`, Section 83

### Related Invariants

- CI-11
- AI-07

---

## REL-SCH-225

### Title

Schema Provenance Declaration Modes

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay Schemas **SHOULD** indicate whether provenance is optional, required, issuer-signed, Application-attested or user-declared.

### Rationale

The five modes distinguish provenance requirement, source and attestation form.

### Source

- REM-09-303
- `design-notes/09-schema-and-interoperability-model.md`, Section 84

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-226

### Title

Stronger Provenance for High-Trust Assertions

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

High-trust assertions **MAY** require stronger provenance than ordinary posts.

### Rationale

Higher-consequence claims may demand stronger origin evidence.

### Source

- REM-09-304
- `design-notes/09-schema-and-interoperability-model.md`, Section 84

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-227

### Title

Creation-Method Declarations

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Relay Schemas **MAY** support creation-method declarations.

### Rationale

Schemas may carry declared creation methods without making the vocabulary universal.

### Source

- REM-09-305
- `design-notes/09-schema-and-interoperability-model.md`, Section 85

### Related Invariants

- CI-10

---

## REL-SCH-228

### Title

Creation-Method Declaration Metadata

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Schema supporting creation-method declarations **SHOULD** identify who made the declaration, whether evidence is included, whether the field is self-declared and whether tools are listed.

### Rationale

All four metadata properties expose source, evidence, self-declaration and tools.

### Source

- REM-09-307
- `design-notes/09-schema-and-interoperability-model.md`, Section 85

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-229

### Title

Sole Content-Analysis Authorship Inference Avoidance

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** infer authorship mode solely from content analysis.

### Rationale

The “solely” qualification prevents speculative content classification from becoming the only basis for an authorship claim.

### Source

- REM-09-308
- `design-notes/09-schema-and-interoperability-model.md`, Section 85

### Related Invariants

- CI-10
- AI-07

---

# 4. Non-Normative Material Accounting

- `REM-09-295`: permission strings remain examples.
- `REM-09-298`: visibility policies remain examples.
- `REM-09-306`: creation-method values remain examples.

No permission syntax, visibility vocabulary, rights vocabulary, provenance vocabulary or creation-method vocabulary is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-294–308` appears in a Source field. The three vocabulary examples remain explicitly non-normative. All five rights semantics, five provenance modes and four creation-declaration properties remain present.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-09-294–308`.
- Numbering: `REL-SCH-218–229`, continuous after `REL-SCH-217`.
- Permission scope does not expand implicitly across unrelated Schemas.
- Repository visibility enforcement remains mandatory.
- All five usage-rights semantics remain explicit.
- Visibility and usage rights remain separate.
- All five provenance modes remain explicit.
- Creation-method support remains optional and retains all four metadata properties.
- Authorship mode is not inferred solely from content analysis.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 17 protects purpose-limited access and evidence integrity without standardising one rights, provenance or creation-method vocabulary.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 18 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 18 — Localisation, Accessibility, Deletion, History and Record Transfer

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part makes language and accessibility portable, requires explicit deletion and historical-version semantics, and preserves provenance and authority across any permitted Record transfer.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 86–90 and `REM-09-309–322`. Section 91 and later Schema-test requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-230

### Title

Schema Localisation Support

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay Schemas **SHOULD** support localisation through language tags, translated fields, directionality, locale-sensitive formatting and alternative text.

### Rationale

The five capabilities allow meaning and presentation to travel across languages, locales and reading directions.

### Source

- REM-09-309
- `design-notes/09-schema-and-interoperability-model.md`, Section 86

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-231

### Title

English and Left-to-Right Assumption Prohibition

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** assume that all content is English or left-to-right.

### Rationale

Application assumptions cannot exclude multilingual or right-to-left content.

### Source

- REM-09-310
- `design-notes/09-schema-and-interoperability-model.md`, Section 86

### Related Invariants

- CI-04
- CI-11

---

## REL-SCH-232

### Title

Media Accessibility Metadata

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Schemas involving visual or audio media **SHOULD** support accessibility metadata where appropriate.

### Rationale

The “where appropriate” qualification preserves relevance to the media form.

### Source

- REM-09-311
- `design-notes/09-schema-and-interoperability-model.md`, Section 87

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-233

### Title

Portable Accessibility Fields

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Accessibility fields **SHOULD** remain portable rather than trapped inside one Application.

### Rationale

Accessibility information must remain available when Applications are replaced.

### Source

- REM-09-313
- `design-notes/09-schema-and-interoperability-model.md`, Section 87

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-234

### Title

Schema Deletion Semantics

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay Schemas **SHOULD** define whether deletion is allowed, whether tombstones are required, whether restoration is allowed, whether Records must instead be revoked and the minimum retained metadata.

### Rationale

All five properties distinguish deletion, revocation, restoration, tombstones and retained evidence.

### Source

- REM-09-314
- `design-notes/09-schema-and-interoperability-model.md`, Section 88

### Related Invariants

- CI-10

---

## REL-SCH-235

### Title

Historical Record Version Treatment

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay Schemas **SHOULD** define whether prior Record versions are fully retained, hash-retained, non-retrievable, privacy-sensitive or externally archived.

### Rationale

All five treatments make historical availability and privacy behaviour explicit.

### Source

- REM-09-317
- `design-notes/09-schema-and-interoperability-model.md`, Section 89

### Related Invariants

- CI-10

---

## REL-SCH-236

### Title

Repository Retention Policy Applicability

**Level:** Repository

**Normative Keyword:** **MUST**

### Statement

The Repository's broader retention policy **MUST** continue to apply to historical Record versions.

### Rationale

Schema lifecycle declarations do not override Repository retention obligations.

### Source

- REM-09-318
- `design-notes/09-schema-and-interoperability-model.md`, Section 89

### Related Invariants

- CI-10
- CI-11

---

## REL-SCH-237

### Title

Controlling Repository Transfer Declaration

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Relay Schema **SHOULD** declare whether a Record may change its controlling Repository.

### Rationale

Transferability is a Schema semantic and must be declared.

### Source

- REM-09-319
- `design-notes/09-schema-and-interoperability-model.md`, Section 90

### Related Invariants

- CI-03
- CI-10

---

## REL-SCH-238

### Title

Record Transfer Provenance and Authority History

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Where Record transfer is permitted, the protocol **MUST** preserve provenance and authority history.

### Rationale

A change of controlling Repository cannot erase derivation or prior authority.

### Source

- REM-09-321
- `design-notes/09-schema-and-interoperability-model.md`, Section 90

### Related Invariants

- CI-02
- CI-10

---

## REL-SCH-239

### Title

v0.1 General Record Transfer Deferral

**Level:** Provisional

**Normative Keyword:** **MAY**

### Statement

Relay v0.1 **MAY** defer general Record transfer.

### Rationale

The explicit v0.1 permission preserves the source's scope deferral.

### Source

- REM-09-322
- `design-notes/09-schema-and-interoperability-model.md`, Section 90

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-09-312`: accessibility fields remain examples.
- `REM-09-315`: credential revocation remains a lifecycle example.
- `REM-09-316`: post deletion and restoration remain a lifecycle example.
- `REM-09-320`: Record-transfer cases remain examples.

No accessibility vocabulary, deletion policy, historical-retention policy or transfer-class vocabulary is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-309–322` appears in a Source field. The four examples remain explicitly non-normative and individually traceable. All five localisation, deletion and history properties remain present with their source qualifications.

---

# 6. Editorial QA

- Coverage: Sections 86–90; `REM-09-309–322`.
- Numbering: `REL-SCH-230–239`, continuous after `REL-SCH-229`.
- All five localisation capabilities remain explicit.
- English and left-to-right assumptions remain prohibited.
- Accessibility retains the “where appropriate” qualification and remains portable.
- All five deletion and five historical-version properties remain explicit.
- Repository retention policy remains applicable.
- Transfer retains the “where permitted” qualification and preserves provenance and authority history.
- General Record transfer remains a permitted v0.1 deferral.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 18 preserves inclusive and historical meaning without silently resolving one accessibility vocabulary, deletion policy or general Record-transfer mechanism.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 19 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 19 — Test Suites, Fixtures, Round Trips and Interoperability Failures

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Schema-test and fixture coverage, makes preservation observable through complete round trips and identifies concrete interoperability failures.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-09-323–332`. Section 96 and later Schema-conflict requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-240

### Title

Schema Publisher Test Suite Coverage

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Schema Publisher **SHOULD** provide valid examples, invalid examples, boundary cases, upgrade cases, unknown-field cases, security-sensitive cases and reference cases.

### Rationale

All seven categories exercise ordinary, invalid, boundary, evolution, unknown-data and security behaviour.

### Source

- REM-09-323
- `design-notes/09-schema-and-interoperability-model.md`, Section 91

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-241

### Title

Core Schema Conformance Fixtures

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** publish standard conformance fixtures for core Schemas.

### Rationale

Standard fixtures can make core behaviour comparable without mandating one encoding.

### Source

- REM-09-325
- `design-notes/09-schema-and-interoperability-model.md`, Section 92

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-242

### Title

Compliant Fixture Handling

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A compliant implementation **SHOULD** be able to validate valid fixtures, reject invalid fixtures, preserve unknown extensions, round-trip Records without changing meaning and migrate supported Schema versions correctly.

### Rationale

The five capabilities test validation, rejection, preservation, round-trip meaning and migration.

### Source

- REM-09-326
- `design-notes/09-schema-and-interoperability-model.md`, Section 92

### Related Invariants

- CI-08
- CI-09
- CI-12

---

## REL-SCH-243

### Title

Record Round-Trip Preservation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Relay Record **SHOULD** survive export from one Provider, import by another Provider, reading and preservation by an Application, subsequent export and comparison with the original logical Record without loss.

### Rationale

The complete five-step path tests Provider and Application replaceability in practice.

### Source

- REM-09-327
- `design-notes/09-schema-and-interoperability-model.md`, Section 93

### Related Invariants

- CI-03
- CI-04
- CI-09

---

## REL-SCH-244

### Title

Normal Round-Trip Serialisation Differences

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Normal serialisation differences **MAY** occur during a Record round trip.

### Rationale

Byte-level or formatting differences are acceptable where logical meaning remains intact.

### Source

- REM-09-328
- `design-notes/09-schema-and-interoperability-model.md`, Section 93

### Related Invariants

- CI-10

---

## REL-SCH-245

### Title

Round-Trip Semantic and Identity Integrity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Record's meaning, identifiers, content and unknown extensions **MUST** remain intact across a round trip.

### Rationale

The four mandatory properties define the non-loss boundary.

### Source

- REM-09-329
- `design-notes/09-schema-and-interoperability-model.md`, Section 93

### Related Invariants

- CI-05
- CI-09
- CI-10

---

## REL-SCH-246

### Title

Round-Trip Preservation Test Controls

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A round-trip preservation test **SHOULD** verify the same Record URI, Schema Identifier, supported field values, unknown extensions, Blob references, visibility, provenance and content hash where canonical encoding is unchanged.

### Rationale

All eight controls test identity, data, references, policy, provenance and qualified hash continuity.

### Source

- REM-09-330
- `design-notes/09-schema-and-interoperability-model.md`, Section 94

### Related Invariants

- CI-05
- CI-08
- CI-09
- CI-10

---

## REL-SCH-247

### Title

Interoperability Failure Conditions

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A system **MUST** be treated as having an interoperability failure when it discards unknown fields, converts Records without disclosure, changes meaning, strips provenance, changes Record URIs, exposes private fields, rewrites unsupported Records or treats an Application-specific format as Provider-owned.

### Rationale

The eight behaviours identify loss, silent reinterpretation, privacy breach, identifier instability and ownership capture.

### Source

- REM-09-331
- `design-notes/09-schema-and-interoperability-model.md`, Section 95

### Related Invariants

- CI-04
- CI-05
- CI-09
- CI-10

---

## REL-SCH-248

### Title

Interoperability Failure Detectability

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Interoperability failures **SHOULD** be detectable through export comparison and verification.

### Rationale

Observable comparison and verification make interoperability claims testable.

### Source

- REM-09-332
- `design-notes/09-schema-and-interoperability-model.md`, Section 95

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-09-324` remains non-normative rationale about implementation consistency. No fixture encoding, canonical serialisation or comparison algorithm is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-323–332` appears in a Source field. The rationale entry remains non-normative. All seven test categories, five fixture capabilities, eight round-trip controls and eight failure conditions remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-09-323–332`.
- Numbering: `REL-SCH-240–248`, continuous after `REL-SCH-239`.
- Normal serialisation differences do not weaken semantic preservation.
- Meaning, identifiers, content and unknown extensions remain intact.
- Content-hash comparison retains the canonical-encoding qualification.
- Provider ownership claims over Application formats remain interoperability failures.
- Export comparison and verification remain the detection recommendation.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 19 turns preservation and interoperability into observable behaviour without selecting a fixture encoding or byte-level canonicalisation rule.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 20 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 20 — Schema Conflict, Aliases, Forks, Core Amendment and Required Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines conflict-safe Schema interpretation, alias and fork boundaries, core-amendment discipline and the complete required Relay v0.1 Schema-operation surface.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 96–100 and `REM-09-333–368`. Section 101 and later Schema invariants are deferred.

---

# 3. Requirements

---

## REL-SCH-249

### Title

Similar Schema Names

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Two Schemas **MAY** use similar names while having different meanings.

### Rationale

Names do not establish shared semantics.

### Source

- REM-09-333
- `design-notes/09-schema-and-interoperability-model.md`, Section 96

### Related Invariants

- CI-10

---

## REL-SCH-250

### Title

No Equivalence from Final Name Component

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** assume Schema semantic equivalence from the final Schema-name component alone.

### Rationale

Namespace and definition, not a trailing label, determine meaning.

### Source

- REM-09-335
- `design-notes/09-schema-and-interoperability-model.md`, Section 96

### Related Invariants

- CI-10

---

## REL-SCH-251

### Title

Full Identifier and Semantic Definition

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** use full Schema Identifiers and semantic definitions when determining Schema meaning.

### Rationale

Complete identity and semantics prevent name-collision reinterpretation.

### Source

- REM-09-336
- `design-notes/09-schema-and-interoperability-model.md`, Section 96

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-252

### Title

Registry Alias Declaration

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema Registry **MAY** declare that two Schema Identifiers are related.

### Rationale

A registry can expose a relationship without collapsing distinct identities.

### Source

- REM-09-337
- `design-notes/09-schema-and-interoperability-model.md`, Section 97

### Related Invariants

- CI-10

---

## REL-SCH-253

### Title

Alias Conversion Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Schema alias **MUST NOT** be treated as automatically guaranteeing lossless conversion.

### Rationale

Related Schemas may remain semantically or structurally non-equivalent.

### Source

- REM-09-339
- `design-notes/09-schema-and-interoperability-model.md`, Section 97

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-254

### Title

Schema Fork Conditions

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema **MAY** be forked when the original Schema Publisher disappears, governance disagrees, a community needs different behaviour or licensing prevents continued development.

### Rationale

Forking preserves evolution when the original line cannot serve the community.

### Source

- REM-09-340
- `design-notes/09-schema-and-interoperability-model.md`, Section 98

### Related Invariants

- CI-04
- CI-10

---

## REL-SCH-255

### Title

Fork Identity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Schema fork **MUST** use a new Schema Namespace or Schema Identifier.

### Rationale

A fork must not silently appropriate the original identity.

### Source

- REM-09-341
- `design-notes/09-schema-and-interoperability-model.md`, Section 98

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-256

### Title

Fork Derivation Declaration

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema fork **MAY** declare derivation from the original Schema.

### Rationale

Explicit derivation can preserve lineage without claiming identity.

### Source

- REM-09-342
- `design-notes/09-schema-and-interoperability-model.md`, Section 98

### Related Invariants

- CI-10

---

## REL-SCH-257

### Title

Existing Record Identity after Fork

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Existing Records **MUST** remain associated with the original Schema Identifier after a Schema fork.

### Rationale

Forking must not rewrite historical Record meaning or identity.

### Source

- REM-09-343
- `design-notes/09-schema-and-interoperability-model.md`, Section 98

### Related Invariants

- CI-05
- CI-09

---

## REL-SCH-258

### Title

Core Schema Amendment Restraint

**Level:** Governance

**Normative Keyword:** **SHOULD NOT**

### Statement

A core Relay Schema **SHOULD NOT** be amended casually.

### Rationale

Core stability protects broad interoperability.

### Source

- REM-09-344
- `design-notes/09-schema-and-interoperability-model.md`, Section 99

### Related Invariants

- CI-10

---

## REL-SCH-259

### Title

Core Schema Change Considerations

**Level:** Governance

**Normative Keyword:** **SHOULD**

### Statement

A core Schema change proposal **SHOULD** consider interoperability impact, security, privacy, migration, existing implementations, backward compatibility and governance legitimacy.

### Rationale

All seven considerations expose ecosystem and user consequences before amendment.

### Source

- REM-09-345
- `design-notes/09-schema-and-interoperability-model.md`, Section 99

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-SCH-260

### Title

Core Stability Priority

**Level:** Governance

**Normative Keyword:** **SHOULD**

### Statement

Core Schema governance **SHOULD** prioritise stability over rapid feature expansion.

### Rationale

A small stable core is more portable than a rapidly changing one.

### Source

- REM-09-346
- `design-notes/09-schema-and-interoperability-model.md`, Section 99

### Related Invariants

- CI-10

---

## REL-SCH-261

### Title

Resolve Schema Identifier

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to resolving a Schema Identifier.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-347
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-262

### Title

Retrieve Schema Definition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to retrieving a Schema definition.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-348
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-263

### Title

Verify Schema Integrity

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to verifying Schema integrity.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-349
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-264

### Title

Verify Schema Publisher

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to verifying a Schema Publisher.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-350
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-265

### Title

Validate Record Structure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to validating Record structure.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-351
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-266

### Title

Validate Schema Constraints

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to validating Schema constraints.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-352
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-267

### Title

Preserve Unknown Schema

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to preserving an unknown Schema.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-353
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-268

### Title

Preserve Unknown Extensions

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to preserving unknown extensions.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-354
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-269

### Title

List Supported Schemas

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to listing supported Schemas.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-355
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-270

### Title

Declare Support Level

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to declaring a support level.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-356
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-271

### Title

Publish Application Schema

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing an Application Schema.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-357
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-272

### Title

Publish Schema Revision

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing a Schema revision.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-358
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-273

### Title

Publish Major Schema Version

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing a major Schema version.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-359
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-274

### Title

Mark Schema Deprecated

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to marking a Schema deprecated.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-360
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-275

### Title

Read Compatibility Declaration

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to reading a compatibility declaration.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-361
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-276

### Title

Translate through Explicit Profile

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to translating a Record through an explicit Translation Profile.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-362
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-277

### Title

Record Translation Provenance

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to recording translation provenance.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-363
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-278

### Title

Export Schema References

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to exporting Schema references.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-364
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-279

### Title

Import Schema References

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to importing Schema references.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-365
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-280

### Title

Detect Conflicting Definitions

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to detecting conflicting Schema definitions.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-366
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-281

### Title

Run Conformance Fixtures

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to running Schema conformance fixtures.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-367
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-282

### Title

First-Reference Shared Registry Limitation

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

A shared automated Schema Registry **MAY** be limited in the first reference implementation.

### Rationale

Registry automation can be staged without weakening the mandatory operation surface.

### Source

- REM-09-368
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-04
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-09-334` remains a non-normative similar-final-name example. `REM-09-338` remains a non-normative list of possible alias relationships. Neither list defines semantic equivalence, a closed alias vocabulary or lossless conversion.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-333–368` appears in a Source field. The two examples remain non-normative. All four fork conditions, seven core-amendment considerations and twenty-one required operations remain explicit and individually traceable.

---

# 6. Editorial QA

- Coverage: Sections 96–100; `REM-09-333–368`.
- Numbering: `REL-SCH-249–282`, continuous after `REL-SCH-248`.
- Similar names and aliases do not establish semantic equivalence or lossless conversion.
- Forks receive new identity while existing Records retain the original Schema Identifier.
- Core-amendment strength and all seven considerations are preserved.
- All twenty-one required v0.1 operations retain **MUST** strength.
- The first-reference Registry limitation does not weaken operation coverage.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 20 preserves distinct Schema identity and complete v0.1 operation coverage without selecting alias syntax, fork procedure, governance process, registry architecture or endpoint design.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 21 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 21 — Schema Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part carries all fifteen Schema invariants into independently traceable catalogue requirements.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Section 101 and `REM-09-369–383`. Section 102 and later compliance and design material are deferred.

---

# 3. Requirements

---

## REL-SCH-283

### Title

Schema Meaning and Record Ownership

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

A Relay Schema **MUST** define structure and meaning and **MUST NOT** be treated as owning Records created using it.

### Rationale

Schema definition is separate from ownership of user Records.

### Source

- REM-09-369
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 1

### Related Invariants

- CI-04
- CI-10

---

## REL-SCH-284

### Title

Published Schema Non-Rewrite Invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A published Schema version **MUST NOT** undergo silent rewriting.

### Rationale

Stable published meaning is required for verification and historical interpretation.

### Source

- REM-09-370
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 2

### Related Invariants

- CI-05
- CI-08

---

## REL-SCH-285

### Title

Historical Record Validity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Historical Records **MUST** remain valid against the Schema definition active when they were accepted.

### Rationale

Later Schema evolution cannot retroactively invalidate accepted history.

### Source

- REM-09-371
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 3

### Related Invariants

- CI-05
- CI-09

---

## REL-SCH-286

### Title

Unknown Valid Schema Preservation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** preserve unknown but structurally valid Schemas.

### Rationale

Provider comprehension is not a precondition for portability.

### Source

- REM-09-372
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 4

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-287

### Title

Ununderstood Record Non-Rewrite Invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** rewrite Records it does not understand.

### Rationale

Unsupported data must remain intact for compatible Applications.

### Source

- REM-09-373
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 5

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-288

### Title

Core-Field Extension Protection

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Extensions **MUST NOT** redefine protocol-level core fields.

### Rationale

Extensions cannot change protocol semantics through local redefinition.

### Source

- REM-09-374
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 6

### Related Invariants

- CI-10

---

## REL-SCH-289

### Title

Major Semantic-Change Versioning

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A major semantic change **MUST** require a new major Schema version.

### Rationale

Major meaning changes require distinct version identity.

### Source

- REM-09-375
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 7

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-290

### Title

Deprecation Preservation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Schema deprecation **MUST NOT** invalidate or delete existing Records.

### Rationale

Deprecation guides new use without erasing history.

### Source

- REM-09-376
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 8

### Related Invariants

- CI-05
- CI-09

---

## REL-SCH-291

### Title

Publisher-Disappearance Portability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Schema Publisher disappearance **MUST NOT** make Records non-portable.

### Rationale

Record portability cannot depend on continuing Publisher operation.

### Source

- REM-09-377
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 9

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-292

### Title

Translation Provenance and Loss Disclosure

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Schema translation **MUST** preserve provenance and disclose information loss.

### Rationale

Interpretation must remain attributable and loss must remain visible.

### Source

- REM-09-378
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 10

### Related Invariants

- CI-08
- CI-09

---

## REL-SCH-293

### Title

Registry Preference and Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Search rank or Schema Registry preference **MUST NOT** determine Schema authority.

### Rationale

Discovery ordering is not an authority mechanism.

### Source

- REM-09-379
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 11

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-294

### Title

No Silent Unsupported-Record Conversion

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Unsupported Records **MUST NOT** be converted silently.

### Rationale

Unsupported data cannot be reinterpreted without disclosure.

### Source

- REM-09-380
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 12

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-295

### Title

Schema Validity Safety-and-Truth Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Schema validity **MUST NOT** be treated as guaranteeing content safety or factual truth.

### Rationale

Structural validity does not establish trust, safety or truth.

### Source

- REM-09-381
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 13

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-296

### Title

Broad-Interoperability Core-Scope Invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Core Relay Schemas **MUST** remain limited to concepts necessary for broad interoperability.

### Rationale

A minimal core leaves room for open application-defined Schemas.

### Source

- REM-09-382
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 14

### Related Invariants

- CI-04
- CI-10

---

## REL-SCH-297

### Title

Namespace Non-Reassignment

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Namespace **MUST NOT** be silently reassigned to another Schema Publisher.

### Rationale

Silent reassignment would corrupt Publisher authority and Schema identity.

### Source

- REM-09-383
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 15

### Related Invariants

- CI-05
- CI-08

---

# 4. Consolidation and Traceability Record

Every identifier in `REM-09-369–383` appears exactly once in a Source field. All fifteen Section 101 invariants remain separate; the compound structure, meaning and ownership boundary in Invariant 1 remains intact.

---

# 5. Editorial QA

- Coverage: Section 101; `REM-09-369–383`.
- Numbering: `REL-SCH-283–297`, continuous after `REL-SCH-282`.
- All fifteen source invariants retain mandatory or prohibitive force.
- Invariant titles and statements remain uniquely auditable without weakening source-authored repetition.
- Historical validity, unknown-Schema preservation and unknown-Record non-rewrite remain distinct.
- Translation preserves provenance and discloses information loss.
- Schema validity remains separate from safety and factual truth.
- Core scope and namespace-authority boundaries remain explicit.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 21 preserves the constitutional boundary between Schema meaning, Record ownership, historical validity, portability, translation accountability and authority.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 22 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 22 — Compliance Scenario

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part converts the complete Schema and Interoperability compliance scenario into independently testable catalogue requirements.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Section 102 and `REM-09-384–401`. Section 103 and later design material are deferred.

---

# 3. Requirements

---

## REL-SCH-298

### Title

Basic Compliance Scenario

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A basic Schema and Interoperability implementation **SHOULD** pass the Section 102 compliance scenario.

### Rationale

The scenario tests the model across creation, replacement, migration, evolution and Publisher disappearance.

### Source

- REM-09-384
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-299

### Title

Core Record Creation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate an Application creating a Record using a core Relay Schema.

### Rationale

Core-Schema creation establishes the ordinary supported path.

### Source

- REM-09-386
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-300

### Title

Verified Core-Schema Validation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate a Provider validating a core Record against the verified Schema definition.

### Rationale

Validation must use verified Schema material.

### Source

- REM-09-387
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-301

### Title

External-Schema Record Creation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate an Application creating a Record using an external Application Schema.

### Rationale

Open namespaces must support application-defined formats.

### Source

- REM-09-388
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-302

### Title

Uninterpreted External Record Preservation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate a Provider preserving an external-Schema Record, its extensions and Blobs despite not fully understanding the format.

### Rationale

Comprehension and preservation remain separate.

### Source

- REM-09-389
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-303

### Title

Replacement Application Support Distinction

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate a replacement Application distinguishing a supported core Schema from an unsupported external Schema.

### Rationale

Replacement clients must report support accurately.

### Source

- REM-09-390
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-304

### Title

Safe Unsupported-Record Identification

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate an Application displaying a supported Record and safely identifying an unsupported Record.

### Rationale

Safe fallback avoids corrupted or misleading display.

### Source

- REM-09-391
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-305

### Title

Unsupported Record Non-Rewrite

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that a replacement Application does not delete or rewrite an unsupported Record.

### Rationale

Replacement must not destroy data it cannot interpret.

### Source

- REM-09-392
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-306

### Title

Provider-Migration Preservation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate Repository migration to a Provider that preserves all Schemas and associated Records.

### Rationale

Provider replacement tests complete Schema and Record portability.

### Source

- REM-09-393
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-307

### Title

Post-Migration Compatible Access

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that an external-Schema Record remains available to a compatible Application after Provider migration.

### Rationale

Migration cannot strand externally defined Records.

### Source

- REM-09-394
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-308

### Title

Prior Major-Version Validity

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that publishing a new major Schema version does not invalidate a Record using the prior major version.

### Rationale

Schema evolution must preserve historical validity.

### Source

- REM-09-395
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-309

### Title

Optional Migration Profile

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

In the compliance scenario, the Schema Publisher **MAY** provide a Migration Profile for the new Schema version.

### Rationale

Migration support is optional and does not invalidate the prior version.

### Source

- REM-09-396
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-310

### Title

Approved Deterministic Conversion

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate user approval of a deterministic Schema conversion.

### Rationale

User approval and determinism bound the lossless migration path.

### Source

- REM-09-397
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-311

### Title

Conversion Traceability

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate a conversion recording the source Schema, source Record URI, translator, migration time, resulting Schema and provenance.

### Rationale

All six fields make the conversion attributable and auditable.

### Source

- REM-09-398
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-312

### Title

Post-Publisher Schema Availability

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that a Schema definition remains available after Publisher disappearance through export, Registry mirrors or content-addressed copies.

### Rationale

Multiple availability paths prevent Publisher closure from orphaning Schema meaning.

### Source

- REM-09-399
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-313

### Title

Post-Publisher Record Preservation and Verification

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that a Record remains preservable and verifiable after its Schema Publisher disappears.

### Rationale

Record durability must not depend on a live Publisher.

### Source

- REM-09-400
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-SCH-314

### Title

Basic Interoperability Objective

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A basic implementation **SHOULD** complete the compliance scenario without data loss, silent reinterpretation or Application ownership of the format.

### Rationale

The three exclusions define successful portable interoperability.

### Source

- REM-09-401
- `design-notes/09-schema-and-interoperability-model.md`, Section 102

### Related Invariants

- CI-04
- CI-09
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-09-385` remains a non-normative test fixture. Applications A–C, Providers A–B and the example core and external Schema Identifiers illustrate roles and values only; they are not literal conformance identifiers.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-384–401` appears in a Source field. The named fixture remains non-normative. Core creation, external preservation, Application replacement, Provider migration, Schema update, lossless conversion and Publisher disappearance remain independently traceable.

---

# 6. Editorial QA

- Coverage: Section 102; `REM-09-384–401`.
- Numbering: `REL-SCH-298–314`, continuous after `REL-SCH-297`.
- Scenario behaviours retain **SHOULD** test strength; the Migration Profile retains **MAY**.
- All six conversion traceability fields remain explicit.
- Format support remains distinct from preservation.
- Prior-version validity and Publisher-independent preservation remain explicit.
- Success excludes data loss, silent reinterpretation and Application format ownership.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 22 defines observable replacement and evolution outcomes without standardising the fixture actors, example identifiers, Registry topology or content-addressing system.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

---

<!-- Part 23 -->

# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 23 — Open Questions, Provisional Decisions and Core Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part closes the Schema and Interoperability source by preserving unresolved questions and provisional assumptions without promoting them into settled catalogue requirements, and by carrying forward the normative core principle.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 103–105 and `REM-09-402–432`. The contextual handoff to the Event and Synchronisation Model is excluded.

---

# 3. Normative Requirement

---

## REL-SCH-315

### Title

Cooperation without Application Lock-In

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

Relay **MUST** standardise enough shared meaning for Applications to cooperate and **MUST NOT** allow a new Record type to trap the user inside the Application that invented it.

### Rationale

Shared meaning must enable cooperation without turning application-defined formats into Application ownership or user lock-in.

### Source

- REM-09-432
- `design-notes/09-schema-and-interoperability-model.md`, Section 105

### Related Invariants

- CI-04
- CI-09
- CI-10

---

# 4. Open Design Questions

The following entries remain unresolved and receive no ordinary `REL-SCH` identifier:

- `REM-09-402`: Schema language or profile.
- `REM-09-403`: canonical Schema storage and distribution.
- `REM-09-404`: Schema Namespace control verification.
- `REM-09-405`: governance of the `com.relay` Schema Namespace.
- `REM-09-406`: placement of unknown fields.
- `REM-09-407`: inheritance versus composition in v0.1.
- `REM-09-408`: portable rich-text representation.
- `REM-09-409`: Translation Profile publication and signing.
- `REM-09-410`: authority for Schema security advisories.
- `REM-09-411`: executable or automation Schemas in v0.1.
- `REM-09-412`: minimum first-reference Interoperability Profiles.
- `REM-09-413`: licensing for core Schemas and Registry metadata.

No outcome is selected by this catalogue.

---

# 5. Provisional v0.1 Decisions

The following Section 104 assumptions remain explicitly provisional and receive no ordinary `REL-SCH` identifier:

- `REM-09-414`: Schema-based, JSON-compatible Records.
- `REM-09-415`: globally unique namespaced Schema Identifiers.
- `REM-09-416`: explicit major Schema versions.
- `REM-09-417`: signed, integrity-addressed Schema definitions.
- `REM-09-418`: immutable published Schema revisions.
- `REM-09-419`: a small Relay core Schema Namespace.
- `REM-09-420`: open Application-defined Schema Namespaces.
- `REM-09-421`: strict core fields with namespaced extension containers.
- `REM-09-422`: deterministic protocol-level Schema validation.
- `REM-09-423`: preservation of unknown Schemas and extensions.
- `REM-09-424`: explicit Application and Provider support levels.
- `REM-09-425`: optional Schema translation with provenance.
- `REM-09-426`: no silent lossy conversion.
- `REM-09-427`: Schema deprecation without Record invalidation.
- `REM-09-428`: Registry mirrors and export-bundled Schema copies.
- `REM-09-429`: composition preferred over unrestricted inheritance.
- `REM-09-430`: no universal Application Schema-support requirement.
- `REM-09-431`: Interoperability Profiles for meaningful support groups.

These entries are recorded for traceability but are not promoted into settled normative requirements.

---

# 6. Consolidation and Traceability Record

All twelve open questions, all eighteen provisional decisions and the Section 105 core principle in `REM-09-402–432` are accounted for. Only the explicitly normative core principle receives an ordinary catalogue identifier.

---

# 7. Editorial QA

- Coverage: Sections 103–105; `REM-09-402–432`.
- Numbering: `REL-SCH-315`, continuous after `REL-SCH-314`.
- Twelve open questions remain unresolved.
- Eighteen v0.1 assumptions remain explicitly provisional.
- No Schema language, storage topology, namespace proof, governance body, rich-text format, licence or executable-Record policy is selected.
- The core principle retains both **MUST** cooperation and **MUST NOT** lock-in force.
- The Event and Synchronisation handoff introduces no Schema requirement.
- Traceability accounts for every REM entry without manufacturing normative force.

---

# Editorial Review Notes

Part 23 closes the catalogue source at `REM-09-432` while preserving the editorial distinction between settled requirements, unresolved questions and provisional assumptions.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.

