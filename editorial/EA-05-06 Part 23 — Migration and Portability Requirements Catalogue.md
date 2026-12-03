# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 23 — Rollback and Cutover Rollback Window

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines pre-completion rollback, post-activation return semantics and the single-writer controls required during an optional cutover rollback window.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 54–55 and verified REM-06 entries `REM-06-340` through `REM-06-350`.

Illustrative rollback reasons remain non-normative and do not form an exhaustive trigger list.

---

# 3. Requirements

---

## REL-MIG-304

### Title

Rollback Before Final Completion

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration **MAY** be rolled back before final completion.

### Rationale

Rollback provides a bounded recovery path while migration has not yet reached final completion.

### Source

- REM-06-340
- `design-notes/06-migration-and-portability-model.md`, Section 54

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-305

### Title

Pre-activation Rollback Normally Restores Source Authority

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

Before activation, rollback **SHOULD** normally return full operational authority to the Source Provider.

### Rationale

Before destination activation, restoring source authority returns the system to its prior operational state while preserving the source qualification “normally”.

### Source

- REM-06-342
- `design-notes/06-migration-and-portability-model.md`, Section 54

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-306

### Title

Post-activation Return Is Another Migration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

After activation, a return to the Source Provider **MUST** be treated as another migration unless a defined cutover rollback window remains active.

### Rationale

Activation changes operational authority; reversing that change requires a new migration lifecycle except within an explicitly bounded rollback window.

### Source

- REM-06-343
- `design-notes/06-migration-and-portability-model.md`, Section 54

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-307

### Title

Optional Limited Rollback Window

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** support a limited rollback window.

### Rationale

A bounded window permits controlled reversal without redefining every post-activation return as ordinary rollback.

### Source

- REM-06-344
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-308

### Title

Source Retains Read-only Replica During Rollback Window

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

During a cutover rollback window, the Source Provider **MUST** retain only a read-only replica for rollback purposes.

### Rationale

Read-only source state preserves rollback capability without creating a second authoritative writer.

### Source

- REM-06-345
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-309

### Title

Destination Remains Authoritative During Rollback Window

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

During a cutover rollback window, the Destination Provider **MUST** remain operationally authoritative.

### Rationale

One authoritative provider prevents rollback preparation from creating a split-brain state.

### Source

- REM-06-346
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-310

### Title

Track New Commits During Rollback Window

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

During a cutover rollback window, new commits **MUST** be tracked for possible rollback transfer.

### Rationale

Tracking preserves destination-side changes that must accompany an authorised reverse transfer.

### Source

- REM-06-347
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-311

### Title

Transfer Destination Commits Back For Rollback

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Rollback during an active cutover rollback window **MUST** transfer applicable Destination Provider commits back to the Source Provider.

### Rationale

Reverse transfer prevents valid post-activation history from being lost when authority returns to the source.

### Source

- REM-06-348
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-312

### Title

Update Identity Document For Rollback

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Rollback to the Source Provider **MUST** update the Identity Document again to reflect the resulting service authority.

### Rationale

Resolution must identify the provider that becomes operationally authoritative after rollback.

### Source

- REM-06-349
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-313

### Title

Rollback Cannot Permit Concurrent Authoritative Writes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The rollback mechanism **MUST NOT** allow the Source Provider and Destination Provider to accept authoritative writes concurrently.

### Rationale

Concurrent authoritative writes would create the split-brain condition rollback controls are required to avoid.

### Source

- REM-06-350
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-341 — Rollback reasons

Failed verification, Destination Provider outage, unsupported data, Controller cancellation, security concern and incomplete blob transfer remain **non-normative examples**. They are not an exhaustive rollback-trigger list and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-340`–`REM-06-350`.
- All eleven entries are represented or explicitly accounted for.
- Section 56 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-303`.
- Current range: `REL-MIG-304`–`REL-MIG-313`.
- The ten identifiers are continuous and unique.

### Normative-strength verification

- Rollback and rollback-window availability retain `MAY`.
- Pre-activation restoration retains `SHOULD normally`.
- Post-activation lifecycle, window controls, reverse transfer and resolution update retain `MUST`.
- Concurrent authoritative writes retain `MUST NOT`.
- Rollback reasons remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example reasons remain outside normative numbering.

---

# Editorial Review Notes

Part 23 permits bounded rollback while maintaining one authoritative writer, preserving post-activation commits and updating identity resolution when authority returns to the source.

This part is ready for founder review and later canonical assembly.
