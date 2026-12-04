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
