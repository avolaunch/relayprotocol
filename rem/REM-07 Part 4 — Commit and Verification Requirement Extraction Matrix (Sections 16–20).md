# REM-07 Part 4 — Commit and Verification Requirement Extraction Matrix (Sections 16–20)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 16–20 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-156`.

---

## Extraction scope

This part covers Sections 16–20: Repository State Root, commit-chain limitations, Inclusion Proof, Absence Proof and Commit Signature.

Requirement identifiers continue at `REM-07-157`.

---

# 16. Repository State Root

## REM-07-157 — Repository State Root definition

**Source**  
Section 16: “The Repository State Root is a cryptographic summary of the repository state after a commit.”

**Requirement**  
A Repository State Root MUST cryptographically summarise the Relay Repository state produced after a Commit.

**Classification**  
Core object definition; state integrity; Commit result.

---

## REM-07-158 — Record-inclusion verification

**Source**  
Section 16: the Repository State Root “should allow verification that” a particular record belongs to the state.

**Requirement**  
A Repository State Root SHOULD allow verification that a particular Relay Record belongs to the represented state.

**Classification**  
Recommended State Root capability; record inclusion; independent verification.

---

## REM-07-159 — Qualified record-absence verification

**Source**  
Section 16: the Repository State Root “should allow verification that” a particular record is absent where supported.

**Requirement**  
A Repository State Root SHOULD allow verification that a particular Relay Record is absent where absence proofs are supported.

**Classification**  
Recommended State Root capability; record absence; independent verification.

**Notes**  
The source qualification “where supported” remains explicit.

---

## REM-07-160 — Export-state verification

**Source**  
Section 16: the Repository State Root “should allow verification that” the exported repository matches the declared state.

**Requirement**  
A Repository State Root SHOULD allow verification that an exported Relay Repository matches the declared state.

**Classification**  
Recommended State Root capability; export integrity; independent verification.

---

## REM-07-161 — Provider-state comparison

**Source**  
Section 16: the Repository State Root “should allow verification that” two providers hold the same state.

**Requirement**  
A Repository State Root SHOULD allow verification whether two Providers hold the same Repository state.

**Classification**  
Recommended State Root capability; Provider comparison; independent verification.

---

## REM-07-162 — Migration-completeness verification

**Source**  
Section 16: the Repository State Root “should allow verification that” migration transferred the complete state.

**Requirement**  
A Repository State Root SHOULD allow verification whether migration transferred the complete Repository state.

**Classification**  
Recommended State Root capability; migration integrity; independent verification.

---

## REM-07-163 — Authenticated data structure may produce State Root

**Source**  
Section 16: “The state root may be produced by an authenticated data structure...”

**Requirement**  
A Repository State Root MAY be produced by a deterministic authenticated data structure.

**Classification**  
Architecture permission; authenticated data structure; implementation flexibility.

---

## REM-07-164 — Authenticated-structure examples are non-normative

**Source**  
Section 16 lists a Merkle tree, Merkle search tree, Merkle DAG or another deterministic authenticated index as examples.

**Requirement**  
**Non-normative Example:** a Repository State Root may be produced using a Merkle tree, Merkle search tree, Merkle DAG or another deterministic authenticated index.

**Classification**  
Non-normative; illustrative data structures; State Root.

**Notes**  
No listed structure is selected as the Relay v0.1 design.

---

# 17. Why a commit chain alone may be insufficient

## REM-07-165 — Hash-linked chain proves Commit ordering

**Source**  
Section 17: “A simple hash-linked commit chain proves ordering...”

**Requirement**  
A hash-linked Commit chain MUST enable verification of Commit ordering.

**Classification**  
Commit-chain capability; ordering; history integrity.

---

## REM-07-166 — Record verification may require full replay

**Source**  
Section 17: verifying one Record from a simple chain “may require replaying all commits.”

**Requirement**  
A verifier MAY need to replay the complete Commit history when verifying a Record from a chain without an efficient authenticated Repository structure.

**Classification**  
Verification-cost qualification; history replay; scalability.

---

## REM-07-167 — Authenticated structure may provide efficient proofs

**Source**  
Section 17: “An authenticated repository structure can provide efficient proofs...”

**Requirement**  
An authenticated Repository structure MAY provide efficient proofs about Repository state.

**Classification**  
Authenticated structure; efficient proofs; scalability.

---

## REM-07-168 — Efficient proofs avoid full download

**Source**  
Section 17: efficient proof may operate “without downloading the full repository.”

