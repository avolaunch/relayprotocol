# REM-14 Part 11 — Conformance Testing Requirement Extraction Matrix (Sections 51–55)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 51–55 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-091`.

---

## Extraction scope

This part covers unknown-Schema migration, failed and emergency migration, split-brain handling and stable Event identity.

Requirement identifiers continue at `REM-14-092`.

---

## REM-14-092 — Unknown-Schema migration preservation

**Source**  
Section 51 defines the associated conformance condition or expected outcome.

**Requirement**  
A destination Provider **MUST** preserve Records unknown to it even when it cannot render them.

**Classification**  
Migration conformance; unknown Schema; destination Provider; Record preservation; rendering.

---

## REM-14-093 — Corrupted-transfer migration failure

**Source**  
Section 52 defines the associated conformance condition or expected outcome.

**Requirement**  
When a Blob or Commit is corrupted during transfer, the destination **MUST** detect the failure, refuse activation, preserve the source as authoritative and report the precise failure.

**Classification**  
Migration conformance; Blob; Commit; corruption; activation refusal; source authority; failure report.

---

## REM-14-094 — Emergency migration outcomes

**Source**  
Section 53 defines the associated conformance condition or expected outcome.

**Requirement**  
When the source Provider is unavailable and restoration uses a recovery export at an older verified Head, the destination Provider **MUST** preserve the Relay Identifier, disclose the recovered Head, disclose the missing Commit range and publish a valid recovery Identity Document.

**Classification**  
Migration conformance; emergency migration; recovery export; Relay Identifier; Repository Head; Commit gap; recovery Identity Document.

---

## REM-14-095 — Split-brain resolution requirements

**Source**  
Section 54 defines the associated conformance condition or expected outcome.

**Requirement**  
When source and destination Providers accept conflicting Commits, the implementation **MUST** detect the fork, suspend ordinary linear synchronisation, require explicit resolution and preserve branch evidence.

**Classification**  
Migration conformance; split brain; conflicting Commit; fork; synchronisation; resolution; branch evidence.

---

## REM-14-096 — Stable Event Identifier across retry

**Source**  
Section 55 defines the associated conformance condition or expected outcome.

**Requirement**  
When a failed Event delivery attempt is retried, the Event Identifier **MUST** remain unchanged.

**Classification**  
Event conformance; delivery retry; Event Identifier; stability.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Related test effects remain consolidated where they share one source condition and remain separate where they establish independently verifiable outcomes.

---

# Non-normative material accounting

Sections 51–55 define test conditions and expected outcomes. Provider labels, cursor values, revision numbers, actor labels and procedural order remain contextual and create no additional requirement.

---

# Open-question and provisional accounting

Sections 51–55 contain no explicit open design question and no explicit provisional marker.

No retention duration, cryptographic algorithm, resolution policy, Blob transport, Schema registry or conversion format is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 51–55.
- Every required observable outcome in those sections remains represented.

## Numbering verification

- Previous endpoint: `REM-14-091`.
- Current range: `REM-14-092` through `REM-14-096`.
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
