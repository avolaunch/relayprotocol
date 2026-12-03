# REM-07 Part 3 — Commit and Verification Requirement Extraction Matrix (Sections 11–15)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 11–15 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-110`.

---

## Extraction scope

This part covers:

11. Commit Identifier
12. Canonical serialisation
13. Content Hash
14. Hash algorithm identifiers
15. Hash agility

Requirement identifiers continue at `REM-07-111`.

---

# 11. Commit Identifier

## REM-07-111 — Commit Identifier derives from deterministic hash

**Source**  
Section 11: “A Commit Identifier should be derived from the deterministic cryptographic hash of the commit’s canonical representation.”

**Requirement**  
A Commit Identifier SHOULD be derived from a deterministic cryptographic hash of the Commit's canonical representation.

**Classification**  
Recommended identifier derivation; deterministic hashing; Commit identity.

---

## REM-07-112 — Commit Identifier example is non-normative

**Source**  
Section 11 gives `sha256:4be1...` as an example Commit Identifier.

**Requirement**  
**Non-normative Example:** a Commit Identifier may use an algorithm-qualified digest such as `sha256:4be1...`.

**Classification**  
Non-normative; illustrative identifier; hash algorithm.

**Notes**  
The example does not mandate SHA-256 or the illustrated textual form.

---

## REM-07-113 — Signed-field change changes Commit Identifier

**Source**  
Section 11: “If any signed commit field changes, the Commit Identifier must change.”

**Requirement**  
If any signed Commit field changes, the Commit Identifier MUST change.

**Classification**  
Commit integrity; identifier sensitivity; signed representation.

---

## REM-07-114 — Operation-list sensitivity

**Source**  
Section 11 states that signed-field changes include changes to the operation list.

**Requirement**  
Changing the Operation list in the signed Commit representation MUST change the Commit Identifier.

**Classification**  
Commit Identifier sensitivity; operation integrity; tamper evidence.

---

## REM-07-115 — Previous-Commit sensitivity

**Source**  
Section 11 states that signed-field changes include changes to the previous commit reference.

**Requirement**  
Changing the previous-Commit reference in the signed Commit representation MUST change the Commit Identifier.

**Classification**  
Commit Identifier sensitivity; history linkage; tamper evidence.

---

## REM-07-116 — Repository-Identifier sensitivity

**Source**  
Section 11 states that signed-field changes include changes to the repository identifier.

**Requirement**  
Changing the Repository Identifier in the signed Commit representation MUST change the Commit Identifier.

**Classification**  
Commit Identifier sensitivity; repository binding; tamper evidence.

---

## REM-07-117 — State-Root sensitivity

**Source**  
Section 11 states that signed-field changes include changes to the resulting state root.

**Requirement**  
Changing the resulting Repository State Root in the signed Commit representation MUST change the Commit Identifier.

**Classification**  
Commit Identifier sensitivity; state integrity; tamper evidence.

---

## REM-07-118 — Authorisation-data sensitivity

**Source**  
Section 11 states that signed-field changes include changes to the authorisation data.

**Requirement**  
Changing the authorisation data in the signed Commit representation MUST change the Commit Identifier.

**Classification**  
Commit Identifier sensitivity; authority binding; tamper evidence.

---

## REM-07-119 — Timestamp sensitivity

**Source**  
Section 11 states that signed-field changes include changes to the timestamp.

**Requirement**  
Changing the signed timestamp in the signed Commit representation MUST change the Commit Identifier.

**Classification**  
Commit Identifier sensitivity; temporal metadata; tamper evidence.

---

## REM-07-120 — Protocol-version sensitivity

**Source**  
Section 11 states that signed-field changes include changes to the protocol version.

**Requirement**  
Changing the protocol version in the signed Commit representation MUST change the Commit Identifier.

**Classification**  
Commit Identifier sensitivity; version binding; tamper evidence.

---

## REM-07-121 — Signature handling may follow canonical format

**Source**  
Section 11: “The signature itself may be excluded from the hashed signing payload or handled according to the chosen canonical format.”

**Requirement**  
The chosen canonical format MAY exclude the signature itself from the hashed signing payload or define another explicit signature-handling rule.

