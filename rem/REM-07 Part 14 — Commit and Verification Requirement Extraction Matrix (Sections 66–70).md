# REM-07 Part 14 — Commit and Verification Requirement Extraction Matrix (Sections 66–70)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 66–70 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-452`.

---

## Extraction scope

This part covers Sections 66–70: Schema disappearance, Blob verification, encrypted-Blob verification, migration verification and Source/Destination comparison.

Requirement identifiers continue at `REM-07-453`.

---

# 66. Schema disappearance

## REM-07-453 — Historical Records remain preservable

**Source**  
Section 66: “If a schema publisher disappears, historical records must remain preservable and verifiable.”

**Requirement**  
Historical Relay Records MUST remain preservable if their Schema publisher disappears.

**Classification**  
Schema disappearance; Record preservation; Application independence.

---

## REM-07-454 — Historical Records remain verifiable

**Source**  
Section 66: “If a schema publisher disappears, historical records must remain preservable and verifiable.”

**Requirement**  
Historical Relay Records MUST remain verifiable if their Schema publisher disappears.

**Classification**  
Schema disappearance; historical verification; Application independence.

---

## REM-07-455 — Export carries durable Schema evidence

**Source**  
Section 66: an export should include the Schema, a verifiable copy, or a stable integrity-addressed reference.

**Requirement**  
A Repository export SHOULD include the applicable Schema, a verifiable Schema copy, or a stable integrity-addressed Schema reference.

**Classification**  
Recommended export content; alternative Schema evidence; portability.

---

## REM-07-456 — Application cannot invalidate Records by deleting Schema

**Source**  
Section 66: “An application should not be able to invalidate user records by deleting its online schema definition.”

**Requirement**  
An Application SHOULD NOT be able to invalidate user Relay Records by deleting its online Schema definition.

**Classification**  
Application independence; Schema availability; historical validity.

---

# 67. Blob verification

## REM-07-457 — Blob verification recalculates Content Hash

**Source**  
Section 67: “A blob is verified by recalculating its content hash.”

**Requirement**  
A verifier MUST recalculate a Blob's Content Hash when cryptographically verifying the Blob.

**Classification**  
Blob integrity; Content Hash; independent verification.

---

## REM-07-458 — Blob hash-algorithm confirmation

**Source**  
Section 67: “The verifier should confirm” algorithm.

**Requirement**  
A Blob verifier SHOULD confirm the hash algorithm.

**Classification**  
Recommended Blob-verification control; algorithm identification; completeness.

---

## REM-07-459 — Blob byte-length confirmation

**Source**  
Section 67: “The verifier should confirm” byte length.

**Requirement**  
A Blob verifier SHOULD confirm the Blob byte length.

**Classification**  
Recommended Blob-verification control; size integrity; completeness.

---

## REM-07-460 — Declared media-type confirmation

**Source**  
Section 67: “The verifier should confirm” media type where declared.

**Requirement**  
A Blob verifier SHOULD confirm the media type where declared.

**Classification**  
Recommended Blob-verification control; media metadata; completeness.

---

## REM-07-461 — Blob Content-Hash confirmation

**Source**  
Section 67: “The verifier should confirm” content hash.

**Requirement**  
A Blob verifier SHOULD confirm the Blob Content Hash.

**Classification**  
Recommended Blob-verification control; content integrity; completeness.

---

## REM-07-462 — Blob Record-reference confirmation

**Source**  
Section 67: “The verifier should confirm” record references.

**Requirement**  
A Blob verifier SHOULD confirm the Relay Record references to the Blob.

**Classification**  
Recommended Blob-verification control; reference integrity; completeness.

---

## REM-07-463 — Media type does not prove safety

**Source**  
Section 67: “Media type does not itself prove content safety.”

**Requirement**  
A verifier MUST NOT represent a declared Blob media type alone as proof of content safety.

**Classification**  
Verification boundary; media type; safety claim.

---

## REM-07-464 — Malware and policy checks remain separate

**Source**  
Section 67: “Malware and content-policy checks are separate.”

**Requirement**  
An implementation MUST distinguish Blob-integrity verification from malware and content-policy checks.

**Classification**  
Concern separation; security scanning; content policy.

---

# 68. Encrypted blob verification

## REM-07-465 — Encrypted-Blob hash target must be defined

