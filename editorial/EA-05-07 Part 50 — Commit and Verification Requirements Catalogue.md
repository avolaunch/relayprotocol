# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 50 — Transparency Log Scope

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits append-only public logging of selected verification and identity evidence while preserving data minimisation for Record contents.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 73 and verified REM-07 requirements `REM-07-496` through `REM-07-498`.

---

# 3. Requirements

---

## REL-COM-244

### Title

Transparency Log Recording Permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Transparency Log **MAY** record Repository Checkpoints or Identity Document updates in an append-only public structure.

### Rationale

Public append-only evidence can support independent detection of inconsistent published history without requiring all Repository data to be public.

### Source

- REM-07-496
- `design-notes/07-commit-and-verification-model.md`, Section 73

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-245

### Title

Record Contents Not Required in Transparency Log

**Level:** Architectural

**Normative Keyword:** **NOT REQUIRED**

### Statement

A Transparency Log is **NOT REQUIRED** to contain Relay Record contents.

### Rationale

Checkpoint and authority evidence can be made transparent without publishing the underlying user content.

### Source

- REM-07-498
- `design-notes/07-commit-and-verification-model.md`, Section 73

### Related Invariants

- CI-08
- CI-09
- AI-09
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-497` records non-normative security analysis that a Transparency Log can help detect hidden rewrites, inconsistent Identity Documents, Provider equivocation and backdated changes. These benefits are not guaranteed outcomes.

---

# 5. Editorial QA

- Covered source: Section 73; `REM-07-496`–`498`.
- Previous endpoint: `REL-COM-243`; current range: `REL-COM-244`–`245`.
- All three REM entries are represented or explicitly accounted for.
- Transparency Log use remains optional.
- Record contents remain not required.
- Detection benefits remain non-normative analysis rather than guaranteed properties.
- No Transparency Log implementation, operator or data schema is selected.

---

# Editorial Review Notes

Part 50 preserves a data-minimised transparency option without requiring publication of Relay Record content.