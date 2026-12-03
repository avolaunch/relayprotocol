# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 23 — Checkpoint Definition and Trust

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines a Checkpoint as a signed Repository-state assertion and preserves the verifier's choice to trust it for incremental validation.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 40 and verified REM-07 requirements `REM-07-316` through `REM-07-318`. Section 41 Checkpoint-purpose requirements are deferred.

---

# 3. Requirements

---

## REL-COM-126

### Title

Checkpoint Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Checkpoint **MUST** be a signed assertion about Relay Repository state at a specified Commit Identifier.

### Rationale

The definition binds the asserted state to a precise history position and signing authority.

### Source

- REM-07-316
- `design-notes/07-commit-and-verification-model.md`, Section 40

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-127

### Title

Trusted Checkpoint Incremental Validation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A verifier **MAY** select a trusted Checkpoint and validate only Commits after that Checkpoint.

### Rationale

The optimisation is explicitly a verifier trust decision and does not silently make every Checkpoint universally trusted.

### Source

- REM-07-318
- `design-notes/07-commit-and-verification-model.md`, Section 40

### Related Invariants

- CI-08
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

`REM-07-317` remains illustrative Checkpoint JSON and does not select field names, nesting or canonical representation.

---

# 5. Editorial QA

- Covered source: Section 40; `REM-07-316`–`318`.
- Previous endpoint: `REL-COM-125`; current range: `REL-COM-126`–`127`.
- All three REM entries are represented or explicitly accounted for.
- Checkpoint definition remains mandatory.
- Trust remains a verifier decision at `MAY`.
- Example JSON remains non-normative.
- Section 41 is not included.

---

# Editorial Review Notes

Part 23 enables incremental verification without obscuring the trust assumption introduced by the selected Checkpoint.