**Requirement**  
An efficient Repository proof SHOULD be verifiable without downloading the complete Relay Repository.

**Classification**  
Recommended proof property; selective verification; data minimisation.

---

## REM-07-169 — Record-inclusion proof example is non-normative

**Source**  
Section 17 illustrates a proof that `Record post_123 exists in Repository Head H`.

**Requirement**  
**Non-normative Example:** an authenticated structure may prove that a named Record exists at a specified Repository Head.

**Classification**  
Non-normative; illustrative proof claim; record inclusion.

---

## REM-07-170 — Relay v0.1 inclusion verification

**Source**  
Section 17: “Relay v0.1 should support efficient record-inclusion verification.”

**Requirement**  
Relay v0.1 SHOULD support efficient Relay Record inclusion verification.

**Classification**  
Recommended v0.1 capability; inclusion proof; scalability.

---

## REM-07-171 — Qualified simpler first implementation

**Source**  
Section 17: “The first reference implementation may use a simpler structure if it remains compatible with later optimisation.”

**Requirement**  
The first reference implementation MAY use a simpler Repository structure only if it remains compatible with later optimisation.

**Classification**  
Provisional implementation permission; forward compatibility; optimisation.

**Notes**  
The compatibility condition is mandatory to the permission.

---

# 18. Inclusion Proof

## REM-07-172 — Inclusion Proof definition

**Source**  
Section 18: “An Inclusion Proof demonstrates that a record or record version is represented in a particular Repository State Root.”

**Requirement**  
An Inclusion Proof MUST demonstrate that a Relay Record or Record version is represented in a specified Repository State Root.

**Classification**  
Core object definition; record inclusion; State Root.

---

## REM-07-173 — Proof Repository Identifier

**Source**  
Section 18: “The proof should identify” the Repository Identifier.

**Requirement**  
An Inclusion Proof SHOULD identify the Repository Identifier.

**Classification**  
Recommended proof field; repository binding; independent verification.

---

## REM-07-174 — Proof Repository Head

**Source**  
Section 18: “The proof should identify” the Repository Head.

**Requirement**  
An Inclusion Proof SHOULD identify the Repository Head.

**Classification**  
Recommended proof field; state binding; independent verification.

---

## REM-07-175 — Proof Record URI

**Source**  
Section 18: “The proof should identify” the Record URI.

**Requirement**  
An Inclusion Proof SHOULD identify the Record URI.

**Classification**  
Recommended proof field; record identity; independent verification.

---

## REM-07-176 — Proof Record version or Content Hash

**Source**  
Section 18: “The proof should identify” the record version or content hash.

**Requirement**  
An Inclusion Proof SHOULD identify the Record version or Content Hash.

**Classification**  
Recommended proof field; version integrity; independent verification.

---

## REM-07-177 — Proof path

**Source**  
Section 18: “The proof should identify” the proof path.

**Requirement**  
An Inclusion Proof SHOULD identify the proof path.

**Classification**  
Recommended proof field; authenticated structure; independent verification.

---

## REM-07-178 — Proof verification algorithm

**Source**  
Section 18: “The proof should identify” the verification algorithm.

**Requirement**  
An Inclusion Proof SHOULD identify the verification algorithm.

**Classification**  
Recommended proof field; algorithm identification; independent verification.

---

## REM-07-179 — Provider-independent inclusion confirmation

**Source**  
Section 18: a verifier can confirm inclusion “without trusting the serving provider.”

**Requirement**  
An Inclusion Proof MUST enable a verifier to confirm Record inclusion without trusting the serving Provider.

**Classification**  
Provider-independent verification; inclusion proof; trust reduction.

---

# 19. Absence Proof

## REM-07-180 — Absence Proof definition

**Source**  
Section 19: “An Absence Proof demonstrates that no active record exists at a specified repository position in a particular state.”

**Requirement**  
An Absence Proof MUST demonstrate that no active Relay Record exists at the specified Repository position in the specified state.

**Classification**  
Core object definition; record absence; state verification.

---

## REM-07-181 — Absence-proof uses are non-normative

**Source**  
Section 19 lists proving an unused Record Key, verifying deletion, checking singleton Records and validating migration completeness as possible uses.

**Requirement**  
**Non-normative Example:** an Absence Proof may support unused-Record-Key, deletion, singleton and migration-completeness checks.

**Classification**  
Non-normative; illustrative uses; absence proof.

---

## REM-07-182 — Absence Proof depends on authenticated structure