**Source**  
Section 68: “For encrypted blobs, the protocol must define whether the permanent hash applies to” plaintext, ciphertext or both.

**Requirement**  
The Relay Protocol MUST define whether an encrypted Blob's permanent hash applies to plaintext, ciphertext or both.

**Classification**  
Unresolved mandatory design decision; encrypted Blob; hash semantics.

---

## REM-07-466 — Encrypted-hash trade-offs are non-normative

**Source**  
Section 68 notes that plaintext hashing improves identity but may leak equality, while ciphertext hashing preserves storage confidentiality but changes on re-encryption.

**Requirement**  
**Non-normative Design Analysis:** plaintext and ciphertext hashing have different identity, equality-leakage, confidentiality and re-encryption consequences.

**Classification**  
Non-normative; design trade-off; encrypted Blob.

---

## REM-07-467 — Separate encrypted-Blob identifiers permitted

**Source**  
Section 68: “Relay may need separate identifiers...”

**Requirement**  
Relay MAY define separate identifiers for plaintext content identity and ciphertext storage identity.

**Classification**  
Design permission; dual hashes; encrypted Blob.

---

## REM-07-468 — Encrypted-hash field names are non-normative

**Source**  
Section 68 gives `plaintextContentHash` and `ciphertextStorageHash` as example identifiers.

**Requirement**  
**Non-normative Example:** separate encrypted-Blob hashes may use labels resembling `plaintextContentHash` and `ciphertextStorageHash`.

**Classification**  
Non-normative; illustrative field names; encrypted Blob.

---

## REM-07-469 — Encrypted-Blob hash semantics remain open

**Source**  
Section 68: “This remains an open design issue.”

**Requirement**  
**Open Question:** whether permanent encrypted-Blob identity is derived from plaintext, ciphertext or both remains unresolved.

**Classification**  
Open Question; encrypted content; hash identity.

**Notes**  
No option is selected by this extraction.

---

# 69. Verification during migration

## REM-07-470 — Export-manifest verification

**Source**  
Section 69: “The destination provider must verify” export manifest.

**Requirement**  
Before migration activation, the Destination Provider MUST verify the export manifest.

**Classification**  
Mandatory migration verification; export completeness; destination acceptance.

---

## REM-07-471 — Identity-Document-chain verification

**Source**  
Section 69: “The destination provider must verify” Identity Document chain.

**Requirement**  
Before migration activation, the Destination Provider MUST verify the Identity Document chain.

**Classification**  
Mandatory migration verification; historical authority; destination acceptance.

---

## REM-07-472 — Genesis-Commit verification

**Source**  
Section 69: “The destination provider must verify” Genesis Commit.

**Requirement**  
Before migration activation, the Destination Provider MUST verify the Genesis Commit.

**Classification**  
Mandatory migration verification; history anchor; destination acceptance.

---

## REM-07-473 — Commit-ancestry verification

**Source**  
Section 69: “The destination provider must verify” commit ancestry.

**Requirement**  
Before migration activation, the Destination Provider MUST verify Commit ancestry.

**Classification**  
Mandatory migration verification; history continuity; destination acceptance.

---

## REM-07-474 — Migration-signature verification

**Source**  
Section 69: “The destination provider must verify” signatures.

**Requirement**  
Before migration activation, the Destination Provider MUST verify all applicable signatures.

**Classification**  
Mandatory migration verification; authority validity; destination acceptance.

---

## REM-07-475 — Resulting-state verification

**Source**  
Section 69: “The destination provider must verify” resulting state.

**Requirement**  
Before migration activation, the Destination Provider MUST verify the resulting Repository state.

**Classification**  
Mandatory migration verification; state integrity; destination acceptance.

---

## REM-07-476 — Migrated-Record verification

**Source**  
Section 69: “The destination provider must verify” records.

**Requirement**  
Before migration activation, the Destination Provider MUST verify the migrated Relay Records.

**Classification**  
Mandatory migration verification; Record integrity; destination acceptance.

---

## REM-07-477 — Tombstone verification

**Source**  
Section 69: “The destination provider must verify” tombstones.

**Requirement**  
Before migration activation, the Destination Provider MUST verify the migrated tombstones.

**Classification**  
Mandatory migration verification; deletion continuity; destination acceptance.

---

## REM-07-478 — Migrated-Blob verification

**Source**  
Section 69: “The destination provider must verify” blobs.

