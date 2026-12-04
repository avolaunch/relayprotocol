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