**Classification**  
Canonical-format option; signing payload; circularity avoidance.

**Notes**  
The source does not select one treatment here.

---

# 12. Canonical serialisation

## REM-07-122 — Deterministic representation for cryptographic hashing

**Source**  
Section 12: “Cryptographic hashes require a deterministic representation.”

**Requirement**  
Commit representations used for cryptographic hashing MUST be deterministic.

**Classification**  
Canonical serialisation; deterministic bytes; cryptographic integrity.

---

## REM-07-123 — Same logical Commit produces same bytes

**Source**  
Section 12: “The same logical commit must produce the same bytes before hashing and signing.”

**Requirement**  
The same logical Commit MUST produce the same bytes before hashing and signing.

**Classification**  
Canonical serialisation; reproducibility; interoperability.

---

## REM-07-124 — Canonical field ordering

**Source**  
Section 12 requires canonical serialisation rules covering field ordering.

**Requirement**  
Relay canonical serialisation rules MUST define field ordering.

**Classification**  
Canonical serialisation; deterministic representation; interoperability.

---

## REM-07-125 — Canonical string encoding

**Source**  
Section 12 requires canonical serialisation rules covering string encoding.

**Requirement**  
Relay canonical serialisation rules MUST define string encoding.

**Classification**  
Canonical serialisation; deterministic representation; interoperability.

---

## REM-07-126 — Canonical number representation

**Source**  
Section 12 requires canonical serialisation rules covering number representation.

**Requirement**  
Relay canonical serialisation rules MUST define number representation.

**Classification**  
Canonical serialisation; deterministic representation; interoperability.

---

## REM-07-127 — Canonical date formatting

**Source**  
Section 12 requires canonical serialisation rules covering date formatting.

**Requirement**  
Relay canonical serialisation rules MUST define date formatting.

**Classification**  
Canonical serialisation; deterministic representation; interoperability.

---

## REM-07-128 — Canonical Unicode normalisation

**Source**  
Section 12 requires canonical serialisation rules covering Unicode normalisation.

**Requirement**  
Relay canonical serialisation rules MUST define Unicode normalisation.

**Classification**  
Canonical serialisation; deterministic representation; interoperability.

---

## REM-07-129 — Canonical omitted-value treatment

**Source**  
Section 12 requires canonical serialisation rules covering omitted values.

**Requirement**  
Relay canonical serialisation rules MUST define omitted-value treatment.

**Classification**  
Canonical serialisation; deterministic representation; interoperability.

---

## REM-07-130 — Canonical null-value treatment

**Source**  
Section 12 requires canonical serialisation rules covering null values.

**Requirement**  
Relay canonical serialisation rules MUST define null-value treatment.

**Classification**  
Canonical serialisation; deterministic representation; interoperability.

---

## REM-07-131 — Canonical array treatment

**Source**  
Section 12 requires canonical serialisation rules covering arrays.

**Requirement**  
Relay canonical serialisation rules MUST define array treatment.

**Classification**  
Canonical serialisation; deterministic representation; interoperability.

---

## REM-07-132 — Canonical binary-reference treatment

**Source**  
Section 12 requires canonical serialisation rules covering binary references.

**Requirement**  
Relay canonical serialisation rules MUST define binary-reference treatment.

**Classification**  
Canonical serialisation; deterministic representation; interoperability.

---

## REM-07-133 — JSON may be developer-facing

**Source**  
Section 12: “JSON may be used as a developer-facing representation...”

**Requirement**  
Relay MAY use JSON as a developer-facing Commit representation.

**Classification**  
Representation permission; developer interface; encoding neutrality.

---

## REM-07-134 — Ordinary JSON is not sufficient alone

**Source**  
Section 12: ordinary JSON serialisation “is not sufficiently deterministic on its own.”

**Requirement**  
An implementation MUST NOT treat ordinary unconstrained JSON serialisation alone as a sufficiently deterministic canonical representation.

**Classification**  
Canonicalisation boundary; JSON; deterministic hashing.

---

## REM-07-135 — Relay v0.1 canonical encoding selection

**Source**  
Section 12: “Relay v0.1 must select or define a canonical encoding.”

