# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 36 — Non-authoritative Test Import

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines an optional non-authoritative test import and the prohibitions that prevent test state from being mistaken for active or canonical service.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 78 and verified REM-06 entries `REM-06-499` through `REM-06-504`.

Illustrative inspection capabilities remain non-normative.

---

# 3. Requirements

---

## REL-MIG-454

### Title

Destination May Offer Non-authoritative Test Import

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** offer a non-authoritative test import.

### Rationale

Test import allows compatibility assessment without moving operational authority.

### Source

- REM-06-499
- `design-notes/06-migration-and-portability-model.md`, Section 78

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-455

### Title

Test Import Cannot Publish Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A non-authoritative test import **MUST NOT** publish records.

### Rationale

Publication would expose test state as live content and undermine its non-authoritative status.

### Source

- REM-06-501
- `design-notes/06-migration-and-portability-model.md`, Section 78

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-456

### Title

Test Import Cannot Accept Canonical Writes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A non-authoritative test import **MUST NOT** accept canonical writes.

### Rationale

Canonical write acceptance would create competing authority before activation.

### Source

- REM-06-502
- `design-notes/06-migration-and-portability-model.md`, Section 78

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-457

### Title

Test Import Cannot Change Identity Resolution

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A non-authoritative test import **MUST NOT** change Identity resolution.

### Rationale

Resolution must continue identifying the current authoritative provider during testing.

### Source

- REM-06-503
- `design-notes/06-migration-and-portability-model.md`, Section 78

### Related Invariants

- CI-01
- CI-07
- AI-04

---

## REL-MIG-458

### Title

Test Import Cannot Appear Active

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A non-authoritative test import **MUST NOT** appear as the active Provider.

### Rationale

Clear representation prevents users and applications from mistaking test state for operational authority.

### Source

- REM-06-504
- `design-notes/06-migration-and-portability-model.md`, Section 78

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-500 — Test-import inspection

Record rendering, unsupported schemas, media availability, application compatibility and storage usage remain **non-normative examples** of possible inspection capabilities. They generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-499`–`REM-06-504`.
- All six entries are represented or explicitly accounted for.
- Section 79 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-453`.
- Current range: `REL-MIG-454`–`REL-MIG-458`.
- The five identifiers are continuous and unique.

### Normative-strength verification

- Test-import offering retains `MAY`.
- Publication, canonical writes, resolution change and active-provider appearance retain `MUST NOT`.
- Inspection capabilities remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The example entry remains outside normative numbering.

---

# Editorial Review Notes

Part 36 permits useful pre-migration testing while preventing test state from publishing, writing canonically, changing resolution or appearing operationally active.

This part is ready for founder review and later canonical assembly.
