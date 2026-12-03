# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 37 — Provider Exit Plan

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the portability and recovery information that compliant Providers should publish before closure or insolvency creates an urgent exit.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 79 and verified REM-06 entries `REM-06-505` through `REM-06-512`.

---

# 3. Requirements

---

## REL-MIG-459

### Title

Publish Standard-export Availability

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining standard-export availability.

### Rationale

Advance export disclosure lets users assess whether repository state can be recovered through a standard format.

### Source

- REM-06-505
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-460

### Title

Publish Migration-api Availability

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining migration-API availability.

### Rationale

API disclosure identifies whether interoperable migration can be initiated before provider failure.

### Source

- REM-06-506
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-461

### Title

Publish Backup Options

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining available backup options.

### Rationale

Backup disclosure identifies independent state sources available if ordinary migration becomes impossible.

### Source

- REM-06-507
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-462

### Title

Publish Closure Notice Period

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining the notice period before closure.

### Rationale

Notice-period disclosure communicates the time users should expect for an orderly exit.

### Source

- REM-06-508
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-463

### Title

Publish Unpaid-account Handling

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining how unpaid accounts are handled.

### Rationale

Account-status policy must not remain unknown until a user needs to recover or migrate state.

### Source

- REM-06-509
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-464

### Title

Publish Residual-data Deletion Handling

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining residual-data deletion.

### Rationale

Deletion disclosure communicates how former-provider copies will be handled after exit.

### Source

- REM-06-510
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-465

### Title

Publish Emergency-access Procedure

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining its emergency-access procedure.

### Rationale

Emergency procedure disclosure provides a known path for access or recovery during provider failure.

### Source

- REM-06-511
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-466

### Title

Portability Cannot First Be Discovered At Insolvency

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Provider insolvency **MUST NOT** be the first time users can discover whether their repository is portable.

### Rationale

Portability must be knowable and testable before the provider is unable to assist.

### Source

- REM-06-512
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-505`–`REM-06-512`.
- All eight entries are represented.
- Section 80 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-458`.
- Current range: `REL-MIG-459`–`REL-MIG-466`.
- The eight identifiers are continuous and unique.

### Normative-strength verification

- Exit-plan disclosures retain `SHOULD`.
- Insolvency-as-first-discovery retains `MUST NOT`.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 37 makes practical portability, backup, closure and emergency-access arrangements discoverable before Provider insolvency or shutdown creates an urgent migration.

This part is ready for founder review and later canonical assembly.