**Requirement**  
Relay v0.1 MUST select or define a canonical encoding.

**Classification**  
Mandatory v0.1 decision; canonical encoding; interoperability.

---

# 13. Content Hash

## REM-07-136 — Content Hash definition

**Source**  
Section 13: “A Content Hash is a cryptographic digest of a record version, blob or other immutable representation.”

**Requirement**  
A Content Hash MUST be a cryptographic digest of a Relay Record version, Blob or other immutable representation.

**Classification**  
Core object definition; content integrity; cryptographic digest.

---

## REM-07-137 — Content Hash example is non-normative

**Source**  
Section 13 gives `sha256:98c2...` as an example Content Hash.

**Requirement**  
**Non-normative Example:** a Content Hash may be represented by an algorithm-qualified digest such as `sha256:98c2...`.

**Classification**  
Non-normative; illustrative digest; hash algorithm.

**Notes**  
The example does not mandate SHA-256.

---

## REM-07-138 — Alteration-detection capability

**Source**  
Section 13: “A content hash allows a verifier to detect alteration.”

**Requirement**  
A Content Hash MUST enable a verifier to detect alteration of the hashed representation, subject to the security of the hash algorithm.

**Classification**  
Verification capability; alteration detection; cryptographic integrity.

---

## REM-07-139 — Retrieved-byte verification

**Source**  
Section 13: a hash proves that “the retrieved bytes match the referenced bytes”.

**Requirement**  
Content Hash verification MUST establish whether retrieved bytes match the referenced hashed bytes.

**Classification**  
Byte integrity; content verification; tamper detection.

---

## REM-07-140 — Identical-hash content comparison

**Source**  
Section 13: identical hashes refer to identical hashed content “subject to the security of the hash function.”

**Requirement**  
Two identical Content Hashes MUST be treated as referring to identical hashed content only subject to the security properties of the identified hash function.

**Classification**  
Hash comparison; security qualification; content identity.

---

## REM-07-141 — Content Hash does not prove authorship

**Source**  
Section 13: “It does not prove who created the content.”

**Requirement**  
An implementation MUST NOT represent Content Hash verification alone as proof of who created the content.

**Classification**  
Verification boundary; authorship; claim accuracy.

---

# 14. Hash algorithm identifiers

## REM-07-142 — Hash algorithm identifier required

**Source**  
Section 14: “Hashes must include an algorithm identifier.”

**Requirement**  
Every Relay hash MUST include a hash-algorithm identifier.

**Classification**  
Hash format; algorithm identification; cryptographic agility.

---

## REM-07-143 — Hash algorithm examples are non-normative

**Source**  
Section 14 lists `sha256`, `sha512` and `blake3` forms as examples.

**Requirement**  
**Non-normative Example:** an algorithm-qualified hash may use a form such as `sha256:...`, `sha512:...` or `blake3:...`.

**Classification**  
Non-normative; illustrative algorithms; hash representation.

**Notes**  
The examples do not approve or mandate any listed algorithm.

---

## REM-07-144 — Protocol permits hash-algorithm upgrades

**Source**  
Section 14: “The protocol must permit algorithm upgrades.”

**Requirement**  
The Relay Protocol MUST permit hash-algorithm upgrades.

**Classification**  
Cryptographic agility; algorithm lifecycle; protocol evolution.

---

## REM-07-145 — No permanent-security assumption

**Source**  
Section 14: “It must not assume that one algorithm remains secure forever.”

**Requirement**  
The Relay Protocol MUST NOT assume that any one hash algorithm remains secure forever.

**Classification**  
Security lifecycle; algorithm deprecation; cryptographic agility.

---

## REM-07-146 — Historical algorithm verification

**Source**  
Section 14: a Record or Commit should be verifiable using the algorithm valid when created, subject to later security policy.

**Requirement**  
A Relay Record or Commit SHOULD remain verifiable using the algorithm that was valid when it was created, subject to later security policy.

**Classification**  
Historical verification; algorithm validity; security-policy qualification.

---

# 15. Hash agility

## REM-07-147 — Cryptographic agility support

**Source**  
Section 15: “Relay should support cryptographic agility.”

