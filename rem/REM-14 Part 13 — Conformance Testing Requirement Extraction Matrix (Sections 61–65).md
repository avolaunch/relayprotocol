# REM-14 Part 13 — Conformance Testing Requirement Extraction Matrix (Sections 61–65)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 61–65 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-102`.

---

## Extraction scope

This part covers migration Event-stream boundaries and Resolver independence, freshness, conflict and Record URI behaviour.

Requirement identifiers continue at `REM-14-103`.

---

## REM-14-103 — Migration Event-stream boundary

**Source**  
Section 61 defines the associated conformance condition or expected outcome.

**Requirement**  
After migration, the source **MUST** expose a final boundary, the destination **MUST** begin from the migrated Head, historical Events **MUST NOT** be presented as new activity and the Client **MUST** be able to resume without duplication or gap.

**Classification**  
Event conformance; migration; source boundary; destination; Repository Head; historical Event; Client resumption.

---

## REM-14-104 — Independently verifiable Resolver result

**Source**  
Section 62 defines the associated conformance condition or expected outcome.

**Requirement**  
A Client **MUST** be able to verify a Resolver result containing the Identity Document, verification chain and service descriptors without blindly trusting the Resolver operator.

**Classification**  
Resolver conformance; Client; Identity Document; verification chain; service descriptor; independent verification.

---

## REM-14-105 — Stale Resolver result rejection

**Source**  
Section 63 defines the associated conformance condition or expected outcome.

**Requirement**  
When newer valid Identity evidence is available, a Client **MUST** reject a stale Resolver result containing an older Provider location.

**Classification**  
Resolver conformance; stale result; Provider location; Identity evidence; rejection.

---

## REM-14-106 — Resolver disagreement detection

**Source**  
Section 64 defines the associated conformance condition or expected outcome.

**Requirement**  
When two Resolvers return incompatible current Identity Documents, the Client **MUST** detect the conflict and **MUST NOT** select one arbitrarily.

**Classification**  
Resolver conformance; disagreement; Identity Document; Client; conflict detection; arbitrary selection.

---

## REM-14-107 — Record URI continuity after migration

**Source**  
Section 65 defines the associated conformance condition or expected outcome.

**Requirement**  
After Provider migration, the same Record URI **MUST** retrieve the Record from the new Provider.

**Classification**  
Resolver conformance; Record URI; Provider migration; Record retrieval; continuity.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Related test effects remain consolidated where they share one source condition and remain separate where they establish independently verifiable outcomes.

---

# Non-normative material accounting

Sections 61–65 define test conditions and expected outcomes. Provider labels, cursor values, revision numbers, actor labels and procedural order remain contextual and create no additional requirement.

---

# Open-question and provisional accounting

Sections 61–65 contain no explicit open design question and no explicit provisional marker.

No retention duration, cryptographic algorithm, resolution policy, Blob transport, Schema registry or conversion format is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 61–65.
- Every required observable outcome in those sections remains represented.

## Numbering verification

- Previous endpoint: `REM-14-102`.
- Current range: `REM-14-103` through `REM-14-107`.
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
