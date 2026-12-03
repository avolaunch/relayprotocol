# REM-07 Part 6 — Commit and Verification Requirement Extraction Matrix (Sections 26–30)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 26–30 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-228`.

---

## Extraction scope

This part covers Sections 26–30: Commit timestamps, Commit sequences, clock uncertainty, Identity Document references and historical key validation.

Requirement identifiers continue at `REM-07-229`.

---

# 26. Commit timestamp

## REM-07-229 — Commit timestamp recommended

**Source**  
Section 26: “A commit should include a timestamp.”

**Requirement**  
A Relay Commit SHOULD include a timestamp.

**Classification**  
Recommended Commit field; temporal metadata; auditability.

---

## REM-07-230 — Self-declared timestamp proves inclusion only

**Source**  
Section 26: “an ordinary self-declared timestamp proves only that the signer included that value.”

**Requirement**  
An ordinary self-declared Commit timestamp MUST be treated as evidence only that the signer included the timestamp value.

**Classification**  
Timestamp evidence boundary; signer claim; verification.

---

## REM-07-231 — No exact-time proof from self-declared timestamp

**Source**  
Section 26: “It does not independently prove exact real-world creation time.”

**Requirement**  
An implementation MUST NOT represent an ordinary self-declared Commit timestamp as independent proof of exact real-world creation time.

**Classification**  
Timestamp limitation; real-world time; claim accuracy.

---

## REM-07-232 — Claimed Commit time

**Source**  
Section 26: “Relay should distinguish between” claimed commit time.

**Requirement**  
Relay SHOULD distinguish signer-claimed Commit time from other Commit time claims.

**Classification**  
Recommended time classification; signer claim; verification semantics.

---

## REM-07-233 — Provider-observed time

**Source**  
Section 26: “Relay should distinguish between” provider-observed time.

**Requirement**  
Relay SHOULD distinguish Provider-observed time from other Commit time claims.

**Classification**  
Recommended time classification; Provider observation; verification semantics.

---

## REM-07-234 — Witness-observed time

**Source**  
Section 26: “Relay should distinguish between” witness-observed time.

**Requirement**  
Relay SHOULD distinguish Witness-observed time from other Commit time claims.

**Classification**  
Recommended time classification; Witness observation; verification semantics.

---

## REM-07-235 — Externally anchored time

**Source**  
Section 26: “Relay should distinguish between” externally anchored time.

**Requirement**  
Relay SHOULD distinguish externally anchored time from other Commit time claims.

**Classification**  
Recommended time classification; external evidence; verification semantics.

---

# 27. Commit sequence

## REM-07-236 — Optional monotonic Commit sequence

**Source**  
Section 27: “A repository may use a monotonically increasing sequence number in addition to hashes.”

**Requirement**  
A Relay Repository MAY use a monotonically increasing Commit sequence number in addition to cryptographic hashes.

**Classification**  
Optional metadata; Commit sequence; synchronisation.

---

## REM-07-237 — Commit-sequence example is non-normative

**Source**  
Section 27 gives `Commit sequence: 1842` as an example.

**Requirement**  
**Non-normative Example:** a Repository may label a Commit with a sequence value such as `1842`.

**Classification**  
Non-normative; illustrative sequence; Commit metadata.

---

## REM-07-238 — Sequence benefits are non-normative

**Source**  
Section 27 lists synchronisation, debugging, missing-Commit detection, pagination and Event delivery as uses for sequence numbers.

**Requirement**  
**Non-normative Example:** a Commit sequence may assist synchronisation, debugging, missing-Commit detection, pagination and Event delivery.

**Classification**  
Non-normative; illustrative uses; sequence metadata.

---

## REM-07-239 — Previous-Commit reference is authoritative ordering

**Source**  
Section 27: “The cryptographic previous-commit reference remains the authoritative ordering mechanism.”

**Requirement**  
The cryptographic previous-Commit reference MUST remain the authoritative Repository ordering mechanism.

**Classification**  
Canonical ordering; Commit ancestry; sequence boundary.

---

## REM-07-240 — Sequence alone is insufficient proof

**Source**  
Section 27: “A sequence number alone is not sufficient proof.”

**Requirement**  
An implementation MUST NOT treat a Commit sequence number alone as sufficient cryptographic proof of ordering or validity.

**Classification**  
Verification boundary; sequence metadata; cryptographic evidence.

---

# 28. Clock uncertainty

## REM-07-241 — Clocks may be inaccurate

**Source**  
Section 28: “Providers and devices may have inaccurate clocks.”

**Requirement**  
Commit verification MUST account for the possibility that Provider and device clocks are inaccurate.

**Classification**  
Clock uncertainty; verification tolerance; distributed systems.

---

## REM-07-242 — Small timestamp differences not invalidity proof

**Source**  
Section 28: “Relay should avoid treating small timestamp differences as proof of invalidity.”

**Requirement**  
Relay SHOULD NOT treat small timestamp differences alone as proof that a Commit is invalid.

**Classification**  
Clock tolerance; invalidity boundary; timestamp evidence.

---

## REM-07-243 — Signer-claimed time recording

**Source**  
Section 28: “The protocol may record” signer-claimed time.

**Requirement**  
The Relay Protocol MAY record signer-claimed time.

**Classification**  
Optional temporal metadata; signer claim; clock uncertainty.

---

## REM-07-244 — Provider-received time recording

**Source**  
Section 28: “The protocol may record” provider-received time.

