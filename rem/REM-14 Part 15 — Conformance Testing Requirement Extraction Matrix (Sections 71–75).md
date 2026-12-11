# REM-14 Part 15 — Conformance Testing Requirement Extraction Matrix (Sections 71–75)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 71–75 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-112`.

---

## Extraction scope

This part covers portable Blob encryption, Schema immutability and historical verification, Schema disappearance and lossy conversion.

Requirement identifiers continue at `REM-14-113`.

---

## REM-14-113 — Provider-only encryption migration failure

**Source**  
Section 71 defines the associated conformance condition or expected outcome.

**Requirement**  
A migration **MUST** fail conformance if the destination receives encrypted content that only the source Provider can decrypt and no valid portable decryption path exists.

**Classification**  
Blob conformance; encryption; migration; source Provider; destination; portable decryption; failure.

---

## REM-14-114 — Schema revision immutability

**Source**  
Section 72 defines the associated conformance condition or expected outcome.

**Requirement**  
The same Schema identifier and revision **MUST NOT** resolve to materially different signed definitions.

**Classification**  
Schema conformance; identifier; revision; signed definition; immutability; prohibition.

---

## REM-14-115 — Historical Schema validity

**Source**  
Section 73 defines the associated conformance condition or expected outcome.

**Requirement**  
A Record created under one Schema revision **MUST** remain valid after a later revision is published.

**Classification**  
Schema conformance; Record; historical Schema; revision; validity.

---

## REM-14-116 — Schema-disappearance verification continuity

**Source**  
Section 74 defines the associated conformance condition or expected outcome.

**Requirement**  
When the original Schema Publisher is unavailable, a Record **MUST** remain verifiable using a bundled Schema copy, registry Mirror, content-addressed Schema or another valid preservation path.

**Classification**  
Schema conformance; Schema Publisher; Record verification; bundled Schema; registry Mirror; content address; preservation.

---

## REM-14-117 — Lossy conversion disclosure

**Source**  
Section 75 defines the associated conformance condition or expected outcome.

**Requirement**  
When a conversion removes fields, the implementation **MUST** disclose the omitted fields, information loss, source Record, conversion tool and user approval.

**Classification**  
Schema conformance; lossy conversion; omitted field; information loss; source Record; tool; user approval; disclosure.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Related test effects remain consolidated where they share one source condition and remain separate where they establish independently verifiable outcomes.

---

# Non-normative material accounting

Sections 71–75 define test conditions and expected outcomes. Provider labels, cursor values, revision numbers, actor labels and procedural order remain contextual and create no additional requirement.

---

# Open-question and provisional accounting

Sections 71–75 contain no explicit open design question and no explicit provisional marker.

No retention duration, cryptographic algorithm, resolution policy, Blob transport, Schema registry or conversion format is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 71–75.
- Every required observable outcome in those sections remains represented.

## Numbering verification

- Previous endpoint: `REM-14-112`.
- Current range: `REM-14-113` through `REM-14-117`.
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
