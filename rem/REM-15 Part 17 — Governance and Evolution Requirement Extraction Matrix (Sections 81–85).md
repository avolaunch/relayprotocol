# REM-15 Part 17 — Governance and Evolution Requirement Extraction Matrix (Sections 81–85)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 81–85 of `design-notes/15-governance-and-evolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-15 sequence from `REM-15-180`.

---

## Extraction scope

This part covers core Schema proposals, versioning and deprecation and conformance-suite openness and change control.

Requirement identifiers continue at `REM-15-181`.

---

## REM-15-181 — Core Schema proposal contents

**Source**  
Section 81 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
A core Schema proposal **SHOULD** include an interoperability use case, at least two intended implementations, privacy analysis, lifecycle rules, versioning and migration plans, sample and invalid Records and conformance fixtures.

**Classification**  
Core Schema; proposal; interoperability; implementation; privacy; lifecycle; versioning; migration; Record; fixture.

---

## REM-15-182 — New identifier for breaking Schema semantics

**Source**  
Section 82 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
A breaking semantic change **MUST** require a new major Schema Identifier.

**Classification**  
Core Schema; breaking change; semantics; Schema Identifier.

---

## REM-15-183 — Historical Schema validity

**Source**  
Section 82 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Old Schema versions **MUST** remain valid and preservable.

**Classification**  
Core Schema; old version; validity; preservation.

---

## REM-15-184 — Core Schema deprecation contents

**Source**  
Section 83 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Core Schema deprecation **SHOULD** provide a reason, replacement, migration guidance, continued preservation requirement, historical verification support and expected support timeline.

**Classification**  
Core Schema; deprecation; reason; replacement; migration; preservation; verification; support.

---

## REM-15-185 — Open conformance suite

**Source**  
Section 84 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
The official conformance suite **MUST** be openly reviewable, independently runnable, versioned, linked to specification requirements and reproducible.

**Classification**  
Conformance governance; test suite; open review; independence; version; traceability; reproducibility.

---

## REM-15-186 — No secret normative test

**Source**  
Section 85 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
A normative test **MUST NOT** be added secretly.

**Classification**  
Conformance governance; normative test; secrecy; prohibition.

---

## REM-15-187 — Test-change documentation

**Source**  
Section 85 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
A test change **SHOULD** identify its specification requirement, expected behaviour, affected profiles, compatibility impact and reason.

**Classification**  
Conformance governance; test change; specification; behaviour; profile; compatibility; reason.

---

# Consolidation and de-duplication record

No duplicate requirement was merged. Namespace, Schema, security and open-implementation effects remain separately traceable.

---

# Non-normative material accounting

Examples and open legal questions remain explicitly non-normative.

---

# Open-question and provisional accounting

Open questions remain unresolved. No legal structure, certifier, algorithm or governance operator is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 81–85.
- Every normative effect and explicit example or open question remains represented.

## Numbering verification

- Previous endpoint: `REM-15-180`.
- Current range: `REM-15-181` through `REM-15-187`.
- The sequence is continuous and unique.

## Traceability verification

- Every entry names its source section.
- All five source sections are represented.
- The design note remains authoritative.

## Normative-language verification

- Mandatory, recommended, prohibited and permissive effects retain their source strength.
- Conditions and accountability qualifications remain explicit.

## Non-normative verification

- Examples and unresolved legal questions remain outside unsupported normative promotion.

## Editorial verification

- Constitutional continuity, independent implementation and open governance remain preserved.
