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
