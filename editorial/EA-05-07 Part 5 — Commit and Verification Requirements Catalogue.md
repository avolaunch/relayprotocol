# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 5 — Canonical Ordering and Genesis Commit

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines canonical Commit ordering, next-Commit eligibility and the Genesis Commit that anchors Repository history.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 9–10 and verified REM-07 requirements `REM-07-092` through `REM-07-110`.

Section 11 Commit-Identifier requirements are deferred.

---

# 3. Requirements

---

## REL-COM-020

### Title

Canonical Predecessor Ordering

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Each non-initial Relay Commit **MUST** identify and reference its immediate previous canonical Commit, and a Relay Repository **MUST** maintain canonical Commit history in the order determined by those references.

### Rationale

Explicit predecessor linkage supplies deterministic ancestry and prevents canonical history from being inferred solely from timestamps or Provider presentation.

### Source

- REM-07-092
- REM-07-094
- REM-07-098
- `design-notes/07-commit-and-verification-model.md`, Section 9

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-021

### Title

Next Canonical Commit Eligibility

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

For a candidate Commit to become the next canonical Commit:

1. its referenced predecessor **MUST** be the current Repository Head;
2. the candidate Commit **MUST** have valid authority; and
3. every contained Operation **MUST** pass applicable validation.

### Rationale

The current-Head, authority and validation conditions prevent stale, unauthorised or invalid candidates from extending canonical Repository history.

### Source

- REM-07-095
- REM-07-096
- REM-07-097
- `design-notes/07-commit-and-verification-model.md`, Section 9

### Related Invariants

- CI-06
- CI-07
- AI-01
- AI-02
- AI-03

---

## REL-COM-022

### Title

Genesis Commit History Anchor

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

The first Commit in a Relay Repository **MUST** be the Genesis Commit and **MUST NOT** identify a previous Commit in that Repository. The Genesis Commit **MUST** provide the history anchor for later Repository verification.

### Rationale

A no-predecessor Genesis Commit gives each Repository history an unambiguous origin and verification anchor.

### Source

- REM-07-099
- REM-07-100
- REM-07-110
- `design-notes/07-commit-and-verification-model.md`, Section 10

### Related Invariants

- CI-05
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-023

### Title

Genesis Commit Information

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Genesis Commit **SHOULD** identify:

1. the Repository Identifier;
2. the associated Relay Identifier;
3. the initial Repository format;
4. the initial Schema rules;
5. its creation time;
6. the initial Identity Document reference;
7. the initial authority; and
8. the initial Repository Head.

### Rationale

The recommended Genesis information establishes Repository identity, format, Schema, time, historical authority and initial canonical state without converting the source's recommendations into mandatory fields.

### Source

- REM-07-101
- REM-07-102
- REM-07-103
- REM-07-104
- REM-07-105
- REM-07-106
- REM-07-107
- REM-07-108
- `design-notes/07-commit-and-verification-model.md`, Section 10

### Related Invariants

- CI-01
- CI-02
- CI-05
- CI-06
- CI-07
- CI-10
- AI-01

---

# 4. Non-Normative Material Accounting

## REM-07-093 — Illustrative Commit Chain

The “Commit A → Commit B → Commit C” notation remains a non-normative illustration and generates no catalogue identifier.

## REM-07-109 — Illustrative Genesis JSON

The Genesis JSON remains non-normative and does not select canonical field names or serialisation.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-020 | REM-07-092, 094, 098 | Predecessor identification, immediate ancestry and ordered history combined |
| REL-COM-021 | REM-07-095–097 | Current Head, valid authority and Operation validation retained as distinct eligibility conditions |
| REL-COM-022 | REM-07-099–100, 110 | First-Commit designation, no-predecessor rule and verification anchor combined with both keywords declared |
| REL-COM-023 | REM-07-101–108 | Eight recommended Genesis fields consolidated at `SHOULD` strength |

All nineteen covered REM entries are normatively represented or explicitly accounted for.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 9–10 are covered.
- REM coverage is `REM-07-092`–`110`.
- No Section 11 requirement is included.

### Numbering verification

- Previous endpoint: `REL-COM-019`.
- Current range: `REL-COM-020`–`023`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Ordering and next-Commit eligibility remain mandatory.
- Genesis no-predecessor status remains `MUST NOT`.
- Genesis information remains `SHOULD`.
- Illustrative notation and JSON remain non-normative.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-07 identifiers and the authoritative source section.

---

# Editorial Review Notes

Part 5 completes the first ten source sections and establishes the canonical history root and extension rules.

This part is ready for founder review and later canonical assembly.
