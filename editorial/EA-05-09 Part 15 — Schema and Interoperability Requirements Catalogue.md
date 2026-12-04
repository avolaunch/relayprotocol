# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 15 — Translation State, Interoperability Profiles and Format Negotiation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part distinguishes temporary, cached-derived and canonical translation results, makes Interoperability Profile claims testable, and governs shared-format negotiation and new-Record Schema selection.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-09-260–276`. Section 76 and later read-fallback requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-191

### Title

Translated Representation Forms

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A translated representation **MAY** be a temporary projection, cached derived Record or canonical converted Record.

### Rationale

The three forms distinguish transient display, derived cache and accepted canonical state.

### Source

- REM-09-260
- `design-notes/09-schema-and-interoperability-model.md`, Section 71

### Related Invariants

- CI-07
- CI-10

---

## REL-SCH-192

### Title

Temporary Translation Projection Boundary

**Level:** Application

**Normative Keyword:** **MUST / MUST NOT**

### Statement

A temporary translation projection **MUST** be used only for display and **MUST NOT** enter the Repository.

### Rationale

Display projections remain non-canonical and cannot silently change Repository state.

### Source

- REM-09-261
- `design-notes/09-schema-and-interoperability-model.md`, Section 71

### Related Invariants

- CI-07
- CI-10

---

## REL-SCH-193

### Title

Cached Derived Translation Record

**Level:** Application

**Normative Keyword:** **MAY / MUST**

### Statement

A cached derived Record **MAY** be stored for performance and **MUST** retain provenance.

### Rationale

Performance storage is permitted only with retained derivation evidence.

### Source

- REM-09-262
- `design-notes/09-schema-and-interoperability-model.md`, Section 71

### Related Invariants

- CI-07
- CI-10

---

## REL-SCH-194

### Title

Controller Acceptance of Canonical Conversion

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A canonical converted Record **MUST** be explicitly accepted into the Repository by the Controller.

### Rationale

Translation becomes canonical only through valid Controller acceptance.

### Source

- REM-09-263
- `design-notes/09-schema-and-interoperability-model.md`, Section 71

### Related Invariants

- CI-02
- CI-07
- CI-10

---

## REL-SCH-195

### Title

Canonical Translation History Boundary

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Only a Controller-accepted canonical converted Record **MAY** become part of canonical Repository history.

### Rationale

Canonical history excludes temporary and merely cached translation output.

### Source

- REM-09-264
- `design-notes/09-schema-and-interoperability-model.md`, Section 71

### Related Invariants

- CI-02
- CI-07
- CI-10

---

## REL-SCH-196

### Title

Interoperability Profile

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A group of Schemas **MAY** form an Interoperability Profile.

### Rationale

Profiles can describe meaningful groups of compatible Schema capabilities.

### Source

- REM-09-265
- `design-notes/09-schema-and-interoperability-model.md`, Section 72

### Related Invariants

- CI-12

---

## REL-SCH-197

### Title

Interoperability Profile Schema Requirements

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An Interoperability Profile **MAY** require support for specified Schemas.

### Rationale

A Profile may define the concrete Schema support expected from conforming implementations.

### Source

- REM-09-267
- `design-notes/09-schema-and-interoperability-model.md`, Section 72

### Related Invariants

- CI-12

---

## REL-SCH-198

### Title

Interoperability Profile Compliance Disclosure

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

An Application claiming compliance with an Interoperability Profile **MUST** identify its supported Schemas, support level, protocol version, known limitations and unsupported optional features.

### Rationale

All five disclosures make Profile claims precise and testable.

### Source

- REM-09-270
- `design-notes/09-schema-and-interoperability-model.md`, Section 73

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-199

### Title

Plain-Text Import Compatibility Claim Prohibition

**Level:** Provider / Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider or Application **MUST NOT** claim full compatibility merely because it can import plain text.

### Rationale

Lowest-common-denominator import is not equivalent to full semantic compatibility.

### Source

- REM-09-271
- `design-notes/09-schema-and-interoperability-model.md`, Section 73

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-200

### Title

Shared Schema Format Negotiation

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

When two Applications interact, they **MAY** negotiate shared Schema formats.

### Rationale

Negotiation can select a mutually supported representation without requiring universal version support.

### Source

- REM-09-272
- `design-notes/09-schema-and-interoperability-model.md`, Section 74

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-201

### Title

Lossy Negotiated Downgrade Prohibition

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

Schema negotiation **MUST NOT** downgrade a Record in a way that loses information without approval.

### Rationale

Format negotiation is not authority to discard information.

### Source

- REM-09-274
- `design-notes/09-schema-and-interoperability-model.md`, Section 74

### Related Invariants

- CI-06
- CI-10

---

## REL-SCH-202

### Title

New Record Write-Format Selection

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

An Application creating a new Record **SHOULD** choose a Schema supported by the Repository, the Application, expected interoperating clients and the user's selected compatibility preference.

### Rationale

All four inputs balance Repository capability, current Application support, ecosystem compatibility and user preference.

### Source

- REM-09-275
- `design-notes/09-schema-and-interoperability-model.md`, Section 75

### Related Invariants

- CI-04
- CI-06
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-09-266` and `REM-09-268`: social and professional Profile contents remain examples.
- `REM-09-269`: Profile compatibility benefits remain explanatory rationale.
- `REM-09-273`: post-version negotiation remains illustrative.
- `REM-09-276`: latest-Schema selection remains non-normative guidance.

No Profile vocabulary, Schema bundle, negotiation algorithm or universal latest-version preference is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-260–276` appears in a Source field. All five examples, rationale or guidance entries remain explicitly non-normative. All three translation representation forms, five compliance disclosures and four write-format inputs remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-09-260–276`.
- Numbering: `REL-SCH-191–202`, continuous after `REL-SCH-190`.
- Temporary projections remain display-only and outside the Repository.
- Cached derived Records retain provenance.
- Canonical conversion requires Controller acceptance.
- Only canonical conversion enters canonical history.
- Profile claims retain all five disclosure categories.
- Plain-text import does not establish full compatibility.
- Lossy negotiated downgrade requires approval.
- Write-format selection retains all four support and preference inputs.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 15 preserves canonical-state authority and meaningful compatibility claims without standardising one Profile bundle, negotiation algorithm or latest-version rule.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
