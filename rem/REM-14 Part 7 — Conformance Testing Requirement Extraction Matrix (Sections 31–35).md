# REM-14 Part 7 — Conformance Testing Requirement Extraction Matrix (Sections 31–35)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 31–35 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-067`.

---

## Extraction scope

This part covers invalid signatures, unknown Schema and field preservation, deletion integrity and fork detection.

Requirement identifiers continue at `REM-14-068`.

---

## REM-14-068 — Invalid signature rejection

**Source**  
Section 31 defines or requires the associated conformance outcome.

**Requirement**  
An implementation **MUST** reject a Commit containing altered content, a wrong key, a revoked key or an invalid signature without advancing the Repository Head.

**Classification**  
Repository conformance; Commit; signature; wrong key; revoked key; Repository Head; rejection.

---

## REM-14-069 — Unknown-Schema round trip

**Source**  
Section 32 defines or requires the associated conformance outcome.

**Requirement**  
A Provider **MUST** be able to export, import, migrate and serve again a valid Record stored under an unknown Schema.

**Classification**  
Repository conformance; unknown Schema; export; import; migration; serving.

---

## REM-14-070 — Unknown-Schema Record preservation

**Source**  
Section 32 defines or requires the associated conformance outcome.

**Requirement**  
A valid Record stored under an unknown Schema **MUST** retain its Record URI, Schema, content, extensions, Blobs, provenance and visibility across export, import, migration and subsequent serving.

**Classification**  
Repository conformance; unknown Schema; Record URI; extensions; Blob; provenance; visibility.

---

## REM-14-071 — Unknown extension-field preservation

**Source**  
Section 33 defines or requires the associated conformance outcome.

**Requirement**  
Unknown namespaced extensions **MUST** survive unchanged when a Client updates a supported field, unless the extensions are separately modified with authority.

**Classification**  
Repository conformance; unknown extension; Client update; authority; round trip.

---

## REM-14-072 — Deletion integrity outcomes

**Source**  
Section 34 defines or requires the associated conformance outcome.

**Requirement**  
When a Record is deleted and content erasure is requested, the implementation **MUST** stop serving active content, retain required Tombstone metadata, preserve Record-identifier non-reuse and retain verification evidence according to profile.

**Classification**  
Repository conformance; deletion; content erasure; Tombstone; identifier non-reuse; verification evidence; profile.

---

## REM-14-073 — Repository fork detection

**Source**  
Section 35 defines or requires the associated conformance outcome.

**Requirement**  
When two Commits are submitted with the same predecessor, the system **MUST** detect the fork and **MUST NOT** present both branches as one linear canonical history.

**Classification**  
Repository conformance; Commit fork; predecessor; canonical history; prohibition.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Each test precondition remains attached to its required observable outcome. Distinct rejection, preservation and continuity effects remain separately traceable where they carry independent conformance consequences.

---

# Non-normative material accounting

Sections 31–35 define test scenarios and expected outcomes. Scenario labels, fixture versions, actor names and procedural sequencing remain contextual and create no additional protocol requirement.

---

# Open-question and provisional accounting

Sections 31–35 contain no explicit open design question and no explicit provisional marker.

No wire format, algorithm, fixture representation, storage design or implementation architecture is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 31–35.
- Every required observable outcome in those sections remains represented.

## Numbering verification

- Previous endpoint: `REM-14-067`.
- Current range: `REM-14-068` through `REM-14-073`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- All source “must”, “must not” and “may” effects retain **MUST**, **MUST NOT** and **MAY**.
- Conditional test preconditions remain explicit.
- No test scenario is promoted beyond its source scope.

## Non-normative verification

- Scenario actors and fixture details remain contextual.
- No example value becomes mandatory.

## Editorial verification

- Required rejection, preservation, continuity and verification outcomes remain independently traceable.
- Canonical state and authority boundaries retain their source meaning.
