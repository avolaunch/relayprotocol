# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 56 — High-Authority Commit Classification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part recommends special classification for Commit types exercising elevated Repository authority and permits stronger authority requirements than for ordinary content Commits.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 79 and verified REM-07 requirements `REM-07-530` through `REM-07-532`.

---

# 3. Requirements

---

## REL-COM-268

### Title

Special Classification of Elevated-Authority Commits

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** specially classify Commit types that exercise elevated Repository authority.

### Rationale

Explicit classification helps implementations and verifiers apply appropriate authority and review controls to consequential Repository actions.

### Source

- REM-07-530
- `design-notes/07-commit-and-verification-model.md`, Section 79

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-269

### Title

Stronger Authority for High-Authority Commits

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A specially classified high-authority Commit **MAY** require stronger authority than an ordinary content Commit.

### Rationale

Actions affecting Repository origin, recovery, migration, keys or termination may justify stronger authorisation than routine content changes.

### Source

- REM-07-532
- `design-notes/07-commit-and-verification-model.md`, Section 79

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-531` illustrates possible high-authority types: `repository-genesis`, `fork-resolution`, `recovery`, `migration-cutover`, `repository-key-delegation`, `repository-key-revocation` and `repository-termination`. The list is not a closed canonical enumeration.

---

# 5. Editorial QA

- Covered source: Section 79; `REM-07-530`–`532`.
- Previous endpoint: `REL-COM-267`; current range: `REL-COM-268`–`269`.
- All three REM entries are represented or explicitly accounted for.
- Special classification retains `SHOULD`.
- Stronger authority remains `MAY`.
- Example type names remain non-normative and non-exhaustive.
- No authority threshold or canonical type registry is invented.

---

# Editorial Review Notes

Part 56 exposes elevated authority as a distinct verification concern without prematurely fixing the type taxonomy or threshold rules.