**Source**  
Section 19: “Absence proofs are more complex than inclusion proofs and depend on the authenticated data structure.”

**Requirement**  
An Absence Proof MUST be defined and verified according to the authenticated data structure that produces the applicable Repository State Root.

**Classification**  
Structure dependency; verification algorithm; proof validity.

**Notes**  
The source also notes greater complexity than Inclusion Proofs without defining a measurable complexity threshold.

---

## REM-07-183 — Optional v0.1 Absence Proofs

**Source**  
Section 19: “Relay v0.1 may make them optional.”

**Requirement**  
Relay v0.1 MAY make Absence Proof support optional.

**Classification**  
Optional v0.1 capability; absence verification; implementation scope.

---

# 20. Commit Signature

## REM-07-184 — Valid Commit Signature required

**Source**  
Section 20: “A commit must contain a valid cryptographic signature.”

**Requirement**  
Every Relay Commit MUST contain a valid cryptographic signature.

**Classification**  
Mandatory Commit field; signature validity; authorisation.

---

## REM-07-185 — Signature binds Repository

**Source**  
Section 20: “The signature binds” repository.

**Requirement**  
A Commit Signature MUST bind the Repository into the signed Commit representation.

**Classification**  
Signature coverage; repository binding; tamper evidence.

---

## REM-07-186 — Signature binds previous Commit

**Source**  
Section 20: “The signature binds” previous commit.

**Requirement**  
A Commit Signature MUST bind the previous-Commit reference into the signed Commit representation.

**Classification**  
Signature coverage; history linkage; tamper evidence.

---

## REM-07-187 — Signature binds Operations

**Source**  
Section 20: “The signature binds” operations.

**Requirement**  
A Commit Signature MUST bind the Operation set into the signed Commit representation.

**Classification**  
Signature coverage; operation integrity; tamper evidence.

---

## REM-07-188 — Signature binds State Root

**Source**  
Section 20: “The signature binds” resulting state root.

**Requirement**  
A Commit Signature MUST bind the resulting Repository State Root into the signed Commit representation.

**Classification**  
Signature coverage; state integrity; tamper evidence.

---

## REM-07-189 — Signature binds authorisation

**Source**  
Section 20: “The signature binds” authorisation information.

**Requirement**  
A Commit Signature MUST bind the authorisation information into the signed Commit representation.

**Classification**  
Signature coverage; authority evidence; tamper evidence.

---

## REM-07-190 — Signature binds time or sequence

**Source**  
Section 20: “The signature binds” timestamp or sequence information.

**Requirement**  
A Commit Signature MUST bind the timestamp or sequence information into the signed Commit representation.

**Classification**  
Signature coverage; ordering metadata; tamper evidence.

---

## REM-07-191 — Signature binds protocol version

**Source**  
Section 20: “The signature binds” protocol version.

**Requirement**  
A Commit Signature MUST bind the protocol version into the signed Commit representation.

**Classification**  
Signature coverage; version binding; tamper evidence.

---

## REM-07-192 — Signature proves private-key authorisation

**Source**  
Section 20: a valid signature proves that the holder of the relevant private key authorised the signed Commit representation.

**Requirement**  
A valid Commit Signature MUST provide cryptographic evidence that the holder of the relevant private key authorised the signed Commit representation.

**Classification**  
Signature evidence; private-key authority; non-repudiation boundary.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 16–20; Section 21 and later signing-authority requirements are excluded.
- Authenticated-structure and proof-use examples remain illustrative.

## Numbering verification

- Previous endpoint: `REM-07-156`.
- Current range: `REM-07-157` through `REM-07-192`.
- Thirty-six identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- State Root capabilities, proof fields and signature-bound fields remain independently traceable.
- “Where supported”, security, structure-dependency and forward-compatibility qualifications remain explicit.

## Normative-language verification

- State Root and proof capabilities retain their source `SHOULD`, `MAY` and `MUST` distinctions.
- Optional Absence Proof support remains `MAY`.
- Commit Signature presence and binding remain mandatory.
- The simpler first-reference structure remains permitted only with later-optimisation compatibility.

## Non-normative verification

- Merkle structures, proof claims and Absence Proof use cases remain non-normative.
- No authenticated data structure or hash algorithm is selected.

## Editorial verification

- Repository-state verification remains Provider-independent.
- Commit-chain ordering remains distinct from efficient Record inclusion.
- Inclusion and absence proofs remain distinct.
- Signature evidence remains tied to the signed representation and relevant private key.
