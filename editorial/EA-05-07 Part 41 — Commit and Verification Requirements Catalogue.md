# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 41 — Verification Warnings and Result Distinctions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits non-invalidating findings to be reported as warnings and keeps cryptographic failure, incomplete evidence, unsupported interpretation and policy warning semantically distinct.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 64 and verified REM-07 requirements `REM-07-441` through `REM-07-446`.

---

# 3. Requirements

---

## REL-COM-199

### Title

Non-Invalidating Warning Classification

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A verifier **MAY** classify a finding as a warning rather than a verification failure where the finding does not invalidate the verified claim.

### Rationale

Verification results should reflect the consequence of a finding rather than treating every limitation or policy concern as cryptographic invalidity.

### Source

- REM-07-441
- `design-notes/07-commit-and-verification-model.md`, Section 64

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-200

### Title

Cryptographic Failure Distinction

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** distinguish cryptographic failure from the other verification-result categories.

### Rationale

Separate result semantics prevent unlike findings from being treated as equivalent and support proportionate interpretation.

### Source

- REM-07-443
- `design-notes/07-commit-and-verification-model.md`, Section 64

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-201

### Title

Incomplete Evidence Distinction

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** distinguish incomplete evidence from the other verification-result categories.

### Rationale

Separate result semantics prevent unlike findings from being treated as equivalent and support proportionate interpretation.

### Source

- REM-07-444
- `design-notes/07-commit-and-verification-model.md`, Section 64

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-202

### Title

Unsupported Interpretation Distinction

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** distinguish unsupported interpretation from the other verification-result categories.

### Rationale

Separate result semantics prevent unlike findings from being treated as equivalent and support proportionate interpretation.

### Source

- REM-07-445
- `design-notes/07-commit-and-verification-model.md`, Section 64

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-203

### Title

Policy Warning Distinction

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** distinguish policy warning from the other verification-result categories.

### Rationale

Separate result semantics prevent unlike findings from being treated as equivalent and support proportionate interpretation.

### Source

- REM-07-446
- `design-notes/07-commit-and-verification-model.md`, Section 64

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-442` illustrates warnings for unknown Schemas, unwitnessed historical time, historically valid old algorithms, intentionally omitted Blobs and self-declared Application provenance. The list is non-exhaustive and does not prescribe warning codes.

---

# 5. Editorial QA

- Covered source: Section 64; `REM-07-441`–`446`.
- Previous endpoint: `REL-COM-198`; current range: `REL-COM-199`–`203`.
- All six REM entries are represented or explicitly accounted for.
- Warning treatment remains conditional on the finding not invalidating the verified claim.
- Each result category remains independently traceable at `SHOULD`.
- Warning examples remain non-normative.
- No output schema, severity scale or code serialisation is invented.

---

# Editorial Review Notes

Part 41 prevents warnings and evidence limitations from being silently conflated with cryptographic failure.