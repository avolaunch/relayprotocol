# REM-14 Part 10 — Conformance Testing Requirement Extraction Matrix (Sections 46–50)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 46–50 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-085`.

---

## Extraction scope

This part covers full and incremental migration, write freeze, source deactivation and destination integrity verification.

Requirement identifiers continue at `REM-14-086`.

---

## REM-14-086 — Full migration preservation

**Source**  
Section 46 defines or requires the associated conformance outcome.

**Requirement**  
A full migration from one Provider to another **MUST** preserve the Relay Identifier, Repository Identifier, Record URIs, Commit history, Repository Head, supported Permission Grants, Relationships, unknown Schemas and Blobs.

**Classification**  
Migration conformance; Provider replacement; Relay Identifier; Repository Identifier; Record URI; Commit history; Repository Head; Permission Grant; Relationship; Schema; Blob.

---

## REM-14-087 — Incremental migration outcomes

**Source**  
Section 47 defines or requires the associated conformance outcome.

**Requirement**  
When a Repository continues receiving valid Commits after the initial snapshot, migration **MUST** transfer the snapshot and later Commits, perform final synchronisation, agree on one final Repository Head and avoid missing changes.

**Classification**  
Migration conformance; incremental migration; snapshot; Commit; final synchronisation; Repository Head.

---

## REM-14-088 — Controlled write-freeze outcomes

**Source**  
Section 48 defines or requires the associated conformance outcome.

**Requirement**  
During a controlled cutover write freeze, the test **MUST** verify that no untracked source writes occur, the destination Provider does not accept canonical writes before activation and queued writes are handled explicitly.

**Classification**  
Migration conformance; cutover; write freeze; source write; destination activation; queued write.

---

## REM-14-089 — Source deactivation outcomes

**Source**  
Section 49 defines or requires the associated conformance outcome.

**Requirement**  
After cutover, the source Provider **MUST** stop accepting canonical writes, source tokens **MUST** fail for writes, the source Provider **MAY** expose signed migration information and the destination Provider **MUST** be current through resolution.

**Classification**  
Migration conformance; cutover; source deactivation; token; signed migration information; destination Provider; resolution.

---

## REM-14-090 — Destination migration verification

**Source**  
Section 50 defines or requires the associated conformance outcome.

**Requirement**  
The destination Provider **MUST** independently verify the Identity Document chain, Commit chain, state root, Records, Tombstones, Blobs and final Repository Head.

**Classification**  
Migration conformance; destination Provider; Identity Document; Commit chain; state root; Record; Tombstone; Blob; Repository Head.

---

## REM-14-091 — Activation failure on critical verification failure

**Source**  
Section 50 defines or requires the associated conformance outcome.

**Requirement**  
Destination activation **MUST** fail if critical migration verification fails.

**Classification**  
Migration conformance; activation; verification failure; prohibition.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Each test precondition remains attached to its required observable outcome. Distinct rejection, preservation and continuity effects remain separately traceable where they carry independent conformance consequences.

---

# Non-normative material accounting

Sections 46–50 define test scenarios and expected outcomes. Scenario labels, fixture versions, actor names and procedural sequencing remain contextual and create no additional protocol requirement.

---

# Open-question and provisional accounting

Sections 46–50 contain no explicit open design question and no explicit provisional marker.

No wire format, algorithm, fixture representation, storage design or implementation architecture is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 46–50.
- Every required observable outcome in those sections remains represented.

## Numbering verification

- Previous endpoint: `REM-14-085`.
- Current range: `REM-14-086` through `REM-14-091`.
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
