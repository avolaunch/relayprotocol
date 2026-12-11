# REM-14 Part 18 — Conformance Testing Requirement Extraction Matrix (Sections 86–90)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 86–90 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-130`.

---

## Extraction scope

This part covers malicious Resolver simulation, partial-support accuracy and machine-readable, human-readable and signed test evidence.

Requirement identifiers continue at `REM-14-131`.

---

## REM-14-131 — Malicious Resolver simulation

**Source**  
Section 86 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A Resolver simulation **MAY** return forged Documents, stale Documents, false Provider endpoints or downgraded protocol versions.

**Classification**  
Adversarial testing; malicious Resolver; forged Document; stale Document; Provider endpoint; downgrade; permission.

---

## REM-14-132 — Resolver evidence verification

**Source**  
Section 86 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Clients **MUST** verify evidence returned by a Resolver.

**Classification**  
Adversarial testing; Resolver; Client; evidence verification.

---

## REM-14-133 — Profile-sensitive partial-support testing

**Source**  
Section 87 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
An implementation claiming preserve-only support **MUST** be tested differently from an implementation claiming full editing support.

**Classification**  
Conformance profile; preserve-only support; editing support; differentiated testing.

---

## REM-14-134 — No penalty for honest limited support

**Source**  
Section 87 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
The conformance suite **SHOULD NOT** penalise honest limited support.

**Classification**  
Conformance profile; limited support; honest claim; penalty; recommendation.

---

## REM-14-135 — Penalty for support misrepresentation

**Source**  
Section 87 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
The conformance suite **SHOULD** penalise misrepresentation of support.

**Classification**  
Conformance profile; support claim; misrepresentation; penalty.

---

## REM-14-136 — Machine-readable report fields

**Source**  
Section 88 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
The conformance suite **SHOULD** produce a machine-readable report containing Relay version, profile, suite version, implementation, result, tests passed, tests failed, tests skipped, limitations and test time.

**Classification**  
Test evidence; machine-readable report; version; profile; implementation; result; tests; limitation; time.

---

## REM-14-137 — Machine-readable report example is non-normative

**Source**  
Section 88 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
**Non-normative Example:** a report may use Relay v0.1, the repository-core profile, suite version 0.1.4, Provider Alpha 2.3.1, a pass result, numeric test counts, a private-encrypted-Record limitation and a 2026-08-25 timestamp.

**Classification**  
Non-normative; machine-readable report; illustrative values; Provider Alpha; timestamp.

---

## REM-14-138 — Human-readable report contents

**Source**  
Section 89 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A human-readable conformance report **SHOULD** explain what was tested, what passed, what failed, what was not tested, whether production behaviour may differ, known limitations and retest requirements.

**Classification**  
Test evidence; human-readable report; scope; result; production difference; limitation; retest.

---

## REM-14-139 — Conformance-result signers

**Source**  
Section 90 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A conformance result **MAY** be signed by the implementation operator, independent tester, certification authority or test harness.

**Classification**  
Test evidence; signed result; operator; tester; certification authority; test harness; permission.

---

## REM-14-140 — Test-result signature attribution

**Source**  
Section 90 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A conformance-result signature **MUST** prove attribution of the report.

**Classification**  
Test evidence; signature; attribution; report.

---

## REM-14-141 — No future-compliance guarantee from signature

**Source**  
Section 90 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A conformance-result signature **MUST NOT** be treated as a guarantee of future compliance.

**Classification**  
Test evidence; signature; future compliance; guarantee; prohibition.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Distinct claim, evidence, failure and lifecycle effects remain separately traceable. Closely related effects remain consolidated only where the source supplies one shared condition.

---

# Non-normative material accounting

Illustrative badge and report values, plugfest scenarios, actor labels and example failure inputs remain explicitly non-normative or contextual. They create no independent protocol requirement.

---

# Open-question and provisional accounting

Sections 86–90 contain no explicit open design question and no explicit provisional marker.

No badge design, registry operator, expiry duration, certification authority, penalty procedure or implementation technology is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 86–90.
- Every normative effect and explicit illustrative item in those sections remains represented or accounted for.

## Numbering verification

- Previous endpoint: `REM-14-130`.
- Current range: `REM-14-131` through `REM-14-141`.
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
