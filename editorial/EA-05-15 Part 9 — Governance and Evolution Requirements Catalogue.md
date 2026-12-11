# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 9 — Rejection and Change Categories

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines rejection and change categories requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-15-107–116`.

---

# 3. Requirements

---

## REL-GOV-103

### Title

Rejected proposal archive

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Rejected proposal **MUST** remain archived with rationale, objections, relevant discussion and possible conditions for reconsideration.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-107
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-104

### Title

Institutional memory for rejected ideas

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Rejected ideas **SHOULD NOT** disappear from institutional memory.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-108
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-105

### Title

Editorial Change definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Editorial Change **MUST** be limited to spelling, formatting, broken references or wording without behavioural effect.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-109
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-106

### Title

Expedited editorial review

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Editorial Change **MAY** use an expedited review process.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-110
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-107

### Title

Clarification definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Clarification **MUST** make existing intended behaviour more precise without changing conformant outcomes.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-111
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-108

### Title

Clarification escalation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

If two reasonable implementations would behave differently before a Clarification, the change **MAY** require broader review as more than editorial.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-112
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-109

### Title

Compatible Addition definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Compatible Addition **MUST** introduce optional capability without breaking existing compliant systems.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-113
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

## REL-GOV-110

### Title

New Profile definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A New Profile **MUST** define an optional interoperable capability set.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-115
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-111

### Title

New Profile support boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Existing implementations **MUST NOT** be required to support a New Profile unless they claim that profile.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-116
- `design-notes/15-governance-and-evolution-model.md`, Sections 41–45

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-114`: Compatible Addition examples are non-normative remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-107–116` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-15-107–116`.
- Numbering: `REL-GOV-103–111`.
- Normative entries: 9; non-normative entries: 1.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
