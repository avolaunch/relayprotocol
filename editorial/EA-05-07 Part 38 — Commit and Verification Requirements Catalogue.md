# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 38 — Offline Export Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part makes Repository exports verifiable independently of the former Provider when the verifier possesses the necessary verification material.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 61 and verified REM-07 requirements `REM-07-419` through `REM-07-426`.

---

# 3. Requirements

---

## REL-COM-183

### Title

Provider-Independent Export Verification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Repository export **MUST** be verifiable without contacting the former Provider when the verifier possesses the required verification material.

### Rationale

A user must be able to assess exported state after leaving a Provider rather than depending on the former Provider's continued operation or cooperation.

### Source

- REM-07-419
- `design-notes/07-commit-and-verification-model.md`, Section 61

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-184

### Title

Offline Verification Material Prerequisites

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

For offline export verification, the verifier **MUST** possess:

- the export package;
- the required Identity Documents;
- the required Schemas;
- the required public keys;
- the required revocation information; and
- the required trusted Checkpoints where Checkpoints are used.

### Rationale

Offline verification is possible only when the verifier has the exported data and the historical authority, interpretation and integrity material needed to validate it.

### Source

- REM-07-420
- REM-07-421
- REM-07-422
- REM-07-423
- REM-07-424
- REM-07-425
- `design-notes/07-commit-and-verification-model.md`, Section 61

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12
- AI-10

---

## REL-COM-185

### Title

Offline Verification as Provider-Independence Capability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Commit and Verification Model **MUST** support offline verification as a Provider-independence capability.

### Rationale

Provider replaceability requires verification to survive departure from, or failure of, the former Provider.

### Source

- REM-07-426
- `design-notes/07-commit-and-verification-model.md`, Section 61

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. The prerequisite list does not select packaging, retrieval or trust-distribution mechanisms.

---

# 5. Editorial QA

- Covered source: Section 61; `REM-07-419`–`426`.
- Previous endpoint: `REL-COM-182`; current range: `REL-COM-183`–`185`.
- All eight REM entries are represented.
- Six same-context verification prerequisites are consolidated without weakening `MUST`.
- The “where Checkpoints are used” qualification remains explicit.
- Former-Provider independence remains conditional on possession of required verification material.
- No export format, key-distribution mechanism or Checkpoint requirement is invented.

---

# Editorial Review Notes

Part 38 makes offline verification a concrete portability property while retaining its material prerequisites and conditional Checkpoint scope.