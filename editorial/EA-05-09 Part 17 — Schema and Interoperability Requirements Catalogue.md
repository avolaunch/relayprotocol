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
