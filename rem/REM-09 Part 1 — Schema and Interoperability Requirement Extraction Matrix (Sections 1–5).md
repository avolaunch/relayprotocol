# REM-09 Part 1 — Schema and Interoperability Requirement Extraction Matrix (Sections 1–5)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 1–5 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. Explanatory wording is added only to make each requirement independently readable, testable and traceable.

---

## Extraction scope

This part covers:

1. Definition
2. Purpose
3. Core components
4. Schema Identifier
5. Schema namespace

Requirement identifiers begin with `REM-09-001`.

---

## REM-09-001 — Relay Schema definition

**Source**  
Section 1 defines a Relay Schema as a versioned, machine-readable definition describing the structure, meaning and validation rules of a Relay Record.

**Requirement**  
A Relay Schema MUST be treated as a versioned, machine-readable definition that describes the structure, meaning and validation rules of a Relay Record.

**Classification**  
Core definition; Relay Schema; machine-readable semantics and validation.

---

## REM-09-002 — Application interoperability responsibilities

**Source**  
Section 1 states that the Schema and Interoperability Model determines how applications understand shared record types, create compatible records, preserve unsupported records, extend records, translate formats, evolve structures and avoid permanent format ownership.

**Requirement**  
The Schema and Interoperability Model MUST define how Applications:

1. understand shared Record types;
2. create compatible Records;
3. preserve Records they do not understand;
4. extend existing Records safely;
5. translate between formats;
6. evolve Record structures over time; and
7. avoid making one Application the permanent owner of a data format.

**Classification**  
Model scope; Application interoperability; portability and evolution.

---

## REM-09-003 — Schema representation definition

**Source**  
Section 1: “A schema defines how information is represented.”

**Requirement**  
A Relay Schema MUST define how information is represented.

**Classification**  
Schema semantics; representation; definition.

---

## REM-09-004 — Schema does not own Records

**Source**  
Section 1: “It does not own the records created using that representation.”

**Requirement**  
A Relay Schema MUST NOT be treated as owning the Relay Records created using its representation.

**Classification**  
Ownership boundary; Schema; Relay Record.

---

## REM-09-005 — Shared-understanding concepts are non-normative examples

**Source**  
Section 2 lists profiles, posts, articles, projects, relationships, credentials, permissions, media and moderation labels as common concepts needing predictable structures.

**Requirement**  
**Non-normative Examples:** shared schemas may describe profiles, posts, articles, projects, relationships, credentials, permissions, media or moderation labels.

**Classification**  
Non-normative; illustrative shared concepts; schema interoperability.

---

## REM-09-006 — No universal prior approval for future Record types

**Source**  
Section 2: “Relay must not require every future record type to be approved by one company or standards body.”

**Requirement**  
Relay MUST NOT require every future Relay Record type to be approved by one company or standards body.

**Classification**  
Ecosystem openness; Record type; central-approval prohibition.

---

## REM-09-007 — Developer-defined Record types

**Source**  
Section 2 states that developers must be able to introduce new record types without breaking portability or forcing every Provider to understand them immediately.

**Requirement**  
Developers MUST be able to introduce new Relay Record types without breaking portability or forcing every Provider to understand those types immediately.

**Classification**  
Extensibility; developer capability; Provider interpretation boundary.

---

## REM-09-008 — Applications understand supported formats

**Source**  
Section 2 states that Applications should be able to understand what they support.

**Requirement**  
Applications SHOULD be able to understand the Relay Record formats they support.

**Classification**  
Application interoperability; supported format; recommendation.

---

## REM-09-009 — Applications preserve unsupported formats

**Source**  
Section 2 states that Applications should be able to preserve what they do not understand.

**Requirement**  
Applications SHOULD be able to preserve Relay Records whose formats they do not understand.

**Classification**  
Opaque preservation; Application; recommendation.

---

## REM-09-010 — Ecosystem extension without Record ownership

**Source**  
Section 2 states that Applications should be able to extend the ecosystem without taking ownership of the user's Records.

**Requirement**  
Applications SHOULD be able to extend the Relay ecosystem without taking ownership of the user's Relay Records.

**Classification**  
Ecosystem extensibility; user Record ownership; Application boundary.

---

## REM-09-011 — Schema-model core components

**Source**  
Section 3 states that the Schema and Interoperability Model contains fourteen named components.

**Requirement**  
The Schema and Interoperability Model MUST contain:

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

**Classification**  
Model composition; required components; schema architecture.

---

## REM-09-012 — Stable globally unique Schema Identifier

**Source**  
Section 4: “Every Relay Schema must have a stable, globally unique identifier.”

**Requirement**  
Every Relay Schema MUST have a stable, globally unique Schema Identifier.

**Classification**  
Schema identity; global uniqueness; stability.

---

## REM-09-013 — Schema Identifier examples are non-normative

