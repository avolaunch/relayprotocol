# REM-14 Part 17 — Conformance Testing Requirement Extraction Matrix (Sections 81–85)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 81–85 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-123`.

---

## Extraction scope

This part covers version downgrade and callback substitution, fault injection and malicious Provider and Application simulations.

Requirement identifiers continue at `REM-14-124`.

---

## REM-14-124 — Minimum supported security policy

**Source**  
Section 81 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
When a malicious peer attempts to force an older insecure Relay version, the implementation **MUST** enforce its minimum supported security policy.

**Classification**  
Security boundary; downgrade; Relay version; malicious peer; security policy.

---

## REM-14-125 — Unregistered callback rejection

**Source**  
Section 82 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
The Authorisation Service **MUST** reject an authorisation flow whose code is redirected to an unregistered callback.

**Classification**  
Security boundary; Authorisation Service; authorisation code; callback substitution; rejection.

---

## REM-14-126 — Fault-injection scenarios

**Source**  
Section 83 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
The conformance suite **SHOULD** simulate network interruption, duplicate messages, delayed Events, stale caches, corrupted Blobs, missing Commits, Provider outage, Resolver disagreement, clock drift, revoked keys, partial migration and storage exhaustion.

**Classification**  
Adversarial testing; fault injection; network; Event; cache; Blob; Commit; Provider; Resolver; key; migration; storage.

---

## REM-14-127 — Correct failure behaviour

**Source**  
Section 83 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Relay compliance **MUST** include correct failure behaviour, not only ideal-path success.

**Classification**  
Adversarial testing; failure behaviour; ideal path; compliance.

---

## REM-14-128 — Malicious Provider simulation

**Source**  
Section 84 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
The test harness **MAY** simulate a Provider that serves different Heads, strips unknown Records, delays migration, returns stale Identity Documents or continues writing after cutover.

**Classification**  
Adversarial testing; malicious Provider; Repository Head; unknown Record; migration; stale Identity Document; cutover; permission.

---

## REM-14-129 — Detectable malicious Provider failures

**Source**  
Section 84 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Clients and verifiers **SHOULD** detect malicious-Provider failures where the protocol provides evidence.

**Classification**  
Adversarial testing; Client; verifier; malicious Provider; protocol evidence; detection.

---

## REM-14-130 — Malicious Application simulation and rejection

**Source**  
Section 85 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
The test harness **MAY** simulate an Application that requests broad Permissions, attempts undeclared actions, strips fields, reuses revoked tokens, submits stale writes or performs background activity without authority; Providers **MUST** reject invalid operations.

**Classification**  
Adversarial testing; malicious Application; Permission; token; stale write; background activity; Provider rejection.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Distinct claim, evidence, failure and lifecycle effects remain separately traceable. Closely related effects remain consolidated only where the source supplies one shared condition.

---

# Non-normative material accounting

Illustrative badge and report values, plugfest scenarios, actor labels and example failure inputs remain explicitly non-normative or contextual. They create no independent protocol requirement.

---

# Open-question and provisional accounting

Sections 81–85 contain no explicit open design question and no explicit provisional marker.

No badge design, registry operator, expiry duration, certification authority, penalty procedure or implementation technology is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 81–85.
- Every normative effect and explicit illustrative item in those sections remains represented or accounted for.

## Numbering verification

- Previous endpoint: `REM-14-123`.
- Current range: `REM-14-124` through `REM-14-130`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- All source mandatory, recommended, prohibited and permissive effects retain **MUST**, **SHOULD**, **MUST NOT**, **SHOULD NOT** and **MAY**.
- Conditional and evidence-based qualifications remain explicit.
- No example value becomes a protocol-wide default.

## Non-normative verification

- Literal report, badge and scenario values remain illustrative.
- No example actor or date becomes mandatory.

## Editorial verification

- Conformance remains profile-scoped and evidence-bound.
- Certification and governance effects do not create Identity termination authority.
- Interoperability remains independent of a single implementation or registry.
