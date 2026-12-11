# REM-14 Part 16 — Conformance Testing Requirement Extraction Matrix (Sections 76–80)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 76–80 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-117`.

---

## Extraction scope

This part covers translation provenance, Provider/Application role separation, root authority, installation revocation and replay handling.

Requirement identifiers continue at `REM-14-118`.

---

## REM-14-118 — Translation provenance preservation

**Source**  
Section 76 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A Record translated between Schemas **MUST** preserve source provenance and **MUST NOT** be represented as the original unmodified Record.

**Classification**  
Schema conformance; translation; source provenance; original Record; representation.

---

## REM-14-119 — Provider hosting does not grant Application access

**Source**  
Section 77 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Provider hosting access **MUST NOT** silently grant an Application access to private data, including when one company operates both Provider and Application.

**Classification**  
Security boundary; role separation; Provider; Application; private data; prohibition.

---

## REM-14-120 — Ordinary Application token root-authority boundary

**Source**  
Section 78 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
An ordinary Application token **MUST NOT** authorise Identity migration, root-key rotation or recovery-authority change.

**Classification**  
Security boundary; Application token; Identity migration; root key; recovery authority; prohibition.

---

## REM-14-121 — Independent installation continuity

**Source**  
Section 79 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
After one Application installation is revoked, other installations **MAY** remain active if separately authorised.

**Classification**  
Security boundary; Application installation; revocation; separate authorisation; permission.

---

## REM-14-122 — Installation revocation does not affect root authority

**Source**  
Section 79 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Revocation of one Application installation **MUST NOT** affect root Identity authority.

**Classification**  
Security boundary; installation revocation; root Identity authority; prohibition.

---

## REM-14-123 — Replay rejection or safe deduplication

**Source**  
Section 80 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A previously valid authorisation message, Event or token replayed outside its valid context **MUST** be rejected or safely deduplicated.

**Classification**  
Security boundary; replay attack; authorisation message; Event; token; rejection; deduplication.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Distinct claim, evidence, failure and lifecycle effects remain separately traceable. Closely related effects remain consolidated only where the source supplies one shared condition.

---

# Non-normative material accounting

Illustrative badge and report values, plugfest scenarios, actor labels and example failure inputs remain explicitly non-normative or contextual. They create no independent protocol requirement.

---

# Open-question and provisional accounting

Sections 76–80 contain no explicit open design question and no explicit provisional marker.

No badge design, registry operator, expiry duration, certification authority, penalty procedure or implementation technology is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 76–80.
- Every normative effect and explicit illustrative item in those sections remains represented or accounted for.

## Numbering verification

- Previous endpoint: `REM-14-117`.
- Current range: `REM-14-118` through `REM-14-123`.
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
