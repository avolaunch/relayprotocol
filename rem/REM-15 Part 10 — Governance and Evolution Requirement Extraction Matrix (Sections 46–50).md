# REM-15 Part 10 — Governance and Evolution Requirement Extraction Matrix (Sections 46–50)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 46–50 of `design-notes/15-governance-and-evolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-15 sequence from `REM-15-116`.

---

## Extraction scope

This part covers core Schema additions, deprecation, breaking changes, security emergencies and constitutional amendments.

Requirement identifiers continue at `REM-15-117`.

---

## REM-15-117 — Reserved core Schema proposal

**Source**  
Section 46 defines the associated governance, authority or proposal requirement.

**Requirement**  
A proposal **MAY** introduce a new Schema under the reserved Relay namespace.

**Classification**  
Change category; core Schema; reserved namespace; proposal; permission.

---

## REM-15-118 — Minimal Core test for new Schema

**Source**  
Section 46 defines the associated governance, authority or proposal requirement.

**Requirement**  
A new Schema under the reserved Relay namespace **MUST** satisfy the Minimal Core test.

**Classification**  
Change category; core Schema; reserved namespace; Minimal Core test.

---

## REM-15-119 — Deprecation preservation duties

**Source**  
Section 47 defines the associated governance, authority or proposal requirement.

**Requirement**  
Deprecation **MUST** discourage future use while preserving historical verification, migration, export and a documented replacement path.

**Classification**  
Change category; deprecation; historical verification; migration; export; replacement path.

---

## REM-15-120 — Deprecation is not immediate removal

**Source**  
Section 47 defines the associated governance, authority or proposal requirement.

**Requirement**  
Deprecation **MUST NOT** be treated as immediate removal.

**Classification**  
Change category; deprecation; removal; prohibition.

---

## REM-15-121 — Breaking Change definition

**Source**  
Section 48 defines the associated governance, authority or proposal requirement.

**Requirement**  
A Breaking Change **MUST** be treated as a change that makes previously compliant implementations or objects incompatible without adaptation.

**Classification**  
Change category; Breaking Change; compliant implementation; object; incompatibility; adaptation.

---

## REM-15-122 — Breaking Change safeguards

**Source**  
Section 48 defines the associated governance, authority or proposal requirement.

**Requirement**  
A Breaking Change **MUST** require strong justification, a migration plan, a long transition, dual support where feasible and an elevated approval threshold.

**Classification**  
Change category; Breaking Change; justification; migration; transition; dual support; approval.

---

## REM-15-123 — Security Emergency definition

**Source**  
Section 49 defines the associated governance, authority or proposal requirement.

**Requirement**  
A Security Emergency **MUST** address an active severe vulnerability.

**Classification**  
Change category; Security Emergency; severe vulnerability.

---

## REM-15-124 — Accelerated emergency procedure constraints

**Source**  
Section 49 defines the associated governance, authority or proposal requirement.

**Requirement**  
A Security Emergency **MAY** use accelerated procedures while preserving accountability, limited scope, later public review, rollback or revision and constitutional constraints.

**Classification**  
Change category; Security Emergency; acceleration; accountability; scope; review; rollback; constitution; permission.

---

## REM-15-125 — No emergency governance shortcut

**Source**  
Section 49 defines the associated governance, authority or proposal requirement.

**Requirement**  
Emergency authority **MUST NOT** become a general shortcut around governance.

**Classification**  
Change category; Security Emergency; authority; governance shortcut; prohibition.

---

## REM-15-126 — Constitutional Amendment definition

**Source**  
Section 50 defines the associated governance, authority or proposal requirement.

**Requirement**  
A Constitutional Amendment **MUST** be treated as a change to foundational guarantees or governance structure.

**Classification**  
Change category; Constitutional Amendment; guarantee; governance structure.

---

## REM-15-127 — Highest amendment scrutiny

**Source**  
Section 50 defines the associated governance, authority or proposal requirement.

**Requirement**  
A Constitutional Amendment **MUST** receive the highest level of scrutiny and approval.

**Classification**  
Change category; Constitutional Amendment; scrutiny; approval.

---

## REM-15-128 — Presumptive rejection of weakening proposal

**Source**  
Section 50 defines the associated governance, authority or proposal requirement.

**Requirement**  
A proposal intended primarily to weaken portability or Controller authority **SHOULD** be presumptively rejected.

**Classification**  
Change category; Constitutional Amendment; portability; Controller authority; rejection.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part. Authority, proposal-state and change-category effects remain separately traceable.

---

# Non-normative material accounting

Entries explicitly marked non-normative remain illustrative or terminological and create no independent protocol requirement.

---

# Open-question and provisional accounting

Any provisional terminology remains visibly marked. No proposal process, council, implementation or approval mechanism is selected beyond the source.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 46–50.
- Every normative effect and explicit example remains represented or accounted for.

## Numbering verification

- Previous endpoint: `REM-15-116`.
- Current range: `REM-15-117` through `REM-15-128`.
- The sequence is continuous and unique.

## Traceability verification

- Every entry names its source section.
- All five source sections are represented.
- The design note remains authoritative.

## Normative-language verification

- Mandatory, recommended, prohibited and permissive effects retain their source strength.
- Definitions, conditions and versioning qualifications remain explicit.

## Non-normative verification

- Examples and provisional terminology remain outside ordinary normative promotion.

## Editorial verification

- Specification authority remains distinct from implementations, tests and precedent.
- Proposal states and change categories retain their source boundaries.
