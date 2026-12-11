# REM-14 Part 2 — Conformance Testing Requirement Extraction Matrix (Sections 6–10)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 6–10 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-017`.

---

## Extraction scope

This part covers profile categories, minimum core profiles, profile dependencies, Self-tested validation and Test-validated validation.

Requirement identifiers continue at `REM-14-018`.

---

## REM-14-018 — Relay v0.1 profile categories

**Source**  
Section 6 lists profile categories that Relay v0.1 may define.

**Requirement**  
Relay v0.1 **MAY** define:

1. Identity profiles for Identity Resolution Core, Identity Hosting Core, Identity Recovery and Handle Verification;
2. Repository profiles for Repository Read, Repository Write, Repository Verification, Repository Export and Repository Migration;
3. Application profiles for Read-only Client, Editing Client, Publishing Client, Local-first Client, AI Client and Automation Client;
4. Service profiles for Authorisation Service, Event Service, Blob Service, Resolver, Backup Provider, Mirror, Migration Service and Independent Verifier; and
5. combined profiles for Full Relay Provider and Full Relay Client.

**Classification**  
Conformance profiles; profile categories; Identity; Repository; Application; service; combined profiles; permission.

---

## REM-14-019 — Initial minimum-core-profile priority

**Source**  
Section 7 lists the profiles that the first Relay reference implementation should prioritise.

**Requirement**  
The first Relay reference implementation **SHOULD** prioritise:

1. Identity Resolution Core;
2. Repository Core;
3. Application Authorisation Core;
4. Repository Export;
5. Repository Migration;
6. Read-only Client;
7. Editing Client;
8. Event Synchronisation Core; and
9. Independent Verification.

**Classification**  
Reference implementation; minimum core profiles; priority; Relay v0.1.

---

## REM-14-020 — Central continuity test coverage

**Source**  
Section 7 states what the prioritised minimum core profiles are sufficient to test.

**Requirement**  
The prioritised minimum core profiles **MUST** collectively test whether Identity, Records, Relationships and Application continuity survive replacement of both Provider and Application.

**Classification**  
Minimum core profiles; continuity; Provider replacement; Application replacement; test coverage.

---

## REM-14-021 — Profile dependencies

**Source**  
Section 8 states that some profiles depend on other profiles.

**Requirement**  
A conformance profile **MAY** depend on other conformance profiles.

**Classification**  
Conformance profile; dependency; composition; permission.

---

## REM-14-022 — Repository Migration dependency example is non-normative

**Source**  
Section 8 provides an illustrative dependency set for Repository Migration.

**Requirement**  
**Non-normative Example:** Repository Migration may depend on Repository Core, Repository Export, Repository Verification and Identity Resolution Core.

**Classification**  
Non-normative; Repository Migration; profile dependency; illustrative dependency set.

---

## REM-14-023 — No migration claim without repository verification

**Source**  
Section 8 prohibits a Provider from claiming migration conformance while failing repository-verification requirements.

**Requirement**  
A Provider **MUST NOT** claim migration conformance while failing repository-verification requirements.

**Classification**  
Migration conformance; Repository Verification; Provider claim; prohibition.

---

## REM-14-024 — Machine-readable profile dependencies

**Source**  
Section 8 requires profile dependencies to be machine-readable where possible.

**Requirement**  
Profile dependencies **MUST** be machine-readable where possible.

**Classification**  
Profile dependency; machine readability; feasibility qualification.

---

## REM-14-025 — Self-tested validation level

**Source**  
Section 9 defines the Self-tested validation level.

**Requirement**  
The Self-tested validation level **MUST** be treated as the operator running the official conformance suite and publishing the results.

**Classification**  
Validation level; Self-tested; operator; official suite; published results.

---

## REM-14-026 — Self-testing uses are non-normative

**Source**  
Section 9 lists uses for which self-testing is useful.

**Requirement**  
**Non-normative Examples:** self-testing may be useful for development, open-source projects, early implementations and continuous integration.

**Classification**  
Non-normative; Self-tested; development; open source; early implementation; continuous integration.

---

## REM-14-027 — Self-testing is not independent verification

**Source**  
Section 9 states that self-testing does not constitute independent verification.

**Requirement**  
Self-testing **MUST NOT** be treated as independent verification.

**Classification**  
Self-tested; independent verification; validation boundary; prohibition.

---

## REM-14-028 — Test-validated validation level

**Source**  
Section 10 defines the Test-validated validation level.

**Requirement**  
The Test-validated validation level **MUST** require the implementation to pass the official automated suite in a reproducible environment.

**Classification**  
Validation level; Test-validated; automated suite; reproducible environment.

---

## REM-14-029 — Test-validation evidence

**Source**  
Section 10 lists evidence that may support a Test-validated result.

**Requirement**  
Test-validation evidence **MAY** include:

1. test logs;
2. a signed test report;
3. implementation version;
4. deployment fingerprint; and
5. test fixture versions.

**Classification**  
Test evidence; Test-validated; logs; signed report; version; fingerprint; fixtures; permission.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

The minimum-profile priority remains distinct from the continuity promise it is intended to test, and the Repository Migration dependency example remains distinct from the prohibition on unsupported migration claims.

---

# Non-normative material accounting

The illustrative Repository Migration dependency set and the listed self-testing uses remain explicitly non-normative.

The profile names are retained as profile-category or priority candidates at the source's **MAY** and **SHOULD** strengths. No additional mandatory profile is created.

---

# Open-question and provisional accounting

Sections 6–10 contain no explicit open design question and no explicit provisional marker.

The Relay v0.1 profile categories remain permissive. The first-reference-implementation priority remains a **SHOULD**, not a permanent mandatory profile registry.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 6–10; Section 11 and later validation levels are excluded.
- Profile categories, initial priorities, dependencies and the first two validation levels remain represented.

## Numbering verification

- Previous endpoint: `REM-14-017`.
- Current range: `REM-14-018` through `REM-14-029`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- Relay v0.1 profile categories remain **MAY**.
- Initial reference-implementation priorities remain **SHOULD**.
- The “where possible” qualification on machine-readable dependencies is preserved.
- Validation-level definitions do not imply a higher assurance level.

## Non-normative verification

- Two illustrative entries remain explicitly non-normative.
- The dependency example does not establish a fixed profile graph.
- Self-testing use cases do not become required uses.

## Editorial verification

- Passing Repository Migration still requires repository-verification requirements.
- Self-testing remains distinct from independent verification.
- Test-validated evidence remains optional and non-exhaustive.
