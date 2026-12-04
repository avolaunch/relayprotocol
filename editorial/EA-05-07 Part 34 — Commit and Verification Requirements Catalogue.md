# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 34 — Deleted-Content Verification Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves verifiable evidence that erased content existed while maintaining the boundary that retained hashes and metadata do not reconstruct the erased content.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 57 and verified REM-07 requirements `REM-07-394` through `REM-07-401`.

---

# 3. Requirements

---

## REL-COM-168

### Title

Optional Post-Erasure Verification Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

After content erasure, a Relay Repository **MAY** retain:

- the Record URI;
- the deleted Record version number;
- the prior Content Hash;
- the deletion Commit;
- a tombstone; and
- the authorising authority.

### Rationale

Limited identity, integrity and authority metadata can preserve deletion traceability without requiring retention of the erased Record body.

### Source

- REM-07-394
- REM-07-395
- REM-07-396
- REM-07-397
- REM-07-398
- REM-07-399
- `design-notes/07-commit-and-verification-model.md`, Section 57

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-169

### Title

Deleted-Version Existence Proof

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Post-erasure verification evidence **MUST** be capable of proving that a version with the recorded Content Hash existed without retaining the erased content itself.

### Rationale

Relay must reconcile deletion with independently checkable evidence of prior version existence while preserving the erasure outcome.

### Source

- REM-07-400
- `design-notes/07-commit-and-verification-model.md`, Section 57

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

## REL-COM-170

### Title

No Hash-Based Reconstruction Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** represent a retained Content Hash as enabling reconstruction of deleted content.

### Rationale

A Content Hash is integrity and existence evidence, not a reversible copy of the erased content.

### Source

- REM-07-401
- `design-notes/07-commit-and-verification-model.md`, Section 57

### Related Invariants

- CI-08
- CI-09
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. The optional retained fields are normative permissions, not a mandatory tombstone schema or minimum retention set.

---

# 5. Editorial QA

- Covered source: Section 57; `REM-07-394`–`401`.
- Previous endpoint: `REL-COM-167`; current range: `REL-COM-168`–`170`.
- All eight REM entries are represented.
- Six same-strength, same-context retention permissions are consolidated without changing `MAY` strength or making the list mandatory.
- Existence proof remains mandatory and explicitly excludes retention of erased content.
- The reconstruction boundary remains a separate `MUST NOT` claim-control requirement.
- No tombstone schema, retention duration or proof format is invented.

---

# Editorial Review Notes

Part 34 preserves deletion verifiability without weakening erasure or treating a retained hash as recoverable content.