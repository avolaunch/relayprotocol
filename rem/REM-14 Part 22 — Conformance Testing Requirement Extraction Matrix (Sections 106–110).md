# REM-14 Part 22 — Conformance Testing Requirement Extraction Matrix (Sections 106–110)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 106–110 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-174`.

---

## Extraction scope

This part covers Provider- and Application-failure continuity scenarios and the required v0.1 fixtures, actors and public test repository.

Requirement identifiers continue at `REM-14-175`.

---

## REM-14-175 — Provider-failure continuity outcomes

**Source**  
Section 106 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
When a Provider becomes unavailable without cooperation and restoration uses a valid recovery export, the test **MUST** verify Identity continuity, recoverable Repository state, accurate disclosure of missing Commits, publication of a new Identity Document and Application reconnection.

**Classification**  
Reference scenario; Provider failure; recovery export; Identity continuity; Repository; Commit gap; Identity Document; Application.

---

## REM-14-176 — Application-failure continuity outcomes

**Source**  
Section 107 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
When an Application disappears, the test **MUST** verify Schema availability, Record availability, extension preservation, Permission Grant revocation and replacement-Application access.

**Classification**  
Reference scenario; Application failure; Schema; Record; extension; revocation; replacement Application.

---

## REM-14-177 — Required Relay v0.1 fixtures

**Source**  
Section 108 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
Relay v0.1 **SHOULD** publish fixtures for Identity Documents, valid and invalid Commits, common Record Schemas, unknown-extension Records, Tombstones, migration packages, Permission Grants, revocation Records, Events, Repository forks, Schema versions, Blobs and recovery exports.

**Classification**  
Test asset; Relay v0.1; fixture; Identity Document; Commit; Schema; Record; Tombstone; migration; Permission; Event; fork; Blob; recovery.

---

## REM-14-178 — Reference test-harness actors

**Source**  
Section 109 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
The test harness **SHOULD** include reference implementations of Controller, Application, source Provider, destination Provider, Resolver, Verifier, Event subscriber and malicious peer.

**Classification**  
Test asset; test harness; Controller; Application; Provider; Resolver; Verifier; Event subscriber; malicious peer.

---

## REM-14-179 — Public test repository contents

**Source**  
Section 110 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
Relay **SHOULD** maintain a repository containing the conformance suite, fixtures, profile definitions, expected results, issue tracker, test proposals and version history.

**Classification**  
Test asset; public repository; conformance suite; fixture; profile; result; issue; proposal; version history.

---

## REM-14-180 — Open reviewability of test suite

**Source**  
Section 110 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
The Relay conformance suite **SHOULD** be openly reviewable.

**Classification**  
Test asset; conformance suite; open review; transparency.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Closely related procedural steps remain consolidated where they form one source outcome. Independent claim, evidence, continuity and authority effects remain separately traceable.

---

# Non-normative material accounting

Illustrative scenarios, actor names, test values and possible surveillance or interoperability examples remain explicitly non-normative or contextual and create no independent requirement.



---

# Open-question and provisional accounting

No open question is answered by implication, and no provisional decision is promoted beyond the status stated in the source.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 106–110.
- Every normative effect, explicit example, open question and provisional marker in scope remains represented or accounted for.

## Numbering verification

- Previous endpoint: `REM-14-174`.
- Current range: `REM-14-175` through `REM-14-180`.
- The sequence is continuous and unique.

## Traceability verification

- Every numbered entry names its source section.
- All source sections are represented through requirements or explicit accounting.
- The design note remains the authoritative source.

## Normative-language verification

- Mandatory, recommended, prohibited and permissive effects retain **MUST**, **SHOULD**, **MUST NOT**, **SHOULD NOT** and **MAY**.
- Conditional and scope qualifications remain explicit.
- No example or open question becomes a settled requirement.

## Non-normative verification

- Scenario actors, literal values and candidate options remain illustrative.
- No implementation mechanism is selected without source authority.

## Editorial verification

- Conformance remains profile-scoped, independently verifiable and continuity-oriented.
- Certification and governance create no ownership of user Identity or authority.
