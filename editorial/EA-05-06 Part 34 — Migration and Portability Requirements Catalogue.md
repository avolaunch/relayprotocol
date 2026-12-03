# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 34 — User Experience and Migration Disclosures

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines ordinary-user understandability and the migration consequences that should be shown without requiring protocol-internal knowledge.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 76 and verified REM-06 entries `REM-06-479` through `REM-06-488`.

---

# 3. Requirements

---

## REL-MIG-434

### Title

Migration Must Be Understandable

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration **MUST** be understandable to ordinary users.

### Rationale

Users must be able to make migration decisions without specialist protocol knowledge.

### Source

- REM-06-479
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-12
- AI-01

---

## REL-MIG-435

### Title

Show What Is Moving

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown what is moving during migration.

### Rationale

Included-scope disclosure makes the authorised transfer understandable.

### Source

- REM-06-480
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-12
- AI-01

---

## REL-MIG-436

### Title

Show What Is Not Moving

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown what is not moving during migration.

### Rationale

Exclusion disclosure prevents partial transfer from appearing complete.

### Source

- REM-06-481
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-437

### Title

Show Service-interruption Status

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown whether service will be interrupted.

### Rationale

Interruption status allows the user to plan for operational impact.

### Source

- REM-06-482
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-438

### Title

Show Application-connectivity Status

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown whether applications will remain connected.

### Rationale

Connectivity status identifies application continuity or reconnection consequences.

### Source

- REM-06-483
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-439

### Title

Show Private-data Support

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown whether private data is supported by the Destination Provider.

### Rationale

Private-data capability materially affects whether protected state can move and remain usable.

### Source

- REM-06-484
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-440

### Title

Show Incompatible Records

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown whether any records are incompatible.

### Rationale

Compatibility disclosure prevents unsupported state from being hidden within a general success claim.

### Source

- REM-06-485
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-441

### Title

Show Source-provider Retention

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown what the Source Provider will retain after migration.

### Rationale

Retention disclosure makes residual source state visible before completion.

### Source

- REM-06-486
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-442

### Title

Show Destination Activation Time

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown when the Destination Provider becomes active.

### Rationale

Activation timing communicates when operational authority changes.

### Source

- REM-06-487
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-443

### Title

Commit-hash Knowledge Is Not Required

**Level:** Compliance

**Normative Keyword:** **SHOULD NOT**

### Statement

The user **SHOULD NOT** need to understand commit hashes in order to migrate safely.

### Rationale

The interface must translate integrity state into understandable consequences rather than expose protocol internals as a usability prerequisite.

### Source

- REM-06-488
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-07
- CI-12

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-479`–`REM-06-488`.
- All ten entries are represented.
- Section 77 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-433`.
- Current range: `REL-MIG-434`–`REL-MIG-443`.
- The ten identifiers are continuous and unique.

### Normative-strength verification

- Ordinary-user understandability retains `MUST`.
- User disclosures retain `SHOULD`.
- Commit-hash knowledge retains `SHOULD NOT` as a migration prerequisite.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 34 makes migration scope, compatibility, continuity, retention and activation understandable without requiring ordinary users to interpret commit hashes.

This part is ready for founder review and later canonical assembly.
