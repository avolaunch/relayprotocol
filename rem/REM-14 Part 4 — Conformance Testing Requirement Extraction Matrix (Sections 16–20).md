# REM-14 Part 4 — Conformance Testing Requirement Extraction Matrix (Sections 16–20)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 16–20 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-040`.

---

## Extraction scope

This part covers white-box testing, reference implementation boundaries, test-harness roles, test isolation and reproducibility.

Requirement identifiers continue at `REM-14-041`.

---

## REM-14-041 — Optional white-box certification assessment

**Source**  
Section 16 lists internal matters that some certification levels may assess through optional white-box review.

**Requirement**  
A certification level **MAY** include optional white-box assessment of:

1. key handling;
2. internal role separation;
3. data retention;
4. access controls;
5. administrative tooling; and
6. incident processes.

**Classification**  
White-box testing; certification; keys; role separation; retention; access control; administration; incidents; permission.

---

## REM-14-042 — Basic-conformance white-box boundary

**Source**  
Section 16 states when white-box review is not required for basic protocol conformance.

**Requirement**  
White-box review **MUST NOT** be required for basic protocol conformance unless the applicable profile specifically includes it.

**Classification**  
White-box testing; basic conformance; profile scope; conditional prohibition.

---

## REM-14-043 — Reference implementation availability

**Source**  
Section 17 recommends maintaining at least one Relay reference implementation.

**Requirement**  
Relay **SHOULD** maintain at least one reference implementation.

**Classification**  
Reference implementation; availability; recommendation.

---

## REM-14-044 — Reference implementation purposes

**Source**  
Section 17 lists the purposes served by the reference implementation.

**Requirement**  
The Relay reference implementation **MUST** serve as:

1. an executable-specification aid;
2. a test-harness target;
3. an example implementation; and
4. an interoperability baseline.

**Classification**  
Reference implementation; executable specification; test harness; example; interoperability.

---

## REM-14-045 — No reference-implementation monoculture

**Source**  
Section 17 prohibits the reference implementation from becoming the only implementation against which others can work.

**Requirement**  
The Relay reference implementation **MUST NOT** become the only implementation against which other implementations can work.

**Classification**  
Reference implementation; implementation diversity; interoperability; prohibition.

---

## REM-14-046 — Specification-and-test conformance authority

**Source**  
Section 17 states what determines conformance and rejects internal-choice equivalence.

**Requirement**  
Conformance **MUST** be determined by the specification and official tests and **MUST NOT** require reproducing every internal choice of the reference server.

**Classification**  
Conformance authority; specification; official tests; reference server; internal architecture.

---

## REM-14-047 — Test-harness actor roles

**Source**  
Section 18 lists roles that the test harness should be able to act as.

**Requirement**  
The test harness **SHOULD** be able to act as:

1. Controller;
2. Relay Identity;
3. Application;
4. source Provider;
5. destination Provider;
6. Resolver;
7. Event subscriber;
8. verifier; and
9. malicious or faulty peer.

**Classification**  
Test harness; actor roles; interoperability; malicious peer; faulty peer.

---

## REM-14-048 — Disposable test resources

**Source**  
Section 19 lists resources that tests should use disposably.

**Requirement**  
Conformance tests **SHOULD** use disposable:

1. Identities;
2. Repositories;
3. Applications;
4. handles;
5. keys;
6. Permission Grants;
7. Event subscriptions; and
8. Blobs.

**Classification**  
Test isolation; disposable resources; Identity; Repository; Application; keys; Permissions; Events; Blobs.

---

## REM-14-049 — No risk to real user data

**Source**  
Section 19 prohibits conformance testing from risking real user data.

**Requirement**  
Conformance testing **MUST NOT** risk real user data.

**Classification**  
Test isolation; user data; safety; prohibition.

---

## REM-14-050 — Reproducible test-result inputs

**Source**  
Section 20 lists inputs from which a test result should be reproducible.

**Requirement**  
A test result **SHOULD** be reproducible from:

1. implementation version;
2. test-suite version;
3. profile;
4. configuration;
5. fixture set; and
6. environment assumptions.

**Classification**  
Reproducibility; implementation version; suite version; profile; configuration; fixtures; environment.

---

## REM-14-051 — Non-standard passing configuration disclosure

**Source**  
Section 20 requires disclosure of non-standard configuration used to pass.

**Requirement**  
A conformance report **SHOULD** identify any non-standard configuration used to pass.

**Classification**  
Conformance report; configuration; disclosure; reproducibility.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Reference implementation purposes remain distinct from the prohibition on monoculture and from specification-and-test authority. Disposable resources remain distinct from the prohibition on risking real user data.

---

# Non-normative material accounting

Sections 16–20 contain no separately identified example or scenario requiring a non-normative REM entry.

The listed internal assessment matters, harness roles, disposable resources and reproducibility inputs remain clauses of their associated requirements.

---

# Open-question and provisional accounting

Sections 16–20 contain no explicit open design question and no explicit provisional marker.

No white-box certification level, reference implementation technology, harness architecture or environment format is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 16–20; Section 21 and later Identity tests are excluded.
- White-box boundaries, reference implementation, harness, isolation and reproducibility remain represented.

## Numbering verification

- Previous endpoint: `REM-14-040`.
- Current range: `REM-14-041` through `REM-14-051`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- Optional white-box assessment remains **MAY**.
- Basic conformance does not require white-box review unless the profile includes it.
- Reference implementation availability retains **SHOULD**.
- Reproducibility and configuration disclosure retain **SHOULD**.

## Non-normative verification

- No illustrative architecture or technology is promoted.
- Lists remain scoped to their source requirements.

## Editorial verification

- Conformance authority remains in the specification and official tests.
- The reference implementation cannot become an interoperability monoculture.
- Test isolation protects real user data.
- Reproducibility retains configuration and environment assumptions.
