# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 25 — Residual Source Data and Deletion

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines residual Source Provider data disclosure, qualified deletion and destination-repository protection.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 58–59 and verified REM-06 entries `REM-06-360` through `REM-06-369`.

Illustrative retention reasons establish neither an independent retention right nor an override of applicable policy or law.

---

# 3. Requirements

---

## REL-MIG-323

### Title

Disclose What Residual Data Remains

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed of what residual data remains with the Source Provider.

### Rationale

Scope disclosure lets the user understand which migrated data still exists at the former provider.

### Source

- REM-06-361
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-324

### Title

Disclose Why Residual Data Remains

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed why residual data remains with the Source Provider.

### Rationale

Purpose disclosure makes retention accountable to a stated policy, obligation or operational reason.

### Source

- REM-06-362
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-325

### Title

Disclose Residual Retention Duration

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed how long residual data is expected to remain with the Source Provider.

### Rationale

A retention period prevents residual copies from being treated as indefinitely retained without notice.

### Source

- REM-06-363
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-326

### Title

Disclose Residual-data Accessibility

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed whether residual Source Provider data remains accessible.

### Rationale

Accessibility status identifies whether retained data remains exposed to operational access.

### Source

- REM-06-364
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-327

### Title

Disclose Residual-data Encryption

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed whether residual Source Provider data is encrypted.

### Rationale

Encryption disclosure communicates a material protection applied to retained data.

### Source

- REM-06-365
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-328

### Title

Disclose Expected Deletion Time

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed when deletion of residual Source Provider data is expected.

### Rationale

The expected deletion time makes residual retention and eventual removal auditable to the user.

### Source

- REM-06-366
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-329

### Title

Delete Residual Operational Copies Where Permitted And Requested

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Where permitted and requested, the Source Provider **SHOULD** delete residual operational copies after migration completion, expiry of the rollback window, Controller verification and fulfilment of applicable legal obligations.

### Rationale

The deletion duty minimises former-provider copies while retaining every source condition and legal qualification.

### Source

- REM-06-367
- `design-notes/06-migration-and-portability-model.md`, Section 59

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-330

### Title

Source Deletion Cannot Delete Destination Repository

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Deletion of Source Provider copies **MUST NOT** delete or invalidate the Destination Provider repository.

### Rationale

Source cleanup must remain isolated from the canonical repository now operated by the destination.

### Source

- REM-06-368
- `design-notes/06-migration-and-portability-model.md`, Section 59

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-331

### Title

Minimal Migration And Audit Metadata May Be Retained

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

The Source Provider **MAY** retain minimal migration and audit metadata where necessary.

### Rationale

Necessary minimal metadata supports accountability without authorising broad continued retention of operational copies.

### Source

- REM-06-369
- `design-notes/06-migration-and-portability-model.md`, Section 59

### Related Invariants

- CI-04
- CI-05
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-360 — Residual-retention reasons

Rollback policy, user-selected backup, legal retention, billing dispute, security investigation and technical deletion delay remain **non-normative examples**. They create no independent retention right, do not override applicable policy or law and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-360`–`REM-06-369`.
- All ten entries are represented or explicitly accounted for.
- Section 60 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-322`.
- Current range: `REL-MIG-323`–`REL-MIG-331`.
- The nine identifiers are continuous and unique.

### Normative-strength verification

- Residual-data disclosures retain `MUST`.
- Source deletion retains `SHOULD` and all policy, request, lifecycle and legal conditions.
- Destination-repository protection retains `MUST NOT`.
- Minimal necessary metadata retention retains `MAY`.
- Retention reasons remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example reasons remain outside normative numbering.

---

# Editorial Review Notes

Part 25 makes residual source data transparent and conditionally deletable while preventing source cleanup from affecting the destination repository.

This part is ready for founder review and later canonical assembly.
