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