**Source**  
Section 4 provides `com.relay.post.v1` and other domain-like Schema Identifier examples.

**Requirement**  
**Non-normative Examples:** Schema Identifiers may use domain-like strings such as `com.relay.post.v1`, `com.example.music.track.v1` or `org.example.research.observation.v2`.

**Classification**  
Non-normative; illustrative identifier syntax; Schema Identifier.

---

## REM-09-014 — Schema Identifier information

**Source**  
Section 4 states that a Schema Identifier should identify the namespace, record concept and major schema version.

**Requirement**  
A Schema Identifier SHOULD identify the Schema Namespace, Relay Record concept and major schema version.

**Classification**  
Schema Identifier; information content; recommendation.

---

## REM-09-015 — Schema Identifier structure is non-normative

**Source**  
Section 4 gives `<namespace>.<record-type>.v<major-version>` as a possible structure and provides examples.

**Requirement**  
**Non-normative Design Option:** a Schema Identifier may combine a namespace, Record type and major version in a domain-like dotted structure.

**Classification**  
Non-normative; possible identifier structure; schema syntax.

---

## REM-09-016 — Exact Schema Identifier syntax remains provisional

**Source**  
Section 4: “The exact syntax remains provisional.”

**Requirement**  
**Provisional Design Boundary:** the exact Schema Identifier syntax remains unresolved.

**Classification**  
Provisional; Schema Identifier syntax; unresolved design.

**Notes**  
No dotted syntax, namespace encoding or version-marker format is selected by this extraction.

---

## REM-09-017 — Schema Namespace identifies defining authority

**Source**  
Section 5 defines the Schema Namespace as identifying the authority responsible for defining the schema.

**Requirement**  
A Schema Namespace MUST identify the authority responsible for defining the Relay Schema.

**Classification**  
Schema Namespace; defining authority; core definition.

---

## REM-09-018 — Schema Namespace examples are non-normative

**Source**  
Section 5 provides `com.relay`, `com.example`, `org.university` and `za.co.example` as examples.

**Requirement**  
**Non-normative Examples:** a Schema Namespace may use a domain-like form such as `com.relay`, `com.example`, `org.university` or `za.co.example`.

**Classification**  
Non-normative; illustrative namespace syntax; Schema Namespace.

---

## REM-09-019 — Namespace-to-publisher uniqueness

**Source**  
Section 5: “A namespace should be uniquely associated with a publisher.”

**Requirement**  
A Schema Namespace SHOULD be uniquely associated with one Schema Publisher.

**Classification**  
Namespace association; Schema Publisher; uniqueness recommendation.

---

## REM-09-020 — Namespace-control methods are non-normative options

**Source**  
Section 5 lists verified domain ownership, signed namespace registration, Relay Identity ownership and registry-issued allocation as possible namespace-control methods.

**Requirement**  
**Non-normative Design Options:** Schema Namespace control may be established through verified domain ownership, signed namespace registration, Relay Identity ownership or registry-issued allocation.

**Classification**  
Non-normative; namespace control; design options.

---

## REM-09-021 — Namespace defines Schema authorship

**Source**  
Section 5: “The namespace defines authorship of the schema definition.”

**Requirement**  
A Schema Namespace MUST define authorship of the associated Schema definition.

**Classification**  
Schema authorship; namespace semantics; authority.

---

## REM-09-022 — Namespace does not define Record ownership

**Source**  
Section 5: “It does not define ownership of records created using that schema.”

**Requirement**  
A Schema Namespace MUST NOT be treated as defining ownership of Relay Records created using the associated Schema.

**Classification**  
Ownership boundary; Schema Namespace; Relay Record.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 1–5; Section 6 and later namespace-ownership requirements are excluded.
- Concept lists, identifier strings, identifier structure and namespace-control methods remain non-normative examples or options.
- The exact Schema Identifier syntax remains explicitly provisional and unresolved.

## Numbering verification

- Current range: `REM-09-001` through `REM-09-022`.
- Twenty-two identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All fourteen core components remain represented.
- Schema representation, authorship and Record-ownership boundaries remain independently traceable.

## Normative-language verification

- Stable, globally unique Schema Identifiers retain mandatory strength.
- Universal approval remains prohibited and developer extensibility remains mandatory.
- Application understanding, opaque preservation and ecosystem extension retain recommendation strength.
- Namespace association and identifier information retain recommendation strength.

## Non-normative and provisional verification

- No literal Schema Identifier, namespace, namespace-control mechanism or identifier grammar is standardised.
- The exact Schema Identifier syntax remains provisional and unresolved.

## Editorial verification

- Schema authorship remains distinct from ownership of Records using the Schema.
- Applications may extend the ecosystem without becoming permanent format or Record owners.
- Providers are not required to understand new Record types immediately.