**Requirement**  
The Relay Protocol MAY record Provider-received time.

**Classification**  
Optional temporal metadata; Provider observation; clock uncertainty.

---

## REM-07-245 — Witness-observed time recording

**Source**  
Section 28: “The protocol may record” witness-observed time.

**Requirement**  
The Relay Protocol MAY record Witness-observed time.

**Classification**  
Optional temporal metadata; Witness observation; clock uncertainty.

---

## REM-07-246 — Clock-source recording

**Source**  
Section 28: “The protocol may record” clock source where available.

**Requirement**  
The Relay Protocol MAY record the clock source where available.

**Classification**  
Optional temporal metadata; clock provenance; clock uncertainty.

---

## REM-07-247 — Commit ancestry establishes primary ordering

**Source**  
Section 28: “Ordering within a repository is established primarily by commit ancestry, not timestamp.”

**Requirement**  
A Relay Repository MUST establish canonical ordering primarily through Commit ancestry rather than timestamps.

**Classification**  
Canonical ordering; ancestry; clock independence.

---

# 29. Identity Document reference

## REM-07-248 — Historical Identity authority verification

**Source**  
Section 29: “Every commit must be verifiable against the identity authority valid at the time of signing.”

**Requirement**  
Every Relay Commit MUST be verifiable against the Relay Identity authority that was valid when the Commit was signed.

**Classification**  
Historical authority; Commit verification; key lifecycle.

---

## REM-07-249 — Identity Document or key-validity reference

**Source**  
Section 29: a Commit should reference “the relevant Identity Document version; or enough key-validity information to resolve it.”

**Requirement**  
A Relay Commit SHOULD reference the relevant Identity Document version or provide enough key-validity information to resolve the authority valid at signing time.

**Classification**  
Recommended Commit field; Identity Document history; alternative evidence.

---

## REM-07-250 — Identity Document JSON is non-normative

**Source**  
Section 29 provides an example `identityDocument` hash reference.

**Requirement**  
**Non-normative Example:** a Commit may contain an algorithm-qualified reference to an Identity Document version.

**Classification**  
Non-normative; illustrative JSON; Identity Document reference.

---

## REM-07-251 — Post-rotation verification capability

**Source**  
Section 29: the reference “allows later verification after keys have rotated.”

**Requirement**  
Identity authority references MUST support later Commit verification after signing keys have rotated.

**Classification**  
Historical verification; key rotation; continuity.

---

# 30. Historical key validation

## REM-07-252 — Revoked key may have historical validity

**Source**  
Section 30: “A key revoked today may have been valid when an earlier commit was created.”

**Requirement**  
A revoked key MAY remain valid evidence for a Commit created during the key's valid authority period.

**Classification**  
Historical validity; key revocation; Commit verification.

---

## REM-07-253 — Key-valid-from determination

**Source**  
Section 30: “Verification must determine” when the key became valid.

**Requirement**  
Historical key verification MUST determine when the signing key became valid.

**Classification**  
Mandatory verification; authority start; key lifecycle.

---

## REM-07-254 — Key-revocation-time determination

**Source**  
Section 30: “Verification must determine” when it was revoked.

**Requirement**  
Historical key verification MUST determine when the signing key was revoked.

**Classification**  
Mandatory verification; authority end; key lifecycle.

---

## REM-07-255 — Commit authority-period determination

**Source**  
Section 30: “Verification must determine” whether the commit falls within that authority period.

**Requirement**  
Historical key verification MUST determine whether the Commit falls within the key's authority period.

**Classification**  
Mandatory verification; temporal authority; key lifecycle.

---

## REM-07-256 — Retroactive-compromise determination

**Source**  
Section 30: “Verification must determine” whether revocation was retroactive because of compromise.

**Requirement**  
Historical key verification MUST determine whether revocation was declared retroactive because of compromise.

**Classification**  
Mandatory verification; compromise handling; key lifecycle.

---

## REM-07-257 — Current key status alone is insufficient

**Source**  
Section 30: “The protocol must not simply check whether the key is active now.”

**Requirement**  
The Relay Protocol MUST NOT determine historical Commit authority solely from whether the signing key is currently active.

**Classification**  
Historical verification boundary; current status; key lifecycle.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 26–30; Section 31 and later revocation-effect requirements are excluded.
- Timestamp, sequence and Identity Document examples remain illustrative.

## Numbering verification

- Previous endpoint: `REM-07-228`.
- Current range: `REM-07-229` through `REM-07-257`.
- Twenty-nine identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Time categories, optional sequence uses, clock metadata and historical-key determinations remain independently traceable.
- “Where available” and authority-period qualifications remain explicit.

## Normative-language verification

- Commit timestamps remain `SHOULD`.
- Time categories remain distinguishable at `SHOULD` strength.
- Sequence numbers and clock metadata remain optional `MAY`.
- Commit ancestry remains the primary mandatory ordering mechanism.
- Historical authority and key-lifecycle determinations remain mandatory.
- Current key status alone remains insufficient.

## Non-normative verification

- Sequence values, sequence benefits and Identity Document JSON remain non-normative.
- No timestamp source or clock service is selected.

## Editorial verification

- Timestamp evidence remains distinct from exact real-world time.
- Sequence metadata remains distinct from cryptographic proof.
- Historical Commit validity is evaluated against authority at signing time.
- Key rotation and revocation do not silently erase valid history.
