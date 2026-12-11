# REM-14 Part 19 — Conformance Testing Requirement Extraction Matrix (Sections 91–95)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 91–95 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-141`.

---

## Extraction scope

This part covers public result registries, expiring results, interoperability events, pairwise testing and implementation diversity.

Requirement identifiers continue at `REM-14-142`.

---

## REM-14-142 — Public conformance-result registry

**Source**  
Section 91 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Relay governance **MAY** maintain a public registry of conformance results.

**Classification**  
Test evidence; governance; public registry; conformance result; permission.

---

## REM-14-143 — Public registry fields

**Source**  
Section 91 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A public conformance-result registry **MAY** list actor, role, profile, Relay version, test date, result, report, expiry or retest date and certification status.

**Classification**  
Test evidence; public registry; actor; role; profile; version; result; report; expiry; certification; permission.

---

## REM-14-144 — No registry testing monopoly

**Source**  
Section 91 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A public conformance-result registry **MUST NOT** become the only way to run or verify conformance tests.

**Classification**  
Test evidence; public registry; test execution; verification; monopoly; prohibition.

---

## REM-14-145 — Conformance-result expiry conditions

**Source**  
Section 92 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A conformance result **MAY** expire after a defined period, major implementation change, protocol update, security incident, failed surveillance test or material role change.

**Classification**  
Conformance lifecycle; result expiry; time; implementation change; protocol update; incident; surveillance test; role change; permission.

---

## REM-14-146 — Expired-result meaning

**Source**  
Section 92 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Expired conformance status **MUST NOT** be treated as automatic non-compliance; it **MUST** mean that the prior evidence is no longer current enough.

**Classification**  
Conformance lifecycle; expired status; non-compliance; evidence currency.

---

## REM-14-147 — Governance-coordinated interoperability events

**Source**  
Section 93 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Relay governance **MAY** coordinate interoperability events where independent implementations test against one another.

**Classification**  
Interoperability event; governance; independent implementation; permission.

---

## REM-14-148 — Plugfest scenarios are non-normative

**Source**  
Section 93 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
**Non-normative Examples:** an interoperability event may test cross-Provider migration, cross-Application editing, Resolver disagreement, Event resumption, unknown-Schema preservation or emergency recovery.

**Classification**  
Non-normative; plugfest; migration; Application; Resolver; Event; Schema; recovery.

---

## REM-14-149 — Interoperability-event ambiguity discovery

**Source**  
Section 93 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Interoperability events **MAY** identify ambiguities that isolated conformance tests miss.

**Classification**  
Interoperability event; ambiguity; isolated testing; permission.

---

## REM-14-150 — Pairwise ambiguity despite suite success

**Source**  
Section 94 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Two implementations that pass the same test suite **MAY** still expose an ambiguity.

**Classification**  
Pairwise interoperability; test suite; ambiguity; permission.

---

## REM-14-151 — Pairwise interoperability outcomes

**Source**  
Section 94 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Pairwise tests **SHOULD** confirm cross-Provider migration, cross-Application Record editing, valid Identity-state agreement between Resolvers and cross-implementation export verification.

**Classification**  
Pairwise interoperability; Provider; Application; Record; Resolver; Identity state; verifier; export.

---

## REM-14-152 — Implementation-diversity testing

**Source**  
Section 95 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
The ecosystem **SHOULD** test implementations built with different programming languages, databases, cryptographic libraries, hosting models, operating systems and organisational structures.

**Classification**  
Implementation diversity; language; database; cryptography; hosting; operating system; organisation.

---

## REM-14-153 — No clone-only interoperability

**Source**  
Section 95 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A protocol **MUST NOT** be treated as genuinely interoperable when it works only between clones of one codebase.

**Classification**  
Implementation diversity; clone; codebase; interoperability; prohibition.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Distinct claim, evidence, failure and lifecycle effects remain separately traceable. Closely related effects remain consolidated only where the source supplies one shared condition.

---

# Non-normative material accounting

Illustrative badge and report values, plugfest scenarios, actor labels and example failure inputs remain explicitly non-normative or contextual. They create no independent protocol requirement.

---

# Open-question and provisional accounting

Sections 91–95 contain no explicit open design question and no explicit provisional marker.

No badge design, registry operator, expiry duration, certification authority, penalty procedure or implementation technology is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 91–95.
- Every normative effect and explicit illustrative item in those sections remains represented or accounted for.

## Numbering verification

- Previous endpoint: `REM-14-141`.
- Current range: `REM-14-142` through `REM-14-153`.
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
