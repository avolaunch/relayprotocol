# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 18 — Migration Without Source Cooperation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resilience expectations for migration when the Source Provider fails or refuses to cooperate.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 45 and verified REM-06 entries `REM-06-294` through `REM-06-296`.

The listed source-failure cases remain non-normative examples rather than an exhaustive trigger list.

---

# 3. Requirements

---

## REL-MIG-263

### Title

Portability Accounts For Source Failure Or Refusal

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A critical portability system **MUST** account for Source Provider failure or refusal.

### Rationale

Portability cannot depend exclusively on the continued availability and cooperation of the provider being left.

### Source

- REM-06-294
- `design-notes/06-migration-and-portability-model.md`, Section 45

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-264

### Title

Migration From Independent Export Or Replica Where Possible

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** support migration using the most recent independently held export or replica where possible.

### Rationale

An independently held copy provides a recovery path when current source state cannot be exported through provider cooperation.

### Source

- REM-06-296
- `design-notes/06-migration-and-portability-model.md`, Section 45

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-295 — Source-failure cases

Provider closure, insolvency, service outage, malicious lockout, lost infrastructure, refusal to export and legal restriction remain **non-normative examples**. They are not an exhaustive failure taxonomy and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-294`–`REM-06-296`.
- All three entries are represented or explicitly accounted for.
- Section 46 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-262`.
- Current range: `REL-MIG-263`–`REL-MIG-264`.
- The two identifiers are continuous and unique.

### Normative-strength verification

- Critical portability retains the mandatory duty to account for source failure or refusal.
- Independent-copy migration retains `SHOULD` and the qualification “where possible”.
- Failure cases remain explicitly non-normative and non-exhaustive.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The example cases remain outside normative numbering.

---

# Editorial Review Notes

Part 18 prevents source cooperation from becoming a single point of portability failure while retaining the feasibility qualification on recovery from independently held state.

This part is ready for founder review and later canonical assembly.
