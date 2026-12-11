# REM-15 Part 13 — Governance and Evolution Requirement Extraction Matrix (Sections 61–65)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 61–65 of `design-notes/15-governance-and-evolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-15 sequence from `REM-15-143`.

---

## Extraction scope

This part covers implementation evidence, independence, public review, objection records and protocol-version identification.

Requirement identifiers continue at `REM-15-144`.

---

## REM-15-144 — Implementation evidence for major additions

**Source**  
Section 61 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Major technical additions **SHOULD** normally require at least two independent implementations or one implementation and one independent prototype, interoperability testing and draft conformance tests.

**Classification**  
Decision process; implementation evidence; prototype; interoperability; conformance.

---

## REM-15-145 — Independent implementation definition

**Source**  
Section 62 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Two implementations **MUST** be treated as independent only when they are not merely deployments of the same codebase, controlled by one organisation, dependent on one hidden proprietary service or sharing the same unreviewed internal library for the tested feature.

**Classification**  
Independent implementation; codebase; organisation; proprietary service; internal library.

---

## REM-15-146 — Honest diversity assessment

**Source**  
Section 62 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Shared open libraries **MUST NOT** automatically eliminate independence, but implementation diversity **SHOULD** be assessed honestly.

**Classification**  
Independent implementation; open library; diversity; assessment.

---

## REM-15-147 — Public proposal review period

**Source**  
Section 63 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Substantive proposals **SHOULD** remain publicly reviewable for a defined minimum period.

**Classification**  
Decision process; proposal; public review; minimum period.

---

## REM-15-148 — Category-specific review period

**Source**  
Section 63 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
A public review period **MAY** vary by change category.

**Classification**  
Decision process; public review; change category; permission.

---

## REM-15-149 — Emergency restricted review and later transparency

**Source**  
Section 63 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
A Security Emergency **MAY** initially use restricted review but **MUST** receive later transparent review.

**Classification**  
Decision process; Security Emergency; restricted review; transparent review.

---

## REM-15-150 — Published objection record

**Source**  
Section 64 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Serious unresolved objections **SHOULD** be published with the final decision to preserve minority reasoning, future reconsideration, implementation warnings and institutional accountability.

**Classification**  
Decision process; objection; final decision; minority; reconsideration; warning; accountability.

---

## REM-15-151 — Protocol-version components

**Source**  
Section 65 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Official Relay versions **SHOULD** identify a major version, minor version and revision or errata level.

**Classification**  
Versioning; major; minor; revision; errata.

---

## REM-15-152 — Version example is non-normative

**Source**  
Section 65 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
**Non-normative Example:** an official version may be written as “Relay Protocol 1.2.3”.

**Classification**  
Non-normative; version; illustrative value.

---

## REM-15-153 — Versioning scheme remains unresolved

**Source**  
Section 65 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
**Non-normative Open Question:** the exact Relay versioning scheme remains unresolved.

**Classification**  
Non-normative; open question; versioning scheme.

---

# Consolidation and de-duplication record

No duplicate requirement was merged. Review, decision, versioning and namespace effects remain separately traceable.

---

# Non-normative material accounting

Candidate mechanisms, literal versions and examples remain explicitly non-normative.

---

# Open-question and provisional accounting

Open questions remain visibly marked and unresolved. No threshold, duration or naming convention is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 61–65.
- Every normative effect and explicit example or open question remains represented.

## Numbering verification

- Previous endpoint: `REM-15-143`.
- Current range: `REM-15-144` through `REM-15-153`.
- The sequence is continuous and unique.

## Traceability verification

- Every entry names its source section.
- All five source sections are represented.
- The design note remains authoritative.

## Normative-language verification

- Mandatory, recommended, prohibited and permissive effects retain their source strength.
- Conditions and feasibility qualifications remain explicit.

## Non-normative verification

- Examples and open questions remain outside unsupported normative promotion.

## Editorial verification

- Review, approval, versioning and namespace authority retain constitutional continuity boundaries.
