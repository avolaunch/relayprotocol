# REM-09 Part 22 — Schema and Interoperability Requirement Extraction Matrix (Section 102)

## Document status

**Canonical editorial extraction**

This document extracts the compliance scenario from Section 102 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-363`.

---

## Extraction scope

This part covers the complete Section 102 compliance scenario: core and external Schema creation, Application replacement, Provider migration, Schema update, lossless migration and Schema Publisher disappearance.

Requirement identifiers continue at `REM-09-364`.

---

## REM-09-364 — Basic implementation passes compliance scenario

**Source**  
Section 102: “A basic Schema and Interoperability implementation should pass the following test.”

**Requirement**  
A basic Schema and Interoperability implementation SHOULD pass the Section 102 compliance scenario.

**Classification**  
Compliance scenario; basic implementation; recommendation.

---

## REM-09-365 — Scenario actors and identifiers are non-normative fixtures

**Source**  
Section 102 uses Applications A–C, Providers A–B and example core and external Schema Identifiers.

**Requirement**  
**Non-normative Test Fixture:** the named Applications, Providers and Schema Identifiers illustrate the compliance scenario and do not standardise literal actors or values.

**Classification**  
Non-normative; compliance fixture; illustrative values.

---

## REM-09-366 — Core Record creation

**Source**  
Section 102 states that Application A creates a Record using the core post Schema.

**Requirement**  
The compliance scenario SHOULD demonstrate an Application creating a Record using a core Relay Schema.

**Classification**  
Compliance scenario; core Record creation; Application.

---

## REM-09-367 — Verified core-Schema validation

**Source**  
Section 102 states that Provider A validates the core Record against the verified Schema definition.

**Requirement**  
The compliance scenario SHOULD demonstrate a Provider validating a core Record against the verified Schema definition.

**Classification**  
Compliance scenario; Provider validation; verified Schema.

---

## REM-09-368 — External-Schema Record creation

**Source**  
Section 102 states that Application B creates a Record using an external design Schema.

**Requirement**  
The compliance scenario SHOULD demonstrate an Application creating a Record using an external Application Schema.

**Classification**  
Compliance scenario; external Schema; Record creation.

---

## REM-09-369 — Preserve uninterpreted external Record

**Source**  
Section 102 states that Provider A does not fully understand the design format but preserves the Record, extensions and Blobs.

**Requirement**  
The compliance scenario SHOULD demonstrate a Provider preserving an external-Schema Record, its extensions and Blobs despite not fully understanding the format.

**Classification**  
Compliance scenario; opaque preservation; external Schema.

---

## REM-09-370 — Replacement Application support distinction

**Source**  
Section 102 states that Application C supports the core post Schema but not the external design Schema.

**Requirement**  
The compliance scenario SHOULD demonstrate a replacement Application distinguishing a supported core Schema from an unsupported external Schema.

**Classification**  
Compliance scenario; Application replacement; support level.

---

## REM-09-371 — Safe unsupported-Record identification

**Source**  
Section 102 states that Application C displays the supported post and safely identifies the design Record as unsupported.

**Requirement**  
The compliance scenario SHOULD demonstrate an Application displaying a supported Record and safely identifying an unsupported Record.

**Classification**  
Compliance scenario; safe fallback; unsupported Record.

---

## REM-09-372 — Replacement Application preserves unsupported Record

**Source**  
Section 102 states that Application C does not delete or rewrite the unsupported design Record.

**Requirement**  
The compliance scenario SHOULD demonstrate that a replacement Application does not delete or rewrite an unsupported Record.

**Classification**  
Compliance scenario; unsupported Record; preservation.

---

## REM-09-373 — Provider migration preserves Schemas and Records

**Source**  
Section 102 states that Provider B preserves both Schemas and all associated Records after Repository migration.

**Requirement**  
The compliance scenario SHOULD demonstrate Repository migration to a Provider that preserves all Schemas and associated Records.

**Classification**  
Compliance scenario; Provider migration; Schema and Record preservation.

---

## REM-09-374 — Compatible Application retains external-Record access

**Source**  
Section 102 states that the design Record remains available to a compatible design Application after Provider migration.

**Requirement**  
The compliance scenario SHOULD demonstrate that an external-Schema Record remains available to a compatible Application after Provider migration.

**Classification**  
Compliance scenario; compatible Application; post-migration availability.

---

## REM-09-375 — New major Schema version preserves prior validity

**Source**  
Section 102 states that the Publisher releases v2 while the v1 Record remains valid.

**Requirement**  
The compliance scenario SHOULD demonstrate that publishing a new major Schema version does not invalidate a Record using the prior major version.

**Classification**  
Compliance scenario; Schema update; prior-version validity.

---

## REM-09-376 — Optional migration profile

**Source**  
Section 102 states that the Schema Publisher provides an optional Migration Profile.

**Requirement**  
In the compliance scenario, the Schema Publisher MAY provide a Migration Profile for the new Schema version.

**Classification**  
Compliance scenario; Migration Profile; permission.

---

## REM-09-377 — User-approved deterministic conversion

**Source**  
Section 102 states that the user approves a deterministic conversion from v1 to v2.

**Requirement**  
The compliance scenario SHOULD demonstrate user approval of a deterministic Schema conversion.

**Classification**  
Compliance scenario; user approval; deterministic conversion.

---

## REM-09-378 — Conversion traceability material

**Source**  
Section 102 states that the conversion records six named information categories.

**Requirement**  
The compliance scenario SHOULD demonstrate a conversion recording the source Schema, source Record URI, translator, migration time, resulting Schema and provenance.

**Classification**  
Compliance scenario; conversion traceability; provenance.

---

## REM-09-379 — Schema availability after Publisher disappearance

**Source**  
Section 102 states that after Publisher closure, the Schema definition remains available through export, Registry mirrors and content-addressed copies.

**Requirement**  
The compliance scenario SHOULD demonstrate that a Schema definition remains available after Publisher disappearance through export, Registry mirrors or content-addressed copies.

**Classification**  
Compliance scenario; Publisher disappearance; Schema availability.

---

## REM-09-380 — Record remains preservable and verifiable after Publisher disappearance

**Source**  
Section 102 states that the user's design Record remains preservable and verifiable after the original Schema Publisher closes.

**Requirement**  
The compliance scenario SHOULD demonstrate that a Record remains preservable and verifiable after its Schema Publisher disappears.

**Classification**  
Compliance scenario; Record preservation; verifiability.

---

## REM-09-381 — Basic Schema and Interoperability objective

**Source**  
Section 102 states that the objective is satisfied when the scenario occurs without data loss, silent reinterpretation or Application ownership of the format.

**Requirement**  
A basic implementation SHOULD complete the compliance scenario without data loss, silent reinterpretation or Application ownership of the format.

**Classification**  
Compliance objective; data integrity; format ownership boundary.

---

# Editorial QA record

## Scope verification

- Source content is limited to Section 102; Section 103 open questions and later material are excluded.
- Scenario actors, Providers and Schema Identifier strings remain non-normative fixtures.
- Scenario behaviours retain the source's SHOULD-level test strength.

## Numbering verification

- Previous endpoint: `REM-09-363`.
- Current range: `REM-09-364` through `REM-09-381`.
- Eighteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Core creation, external preservation, Application replacement, Provider migration, Schema update, conversion and Publisher disappearance remain independently traceable.
- All six conversion-traceability fields remain represented.

## Normative-language verification

- The compliance scenario remains a recommendation.
- The optional Migration Profile remains a permission.
- Prior-version validity, unsupported-Record preservation and Publisher-independent availability remain explicit scenario outcomes.

## Non-normative verification

- No literal Application, Provider, Schema Identifier, Registry topology or content-addressing system is standardised.

## Editorial verification

- Format support and preservation remain distinct.
- Application and Provider replacement do not confer format ownership.
- The objective excludes data loss and silent reinterpretation.
