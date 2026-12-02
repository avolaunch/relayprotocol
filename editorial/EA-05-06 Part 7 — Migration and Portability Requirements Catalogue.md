# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 7 — Active Repository Export and Migration Snapshots

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration from an actively changing repository and the integrity properties of the Migration Snapshot used as the destination baseline.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 19–20 and verified REM-06 entries `REM-06-142` through `REM-06-153`.

The example export-head notation is accounted for as non-normative. Section 21 and later blob-transfer requirements are deferred.

---

# 3. Requirements

---

## REL-MIG-123

### Title

Repository May Remain Writable During Initial Export

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A repository **MAY** continue receiving writes while the initial export is produced.

### Rationale

Allowing writes during initial export reduces disruption while later requirements preserve a precise snapshot boundary.

### Source

- REM-06-142
- `design-notes/06-migration-and-portability-model.md`, Section 19

### Related Invariants

- CI-03
- AI-04

---

## REL-MIG-124

### Title

Active-repository Export Represents A Specific Head

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Where a repository continues receiving writes during export, the export **MUST** represent a specific Repository Head.

### Rationale

A specific Repository Head gives the export an unambiguous historical boundary even while new writes continue.

### Source

- REM-06-143
- `design-notes/06-migration-and-portability-model.md`, Section 19

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-125

### Title

Post-export-head Commits Transfer During Final Synchronisation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every valid commit created after the initial export’s Repository Head **MUST** be transferred during final synchronisation.

### Rationale

Transferring every post-snapshot commit brings the Destination Provider from the initial export state to the final authoritative state.

### Source

- REM-06-145
- `design-notes/06-migration-and-portability-model.md`, Section 19

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-126

### Title

Ordered Migration Delta

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Source Provider **MUST** retain an ordered migration delta for commits created after the initial export head.

### Rationale

An ordered delta preserves commit order and prevents concurrent activity from being lost or applied ambiguously.

### Source

- REM-06-146
- `design-notes/06-migration-and-portability-model.md`, Section 19

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-127

### Title

Initial Export Creates A Migration Snapshot

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The initial export **MUST** create a Migration Snapshot.

### Rationale

A named Migration Snapshot creates a stable object for import, verification and later final synchronisation.

### Source

- REM-06-147
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-128

### Title

Snapshot State At A Defined Commit

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Migration Snapshot **MUST** contain the complete repository state represented by a defined commit.

### Rationale

Binding the snapshot to a defined commit makes its complete state and historical position explicit.

### Source

- REM-06-148
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-129

### Title

Snapshot Internal Consistency

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Migration Snapshot **MUST** be internally consistent.

### Rationale

Internal consistency prevents a snapshot from combining mutually incompatible repository components.

### Source

- REM-06-149
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-130

### Title

Snapshot Verifiability

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Migration Snapshot **MUST** be verifiable.

### Rationale

Verifiability allows the Destination Provider and independent verifiers to establish snapshot integrity.

### Source

- REM-06-150
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-131

### Title

Snapshot Linkage To Repository Head

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Migration Snapshot **MUST** be linked to a Repository Head.

### Rationale

Repository Head linkage connects snapshot state to the canonical commit chain.

### Source

- REM-06-151
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-132

### Title

Snapshot Reproducibility Where Required

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Where commit-history reproducibility is required, the Migration Snapshot **MUST** be reproducible from the included commit history.

### Rationale

Conditional reproducibility permits the included history to regenerate the snapshot wherever the migration profile requires that stronger property.

### Source

- REM-06-152
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-133

### Title

Snapshot Import Precedes Final Synchronisation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** import the Migration Snapshot before final synchronisation.

### Rationale

Importing the snapshot first establishes the baseline to which the final migration delta is applied.

### Source

- REM-06-153
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-144 — Initial export-head notation

The example content-hash notation remains **non-normative**. It generates no `REL-MIG` identifier and does not prescribe a final hash encoding.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-142`–`REM-06-153`.
- All twelve REM entries are represented or explicitly accounted for.
- Section 21 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-122`.
- Current range: `REL-MIG-123`–`REL-MIG-133`.
- The eleven identifiers are continuous and unique.

### Normative-strength verification

- Continued writes during initial export remain `MAY`.
- Repository Head, ordered delta, snapshot integrity and import ordering remain mandatory.
- The conditional reproducibility qualification remains intact.
- Example hash notation remains non-normative.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section.

---

# Editorial Review Notes

Part 7 permits low-disruption initial export without sacrificing a precise Repository Head, ordered migration delta or verifiable snapshot baseline.

This part is ready for founder review and later canonical assembly.

