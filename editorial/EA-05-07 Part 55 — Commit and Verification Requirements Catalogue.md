# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 55 — Multi-Party Commit Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits organisational multi-approval policies and several evidence forms while requiring the satisfied authority rule to remain identifiable.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 78 and verified REM-07 requirements `REM-07-524` through `REM-07-529`.

---

# 3. Requirements

---

## REL-COM-263

### Title

Multiple Approvals for Specified Commit Types

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An organisation **MAY** require multiple approvals for specified Relay Commit types.

### Rationale

Organisational authority may require collective approval for actions with elevated consequences.

### Source

- REM-07-524
- `design-notes/07-commit-and-verification-model.md`, Section 78

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-264

### Title

Multiple Commit Signatures

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Commit **MAY** contain multiple signatures as evidence of multi-party approval.

### Rationale

This evidence form can demonstrate satisfaction of organisational authority without being selected as the sole multi-party mechanism.

### Source

- REM-07-526
- `design-notes/07-commit-and-verification-model.md`, Section 78

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-265

### Title

Threshold-Signature Proof

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Commit **MAY** contain a threshold-signature proof as evidence of multi-party approval.

### Rationale

This evidence form can demonstrate satisfaction of organisational authority without being selected as the sole multi-party mechanism.

### Source

- REM-07-527
- `design-notes/07-commit-and-verification-model.md`, Section 78

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-266

### Title

Completed Approval-Record Reference

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Commit **MAY** contain a reference to a completed approval record as evidence of multi-party approval.

### Rationale

This evidence form can demonstrate satisfaction of organisational authority without being selected as the sole multi-party mechanism.

### Source

- REM-07-528
- `design-notes/07-commit-and-verification-model.md`, Section 78

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-267

### Title

Satisfied Multi-Party Authority Rule Identification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Protocol **MUST** identify which authority rule a multi-party Commit satisfied.

### Rationale

A verifier must be able to connect approval evidence to the governing authority rule rather than infer validity from signatures alone.

### Source

- REM-07-529
- `design-notes/07-commit-and-verification-model.md`, Section 78

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-525` illustrates a two-director approval rule for Repository migration. It does not establish a default threshold or mandatory organisational policy.

---

# 5. Editorial QA

- Covered source: Section 78; `REM-07-524`–`529`.
- Previous endpoint: `REL-COM-262`; current range: `REL-COM-263`–`267`.
- All six REM entries are represented or explicitly accounted for.
- Multi-approval policy and all three evidence forms remain optional.
- Each evidence form remains independently traceable.
- Authority-rule identification retains `MUST`.
- The two-director example remains non-normative.
- No signature or threshold mechanism is selected.

---

# Editorial Review Notes

Part 55 permits several multi-party evidence forms while keeping their governing authority rule explicit and verifiable.