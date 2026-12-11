# REM-15 Part 25 — Governance and Evolution Requirement Extraction Matrix (Sections 121–125)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 121–125 of `design-notes/15-governance-and-evolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-15 sequence from `REM-15-262`.

---

## Extraction scope

This part covers reference divergence, capture, succession and initial non-compliant governance scenarios.

Requirement identifiers continue at `REM-15-263`.

---

## REM-15-263 — Reference-implementation divergence scenario

**Source**  
Section 121 defines the associated governance and evolution requirement.

**Requirement**  
**Non-normative Compliant Scenario:** when a reference server accepts a record form prohibited by the specification, governance treats the implementation as incorrect, fixes it and does not silently change the specification to match dominant code.

**Classification**  
Non-normative; compliant scenario; reference implementation; record; specification authority.

---

## REM-15-264 — Governance-capture attempt scenario

**Source**  
Section 122 defines the associated governance and evolution requirement.

**Requirement**  
**Non-normative Compliant Scenario:** a Provider consortium cannot remove operational migration through ordinary commercial voting when constitutional review identifies a violation of the Continuity Principle.

**Classification**  
Non-normative; compliant scenario; governance capture; Provider; migration; constitutional review; Continuity Principle.

---

## REM-15-265 — Stewardship-failure scenario

**Source**  
Section 123 defines the associated governance and evolution requirement.

**Requirement**  
**Non-normative Compliant Scenario:** replacement procedures transfer archives, rotate keys, preserve reserved-namespace records and recognise a successor through the required multi-stakeholder process while specifications and identifiers remain unchanged.

**Classification**  
Non-normative; compliant scenario; stewardship failure; archive; key rotation; namespace; succession; continuity.

---

## REM-15-266 — Vendor-defined standard is non-compliant

**Source**  
Section 124 defines the associated governance and evolution requirement.

**Requirement**  
**Non-normative Non-compliant Example:** a Provider cannot make modified implementation behaviour Relay-compliant merely by announcing it without a specification change.

**Classification**  
Non-normative; non-compliant example; Provider; implementation; compliance claim; specification change.

---

## REM-15-267 — Test-suite legislation is non-compliant

**Source**  
Section 125 defines the associated governance and evolution requirement.

**Requirement**  
**Non-normative Non-compliant Example:** a test maintainer cannot add normative conformance requirements without corresponding specification approval.

**Classification**  
Non-normative; non-compliant example; test maintainer; conformance; normative requirement; specification approval.

---

# Consolidation and de-duplication record

No duplicate requirement was merged. Distinct governance permissions, duties, prohibitions, examples and unresolved questions remain separately traceable.

---

# Non-normative material accounting

Illustrative scenarios and examples remain explicitly non-normative.

---

# Open-question and provisional accounting

Open questions remain unresolved. Provisional decisions remain marked as provisional and do not silently settle final governance design.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 121–125.
- Every normative effect and explicit scenario, open question or provisional decision remains represented.

## Numbering verification

- Previous endpoint: `REM-15-262`.
- Current range: `REM-15-263` through `REM-15-267`.
- The sequence is continuous and unique.

## Traceability verification

- Every entry names its source section.
- All source sections in this part are represented.
- The design note remains authoritative.

## Normative-language verification

- Mandatory, recommended, prohibited and permissive effects retain their source strength.
- Conditions, lists and accountability qualifications remain explicit.

## Non-normative verification

- Scenarios, examples and unresolved questions remain outside unsupported normative promotion.

## Editorial verification

- Constitutional continuity, independent implementation, replaceability and open governance remain preserved.
