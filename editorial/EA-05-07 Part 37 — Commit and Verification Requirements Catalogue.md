# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 37 — Verification API Capabilities

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the recommended provider capabilities needed for interoperable verification while leaving exact transport and endpoint design to a later protocol decision.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 60 and verified REM-07 requirements `REM-07-410` through `REM-07-418`.

---

# 3. Requirements

---

## REL-COM-175

### Title

Read Repository Head Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reading the Repository Head.

### Rationale

This capability supports interoperable head discovery without prescribing a transport or endpoint shape.

### Source

- REM-07-410
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-176

### Title

Read Commit Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reading a Commit.

### Rationale

This capability supports interoperable history access without prescribing a transport or endpoint shape.

### Source

- REM-07-411
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-177

### Title

List Post-Head Commits Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to listing Commits after a known Head.

### Rationale

This capability supports interoperable incremental verification without prescribing a transport or endpoint shape.

### Source

- REM-07-412
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-178

### Title

Verify Commit Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to verifying a Commit.

### Rationale

This capability supports interoperable Commit verification without prescribing a transport or endpoint shape.

### Source

- REM-07-413
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-179

### Title

Read Record Proof Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reading a Relay Record proof.

### Rationale

This capability supports interoperable selective verification without prescribing a transport or endpoint shape.

### Source

- REM-07-414
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-180

### Title

Read Checkpoint Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reading a Checkpoint.

### Rationale

This capability supports interoperable snapshot verification without prescribing a transport or endpoint shape.

### Source

- REM-07-415
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-181

### Title

Read Witness Statements Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reading Witness statements.

### Rationale

This capability supports interoperable independent verification evidence without prescribing a transport or endpoint shape.

### Source

- REM-07-416
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-182

### Title

Report Fork Status Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reporting Fork status.

### Rationale

This capability supports interoperable Fork transparency without prescribing a transport or endpoint shape.

### Source

- REM-07-417
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-418` records the unresolved editorial boundary: exact Verification API transport and endpoint design will be defined later. No endpoint path, method, encoding or transport is selected here.

---

# 5. Editorial QA

- Covered source: Section 60; `REM-07-410`–`418`.
- Previous endpoint: `REL-COM-174`; current range: `REL-COM-175`–`182`.
- All nine REM entries are represented or explicitly accounted for.
- Each of the eight recommended capabilities remains independently traceable.
- Every capability retains `SHOULD` and the source phrase “operation equivalent to”.
- Exact transport and endpoint design remains unresolved and non-normative.
- No path, method, encoding, pagination rule or response schema is invented.

---

# Editorial Review Notes

Part 37 establishes a transport-neutral verification capability surface and preserves each operation as a separately auditable recommendation.