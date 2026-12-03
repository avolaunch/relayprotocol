# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 38 — Provider Shutdown

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines recommended Provider shutdown conduct and ecosystem assistance for affected users.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 80 and verified REM-06 entries `REM-06-513` through `REM-06-521`.

Residual-data deletion retains the applicable-policy qualification, and transitional resolution is limited to a transition period.

---

# 3. Requirements

---

## REL-MIG-467

### Title

Notify Users Of Planned Shutdown

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** notify users.

### Rationale

Notice gives users time to export, back up or migrate before service ends.

### Source

- REM-06-513
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-468

### Title

Stop Accepting Long-term Commitments

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** stop accepting long-term commitments.

### Rationale

New long-term commitments would conflict with the known end of Provider service.

### Source

- REM-06-514
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-469

### Title

Provide Migration Tools

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** provide migration tools.

### Rationale

Available tooling enables an orderly user exit while the Provider can still participate.

### Source

- REM-06-515
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-470

### Title

Permit Bulk Transfer

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** permit bulk transfer.

### Rationale

Bulk transfer supports practical migration of complete repositories before closure.

### Source

- REM-06-516
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-471

### Title

Publish Signed Shutdown Status

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** publish signed shutdown status.

### Rationale

A signed status makes closure information attributable and verifiable.

### Source

- REM-06-517
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-472

### Title

Maintain Transitional Resolution Or Redirection

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** maintain resolution or redirection for a transition period.

### Rationale

Time-bounded transitional routing helps clients discover migrated services without making the former provider a permanent continuity dependency.

### Source

- REM-06-518
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-473

### Title

Support Recovery Exports

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** support recovery exports.

### Rationale

Recovery exports provide independently held state if ordinary migration cannot complete before closure.

### Source

- REM-06-519
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-474

### Title

Delete Residual Data According To Policy

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** delete residual data according to applicable policy.

### Rationale

Shutdown does not remove the governance conditions applicable to residual user data.

### Source

- REM-06-520
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-475

### Title

Permit Ecosystem Assistance

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** permit ecosystem services to assist users affected by Provider shutdown.

### Rationale

Ecosystem assistance can extend migration and recovery capacity when the shutting-down Provider is constrained.

### Source

- REM-06-521
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Qualification Accounting

- Transitional resolution or redirection remains limited to a transition period.
- Residual-data deletion remains governed by applicable policy.
- Ecosystem assistance does not itself transfer Controller or Recovery Authority.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-513`–`REM-06-521`.
- All nine entries are represented.
- Section 81 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-466`.
- Current range: `REL-MIG-467`–`REL-MIG-475`.
- The nine identifiers are continuous and unique.

### Normative-strength verification

- All shutdown actions and ecosystem assistance retain `SHOULD`.
- Transitional and policy qualifications remain explicit.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 38 supports an orderly Provider shutdown through notice, migration tooling, bulk transfer, signed status, transitional routing, recovery exports and policy-governed cleanup.

This part is ready for founder review and later canonical assembly.
