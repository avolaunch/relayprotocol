# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 3 — Provider, Migration and Continuity Principles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines provider, migration and continuity principles requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 11–15 and `REM-15-037–047`.

---

# 3. Requirements

---

## REL-GOV-036

### Title

Provider service competition

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Providers **SHOULD** compete through reliability, security, support, price, jurisdiction, storage, privacy, recovery and performance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-037
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-037

### Title

No Provider competition through captivity

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Providers **MUST NOT** compete by making departure technically impossible.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-038
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-038

### Title

Migration not failure or concession

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Migration **MUST NOT** be treated as a failure, breach or exceptional concession.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-039
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-039

### Title

Migration as normal capability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Migration **MUST** be treated as a normal protocol capability.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-040
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-040

### Title

Provider loss without continuity loss

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A successful Provider **MAY** lose a customer to another Provider without the user losing continuity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-041
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-041

### Title

Unknown-data preservation

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A compliant system **SHOULD** preserve valid Records and extensions it does not understand.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-042
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-12

---

## REL-GOV-042

### Title

No destruction authority from non-interpretation

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Lack of interpretation **MUST NOT** be treated as Permission to destroy valid data.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-043
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-043

### Title

Backward-continuity capabilities

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Protocol evolution **SHOULD** preserve the ability to resolve older Identities, verify older Records, interpret earlier Schemas, migrate earlier Repositories and understand historical signatures.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-044
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-08
- CI-12

---

## REL-GOV-044

### Title

No permanent recommendation requirement

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Backward continuity **MUST NOT** require every old feature to remain actively recommended forever.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-045
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-12

---

## REL-GOV-045

### Title

No unilateral authority from implementation adoption

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A widely used implementation **MUST NOT** gain the right to redefine Relay unilaterally.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-046
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-046

### Title

No specification authority from market share

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Market share **MUST NOT** be treated as specification authority.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-047
- `design-notes/15-governance-and-evolution-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-037–047` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 11–15; `REM-15-037–047`.
- Numbering: `REL-GOV-036–046`.
- Normative entries: 11; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
