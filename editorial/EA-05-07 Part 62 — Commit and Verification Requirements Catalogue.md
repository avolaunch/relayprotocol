# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 62 — Commit Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part catalogues the fifteen Commit invariants governing canonical ancestry, identifiers, authority, atomicity, Forks, migration, key rotation, erasure, exports, independent verification and unknown Schemas.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 85 and verified REM-07 requirements `REM-07-584` through `REM-07-598`.

---

# 3. Requirements

---

## REL-COM-319

### Title

Canonical Commit Predecessor Reference

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Every non-Genesis canonical Relay Commit **MUST** reference the previous canonical Relay Commit.

### Rationale

Preserves an unambiguous canonical ancestry chain.

### Source

- REM-07-584
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-320

### Title

Commit Identifier Changes with Signed Contents

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Commit's Identifier **MUST** change if its signed contents change.

### Rationale

Makes changes to signed Commit content detectable through its identifier.

### Source

- REM-07-585
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-321

### Title

Signature Does Not Establish Factual Truth

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A valid signature **MUST NOT** by itself be treated as proof of factual truth.

### Rationale

Preserves the boundary between provenance and truth.

### Source

- REM-07-586
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-322

### Title

Canonical Commit Requires Valid Acceptance-Time Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Commit **MUST NOT** become canonical unless its authority was valid when the Commit was accepted.

### Rationale

Prevents invalid authority from entering canonical history.

### Source

- REM-07-587
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-323

### Title

Rejected Commit Does Not Alter State

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A rejected Relay Commit **MUST NOT** alter Repository state.

### Rationale

Keeps failed transitions outside canonical state.

### Source

- REM-07-588
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-324

### Title

Accepted Commit Operations Are Atomic

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

All operations in an accepted Relay Commit **MUST** be applied atomically.

### Rationale

Prevents partially applied accepted Commits.

### Source

- REM-07-589
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-325

### Title

Repository Head Identifies One Canonical Commit

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Repository Head **MUST** identify one current canonical Relay Commit.

### Rationale

Provides a single current canonical history endpoint.

### Source

- REM-07-590
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-326

### Title

Conflicting Successors Create Detectable Fork

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Two conflicting successors to one Relay Commit **MUST** create a detectable Fork.

### Rationale

Ensures divergent histories cannot remain indistinguishable.

### Source

- REM-07-591
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-327

### Title

Provider Attestation Does Not Replace Identity Authority

**Level:** Constitutional

**Normative Keyword:** **MAY**, **MUST NOT**

### Statement

A Provider **MAY** attest to a Relay Commit but **MUST NOT** replace Identity authority.

### Rationale

Permits Provider evidence without transferring underlying Identity authority.

### Source

- REM-07-592
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-328

### Title

Historical Commit Verifiability After Migration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Historical Relay Commits **MUST** remain verifiable after Provider migration.

### Rationale

Preserves verification continuity across Provider replacement.

### Source

- REM-07-593
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-329

### Title

Key Rotation Preserves Earlier Valid Commits

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Key rotation **MUST NOT** invalidate Relay Commits that were validly signed before rotation.

### Rationale

Maintains acceptance-time validity across key lifecycle changes.

### Source

- REM-07-594
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-330

### Title

Erasure with Minimum Integrity Evidence

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Deleted content **MAY** be erased while minimum integrity evidence is retained.

### Rationale

Reconciles erasure with bounded historical verification evidence.

### Source

- REM-07-595
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-331

### Title

Export Matches Declared Head and State Root

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Repository export **MUST** match its declared Repository Head and State Root.

### Rationale

Binds exported state to its declared canonical endpoint and integrity root.

### Source

- REM-07-596
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-332

### Title

Current-Provider-Independent Verification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Repository verification **MUST** be possible independently of the current Provider.

### Rationale

Makes verification portable and reduces reliance on the serving Provider.

### Source

- REM-07-597
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-333

### Title

Unknown Schema Preserves Integrity Evidence

**Level:** Constitutional

**Normative Keyword:** **MAY**, **MUST NOT**

### Statement

An unknown Schema **MAY** limit interpretation of a Relay Record but **MUST NOT** prevent preservation of the Record's integrity evidence.

### Rationale

Separates semantic interpretability from preservation of integrity evidence.

### Source

- REM-07-598
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. Each invariant preserves its source permission, obligation, prohibition and qualification.

---

# 5. Editorial QA

- Covered source: Section 85; `REM-07-584`–`598`.
- Previous endpoint: `REL-COM-318`; current range: `REL-COM-319`–`333`.
- All fifteen REM entries are represented by fifteen independently traceable catalogue requirements.
- Each invariant retains its original normative strength.
- Provider attestation preserves both the `MAY` and `MUST NOT` clauses.
- Unknown-Schema handling preserves both the interpretation `MAY` and integrity-preservation `MUST NOT`.
- No invariant is merged with a weaker or stronger requirement.
- No implementation mechanism is invented.

---

# Editorial Review Notes

Part 62 preserves the complete Commit invariant set as the constitutional boundary for implementations and later canonical drafting.