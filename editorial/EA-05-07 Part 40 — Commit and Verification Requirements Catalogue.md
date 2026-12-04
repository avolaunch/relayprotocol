# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 40 — Verification Failure Classes

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part establishes clear, semantically distinct verification failure classes and prevents diagnostic information from being collapsed into a generic invalid-Repository response.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 63 and verified REM-07 requirements `REM-07-431` through `REM-07-440`.

---

# 3. Requirements

---

## REL-COM-189

### Title

Clear Verification-Failure Grouping

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** group verification failures into clear error classes.

### Rationale

Clear grouping supports interoperable diagnostics, remediation and comparison of verifier results.

### Source

- REM-07-431
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-190

### Title

Content Hash Mismatch Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify content that does not match its hash as a Content Hash mismatch failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-432
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-191

### Title

Authority Validity Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify an invalid Signature or Permission Grant as an authority validity failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-433
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-192

### Title

History Continuity Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify missing or inconsistent Commit ancestry as a history continuity failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-434
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-193

### Title

State Integrity Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify resulting state that does not match the declared State Root as a state integrity failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-435
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-194

### Title

Identity Authority Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify a signing key that was not valid for the Relay Identity as an Identity authority failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-436
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-195

### Title

Export Completeness Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify missing required Records, Commits or Blobs as an export completeness failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-437
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-196

### Title

Schema Validity Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify Record content that does not match its declared Schema as a Schema validity failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-438
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-197

### Title

Fork Detection Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify competing Repository histories as a Fork detection failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-439
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-198

### Title

No Generic Invalid-Repository Collapse

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

A verifier **SHOULD NOT** collapse distinct verification failures into one generic `invalid repository` response.

### Rationale

A generic result hides whether integrity, authority, continuity, state, identity, completeness, Schema or Fork evidence failed.

### Source

- REM-07-440
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. This part defines semantic failure distinctions without selecting error codes or wire serialisation.

---

# 5. Editorial QA

- Covered source: Section 63; `REM-07-431`–`440`.
- Previous endpoint: `REL-COM-188`; current range: `REL-COM-189`–`198`.
- All ten REM entries are represented.
- Each failure class remains independently traceable.
- Classification requirements retain `SHOULD`; generic collapse retains `SHOULD NOT`.
- The defined mappings preserve integrity, authority, continuity, state, identity, completeness, Schema and Fork distinctions.
- No error code, response schema or transport representation is invented.

---

# Editorial Review Notes

Part 40 preserves diagnostic specificity while remaining neutral about serialisation and implementation details.