# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 49 — Optional External Checkpoint Anchoring

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits external checkpoint anchoring while keeping it optional and preserving infrastructure neutrality.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 72 and verified REM-07 requirements `REM-07-492` through `REM-07-495`.

---

# 3. Requirements

---

## REL-COM-241

### Title

External Checkpoint Anchoring Permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository **MAY** anchor a Checkpoint in an external system.

### Rationale

External anchoring can add independent timestamp or publication evidence without becoming a baseline dependency.

### Source

- REM-07-492
- `design-notes/07-commit-and-verification-model.md`, Section 72

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-242

### Title

No Mandatory External Anchoring

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay implementations and Repository controllers **MUST NOT** be required to use external Checkpoint anchoring.

### Rationale

External anchoring is an optional strengthening mechanism, not a prerequisite for Relay participation or Repository control.

### Source

- REM-07-494
- `design-notes/07-commit-and-verification-model.md`, Section 72

### Related Invariants

- CI-08
- CI-09
- CI-11

---

## REL-COM-243

### Title

External Anchoring Infrastructure Neutrality

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require one specific external anchoring infrastructure.

### Rationale

Infrastructure neutrality avoids protocol dependence on a single external operator, technology or governance system.

### Source

- REM-07-495
- `design-notes/07-commit-and-verification-model.md`, Section 72

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-493` lists public transparency logs, trusted timestamp services, institutional archives, distributed ledgers and public blockchains as examples only. No option is selected or privileged.

---

# 5. Editorial QA

- Covered source: Section 72; `REM-07-492`–`495`.
- Previous endpoint: `REL-COM-240`; current range: `REL-COM-241`–`243`.
- All four REM entries are represented or explicitly accounted for.
- Anchoring remains `MAY`.
- Mandatory use and single-infrastructure dependence remain prohibited.
- Infrastructure examples remain non-normative.
- No anchoring provider, ledger or timestamp service is selected.

---

# Editorial Review Notes

Part 49 permits stronger external evidence without turning Relay into a blockchain- or infrastructure-dependent protocol.