**Requirement**  
Relay SHOULD support cryptographic agility.

**Classification**  
Recommended architecture; algorithm evolution; long-term verification.

---

## REM-07-148 — Approval of new hash algorithms

**Source**  
Section 15: “A future protocol version may” approve new hash algorithms.

**Requirement**  
A future Relay Protocol version MAY approve new hash algorithms.

**Classification**  
Protocol evolution; cryptographic agility; future-version permission.

---

## REM-07-149 — Deprecation of weak algorithms

**Source**  
Section 15: “A future protocol version may” deprecate weak algorithms.

**Requirement**  
A future Relay Protocol version MAY deprecate weak hash algorithms.

**Classification**  
Protocol evolution; cryptographic agility; future-version permission.

---

## REM-07-150 — Re-checkpointing requirement

**Source**  
Section 15: “A future protocol version may” require re-checkpointing.

**Requirement**  
A future Relay Protocol version MAY require re-checkpointing.

**Classification**  
Protocol evolution; cryptographic agility; future-version permission.

---

## REM-07-151 — Dual hashes during migration

**Source**  
Section 15: “A future protocol version may” permit dual hashes during migration.

**Requirement**  
A future Relay Protocol version MAY permit dual hashes during migration.

**Classification**  
Protocol evolution; cryptographic agility; future-version permission.

---

## REM-07-152 — Historical and current algorithm distinction

**Source**  
Section 15: “A future protocol version may” distinguish historically valid from currently recommended algorithms.

**Requirement**  
A future Relay Protocol version MAY distinguish historically valid algorithms from currently recommended algorithms.

**Classification**  
Protocol evolution; cryptographic agility; future-version permission.

---

## REM-07-153 — Hash change preserves logical Record URI

**Source**  
Section 15: changing the hash algorithm “must not change the logical Record URI or Relay Identifier.”

**Requirement**  
Changing the hash algorithm MUST NOT change the logical Record URI.

**Classification**  
Stable identifier; hash agility; Record continuity.

---

## REM-07-154 — Hash change preserves Relay Identifier

**Source**  
Section 15: changing the hash algorithm “must not change the logical Record URI or Relay Identifier.”

**Requirement**  
Changing the hash algorithm MUST NOT change the Relay Identifier.

**Classification**  
Persistent identity; hash agility; Identity continuity.

---

## REM-07-155 — Hash change may create new cryptographic representation

**Source**  
Section 15: changing the hash algorithm “may produce a new cryptographic representation or checkpoint.”

**Requirement**  
Changing the hash algorithm MAY produce a new cryptographic representation.

**Classification**  
Cryptographic agility; representation evolution; stable logical identity.

---

## REM-07-156 — Hash change may create new Checkpoint

**Source**  
Section 15: changing the hash algorithm “may produce a new cryptographic representation or checkpoint.”

**Requirement**  
Changing the hash algorithm MAY produce a new Checkpoint.

**Classification**  
Cryptographic agility; Checkpoint; stable logical identity.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 11–15; Section 16 and later are excluded.
- Algorithm examples and textual digest forms remain illustrative.

## Numbering verification

- Previous endpoint: `REM-07-110`.
- Current range: `REM-07-111` through `REM-07-156`.
- Forty-six identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Signed-field sensitivity, canonicalisation dimensions and hash-agility options remain independently traceable.
- Historical-security-policy and hash-function-security qualifications remain explicit.

## Normative-language verification

- Identifier derivation remains `SHOULD`; signed-field sensitivity remains `MUST`.
- Canonical encoding and deterministic-byte rules remain `MUST`.
- Developer-facing JSON remains `MAY`; unconstrained JSON remains insufficient.
- Historical verification remains `SHOULD` subject to later policy.
- Future-version options remain `MAY`.
- Record URI and Relay Identifier stability remain `MUST NOT` change.

## Non-normative verification

- Example Commit Identifiers, Content Hashes and algorithms remain non-normative.
- SHA-256, SHA-512 and BLAKE3 are not selected or approved.

## Editorial verification

- Logical identifiers remain stable across hash-algorithm changes.
- Cryptographic representations remain deterministic and reproducible.
- Content hashing proves byte integrity but not authorship.
