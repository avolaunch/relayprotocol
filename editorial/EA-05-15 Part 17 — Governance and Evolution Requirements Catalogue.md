# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 17 — Core Schema and Conformance-Test Governance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines core schema and conformance-test governance requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-15-181–187`.

---

# 3. Requirements

---

## REL-GOV-170

### Title

Core Schema proposal contents

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A core Schema proposal **SHOULD** include an interoperability use case, at least two intended implementations, privacy analysis, lifecycle rules, versioning and migration plans, sample and invalid Records and conformance fixtures.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-181
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-171

### Title

New identifier for breaking Schema semantics

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A breaking semantic change **MUST** require a new major Schema Identifier.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-182
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-172

### Title

Historical Schema validity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Old Schema versions **MUST** remain valid and preservable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-183
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-173

### Title

Core Schema deprecation contents

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Core Schema deprecation **SHOULD** provide a reason, replacement, migration guidance, continued preservation requirement, historical verification support and expected support timeline.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-184
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-174

### Title

Open conformance suite

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The official conformance suite **MUST** be openly reviewable, independently runnable, versioned, linked to specification requirements and reproducible.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-185
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-175

### Title

No secret normative test

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A normative test **MUST NOT** be added secretly.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-186
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-176

### Title

Test-change documentation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A test change **SHOULD** identify its specification requirement, expected behaviour, affected profiles, compatibility impact and reason.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-187
- `design-notes/15-governance-and-evolution-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-181–187` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-15-181–187`.
- Numbering: `REL-GOV-170–176`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
