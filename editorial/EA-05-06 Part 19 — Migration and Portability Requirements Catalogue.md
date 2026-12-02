# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 19 — Recovery Export and Backup Provider

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines user-held recovery exports, protection of private recovery content and the authority boundary for independent backup providers.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 46–47 and verified REM-06 entries `REM-06-297` through `REM-06-303`.

Recovery-export storage options remain non-normative alternatives and establish no required provider or architecture.

---

# 3. Requirements

---

## REL-MIG-265

### Title

Periodically Updated User Recovery Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Users **SHOULD** be able to maintain a periodically updated recovery export.

### Rationale

A current user-controlled copy reduces dependence on source-provider availability and cooperation.

### Source

- REM-06-297
- `design-notes/06-migration-and-portability-model.md`, Section 46

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-266

### Title

Private Recovery Export Requires Encryption

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A recovery export **MUST** be encrypted where it contains restricted or private information.

### Rationale

Portability and recovery must not expose protected information in user-held or independently stored copies.

### Source

- REM-06-299
- `design-notes/06-migration-and-portability-model.md`, Section 46

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-267

### Title

Independent Backup-provider Authorisation

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

A user **MAY** authorise an independent backup provider to maintain a continuously updated replica.

### Rationale

User-authorised replication provides a current recovery source without automatically transferring active-provider authority.

### Source

- REM-06-300
- `design-notes/06-migration-and-portability-model.md`, Section 47

### Related Invariants

- CI-03
- CI-12
- AI-01

---

## REL-MIG-268

### Title

Backup Replica Content Within Approved Scope

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An authorised backup provider **MAY** receive repository commits, encrypted blobs, Identity Document history and migration metadata within its approved scope.

### Rationale

The permitted content supports restoration while the scope qualification limits replication to authorised state.

### Source

- REM-06-301
- `design-notes/06-migration-and-portability-model.md`, Section 47

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-MIG-269

### Title

Backup Provider Lacks Automatic Active Authority

**Level:** Authority

**Normative Keyword:** **SHOULD NOT**

### Statement

An independent backup provider **SHOULD NOT** automatically have authority to serve as the active provider.

### Rationale

Possession of a replica is distinct from authority to operate as the identity's active provider.

### Source

- REM-06-302
- `design-notes/06-migration-and-portability-model.md`, Section 47

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-270

### Title

Backup Activation Requires Controller Or Recovery Authority

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Activation of a backup provider **MUST** require Controller or Recovery Authority approval.

### Rationale

Explicit approval prevents replicated state from conferring operational authority by possession alone.

### Source

- REM-06-303
- `design-notes/06-migration-and-portability-model.md`, Section 47

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-298 — Recovery-export storage options

A user device, user-chosen cloud storage, backup provider, encrypted distributed storage and trusted custodians remain **non-normative alternative examples**. They establish no required storage provider or architecture and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-297`–`REM-06-303`.
- All seven entries are represented or explicitly accounted for.
- Section 48 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-264`.
- Current range: `REL-MIG-265`–`REL-MIG-270`.
- The six identifiers are continuous and unique.

### Normative-strength verification

- User recovery-export capability retains `SHOULD`.
- Encryption and backup activation retain `MUST`.
- Backup authorisation and scoped replica content retain `MAY`.
- Lack of automatic active authority retains `SHOULD NOT`.
- Storage alternatives remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Storage examples remain outside normative numbering.

---

# Editorial Review Notes

Part 19 supports independently held recovery state while protecting private content and separating replica possession from active-provider authority.

This part is ready for founder review and later canonical assembly.
