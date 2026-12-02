# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 9 — Blob Identity and Destination Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines storage-independent blob identity and the verification checks the Destination Provider must complete before activation.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 24–25 and verified REM-06 entries `REM-06-177` through `REM-06-193`.

The content-addressed blob identifier is retained as a non-normative example. Section 26 and later verification-report requirements are deferred.

---

# 3. Requirements

---

## REL-MIG-157

### Title

Permanent Blob Identity Is Storage-URL Independent

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A blob’s permanent identity **MUST NOT** depend on its current storage URL.

### Rationale

Storage-URL independence allows blob identity and record references to survive Provider and storage-location changes.

### Source

- REM-06-177
- `design-notes/06-migration-and-portability-model.md`, Section 24

### Related Invariants

- CI-03
- CI-05
- CI-10
- AI-04

---

## REL-MIG-158

### Title

Destination May Change Blob-serving URL Without Changing References

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** serve a permanently identified blob from a new URL without changing records that reference that blob.

### Rationale

A new serving URL can improve locality or Provider independence without rewriting stable record references.

### Source

- REM-06-179
- `design-notes/06-migration-and-portability-model.md`, Section 24

### Related Invariants

- CI-03
- CI-05
- CI-10
- AI-04

---

## REL-MIG-159

### Title

Temporary Source URLs Should Not Become Canonical Identifiers

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Temporary Source Provider URLs **SHOULD NOT** become permanent canonical blob identifiers.

### Rationale

Temporary transport locations must not become permanent identifiers that recreate Source Provider dependence.

### Source

- REM-06-180
- `design-notes/06-migration-and-portability-model.md`, Section 24

### Related Invariants

- CI-03
- CI-05
- CI-10
- AI-04

---

## REL-MIG-160

### Title

Verify Relay Identifier Consistency

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify Relay Identifier consistency.

### Rationale

Verifying relay identifier consistency establishes a required part of destination confidence before activation.

### Source

- REM-06-181
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-161

### Title

Verify Repository Identifier Consistency

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify Repository Identifier consistency.

### Rationale

Verifying repository identifier consistency establishes a required part of destination confidence before activation.

### Source

- REM-06-182
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-162

### Title

Verify Identity Document Chain

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify the Identity Document chain.

### Rationale

Verifying identity document chain establishes a required part of destination confidence before activation.

### Source

- REM-06-183
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-01
- CI-02
- CI-08
- AI-04

---

## REL-MIG-163

### Title

Verify Commit Signatures

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify commit signatures.

### Rationale

Verifying commit signatures establishes a required part of destination confidence before activation.

### Source

- REM-06-184
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-02

---

## REL-MIG-164

### Title

Verify Commit Ordering

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify commit ordering.

### Rationale

Verifying commit ordering establishes a required part of destination confidence before activation.

### Source

- REM-06-185
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-02

---

## REL-MIG-165

### Title

Verify Repository Head

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify the Repository Head.

### Rationale

Verifying repository head establishes a required part of destination confidence before activation.

### Source

- REM-06-186
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-02

---

## REL-MIG-166

### Title

Verify Record Hashes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify record hashes.

### Rationale

Verifying record hashes establishes a required part of destination confidence before activation.

### Source

- REM-06-187
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-167

### Title

Verify Record Schemas

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify record schemas.

### Rationale

Verifying record schemas establishes a required part of destination confidence before activation.

### Source

- REM-06-188
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-09
- CI-10
- AI-04

---

## REL-MIG-168

### Title

Verify Tombstones

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify tombstones.

### Rationale

Verifying tombstones establishes a required part of destination confidence before activation.

### Source

- REM-06-189
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-09
- CI-10
- AI-04

---

## REL-MIG-169

### Title

Verify Blob Hashes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify blob hashes.

### Rationale

Verifying blob hashes establishes a required part of destination confidence before activation.

### Source

- REM-06-190
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-170

### Title

Verify Export Integrity Root

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify the export integrity root.

### Rationale

Verifying export integrity root establishes a required part of destination confidence before activation.

### Source

- REM-06-191
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-171

### Title

Verify Migration Authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify migration authority.

### Rationale

Verifying migration authority establishes a required part of destination confidence before activation.

### Source

- REM-06-192
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-172

### Title

Unverifiable Repository Must Not Activate

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** activate a repository it cannot verify.

### Rationale

Activation without successful verification would convert untrusted imported state into operational authority.

### Source

- REM-06-193
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-178 — Content-addressed blob identifier

The example `blob:sha256:...` notation remains **non-normative**. It generates no `REL-MIG` identifier and does not prescribe a final blob-identifier syntax.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-177`–`REM-06-193`.
- All 17 REM entries are represented or explicitly accounted for.
- Section 26 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-156`.
- Current range: `REL-MIG-157`–`REL-MIG-172`.
- The 16 identifiers are continuous and unique.

### Normative-strength verification

- URL-independent blob identity retains `MUST NOT`.
- Destination URL change remains `MAY`.
- Temporary canonical identifiers retain `SHOULD NOT`.
- Every destination verification check remains `MUST`.
- Activation of an unverifiable repository remains `MUST NOT`.
- Example syntax remains non-normative.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section.

---

# Editorial Review Notes

Part 9 keeps blob references stable across storage changes and makes Destination Provider activation conditional on verification of identity, history, records, blobs, authority and the export integrity root.

This part is ready for founder review and later canonical assembly.

