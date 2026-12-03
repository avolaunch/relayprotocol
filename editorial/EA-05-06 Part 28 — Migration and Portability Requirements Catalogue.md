# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 28 — Private Encryption and Re-encryption

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines encrypted-record portability, key continuity and the representation changes permitted during re-encryption without changing logical Record identity.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 62–63 and verified REM-06 entries `REM-06-398` through `REM-06-411`.

Illustrative reasons for re-encryption remain non-normative. Representation changes do not weaken the logical Record URI invariant.

---

# 3. Requirements

---

## REL-MIG-360

### Title

Destination Serves Authorised Ciphertext

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that the Destination Provider can serve authorised ciphertext.

### Rationale

The destination must remain capable of serving protected records within their authorisation model.

### Source

- REM-06-398
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-03
- CI-04
- CI-05

---

## REL-MIG-361

### Title

User-controlled Keys Remain Available

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that user-controlled keys remain available.

### Rationale

Key availability preserves user control and continued access to migrated encrypted state.

### Source

- REM-06-399
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-362

### Title

Source-provider-only Keys Are Not Required

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that Source-Provider-only keys are not required to use the migrated repository.

### Rationale

Dependence on source-only keys would make encrypted state non-portable after migration.

### Source

- REM-06-400
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-03
- CI-04
- AI-04

---

## REL-MIG-363

### Title

Update Key Wrapping Where Necessary

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that key wrapping is updated where necessary.

### Rationale

Necessary wrapping updates allow authorised keys and destination key-management arrangements to protect migrated content.

### Source

- REM-06-401
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-364

### Title

Prevent Unintended Destination Plaintext Access

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that Destination Provider staff do not gain unintended plaintext access.

### Rationale

Migration must not expand plaintext access merely because ciphertext moves to a new provider.

### Source

- REM-06-402
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-365

### Title

Revoked Source Keys Cannot Decrypt Future Content

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that revoked Source Provider keys cannot decrypt future content.

### Rationale

Forward isolation prevents revoked source credentials from retaining access after authority moves.

### Source

- REM-06-403
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-366

### Title

Migration Model May Require Re-encryption

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration model **MAY** require re-encryption.

### Rationale

Different provider, key-management or recipient arrangements may require a cryptographic representation transition.

### Source

- REM-06-404
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-367

### Title

Re-encryption Preserves Logical Record URI

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Re-encryption **MUST NOT** change the logical Record URI.

### Rationale

Cryptographic representation changes must not create a new logical record identity.

### Source

- REM-06-406
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-368

### Title

Re-encryption May Change Ciphertext

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Re-encryption **MAY** change ciphertext.

### Rationale

New encryption inputs or keys naturally produce a different encrypted representation.

### Source

- REM-06-407
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-03
- CI-04
- CI-05

---

## REL-MIG-369

### Title

Re-encryption May Change Storage Representation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Re-encryption **MAY** change the storage representation.

### Rationale

Destination storage and encryption arrangements may encode the protected content differently.

### Source

- REM-06-408
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-MIG-370

### Title

Re-encryption May Change Encryption Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Re-encryption **MAY** change encryption metadata.

### Rationale

Key, algorithm or recipient changes may require updated metadata while logical identity remains stable.

### Source

- REM-06-409
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-03
- CI-04
- CI-05

---

## REL-MIG-371

### Title

Re-encryption May Change Ciphertext-based Blob Hash

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Re-encryption **MAY** change a blob storage hash where that hash applies to ciphertext.

### Rationale

A hash of ciphertext can change with the encrypted representation even though the logical record remains unchanged.

### Source

- REM-06-410
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-372

### Title

Define Content-identifier Representation Basis

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** define whether content identifiers refer to plaintext or to the encrypted representation.

### Rationale

Explicit identifier semantics are required to interpret identity and integrity across re-encryption.

### Source

- REM-06-411
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-03
- CI-11
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-405 — Re-encryption circumstances

Replacing a Source Provider storage key, changing Destination Provider key-management systems, removing a compromised provider and updating recipient key sets remain **non-normative examples**. They generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-398`–`REM-06-411`.
- All fourteen entries are represented or explicitly accounted for.
- Section 64 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-359`.
- Current range: `REL-MIG-360`–`REL-MIG-372`.
- The thirteen identifiers are continuous and unique.

### Normative-strength verification

- Encrypted-data portability and identifier-semantics duties retain `MUST`.
- Logical Record URI change retains `MUST NOT`.
- Re-encryption and qualified representation changes retain `MAY`.
- Necessary key wrapping and ciphertext-hash qualifications remain visible.
- Re-encryption circumstances remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example circumstances remain outside normative numbering.

---

# Editorial Review Notes

Part 28 preserves encrypted-record usability and logical identity while permitting the representation changes inherent in provider-independent re-encryption.

This part is ready for founder review and later canonical assembly.
