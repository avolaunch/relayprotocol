# REM-14 Part 6 — Conformance Testing Requirement Extraction Matrix (Sections 26–30)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 26–30 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-058`.

---

## Extraction scope

This part covers Identity fork handling, Repository creation, Record lifecycle, stale-update conflict handling and atomic Commit rejection.

Requirement identifiers continue at `REM-14-059`.

---

## REM-14-059 — Identity fork response

**Source**  
Section 26 defines or requires the associated conformance outcome.

**Requirement**  
When two Identity Documents are published from the same predecessor, the implementation **MUST** detect the conflict, **MUST NOT** silently choose one, **MUST** expose a resolution-conflict state and **MUST** restrict high-authority actions where required.

**Classification**  
Identity conformance; Identity Document fork; conflict detection; resolution-conflict state; high-authority action.

---

## REM-14-060 — Repository creation artefacts

**Source**  
Section 27 defines or requires the associated conformance outcome.

**Requirement**  
A Repository creation test **MUST** create a Repository Identifier, Genesis Commit, initial Repository Head and association with the Relay Identity.

**Classification**  
Repository conformance; Repository creation; Repository Identifier; Genesis Commit; Repository Head; Relay Identity.

---

## REM-14-061 — Repository creation verification

**Source**  
Section 27 defines or requires the associated conformance outcome.

**Requirement**  
All identifiers and signatures produced by Repository creation **MUST** verify.

**Classification**  
Repository conformance; identifier verification; signature verification.

---

## REM-14-062 — Record lifecycle operations

**Source**  
Section 28 defines or requires the associated conformance outcome.

**Requirement**  
A Record lifecycle test **MUST** perform create, read, update, delete and restore operations.

**Classification**  
Repository conformance; Record lifecycle; create; read; update; delete; restore.

---

## REM-14-063 — Record lifecycle preservation

**Source**  
Section 28 defines or requires the associated conformance outcome.

**Requirement**  
Across the Record lifecycle, an implementation **MUST** preserve the stable Record URI, version history, Commit references, Tombstone requirements and authority evidence.

**Classification**  
Repository conformance; Record URI; version history; Commit; Tombstone; authority evidence.

---

## REM-14-064 — Stale-update conflict handling

**Source**  
Section 29 defines or requires the associated conformance outcome.

**Requirement**  
When an update targets a stale Record version, the implementation **MUST** reject the stale update or enter explicit conflict resolution.

**Classification**  
Repository conformance; stale update; rejection; conflict resolution.

---

## REM-14-065 — No silent stale overwrite

**Source**  
Section 29 defines or requires the associated conformance outcome.

**Requirement**  
A stale update **MUST NOT** silently overwrite a later Record version.

**Classification**  
Repository conformance; stale update; overwrite; prohibition.

---

## REM-14-066 — Atomic rejection of invalid Commit

**Source**  
Section 30 defines or requires the associated conformance outcome.

**Requirement**  
When one operation in a multi-operation Commit is invalid, the implementation **MUST** reject the entire Commit.

**Classification**  
Repository conformance; atomic Commit; invalid operation; rejection.

---

## REM-14-067 — No partial canonical state after atomic rejection

**Source**  
Section 30 defines or requires the associated conformance outcome.

**Requirement**  
A rejected multi-operation Commit **MUST NOT** leave partial canonical state.

**Classification**  
Repository conformance; atomicity; partial state; canonical state; prohibition.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Each test precondition remains attached to its required observable outcome. Distinct rejection, preservation and continuity effects remain separately traceable where they carry independent conformance consequences.

---

# Non-normative material accounting

Sections 26–30 define test scenarios and expected outcomes. Scenario labels, fixture versions, actor names and procedural sequencing remain contextual and create no additional protocol requirement.

---

# Open-question and provisional accounting

Sections 26–30 contain no explicit open design question and no explicit provisional marker.

No wire format, algorithm, fixture representation, storage design or implementation architecture is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 26–30.
- Every required observable outcome in those sections remains represented.

## Numbering verification

- Previous endpoint: `REM-14-058`.
- Current range: `REM-14-059` through `REM-14-067`.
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
