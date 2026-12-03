# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 27 — Migration Audit Trail

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the recommended migration audit events and the boundary between private operational detail and verifiable migration outcome.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 61 and verified REM-06 entries `REM-06-385` through `REM-06-397`.

Audit-detail privacy does not weaken the recommended verifiability of migration existence and outcome.

---

# 3. Requirements

---

## REL-MIG-347

### Title

Preserve Migration-requested Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that migration was requested.

### Rationale

The event records the start of the migration audit lifecycle.

### Source

- REM-06-385
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-348

### Title

Preserve Migration-authorised Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that migration was authorised.

### Rationale

The event records the authority decision permitting transfer.

### Source

- REM-06-386
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-349

### Title

Preserve Export-produced Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the migration export was produced.

### Rationale

The event records creation of the transfer artefact used by the destination.

### Source

- REM-06-387
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-350

### Title

Preserve Destination-verified Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the Destination Provider was verified.

### Rationale

The event records completion of destination verification before authority transition.

### Source

- REM-06-388
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-351

### Title

Preserve Write-freeze-started Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the write freeze started.

### Rationale

The event identifies the point at which final-cutover write restrictions began.

### Source

- REM-06-389
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-352

### Title

Preserve Final-head-agreed Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the final Repository Head was agreed.

### Rationale

The event records the canonical history boundary accepted for activation.

### Source

- REM-06-390
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-353

### Title

Preserve Identity-document-updated Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the Identity Document was updated.

### Rationale

The event records publication of the resolution state used for destination discovery.

### Source

- REM-06-391
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-01
- CI-07
- AI-04

---

## REL-MIG-354

### Title

Preserve Destination-activated Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the Destination Provider was activated.

### Rationale

The event records when destination operational authority became effective.

### Source

- REM-06-392
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-355

### Title

Preserve Source-deactivated Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the Source Provider was deactivated.

### Rationale

The event records termination of source operational authority.

### Source

- REM-06-393
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-356

### Title

Preserve Migration-completed Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that migration was completed.

### Rationale

The event closes the principal migration lifecycle in the audit trail.

### Source

- REM-06-394
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-357

### Title

Preserve Residual-deletion-confirmed Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that residual-data deletion was confirmed.

### Rationale

The event records completion of source-data cleanup where deletion occurs.

### Source

- REM-06-395
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-MIG-358

### Title

Sensitive Operational Details May Remain Private

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

Sensitive operational details of the migration audit trail **MAY** remain private.

### Rationale

The permission protects sensitive implementation detail without making the migration itself unverifiable.

### Source

- REM-06-396
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-359

### Title

Migration Existence And Outcome Remain Verifiable

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The existence and outcome of a migration **SHOULD** remain verifiable even where sensitive operational details remain private.

### Rationale

Privacy of operational detail must not prevent verification that migration occurred or what outcome it produced.

### Source

- REM-06-397
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- CI-12
- AI-04

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-385`–`REM-06-397`.
- All thirteen entries are represented.
- Section 62 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-346`.
- Current range: `REL-MIG-347`–`REL-MIG-359`.
- The thirteen identifiers are continuous and unique.

### Normative-strength verification

- Audit-event preservation and outcome verifiability retain `SHOULD`.
- Sensitive-detail privacy retains `MAY`.
- Privacy does not weaken the verification qualification.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section. Each independently verifiable audit event remains separately catalogued.

---

# Editorial Review Notes

Part 27 provides lifecycle traceability while allowing sensitive operational detail to remain private without obscuring migration existence or outcome.

This part is ready for founder review and later canonical assembly.
