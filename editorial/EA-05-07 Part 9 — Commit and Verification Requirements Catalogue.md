# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 9 — Repository State Roots and Efficient Proof Architecture

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Repository State Root semantics and the relationship between Commit-chain ordering and efficient authenticated Repository proofs.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 16–17 and verified REM-07 requirements `REM-07-157` through `REM-07-171`. Detailed Inclusion Proof requirements begin in the next part.

---

# 3. Requirements

---

## REL-COM-043

### Title

Repository State Root Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Repository State Root **MUST** cryptographically summarise the Relay Repository state produced after a Commit.

### Rationale

The State Root binds a Commit to the resulting Repository state and provides a compact verification target.

### Source

- REM-07-157
- `design-notes/07-commit-and-verification-model.md`, Section 16

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-044

### Title

Repository State Root Verification Capabilities

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Repository State Root **SHOULD** allow verification:

1. that a particular Relay Record belongs to the represented state;
2. that a particular Relay Record is absent, where Absence Proofs are supported;
3. that an exported Repository matches the declared state;
4. whether two Providers hold the same Repository state; and
5. whether migration transferred the complete Repository state.

### Rationale

The capabilities connect the State Root to Record inclusion, qualified absence, export integrity, Provider comparison and migration completeness while preserving the source's recommendation strength.

### Source

- REM-07-158
- REM-07-159
- REM-07-160
- REM-07-161
- REM-07-162
- `design-notes/07-commit-and-verification-model.md`, Section 16

### Related Invariants

- CI-03
- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-COM-045

### Title

Authenticated State-Root Structure

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository State Root **MAY** be produced by a deterministic authenticated data structure.

### Rationale

The permission enables efficient proof architectures without selecting one data structure as the Relay v0.1 design.

### Source

- REM-07-163
- `design-notes/07-commit-and-verification-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

## REL-COM-046

### Title

Commit-Chain Ordering Verification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A hash-linked Commit chain **MUST** enable verification of Commit ordering.

### Rationale

The chain establishes history sequence even where a separate authenticated state structure is needed for efficient Record-level proofs.

### Source

- REM-07-165
- `design-notes/07-commit-and-verification-model.md`, Section 17

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-02

---

## REL-COM-047

### Title

Full-History Replay Qualification

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A verifier **MAY** need to replay the complete Commit history when verifying a Relay Record from a chain without an efficient authenticated Repository structure.

### Rationale

The qualification distinguishes proof of Commit ordering from efficient proof of a particular Record's presence in current state.

### Source

- REM-07-166
- `design-notes/07-commit-and-verification-model.md`, Section 17

### Related Invariants

- CI-08
- CI-10

---

## REL-COM-048

### Title

Efficient Record Proof Support

**Level:** Architectural

**Normative Keyword:** **MAY / SHOULD**

### Statement

An authenticated Repository structure **MAY** provide efficient proofs about Repository state. An efficient Repository proof **SHOULD** be verifiable without downloading the complete Repository, and Relay v0.1 **SHOULD** support efficient Relay Record inclusion verification.

### Rationale

Selective proof verification reduces bandwidth and replay cost while retaining the source's distinction between architectural permission and recommended v0.1 capability.

### Source

- REM-07-167
- REM-07-168
- REM-07-170
- `design-notes/07-commit-and-verification-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

## REL-COM-049

### Title

Forward-Compatible Initial Repository Structure

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The first reference implementation **MAY** use a simpler Repository structure only if it remains compatible with later optimisation.

### Rationale

Initial simplicity is permitted, but not at the cost of blocking later efficient proof architecture.

### Source

- REM-07-171
- `design-notes/07-commit-and-verification-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-07-164`: Merkle tree, Merkle search tree, Merkle DAG and deterministic authenticated index remain illustrative; none is selected.
- `REM-07-169`: the named Record-at-Head proof claim remains a non-normative example.

---

# 5. Editorial QA

- Covered source: Sections 16–17; `REM-07-157`–`171`.
- Previous endpoint: `REL-COM-042`; current range: `REL-COM-043`–`049`.
- All fifteen REM entries are represented or explicitly accounted for.
- “Where supported” and later-optimisation qualifications remain explicit.
- No authenticated data structure is selected.
- Section 18 proof fields are not imported.

---

# Editorial Review Notes

Part 9 binds canonical state to a compact cryptographic root while separating ordered history from efficient selective verification.
