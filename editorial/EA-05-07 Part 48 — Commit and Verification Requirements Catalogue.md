# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 48 — Verification Receipt Semantics

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits signed verification receipts, requires them to bind a result to the performed check and prevents them from being represented as eternal guarantees of Repository truth.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 71 and verified REM-07 requirements `REM-07-488` through `REM-07-491`.

---

# 3. Requirements

---

## REL-COM-238

### Title

Signed Verification Receipt

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A verification process **MAY** produce a signed verification receipt.

### Rationale

A signed receipt can make the verifier's result portable and attributable without making receipts mandatory for every verification.

### Source

- REM-07-488
- `design-notes/07-commit-and-verification-model.md`, Section 71

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-239

### Title

Receipt Binding to Performed Check

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A verification receipt **MUST** identify or otherwise bind the verification result to what was checked.

### Rationale

A result has evidentiary meaning only when its scope and verified subject can be determined.

### Source

- REM-07-490
- `design-notes/07-commit-and-verification-model.md`, Section 71

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-240

### Title

No Eternal-Truth Receipt Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** represent a verification receipt as an eternal guarantee of Repository truth.

### Rationale

A receipt records a bounded verification event and cannot guarantee all future state, evidence or external facts.

### Source

- REM-07-491
- `design-notes/07-commit-and-verification-model.md`, Section 71

### Related Invariants

- CI-08
- CI-09
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-489` illustrates receipt fields for Repository, verified Head, verified State Root, mode, time, verifier, result and signature. It does not define a canonical receipt schema.

---

# 5. Editorial QA

- Covered source: Section 71; `REM-07-488`–`491`.
- Previous endpoint: `REL-COM-237`; current range: `REL-COM-238`–`240`.
- All four REM entries are represented or explicitly accounted for.
- Receipt production remains optional.
- Scope binding remains mandatory.
- The “not an eternal guarantee” boundary remains an explicit prohibition.
- Example JSON fields remain non-normative; no receipt schema is invented.

---

# Editorial Review Notes

Part 48 supports portable verification evidence while preserving its temporal and evidentiary limits.