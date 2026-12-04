# REM-10 Part 12 — Event and Synchronisation Requirement Extraction Matrix (Sections 56–60)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 56–60 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-167`.

---

## Extraction scope

This part covers Commit-based Synchronisation, Change Sets, Snapshots, Snapshot-plus-delta Synchronisation and partial Snapshots.

Requirement identifiers continue at `REM-10-168`.

---

## REM-10-168 — Commit-based Synchronisation contexts are non-normative

**Source**  
Section 56 lists Mirrors, backups, migrations, local-first devices and full-Repository clients as suitable contexts for Commit-based Synchronisation.

**Requirement**  
**Non-normative Context:** Commit-based Synchronisation may be suitable for Mirrors, backups, migrations, local-first devices and full-Repository clients.

**Classification**  
Non-normative; Commit-based Synchronisation; suitable consumers.

---

## REM-10-169 — Commit-based Synchronisation preservation

**Source**  
Section 56 states that Commit-based Synchronisation preserves four named properties.

**Requirement**  
Commit-based Synchronisation MUST preserve:

1. atomic operations;
2. Commit order;
3. Repository integrity; and
4. exact state progression.

**Classification**  
Commit-based Synchronisation; preservation; canonical progression.

---

## REM-10-170 — Feed-reader Synchronisation alternative

**Source**  
Section 56 states that a simple feed reader may instead use filtered Record Events and current-Record retrieval.

**Requirement**  
A simple feed reader MAY use filtered Record Events and current canonical Record retrieval instead of Commit-based Synchronisation.

**Classification**  
Feed reader; Event-assisted Synchronisation; permission.

---

## REM-10-171 — Change Set definition

**Source**  
Section 57 defines a Change Set as the collection of canonical changes required to move a consumer between two verified Repository states.

**Requirement**  
A Change Set MUST be treated as the collection of canonical changes required to move a consumer from one verified Repository state to another.

**Classification**  
Change Set; verified Repository states; core definition.

---

## REM-10-172 — Change Set JSON is non-normative

**Source**  
Section 57 provides an illustrative Change Set containing Repository, starting head, ending head and ordered Commit identifiers.

**Requirement**  
**Non-normative Example:** a Change Set may identify its Repository, starting Repository Head, ending Repository Head and included Commits.

**Classification**  
Non-normative; illustrative Change Set; serialisation.

---

## REM-10-173 — Change Set Commit ordering

**Source**  
Section 57: “A Change Set must preserve commit ordering.”

**Requirement**  
A Change Set MUST preserve Commit ordering.

**Classification**  
Change Set; Commit order; mandatory preservation.

---

## REM-10-174 — Snapshot definition

**Source**  
Section 58 defines a Snapshot as a consistent representation of Repository state at one Repository Head.

**Requirement**  
A Snapshot MUST be a consistent representation of Repository state at one declared Repository Head.

**Classification**  
Snapshot; Repository state; consistency.

---

## REM-10-175 — Snapshot contents

**Source**  
Section 58 states that a Snapshot may contain seven named categories.

**Requirement**  
A Snapshot MAY contain:

1. Repository metadata;
2. current Records;
3. Tombstones;
4. State Root;
5. Blob manifest;
6. relevant Schemas; and
7. verification proof.

**Classification**  
Snapshot; permitted contents; Repository state.

---

## REM-10-176 — Snapshot uses are non-normative context

**Source**  
Section 58 lists initial Synchronisation, recovery, migration and large-client bootstrapping as Snapshot uses.

**Requirement**  
**Non-normative Context:** Snapshots may support initial Synchronisation, recovery, migration or large-client bootstrapping.

**Classification**  
Non-normative; Snapshot; operational uses.

---

## REM-10-177 — Snapshot-plus-delta example is non-normative

**Source**  
Section 59 illustrates retrieving a Snapshot at one head, retrieving subsequent Commits and verifying the resulting head.

**Requirement**  
**Non-normative Example:** Snapshot-plus-delta Synchronisation may retrieve a Snapshot at a verified head, retrieve subsequent Commits and verify the resulting Repository Head.

**Classification**  
Non-normative; Snapshot plus delta; Synchronisation sequence.

---

## REM-10-178 — Snapshot bootstrapping rationale is non-normative

**Source**  
Section 59 states that Snapshot-plus-delta prevents a new client from replaying an entire long Repository history.

**Requirement**  
**Non-normative Rationale:** Snapshot-plus-delta Synchronisation can avoid requiring a new client to replay an entire long Repository history.

**Classification**  
Non-normative; Snapshot bootstrapping; efficiency rationale.

---

## REM-10-179 — Partial Snapshot scopes

**Source**  
Section 60 states that a consumer may request a Snapshot limited to five named scopes.

**Requirement**  
A consumer MAY request a Snapshot limited to:

1. public Records;
2. one collection;
3. one date range;
4. Records authorised under a Permission Grant; or
5. metadata only.

**Classification**  
Partial Snapshot; consumer request; permitted scope.

---

## REM-10-180 — Snapshot scope declaration

**Source**  
Section 60: “The snapshot must clearly declare its scope.”

**Requirement**  
A Snapshot MUST clearly declare its scope.

**Classification**  
Snapshot; scope declaration; mandatory clarity.

---

## REM-10-181 — Partial Snapshot completeness boundary

**Source**  
Section 60: “A partial snapshot must not be presented as the complete repository state.”

**Requirement**  
A partial Snapshot MUST NOT be presented as the complete Repository state.

**Classification**  
Partial Snapshot; completeness claim; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 56–60; Section 61 and later Snapshot-verification requirements are excluded.
- Suitable consumers, JSON, Snapshot uses, Snapshot-plus-delta steps and efficiency effects remain non-normative.
- No Change Set encoding, Snapshot format or partial-scope query syntax is selected.

## Numbering verification

- Previous endpoint: `REM-10-167`.
- Current range: `REM-10-168` through `REM-10-181`.
- Fourteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All four Commit-preservation properties, seven Snapshot contents and five partial scopes remain represented.
- Change Set ordering and Snapshot completeness remain independently traceable.

## Normative-language verification

- Commit-based Synchronisation preserves atomicity, order, integrity and progression.
- Feed-reader alternatives remain permitted.
- Change Sets move between verified states and preserve Commit ordering.
- Snapshot contents and partial scopes remain permissions.
- Scope declaration remains mandatory and partial state cannot be presented as complete.

## Non-normative verification

- No literal head, Commit range, JSON field, Snapshot representation or query language is standardised.

## Editorial verification

- Events and current-Record retrieval remain suitable for simple feed clients without weakening full Commit Synchronisation.
- Snapshot consistency remains bound to one declared Repository Head.
- Partial Snapshot claims remain visibly scoped.
