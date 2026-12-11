# REM-14 Part 14 — Conformance Testing Requirement Extraction Matrix (Sections 66–70)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 66–70 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-107`.

---

## Extraction scope

This part covers read-only Mirror routing and Blob integrity, location, restricted access and deletion.

Requirement identifiers continue at `REM-14-108`.

---

## REM-14-108 — No canonical writes to read-only Mirror

**Source**  
Section 66 defines the associated conformance condition or expected outcome.

**Requirement**  
When resolution identifies a canonical write Provider and a read-only Mirror, the Client **MUST NOT** submit canonical writes to the Mirror.

**Classification**  
Resolver conformance; canonical write Provider; read-only Mirror; Client; prohibition.

---

## REM-14-109 — Transferred Blob integrity verification

**Source**  
Section 67 defines the associated conformance condition or expected outcome.

**Requirement**  
A receiver **MUST** verify the declared cryptographic hash of a transferred Blob.

**Classification**  
Blob conformance; transfer; receiver; cryptographic hash; integrity.

---

## REM-14-110 — Blob identity across location change

**Source**  
Section 68 defines the associated conformance condition or expected outcome.

**Requirement**  
When a Blob moves to a new storage endpoint, its Blob Identifier and the referencing Record URI **MUST** remain unchanged.

**Classification**  
Blob conformance; storage endpoint; Blob Identifier; Record URI; stability.

---

## REM-14-111 — Restricted Blob access remains authority-bound

**Source**  
Section 69 defines the associated conformance condition or expected outcome.

**Requirement**  
An unauthorised Client **MUST** be denied access to a restricted Blob even when it knows the storage URL; knowledge of that URL **MUST NOT** be treated as authority.

**Classification**  
Blob conformance; restricted Blob; unauthorised Client; storage URL; authority; denial.

---

## REM-14-112 — Referenced Blob deletion boundary

**Source**  
Section 70 defines the associated conformance condition or expected outcome.

**Requirement**  
A Blob referenced by two Records **MUST NOT** be physically deleted while one valid reference remains.

**Classification**  
Blob conformance; physical deletion; Record reference; valid reference; prohibition.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Related test effects remain consolidated where they share one source condition and remain separate where they establish independently verifiable outcomes.

---

# Non-normative material accounting

Sections 66–70 define test conditions and expected outcomes. Provider labels, cursor values, revision numbers, actor labels and procedural order remain contextual and create no additional requirement.

---

# Open-question and provisional accounting

Sections 66–70 contain no explicit open design question and no explicit provisional marker.

No retention duration, cryptographic algorithm, resolution policy, Blob transport, Schema registry or conversion format is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 66–70.
- Every required observable outcome in those sections remains represented.

## Numbering verification

- Previous endpoint: `REM-14-107`.
- Current range: `REM-14-108` through `REM-14-112`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- All source mandatory and prohibited outcomes retain **MUST** and **MUST NOT**.
- Scenario conditions and failure predicates remain explicit.
- No example value becomes a protocol-wide default.

## Non-normative verification

- Scenario labels and values remain contextual.
- No implementation mechanism is promoted from a test fixture.

## Editorial verification

- Integrity, authority, continuity and verifiability boundaries retain their source meaning.
- Cross-model terminology remains aligned with the canonical terminology map.
