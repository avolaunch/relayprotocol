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
