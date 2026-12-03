# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 4 — Commit Definition and Atomic Acceptance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines a Relay Commit as an accepted atomic group of validated Operations and requires all-or-nothing application.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 7–8 and verified REM-07 requirements `REM-07-083` through `REM-07-091`.

The exact Commit serialisation remains explicitly provisional. Section 9 ordering requirements are deferred.

---

# 3. Requirements

---

## REL-COM-018

### Title

Commit as Accepted Atomic Operation Group

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Commit **MUST** represent its contained Operations as one atomic group, contain only Operations that passed applicable validation, and represent Operations accepted into Relay Repository history.

### Rationale

A Commit is not merely a batch or proposal. It is a validated, accepted and atomic history entry whose Operations share one acceptance outcome.

### Source

- REM-07-083
- REM-07-084
- REM-07-085
- `design-notes/07-commit-and-verification-model.md`, Section 7

### Related Invariants

- CI-07
- CI-10
- AI-02
- AI-03

---

## REL-COM-019

### Title

All-or-Nothing Commit Application

**Level:** Architectural

**Normative Keyword:** **MUST / MUST NOT**

### Statement

All Operations in a Commit **MUST** be accepted together or fail together. A Relay Repository **MUST NOT** apply only part of a Commit while representing that Commit as valid.

### Rationale

Atomicity prevents a Commit identifier or signature from appearing to authorise a state transition different from the one actually applied.

### Source

- REM-07-088
- REM-07-089
- REM-07-090
- `design-notes/07-commit-and-verification-model.md`, Section 8

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-02
- AI-03
- AI-10

---

# 4. Non-Normative and Provisional Material Accounting

## REM-07-086 — Illustrative Commit JSON

The example Commit representation remains non-normative and does not select final field names, nesting or canonical serialisation.

## REM-07-087 — Provisional Commit Serialisation

The exact Relay Commit serialisation remains explicitly provisional pending a later documented protocol decision. No encoding is selected and no ordinary `REL-COM` conformance identifier is created from this editorial status marker.

## REM-07-091 — Illustrative Atomic Workflow

The article, cover-image and project-index workflow remains a non-normative example of all-or-nothing failure and generates no catalogue identifier.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-018 | REM-07-083–085 | Atomic, validated and accepted Commit-definition properties combined |
| REL-COM-019 | REM-07-088–090 | Acceptance, failure and partial-validity prohibition combined with both operative keywords declared |

`REM-07-086`, `087` and `091` are explicitly accounted for without inventing normative serialisation.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 7–8 are covered.
- REM coverage is `REM-07-083`–`091`.
- No Section 9 ordering requirement is included.

### Numbering verification

- Previous endpoint: `REL-COM-017`.
- Current range: `REL-COM-018`–`019`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Commit definition and atomic application remain mandatory.
- The partial-validity prohibition remains `MUST NOT`.
- Exact serialisation remains provisional and unresolved.

### Traceability verification

All nine REM entries are normatively represented or explicitly accounted for.

---

# Editorial Review Notes

Part 4 completes Commit definition and atomicity without selecting the provisional serialisation.

This part is ready for founder review and later canonical assembly.
