# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 21 — Provider Disappearance and Identity-document Recovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines provider-independent resolution recovery when a provider disappears, while preserving the unresolved choice of replacement-publication mechanism.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 50 and verified REM-06 entries `REM-06-319` through `REM-06-322`.

Candidate publication mechanisms remain non-normative examples. The precise authority and resolution mechanism remains an explicit Open Design Issue.

---

# 3. Requirements

---

## REL-MIG-286

### Title

Resolution Cannot Depend Permanently On A Provider

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Identity resolution **MUST NOT** depend permanently on a provider that may disappear.

### Rationale

Permanent provider dependence would allow provider disappearance to terminate identity continuity and block authorised recovery.

### Source

- REM-06-319
- `design-notes/06-migration-and-portability-model.md`, Section 50

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-287

### Title

Authority Path For Replacement Identity Document

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** provide an authority path through which a valid Controller can publish a replacement Identity Document.

### Rationale

An independent authorised publication path allows identity resolution to recover when the former provider can no longer publish or serve current state.

### Source

- REM-06-320
- `design-notes/06-migration-and-portability-model.md`, Section 50

### Related Invariants

- CI-01
- CI-03
- AI-01

---

# 4. Non-Normative and Open-Issue Accounting

## REM-06-321 — Replacement-publication mechanisms

A Controller-owned domain, decentralised identifier resolution, independent identity registry, replicated signed document log and Recovery Authority publication remain **non-normative examples**. None is promoted into a settled protocol mechanism and no catalogue identifier is generated.

## REM-06-322 — Replacement-publication mechanism

**Open Design Issue:** determine the precise authority and resolution mechanism through which a valid Controller can publish a replacement Identity Document after provider disappearance.

This issue remains unresolved. `REL-MIG-287` standardises the required capability, not its mechanism.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-319`–`REM-06-322`.
- All four entries are represented or explicitly accounted for.
- Section 51 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-285`.
- Current range: `REL-MIG-286`–`REL-MIG-287`.
- The two identifiers are continuous and unique.

### Normative-strength verification

- Permanent provider dependence retains `MUST NOT`.
- Replacement-publication capability retains `MUST`.
- Candidate mechanisms remain non-normative.
- The precise mechanism remains an explicit unresolved Open Design Issue.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Examples and the unresolved mechanism remain outside normative numbering.

---

# Editorial Review Notes

Part 21 requires recoverable, provider-independent identity resolution without prematurely selecting among the design note's candidate replacement-publication mechanisms.

This part is ready for founder review and later canonical assembly, subject to the preserved Open Design Issue.
