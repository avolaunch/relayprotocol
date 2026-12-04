# REM-09 Part 19 — Schema and Interoperability Requirement Extraction Matrix (Sections 91–95)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 91–95 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-322`.

---

## Extraction scope

This part covers Sections 91–95: Schema test suites, conformance fixtures, round-trip preservation, round-trip tests and interoperability failures.

Requirement identifiers continue at `REM-09-323`.

---

## REM-09-323 — Schema Publisher test suite

**Source**  
Section 91 states that a Schema Publisher should provide seven categories of test cases.

**Requirement**  
A Schema Publisher SHOULD provide valid examples, invalid examples, boundary cases, upgrade cases, unknown-field cases, security-sensitive cases and reference cases.

**Classification**  
Schema test suite; Publisher; recommended coverage.

---

## REM-09-324 — Test-suite consistency benefit is non-normative

**Source**  
Section 91 explains that test suites improve consistency across implementations.

**Requirement**  
**Non-normative Rationale:** Schema test suites can improve consistency across implementations.

**Classification**  
Non-normative; test-suite benefit; implementation consistency.

---

## REM-09-325 — Core-Schema conformance fixtures permitted

**Source**  
Section 92: “Relay may publish standard fixtures for core schemas.”

**Requirement**  
Relay MAY publish standard conformance fixtures for core Schemas.

**Classification**  
Conformance fixture; core Schema; permission.

---

## REM-09-326 — Compliant fixture-handling capabilities

**Source**  
Section 92 states that a compliant implementation should support five named fixture behaviours.

**Requirement**  
A compliant implementation SHOULD be able to validate valid fixtures, reject invalid fixtures, preserve unknown extensions, round-trip Records without changing meaning and migrate supported Schema versions correctly.

**Classification**  
Conformance fixture; compliant implementation; recommended capabilities.

---

## REM-09-327 — Round-trip preservation process

**Source**  
Section 93 states that a Record should survive a five-step Provider and Application round trip without loss.

**Requirement**  
A Relay Record SHOULD survive export from one Provider, import by another Provider, reading and preservation by an Application, subsequent export and comparison with the original logical Record without loss.

**Classification**  
Round-trip preservation; Provider migration; Application preservation.

---

## REM-09-328 — Normal serialisation differences permitted

**Source**  
Section 93: “Normal serialisation differences may occur.”

**Requirement**  
Normal serialisation differences MAY occur during a Record round trip.

**Classification**  
Serialisation difference; round trip; permission.

---

## REM-09-329 — Round-trip semantic and identity integrity

**Source**  
Section 93 states that meaning, identifiers, content and unknown extensions must remain intact.

**Requirement**  
A Record's meaning, identifiers, content and unknown extensions MUST remain intact across a round trip.

**Classification**  
Round-trip integrity; Record meaning; unknown extension.

---

## REM-09-330 — Round-trip test controls

**Source**  
Section 94 states that a preservation test should verify eight named properties.

**Requirement**  
A round-trip preservation test SHOULD verify the same Record URI, Schema Identifier, supported field values, unknown extensions, Blob references, visibility, provenance and content hash where canonical encoding is unchanged.

**Classification**  
Round-trip test; preservation controls; recommendation.

---

## REM-09-331 — Interoperability-failure conditions

**Source**  
Section 95 defines interoperability failure through eight named behaviours.

**Requirement**  
A system MUST be treated as having an interoperability failure when it discards unknown fields, converts Records without disclosure, changes meaning, strips provenance, changes Record URIs, exposes private fields, rewrites unsupported Records or treats an Application-specific format as Provider-owned.

**Classification**  
Interoperability failure; prohibited behaviour; failure definition.

---

## REM-09-332 — Interoperability-failure detectability

**Source**  
Section 95 states that such failures should be detectable through export comparison and verification.

**Requirement**  
Interoperability failures SHOULD be detectable through export comparison and verification.

**Classification**  
Failure detection; export comparison; verification recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 91–95; Section 96 and later Schema-conflict requirements are excluded.
- Test-suite benefits remain non-normative rationale.
- Normal serialisation differences remain permitted without weakening semantic preservation.

## Numbering verification

- Previous endpoint: `REM-09-322`.
- Current range: `REM-09-323` through `REM-09-332`.
- Ten identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All test categories, fixture capabilities, round-trip controls and interoperability-failure conditions remain represented.
- The canonical-encoding qualification remains explicit for content-hash comparison.

## Normative-language verification

- Test suites and fixture capabilities retain recommendation strength.
- Core fixtures remain optional.
- Round-trip meaning, identifiers, content and unknown extensions remain mandatory.
- Interoperability failures remain detectable.

## Non-normative verification

- No fixture encoding, canonical serialisation or comparison algorithm is selected.

## Editorial verification

- Normal serialisation changes do not permit semantic loss.
- Unknown fields and extensions remain preserved.
- Provider ownership claims over Application-specific formats constitute interoperability failure.
