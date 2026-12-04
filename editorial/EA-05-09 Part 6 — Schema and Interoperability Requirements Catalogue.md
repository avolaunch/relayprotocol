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