**Requirement**  
Before migration activation, the Destination Provider MUST verify the migrated Blobs.

**Classification**  
Mandatory migration verification; Blob integrity; destination acceptance.

---

## REM-07-479 — Final-Head verification

**Source**  
Section 69: “The destination provider must verify” final Repository Head.

**Requirement**  
Before migration activation, the Destination Provider MUST verify the final Repository Head.

**Classification**  
Mandatory migration verification; canonical endpoint; destination acceptance.

---

## REM-07-480 — No activation after critical verification failure

**Source**  
Section 69: “Activation must not occur if critical verification fails.”

**Requirement**  
Migration activation MUST NOT occur if critical verification fails.

**Classification**  
Activation gate; verification failure; migration safety.

---

# 70. Source and destination comparison

## REM-07-481 — Repository-Identifier comparison

**Source**  
Section 70: before activation, both Providers “should report the same” Repository Identifier.

**Requirement**  
Before migration activation, the Source and Destination Providers SHOULD report the same Repository Identifier.

**Classification**  
Recommended migration comparison; repository identity; cross-Provider consistency.

---

## REM-07-482 — Final-Head comparison

**Source**  
Section 70: before activation, both Providers “should report the same” Final Repository Head.

**Requirement**  
Before migration activation, the Source and Destination Providers SHOULD report the same final Repository Head.

**Classification**  
Recommended migration comparison; canonical endpoint; cross-Provider consistency.

---

## REM-07-483 — State-Root comparison

**Source**  
Section 70: before activation, both Providers “should report the same” Repository State Root.

**Requirement**  
Before migration activation, the Source and Destination Providers SHOULD report the same Repository State Root.

**Classification**  
Recommended migration comparison; state integrity; cross-Provider consistency.

---

## REM-07-484 — Record-count comparison

**Source**  
Section 70: before activation, both Providers “should report the same” Record count.

**Requirement**  
Before migration activation, the Source and Destination Providers SHOULD report the same Record count.

**Classification**  
Recommended migration comparison; completeness indicator; cross-Provider consistency.

---

## REM-07-485 — Blob-manifest-root comparison

**Source**  
Section 70: before activation, both Providers “should report the same” Blob manifest root.

**Requirement**  
Before migration activation, the Source and Destination Providers SHOULD report the same Blob manifest root.

**Classification**  
Recommended migration comparison; Blob completeness; cross-Provider consistency.

---

## REM-07-486 — Count equality alone is insufficient

**Source**  
Section 70: “Count equality alone is not sufficient.”

**Requirement**  
An implementation MUST NOT treat equal Record or Blob counts alone as sufficient proof of migrated-state equality.

**Classification**  
Verification boundary; count comparison; cryptographic evidence.

---

## REM-07-487 — Cryptographic roots provide stronger comparison

**Source**  
Section 70: “The cryptographic roots provide the stronger comparison.”

**Requirement**  
Migration comparison SHOULD use cryptographic roots as stronger evidence than count equality.

**Classification**  
Recommended verification method; State Root; manifest root.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 66–70; Section 71 and later receipt requirements are excluded.
- Encrypted-Blob trade-offs and example field names remain non-normative.
- The encrypted-Blob hash choice remains explicitly unresolved.

## Numbering verification

- Previous endpoint: `REM-07-452`.
- Current range: `REM-07-453` through `REM-07-487`.
- Thirty-five identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Blob controls, all ten destination checks and all five comparison values remain independently traceable.
- “Where declared”, alternative Schema evidence and critical-failure qualifications remain explicit.

## Normative-language verification

- Historical Records remain preservable and verifiable after Schema-publisher disappearance.
- Blob integrity remains separate from safety and policy checks.
- The protocol must eventually define encrypted-Blob hash semantics, but no answer is invented.
- Destination verification and the critical-failure activation gate remain mandatory.
- Cross-Provider values remain `SHOULD`; counts alone remain insufficient.

## Non-normative and unresolved verification

- Hash trade-offs and field names remain non-normative.
- The Section 68 design issue remains an explicit Open Question.
- No plaintext, ciphertext or dual-hash design is selected.

## Editorial verification

- Application disappearance cannot invalidate historical Records.
- Migration comparison uses cryptographic evidence rather than counts alone.
- Verification failure prevents unsafe activation.
