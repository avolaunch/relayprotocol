# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 19 — Test Suites, Fixtures, Round Trips and Interoperability Failures

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Schema-test and fixture coverage, makes preservation observable through complete round trips and identifies concrete interoperability failures.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-09-323–332`. Section 96 and later Schema-conflict requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-240

### Title

Schema Publisher Test Suite Coverage

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Schema Publisher **SHOULD** provide valid examples, invalid examples, boundary cases, upgrade cases, unknown-field cases, security-sensitive cases and reference cases.

### Rationale

All seven categories exercise ordinary, invalid, boundary, evolution, unknown-data and security behaviour.

### Source

- REM-09-323
- `design-notes/09-schema-and-interoperability-model.md`, Section 91

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-241

### Title

Core Schema Conformance Fixtures

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** publish standard conformance fixtures for core Schemas.

### Rationale

Standard fixtures can make core behaviour comparable without mandating one encoding.

### Source

- REM-09-325
- `design-notes/09-schema-and-interoperability-model.md`, Section 92

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-242

### Title

Compliant Fixture Handling

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A compliant implementation **SHOULD** be able to validate valid fixtures, reject invalid fixtures, preserve unknown extensions, round-trip Records without changing meaning and migrate supported Schema versions correctly.

### Rationale

The five capabilities test validation, rejection, preservation, round-trip meaning and migration.

### Source

- REM-09-326
- `design-notes/09-schema-and-interoperability-model.md`, Section 92

### Related Invariants

- CI-08
- CI-09
- CI-12

---

## REL-SCH-243

### Title

Record Round-Trip Preservation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Relay Record **SHOULD** survive export from one Provider, import by another Provider, reading and preservation by an Application, subsequent export and comparison with the original logical Record without loss.

### Rationale

The complete five-step path tests Provider and Application replaceability in practice.

### Source

- REM-09-327
- `design-notes/09-schema-and-interoperability-model.md`, Section 93

### Related Invariants

- CI-03
- CI-04
- CI-09

---

## REL-SCH-244

### Title

Normal Round-Trip Serialisation Differences

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Normal serialisation differences **MAY** occur during a Record round trip.

### Rationale

Byte-level or formatting differences are acceptable where logical meaning remains intact.

### Source

- REM-09-328
- `design-notes/09-schema-and-interoperability-model.md`, Section 93

### Related Invariants

- CI-10

---

## REL-SCH-245

### Title

Round-Trip Semantic and Identity Integrity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Record's meaning, identifiers, content and unknown extensions **MUST** remain intact across a round trip.

### Rationale

The four mandatory properties define the non-loss boundary.

### Source

- REM-09-329
- `design-notes/09-schema-and-interoperability-model.md`, Section 93

### Related Invariants

- CI-05
- CI-09
- CI-10

---

## REL-SCH-246

### Title

Round-Trip Preservation Test Controls

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A round-trip preservation test **SHOULD** verify the same Record URI, Schema Identifier, supported field values, unknown extensions, Blob references, visibility, provenance and content hash where canonical encoding is unchanged.

### Rationale

All eight controls test identity, data, references, policy, provenance and qualified hash continuity.

### Source

- REM-09-330
- `design-notes/09-schema-and-interoperability-model.md`, Section 94

### Related Invariants

- CI-05
- CI-08
- CI-09
- CI-10

---

## REL-SCH-247

### Title

Interoperability Failure Conditions

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A system **MUST** be treated as having an interoperability failure when it discards unknown fields, converts Records without disclosure, changes meaning, strips provenance, changes Record URIs, exposes private fields, rewrites unsupported Records or treats an Application-specific format as Provider-owned.

### Rationale

The eight behaviours identify loss, silent reinterpretation, privacy breach, identifier instability and ownership capture.

### Source

- REM-09-331
- `design-notes/09-schema-and-interoperability-model.md`, Section 95

### Related Invariants

- CI-04
- CI-05
- CI-09
- CI-10

---

## REL-SCH-248

### Title

Interoperability Failure Detectability

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Interoperability failures **SHOULD** be detectable through export comparison and verification.

### Rationale

Observable comparison and verification make interoperability claims testable.

### Source

- REM-09-332
- `design-notes/09-schema-and-interoperability-model.md`, Section 95

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-09-324` remains non-normative rationale about implementation consistency. No fixture encoding, canonical serialisation or comparison algorithm is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-323–332` appears in a Source field. The rationale entry remains non-normative. All seven test categories, five fixture capabilities, eight round-trip controls and eight failure conditions remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-09-323–332`.
- Numbering: `REL-SCH-240–248`, continuous after `REL-SCH-239`.
- Normal serialisation differences do not weaken semantic preservation.
- Meaning, identifiers, content and unknown extensions remain intact.
- Content-hash comparison retains the canonical-encoding qualification.
- Provider ownership claims over Application formats remain interoperability failures.
- Export comparison and verification remain the detection recommendation.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 19 turns preservation and interoperability into observable behaviour without selecting a fixture encoding or byte-level canonicalisation rule.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
