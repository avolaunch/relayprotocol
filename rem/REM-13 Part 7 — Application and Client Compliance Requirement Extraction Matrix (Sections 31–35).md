# REM-13 Part 7 — Application and Client Compliance Requirement Extraction Matrix (Sections 31–35)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 31–35 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-092`.

---

## Extraction scope

This part covers Record restoration, unsupported-Schema handling, preserve-only support, unknown-field preservation and round-trip safety.

Requirement identifiers continue at `REM-13-093`.

---

## REM-13-093 — Restoration as a new canonical operation

**Source**  
Section 31 requires restoration, when supported, to be treated as a new canonical operation.

**Requirement**  
If Record restoration is supported, an Application **MUST** treat restoration as a new canonical operation.

**Classification**  
Record restoration; canonical operation; conditional requirement.

---

## REM-13-094 — Historical deletion-event preservation

**Source**  
Section 31 prohibits restoration from erasing the historical deletion event.

**Requirement**  
An Application **MUST NOT** erase the historical deletion Event when restoring a Record.

**Classification**  
Record restoration; deletion Event; history; prohibition.

---

## REM-13-095 — Unsupported-Schema handling

**Source**  
Section 32 lists required behaviour when an Application encounters an unsupported Schema.

**Requirement**  
An Application encountering an unsupported Schema **MUST**:

1. preserve the Record;
2. avoid destructive editing;
3. display safe metadata where possible;
4. explain that the format is unsupported; and
5. offer an appropriate compatible Application where available.

**Classification**  
Unsupported Schema; Record preservation; safe metadata; compatible Application.

---

## REM-13-096 — No silent reduced-format conversion

**Source**  
Section 32 prohibits silently converting an unsupported Record into a reduced format.

**Requirement**  
An Application **MUST NOT** silently convert an unsupported Record into a reduced format.

**Classification**  
Unsupported Schema; reduced format; conversion; prohibition.

---

## REM-13-097 — Preserve-only support obligations

**Source**  
Section 33 lists information an Application claiming preserve-only support must preserve.

**Requirement**  
An Application claiming preserve-only support **MUST** preserve:

1. Record URI;
2. Schema;
3. content;
4. extensions;
5. Blob references;
6. provenance;
7. visibility; and
8. version metadata.

**Classification**  
Preserve-only support; Record URI; Schema; content; extensions; Blob; provenance; visibility; version.

---

## REM-13-098 — No render or edit obligation for preserve-only support

**Source**  
Section 33 states that preserve-only support need not render or edit the Record.

**Requirement**  
An Application claiming preserve-only support **MUST NOT** be required to render or edit the preserved Record merely to satisfy preserve-only support.

**Classification**  
Preserve-only support; rendering; editing; limitation.

---

## REM-13-099 — Unknown valid extension-field preservation

**Source**  
Section 34 requires preservation of unknown valid extension fields when editing otherwise supported Records.

**Requirement**  
When editing a Record it otherwise supports, an Application **MUST** preserve unknown valid extension fields.

**Classification**  
Unknown field; extension; Record editing; preservation; validity qualification.

---

## REM-13-100 — No stripping another Application's fields

**Source**  
Section 34 prohibits parsing, rewriting and saving a Record in a way that strips fields belonging to another Application.

**Requirement**  
An Application **MUST NOT** parse, rewrite and save a Record in a manner that strips fields belonging to another Application.

**Classification**  
Unknown field; cross-Application preservation; Record rewrite; prohibition.

---

## REM-13-101 — Round-trip safety test

**Source**  
Section 35 recommends that a compliant editing Application pass a five-step round-trip test.

**Requirement**  
A compliant Editing Application **SHOULD** pass a round-trip test that:

1. retrieves a Record containing known and unknown fields;
2. modifies a supported field;
3. submits an update;
4. preserves all unknown fields that remain valid; and
5. retains the same Record URI and Schema.

**Classification**  
Round-trip safety; Editing Application; unknown field; Record URI; Schema; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 31–35; Section 36 and later extension-Schema requirements are excluded.
- Restoration is mandatory only when supported.
- Unsupported-Schema metadata and compatible-Application actions retain “where possible” and “where available” qualifications.
- No restoration mechanism, metadata set, compatible-Application discovery process or round-trip test harness is selected.

## Numbering verification

- Previous endpoint: `REM-13-092`.
- Current range: `REM-13-093` through `REM-13-101`.
- Nine identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five unsupported-Schema actions, eight preserve-only fields and five round-trip steps remain represented.
- Preserve-only storage obligations remain separate from rendering and editing capabilities.

## Normative-language verification

- Restoration remains conditional on support but preserves deletion history.
- Unsupported Records remain preserved and protected from destructive or silent reduced conversion.
- Preserve-only support imposes no rendering or editing obligation.
- Unknown-field preservation is limited to valid extension fields.
- Round-trip testing retains SHOULD strength.

## Non-normative verification

- No example payload, field name, renderer, editor or test implementation is made normative.

## Editorial verification

- “Otherwise supports” remains attached to unknown-field preservation.
- “That remain valid” remains attached to round-trip preservation.
- Record URI and Schema stability remain explicit in the round-trip test.
