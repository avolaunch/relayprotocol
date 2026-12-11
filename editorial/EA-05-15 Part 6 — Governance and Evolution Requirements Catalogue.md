# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 6 — Editors, Forums and Specification Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines editors, forums and specification authority requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-15-073–085`.

---

# 3. Requirements

---

## REL-GOV-070

### Title

Specification Editor responsibilities

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Specification Editors **MUST** maintain document structure, terminology, issue tracking, accepted-proposal integration, publication formatting and change logs.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-073
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-071

### Title

No unilateral Editor behavioural authority

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Specification Editors **MUST NOT** gain unilateral authority to introduce substantive behavioural changes.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-074
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-072

### Title

Implementer Forum feedback

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Implementer Forum **MAY** provide structured feedback from organisations and individuals building Relay systems.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-075
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-12

---

## REL-GOV-073

### Title

Implementer Forum issue identification

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

An Implementer Forum **MAY** identify ambiguous requirements, incompatible interpretations, performance issues, deployment challenges, missing test cases and migration failures.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-076
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-074

### Title

Popularity and practical-evidence boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT** / **MUST**

### Statement

Implementation popularity **MUST NOT** automatically determine protocol policy, but practical implementation evidence **MUST** be considered seriously.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-077
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-12

---

## REL-GOV-075

### Title

User Forum review scope

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A User Forum or public-interest review process **SHOULD** examine migration usability, consent clarity, recovery, data-loss risks, accessibility, real-world lock-in and non-technical harms.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-078
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-076

### Title

Governance not exclusively engineering

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Relay governance **MUST NOT** become exclusively an engineering exercise.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-079
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-12

---

## REL-GOV-077

### Title

Official specification authority

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The official Relay specification **MUST** be authoritative for protocol conformance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-080
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-078

### Title

No silent normative redefinition

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

The reference implementation, largest Provider, most popular Application, test suite alone and unofficial documentation sites **MUST NOT** silently redefine normative behaviour.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-081
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-GOV-079

### Title

Open specification-suite conflict resolution

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A conflict between the specification and test suite **MUST** be resolved openly.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-082
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-080

### Title

Reference implementation roles

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The reference implementation **MUST** be treated as an example, test target, implementation aid and source of practical feedback.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-083
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-081

### Title

No automatic reference-implementation correctness

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

The reference implementation **MUST NOT** be treated as automatically correct merely because it is official or widely deployed.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-084
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-12

---

## REL-GOV-082

### Title

Inconsistent implementation treatment

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Implementation behaviour inconsistent with the specification **MUST** be treated as a bug or specification ambiguity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-085
- `design-notes/15-governance-and-evolution-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-073–085` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-15-073–085`.
- Numbering: `REL-GOV-070–082`.
- Normative entries: 13; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
