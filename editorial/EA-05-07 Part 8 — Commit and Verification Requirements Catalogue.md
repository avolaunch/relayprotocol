# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 8 — Content Hashes and Cryptographic Agility

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Content Hash semantics, algorithm identification, historical verification and cryptographic agility without selecting the illustrative algorithms.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 13–15 and verified REM-07 requirements `REM-07-136` through `REM-07-156`. Section 16 and later proof requirements are deferred.

---

# 3. Requirements

---

## REL-COM-032

### Title

Content Hash Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Content Hash **MUST** be a cryptographic digest of a Relay Record version, Blob or other immutable representation.

### Rationale

The digest binds a stable cryptographic reference to the exact immutable representation being verified.

### Source

- REM-07-136
- `design-notes/07-commit-and-verification-model.md`, Section 13

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-033

### Title

Content Alteration and Byte Verification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Content Hash **MUST** enable a verifier to detect alteration of the hashed representation, subject to the security of the hash algorithm, and Content Hash verification **MUST** establish whether retrieved bytes match the referenced hashed bytes.

### Rationale

Content hashing supplies byte-level integrity evidence while retaining the necessary dependency on the identified algorithm's security.

### Source

- REM-07-138
- REM-07-139
- `design-notes/07-commit-and-verification-model.md`, Section 13

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-034

### Title

Qualified Hash-Equality Interpretation

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Two identical Content Hashes **MUST** be treated as referring to identical hashed content only subject to the security properties of the identified hash function.

### Rationale

Hash equality is cryptographic evidence, not an unconditional mathematical identity claim independent of collision resistance and later security findings.

### Source

- REM-07-140
- `design-notes/07-commit-and-verification-model.md`, Section 13

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-035

### Title

Content Hash Does Not Prove Authorship

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** represent Content Hash verification alone as proof of who created the content.

### Rationale

A digest proves correspondence with hashed bytes, not human or Application authorship.

### Source

- REM-07-141
- `design-notes/07-commit-and-verification-model.md`, Section 13

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-036

### Title

Hash Algorithm Identification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every Relay hash **MUST** include a hash-algorithm identifier.

### Rationale

Algorithm qualification lets verifiers interpret historical hashes correctly and permits controlled algorithm evolution.

### Source

- REM-07-142
- `design-notes/07-commit-and-verification-model.md`, Section 14

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-COM-037

### Title

Hash Algorithm Upgrade Support

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

The Relay Protocol **MUST** permit hash-algorithm upgrades and **MUST NOT** assume that any one hash algorithm remains secure forever.

### Rationale

Long-lived identities and histories require cryptographic replacement without freezing the protocol to an algorithm that may later weaken.

### Source

- REM-07-144
- REM-07-145
- `design-notes/07-commit-and-verification-model.md`, Section 14

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-COM-038

### Title

Historical Hash Verification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Record or Commit **SHOULD** remain verifiable using the hash algorithm that was valid when it was created, subject to later security policy.

### Rationale

Historical validity should survive ordinary algorithm evolution, while later security policy can qualify reliance on a compromised algorithm.

### Source

- REM-07-146
- `design-notes/07-commit-and-verification-model.md`, Section 14

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-COM-039

### Title

Cryptographic Agility

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** support cryptographic agility.

### Rationale

Agility permits long-term verification and controlled evolution as algorithms, threat models and implementation guidance change.

### Source

- REM-07-147
- `design-notes/07-commit-and-verification-model.md`, Section 15

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-COM-040

### Title

Future Hash-Algorithm Evolution

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A future Relay Protocol version **MAY**:

1. approve new hash algorithms;
2. deprecate weak hash algorithms;
3. require re-checkpointing;
4. permit dual hashes during migration; and
5. distinguish historically valid algorithms from currently recommended algorithms.

### Rationale

The permissions preserve multiple evolution mechanisms without prematurely requiring any one migration strategy.

### Source

- REM-07-148
- REM-07-149
- REM-07-150
- REM-07-151
- REM-07-152
- `design-notes/07-commit-and-verification-model.md`, Section 15

### Related Invariants

- CI-03
- CI-08
- CI-10
- CI-12
- AI-04

---

## REL-COM-041

### Title

Logical Identifier Stability Across Hash Changes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Changing the hash algorithm **MUST NOT** change the logical Record URI or Relay Identifier.

### Rationale

Cryptographic representation can evolve without changing the persistent logical identity of the person or Record.

### Source

- REM-07-153
- REM-07-154
- `design-notes/07-commit-and-verification-model.md`, Section 15

### Related Invariants

- CI-01
- CI-05
- CI-10
- CI-12

---

## REL-COM-042

### Title

New Representation or Checkpoint After Hash Change

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Changing the hash algorithm **MAY** produce a new cryptographic representation or a new Checkpoint.

### Rationale

New cryptographic evidence can reflect upgraded algorithms while logical identifiers and historical continuity remain stable.

### Source

- REM-07-155
- REM-07-156
- `design-notes/07-commit-and-verification-model.md`, Section 15

### Related Invariants

- CI-05
- CI-08
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-07-137`: the example Content Hash remains non-normative and does not mandate SHA-256.
- `REM-07-143`: SHA-256, SHA-512 and BLAKE3 forms remain illustrative and are neither approved nor mandated here.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-032 | REM-07-136 | Content Hash definition retained |
| REL-COM-033 | REM-07-138–139 | Alteration detection and byte comparison combined with security qualification |
| REL-COM-034–039 | REM-07-140–142, 144–147 | Hash semantics, boundaries, identification, upgrade and historical-verification rules retained |
| REL-COM-040 | REM-07-148–152 | Five future-version permissions consolidated at `MAY` |
| REL-COM-041 | REM-07-153–154 | Record URI and Relay Identifier stability combined |
| REL-COM-042 | REM-07-155–156 | New representation and Checkpoint permissions combined |

All twenty-one REM entries are represented or explicitly accounted for.

---

# 6. Editorial QA

- Covered source: Sections 13–15; `REM-07-136`–`156`.
- Previous endpoint: `REL-COM-031`; current range: `REL-COM-032`–`042`.
- Hash-function security and later-policy qualifications remain explicit.
- Historical verification and cryptographic agility remain `SHOULD`.
- Future-version options remain `MAY`.
- Logical identifiers remain stable under `MUST NOT`.
- No illustrative algorithm is selected.
- No Section 16 material is included.

---

# Editorial Review Notes

Part 8 provides cryptographic evolution without sacrificing stable identifiers, historical traceability or claim accuracy.
