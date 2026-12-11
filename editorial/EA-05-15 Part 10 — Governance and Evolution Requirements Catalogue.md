# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 10 — Schema, Deprecation and High-Impact Change Categories

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines schema, deprecation and high-impact change categories requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-15-117–128`.

---

# 3. Requirements

---

## REL-GOV-112

### Title

Reserved core Schema proposal

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A proposal **MAY** introduce a new Schema under the reserved Relay namespace.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-117
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-113

### Title

Minimal Core test for new Schema

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A new Schema under the reserved Relay namespace **MUST** satisfy the Minimal Core test.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-118
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-114

### Title

Deprecation preservation duties

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Deprecation **MUST** discourage future use while preserving historical verification, migration, export and a documented replacement path.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-119
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-115

### Title

Deprecation is not immediate removal

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Deprecation **MUST NOT** be treated as immediate removal.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-120
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-116

### Title

Breaking Change definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Breaking Change **MUST** be treated as a change that makes previously compliant implementations or objects incompatible without adaptation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-121
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-117

### Title

Breaking Change safeguards

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Breaking Change **MUST** require strong justification, a migration plan, a long transition, dual support where feasible and an elevated approval threshold.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-122
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-118

### Title

Security Emergency definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Security Emergency **MUST** address an active severe vulnerability.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-123
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-119

### Title

Accelerated emergency procedure constraints

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A Security Emergency **MAY** use accelerated procedures while preserving accountability, limited scope, later public review, rollback or revision and constitutional constraints.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-124
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-120

### Title

No emergency governance shortcut

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Emergency authority **MUST NOT** become a general shortcut around governance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-125
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-121

### Title

Constitutional Amendment definition

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Constitutional Amendment **MUST** be treated as a change to foundational guarantees or governance structure.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-126
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-122

### Title

Highest amendment scrutiny

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Constitutional Amendment **MUST** receive the highest level of scrutiny and approval.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-127
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-12

---

## REL-GOV-123

### Title

Presumptive rejection of weakening proposal

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A proposal intended primarily to weaken portability or Controller authority **SHOULD** be presumptively rejected.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-128
- `design-notes/15-governance-and-evolution-model.md`, Sections 46–50

### Related Invariants

- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-117–128` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-15-117–128`.
- Numbering: `REL-GOV-112–123`.
- Normative entries: 12; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
