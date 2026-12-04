# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 61 — Required Relay v0.1 Commit Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part enumerates the required Relay v0.1 Commit and Verification operations and preserves the limited optionality of witnessing and absence proofs in the first reference implementation.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 84 and verified REM-07 requirements `REM-07-557` through `REM-07-583`.

---

# 3. Requirements

---

## REL-COM-292

### Title

Required v0.1 Operation: Create Genesis Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support creating a Genesis Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-557
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-293

### Title

Required v0.1 Operation: Validate Repository Operation

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support validating a Repository operation.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-558
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-294

### Title

Required v0.1 Operation: Create Relay Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support creating a Relay Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-559
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-295

### Title

Required v0.1 Operation: Sign Relay Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support signing a Relay Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-560
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-296

### Title

Required v0.1 Operation: Verify Commit Signature

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a Relay Commit signature.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-561
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-297

### Title

Required v0.1 Operation: Calculate Commit Identifier

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support calculating a Commit Identifier.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-562
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-298

### Title

Required v0.1 Operation: Read Previous Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support reading the previous Relay Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-563
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-299

### Title

Required v0.1 Operation: Read Repository Head

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support reading the Repository Head.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-564
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-300

### Title

Required v0.1 Operation: Advance Repository Head

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support advancing the Repository Head.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-565
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-301

### Title

Required v0.1 Operation: Reject Stale-Head Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support rejecting a stale-Head Relay Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-566
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-302

### Title

Required v0.1 Operation: Calculate Repository State Root

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support calculating the Repository State Root.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-567
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-303

### Title

Required v0.1 Operation: Generate Record Inclusion Proof

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support generating a Relay Record inclusion proof.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-568
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-304

### Title

Required v0.1 Operation: Verify Record Inclusion Proof

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a Relay Record inclusion proof.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-569
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-305

### Title

Required v0.1 Operation: Create Repository Checkpoint

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support creating a Repository Checkpoint.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-570
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-306

### Title

Required v0.1 Operation: Verify Repository Checkpoint

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a Repository Checkpoint.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-571
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-307

### Title

Required v0.1 Operation: List Commits After Known Head

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support listing Relay Commits after a known Repository Head.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-572
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-308

### Title

Required v0.1 Operation: Detect Missing Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support detecting a missing Relay Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-573
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-309

### Title

Required v0.1 Operation: Detect Repository Fork

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support detecting a Repository Fork.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-574
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-310

### Title

Required v0.1 Operation: Report Fork Status

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support reporting Repository Fork status.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-575
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-311

### Title

Required v0.1 Operation: Create Resolution Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support creating a Resolution Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-576
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-312

### Title

Required v0.1 Operation: Verify Repository Export

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a Repository export.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-577
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-313

### Title

Required v0.1 Operation: Verify Migrated Repository

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a migrated Repository.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-578
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-314

### Title

Required v0.1 Operation: Verify Blob Hash

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a Blob hash.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-579
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-315

### Title

Required v0.1 Operation: Verify Historical Key Authority

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying historical key authority.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-580
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-316

### Title

Required v0.1 Operation: Produce Verification Report

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support producing a verification report.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-581
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-317

### Title

Witnessing Optional in First Reference Implementation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Witnessing **MAY** be optional in the first Relay reference implementation.

### Rationale

The first reference implementation can defer witnessing without removing it from the wider architecture.

### Source

- REM-07-582
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-318

### Title

Absence Proofs Optional in First Reference Implementation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Absence proofs **MAY** be optional in the first Relay reference implementation.

### Rationale

The initial reference implementation can defer absence proofs while retaining the future verification capability.

### Source

- REM-07-583
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. Operation names define required capabilities, not transport endpoints or function signatures.

---

# 5. Editorial QA

- Covered source: Section 84; `REM-07-557`–`583`.
- Previous endpoint: `REL-COM-291`; current range: `REL-COM-292`–`318`.
- All twenty-seven REM entries are represented.
- All twenty-five required v0.1 operations remain independently traceable and retain `MUST`.
- Witnessing and absence-proof optionality remains limited to the first reference implementation.
- No required operation is weakened by the reference-implementation qualification.
- No API endpoint, function signature or serialisation is invented.

---

# Editorial Review Notes

Part 61 defines the complete v0.1 operational conformance surface while keeping two explicitly deferred reference-implementation features narrowly scoped.