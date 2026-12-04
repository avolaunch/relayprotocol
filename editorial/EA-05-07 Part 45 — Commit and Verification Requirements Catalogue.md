# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 45 — Encrypted-Blob Hash Semantics

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft — Open Design Issue Preserved

---

# 1. Purpose

This part records the mandatory need to define encrypted-Blob hash semantics while preserving the unresolved choice between plaintext, ciphertext and dual identity.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 68 and verified REM-07 requirements `REM-07-465` through `REM-07-469`.

---

# 3. Requirements

---

## REL-COM-218

### Title

Encrypted-Blob Permanent-Hash Semantics

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Unresolved design requirement:** the Relay Protocol **MUST** define whether an encrypted Blob's permanent hash applies to plaintext, ciphertext or both.

### Rationale

Verification, equality disclosure, re-encryption and storage identity cannot be implemented interoperably until the hash target is explicitly defined.

### Source

- REM-07-465
- REM-07-469
- `design-notes/07-commit-and-verification-model.md`, Section 68

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-219

### Title

Separate Plaintext and Ciphertext Identifiers

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Unresolved design space:** Relay **MAY** define separate identifiers for plaintext content identity and ciphertext storage identity.

### Rationale

Separate identifiers are a permitted approach to distinguish stable content identity from the representation that may change when encrypted content is re-encrypted.

### Source

- REM-07-467
- `design-notes/07-commit-and-verification-model.md`, Section 68

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

- `REM-07-466` records non-normative trade-offs: plaintext hashing improves content identity but may disclose equality; ciphertext hashing preserves storage confidentiality but changes on re-encryption.
- `REM-07-468` gives `plaintextContentHash` and `ciphertextStorageHash` only as illustrative field names.
- `REM-07-469` remains an explicit Open Question. No plaintext, ciphertext or dual-hash design is selected.

---

# 5. Editorial QA

- Covered source: Section 68; `REM-07-465`–`469`.
- Previous endpoint: `REL-COM-217`; current range: `REL-COM-218`–`219`.
- All five REM entries are represented or explicitly accounted for.
- The protocol-level obligation to define semantics retains `MUST`.
- Separate identifiers remain a `MAY`, not a selected solution.
- Trade-offs and example field names remain non-normative.
- The open question and unresolved status are visible in metadata, statements and accounting.
- No encrypted-Blob identity design is invented.

---

# Editorial Review Notes

Part 45 catalogues the obligation and permitted design space without resolving the founder-level encrypted-Blob hash choice.