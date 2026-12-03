# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 33 — Transfer Performance and Checkpoints

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines recommended large-transfer capabilities and the distinction between verified checkpoint progress and completed migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 74–75 and verified REM-06 entries `REM-06-468` through `REM-06-478`.

Illustrative checkpoint fields remain non-normative and do not establish a final checkpoint schema.

---

# 3. Requirements

---

## REL-MIG-424

### Title

Support Resumable Transfers

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support resumable migration transfers.

### Rationale

Resumability prevents transient interruption from discarding verified transfer progress.

### Source

- REM-06-468
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-425

### Title

Support Chunked Blob Transfer

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support chunked blob transfer.

### Rationale

Chunking allows large blobs to transfer and resume in bounded units.

### Source

- REM-06-469
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-426

### Title

Support Deduplication

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support deduplication during migration.

### Rationale

Deduplication reduces redundant transfer without changing logical migrated state.

### Source

- REM-06-470
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-427

### Title

Support Parallel Verification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support parallel migration verification.

### Rationale

Parallel verification improves throughput while retaining item-level integrity checks.

### Source

- REM-06-471
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-428

### Title

Support Compression

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support compression during migration transfer.

### Rationale

Compression can reduce transfer volume without weakening verification of restored state.

### Source

- REM-06-472
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-429

### Title

Support Incremental Commits

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support incremental commits during migration.

### Rationale

Incremental commit transfer allows progress to follow repository changes without restarting the full migration.

### Source

- REM-06-473
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-430

### Title

Support Transfer Checkpoints

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support migration transfer checkpoints.

### Rationale

Checkpoints record verified progress from which interrupted transfer can resume.

### Source

- REM-06-474
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-431

### Title

Network Failure Should Not Restart Large Migration

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

A failed network connection **SHOULD NOT** require a multi-terabyte migration to restart from the beginning.

### Rationale

Large migrations must tolerate interruption without losing all prior verified progress.

### Source

- REM-06-475
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-432

### Title

Destination May Record Verified Checkpoints

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** record verified migration checkpoints.

### Rationale

Verified checkpoints provide attributable intermediate state for resumable transfer.

### Source

- REM-06-476
- `design-notes/06-migration-and-portability-model.md`, Section 75

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-433

### Title

Checkpoint Cannot Be Mistaken For Completion

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A migration checkpoint **MUST NOT** be treated as evidence that migration is complete.

### Rationale

Intermediate verified progress does not establish completion, activation or full migrated scope.

### Source

- REM-06-478
- `design-notes/06-migration-and-portability-model.md`, Section 75

### Related Invariants

- CI-03
- CI-07
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-477 — Transfer checkpoint content

Migration identifier, last verified commit, verified-blob count, remaining-blob count and update time remain **non-normative example fields**. They establish no final checkpoint schema and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-468`–`REM-06-478`.
- All eleven entries are represented or explicitly accounted for.
- Section 76 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-423`.
- Current range: `REL-MIG-424`–`REL-MIG-433`.
- The ten identifiers are continuous and unique.

### Normative-strength verification

- Performance capabilities retain `SHOULD`; restart-from-beginning behaviour retains `SHOULD NOT`.
- Checkpoint recording retains `MAY`.
- Checkpoint-as-completion treatment retains `MUST NOT`.
- Example checkpoint content remains non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The example entry remains outside normative numbering.

---

# Editorial Review Notes

Part 33 supports resumable, efficient large transfers while preventing intermediate checkpoint evidence from being represented as completed migration.

This part is ready for founder review and later canonical assembly.
