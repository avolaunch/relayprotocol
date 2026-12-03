# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 21 — System-Generated Commits and Deterministic State

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the authority and attribution required for Provider-generated Commits and the deterministic derivation of canonical Repository state.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 36–37 and verified REM-07 requirements `REM-07-289` through `REM-07-295`. Verification modes begin in Part 22.

---

# 3. Requirements

---

## REL-COM-112

### Title

Provider-Generated Commit Permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** generate a Commit when acting under valid delegated authority.

### Rationale

System operation is permitted only as an exercise of authority delegated through the Relay model, not as inherent Provider ownership.

### Source

- REM-07-289
- `design-notes/07-commit-and-verification-model.md`, Section 36

### Related Invariants

- CI-02
- CI-03
- CI-06
- CI-07
- CI-11
- AI-02

---

## REL-COM-113

### Title

System-Generated Commit Delegated Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A system-generated Commit **MUST** have valid delegated authority.

### Rationale

Automation does not remove the requirement for explicit and limited authority over canonical Repository changes.

### Source

- REM-07-291
- `design-notes/07-commit-and-verification-model.md`, Section 36

### Related Invariants

- CI-02
- CI-06
- CI-07
- AI-02

---

## REL-COM-114

### Title

Provider-Generated Commit Attribution

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A Provider-generated Commit **MUST** identify the Provider as submitter and state the authority used.

### Rationale

Attribution and authority traceability allow independent review of the Provider's automated action.

### Source

- REM-07-292
- REM-07-293
- `design-notes/07-commit-and-verification-model.md`, Section 36

### Related Invariants

- CI-06
- CI-08
- CI-10
- CI-11
- AI-10

---

## REL-COM-115

### Title

Cross-Implementation Deterministic State

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Given the same Genesis Commit, ordered valid Commits, Schemas and deterministic rules, two compliant implementations **SHOULD** derive the same canonical Relay Repository state.

### Rationale

Equivalent verified inputs should produce interoperable canonical state across implementations.

### Source

- REM-07-294
- `design-notes/07-commit-and-verification-model.md`, Section 37

### Related Invariants

- CI-07
- CI-08
- CI-09
- CI-10
- AI-01
- AI-03
- AI-09

---

## REL-COM-116

### Title

Non-Deterministic Behaviour Excluded from Protocol State

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Non-deterministic or Application-specific Schema behaviour **MUST NOT** affect protocol-level Repository state calculation.

### Rationale

Application interpretation cannot make canonical protocol state vary between otherwise compliant implementations.

### Source

- REM-07-295
- `design-notes/07-commit-and-verification-model.md`, Section 37

### Related Invariants

- CI-04
- CI-07
- CI-09
- CI-11
- AI-01
- AI-09

---

# 4. Non-Normative Material Accounting

`REM-07-290` remains a non-normative list of illustrative Provider-generated actions and generates no catalogue identifier.

---

# 5. Editorial QA

- Covered source: Sections 36–37; `REM-07-289`–`295`.
- Previous endpoint: `REL-COM-111`; current range: `REL-COM-112`–`116`.
- All seven REM entries are represented or explicitly accounted for.
- Provider generation remains conditional on valid delegation.
- Submitter and authority attribution remain mandatory.
- Cross-implementation equivalence remains `SHOULD`.
- Application-specific non-determinism remains excluded at `MUST NOT`.
- Section 38 is not included.

---

# Editorial Review Notes

Part 21 permits authorised automation without allowing Provider authority or non-deterministic Application behaviour to redefine canonical state.
