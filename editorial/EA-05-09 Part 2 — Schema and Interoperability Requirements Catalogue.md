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
