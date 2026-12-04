# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 46 — Verification During Migration

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the Destination Provider's mandatory pre-activation verification set and prohibits activation after a critical verification failure.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 69 and verified REM-07 requirements `REM-07-470` through `REM-07-480`.

---

# 3. Requirements

---

## REL-COM-220

### Title

Export Manifest Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the export manifest.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-470
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-221

### Title

Identity Document Chain Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the Identity Document chain.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-471
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-222

### Title

Genesis Commit Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the Genesis Commit.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-472
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-223

### Title

Commit Ancestry Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify Commit ancestry.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-473
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-224

### Title

Migration Signature Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify all applicable signatures.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-474
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-225

### Title

Resulting Repository State Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the resulting Repository state.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-475
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-226

### Title

Migrated Record Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the migrated Relay Records.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-476
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-227

### Title

Migrated Tombstone Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the migrated tombstones.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-477
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-228

### Title

Migrated Blob Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the migrated Blobs.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-478
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-229

### Title

Final Repository Head Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the final Repository Head.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-479
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-230

### Title

Critical Verification Failure Activation Gate

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Migration activation **MUST NOT** occur if critical verification fails.

### Rationale

A Destination Provider cannot safely activate state whose critical integrity, authority, continuity or completeness checks have failed.

### Source

- REM-07-480
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. This part does not define verification order, error serialisation or the complete taxonomy of critical failures.

---

# 5. Editorial QA

- Covered source: Section 69; `REM-07-470`–`480`.
- Previous endpoint: `REL-COM-219`; current range: `REL-COM-220`–`230`.
- All eleven REM entries are represented.
- All ten Destination Provider checks remain independently traceable and retain `MUST`.
- Every check remains explicitly pre-activation.
- The critical-failure gate remains `MUST NOT`.
- No check is reduced to a recommendation or inferred as optional.
- No verification order, failure code or activation workflow is invented.

---

# Editorial Review Notes

Part 46 makes verified migration state a prerequisite for activation and preserves each destination-side check as a separately auditable obligation.