# REM-07 Part 12 — Commit and Verification Requirement Extraction Matrix (Sections 56–60)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 56–60 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-390`.

---

## Extraction scope

This part covers Sections 56–60: pruning declarations, deleted-content verification, Commit-metadata privacy, public/private Commit streams and the Verification API.

Requirement identifiers continue at `REM-07-391`.

---

# 56. Pruning declaration

## REM-07-391 — Verification-retention disclosure

**Source**  
Section 56: “A repository should disclose its verification-retention mode.”

**Requirement**  
A Relay Repository SHOULD disclose its verification-retention mode.

**Classification**  
Recommended disclosure; retention policy; verification expectations.

---

## REM-07-392 — Retention-mode examples are non-normative

**Source**  
Section 56 lists full-history, checkpointed-history, metadata-only-history and limited-history as examples.

**Requirement**  
**Non-normative Example:** a Repository may describe retention as full, checkpointed, metadata-only or limited history.

**Classification**  
Non-normative; illustrative vocabulary; retention mode.

**Notes**  
The labels do not create a closed canonical enumeration.

---

## REM-07-393 — No false full-history claim

**Source**  
Section 56: “A provider must not claim full historical verification if required data has been discarded.”

**Requirement**  
A Provider MUST NOT claim full historical verification when data required for that verification has been discarded.

**Classification**  
Compliance claim; evidence availability; Provider accuracy.

---

# 57. Deleted-content verification

## REM-07-394 — Deleted Record URI retention

**Source**  
Section 57: after erasure, “the repository may retain” Record URI.

**Requirement**  
After content erasure, a Relay Repository MAY retain the Record URI.

**Classification**  
Post-erasure metadata; record identity; verification.

---

## REM-07-395 — Deleted version-number retention

**Source**  
Section 57: after erasure, “the repository may retain” deleted version number.

**Requirement**  
After content erasure, a Relay Repository MAY retain the deleted Record version number.

**Classification**  
Post-erasure metadata; version history; verification.

---

## REM-07-396 — Prior Content Hash retention

**Source**  
Section 57: after erasure, “the repository may retain” prior content hash.

**Requirement**  
After content erasure, a Relay Repository MAY retain the prior Content Hash.

**Classification**  
Post-erasure metadata; existence evidence; verification.

---

## REM-07-397 — Deletion-Commit retention

**Source**  
Section 57: after erasure, “the repository may retain” deletion commit.

**Requirement**  
After content erasure, a Relay Repository MAY retain the deletion Commit.

**Classification**  
Post-erasure metadata; deletion evidence; verification.

---

## REM-07-398 — Tombstone retention

**Source**  
Section 57: after erasure, “the repository may retain” tombstone.

**Requirement**  
After content erasure, a Relay Repository MAY retain a tombstone.

**Classification**  
Post-erasure metadata; deletion state; verification.

---

## REM-07-399 — Deleting-authority retention

**Source**  
Section 57: after erasure, “the repository may retain” authorising authority.

**Requirement**  
After content erasure, a Relay Repository MAY retain the authorising authority.

**Classification**  
Post-erasure metadata; authority traceability; verification.

---

## REM-07-400 — Deleted-version existence proof

**Source**  
Section 57: retained evidence “proves that a version with a particular hash existed without retaining the content itself.”

**Requirement**  
Post-erasure verification evidence MUST be capable of proving that a version with the recorded Content Hash existed without retaining the erased content itself.

**Classification**  
Deletion verification; existence evidence; content erasure.

---

## REM-07-401 — Hash cannot reconstruct deleted content

**Source**  
Section 57: “A verifier cannot reconstruct deleted content from the hash.”

**Requirement**  
An implementation MUST NOT represent a retained Content Hash as enabling reconstruction of deleted content.

**Classification**  
Cryptographic boundary; erasure; claim accuracy.

---

# 58. Privacy of commit metadata

## REM-07-402 — Metadata-leakage examples are non-normative

**Source**  
Section 58 lists timing, Record count, Application usage, Relationship activity and Repository growth as metadata that may be revealed.

**Requirement**  
**Non-normative Example:** Commit metadata may reveal activity timing, Record counts, Application use, Relationship activity or Repository growth even when content is encrypted.

**Classification**  
Non-normative; illustrative privacy leakage; Commit metadata.

---

## REM-07-403 — Metadata-protection approaches are non-normative

**Source**  
Section 58 lists encrypted Operation details, padded Commits, batched timing, private Witnesses and separated streams as possible protections.

**Requirement**  
**Non-normative Example:** sensitive Repositories may use encrypted Operation details, padding, batched timing, private Witness arrangements or separated streams.

**Classification**  
Non-normative; illustrative privacy controls; metadata protection.

---

## REM-07-404 — Qualified initial metadata leakage

**Source**  
Section 58: “Relay v0.1 may initially accept some metadata leakage while clearly documenting it.”

**Requirement**  
Relay v0.1 MAY initially accept some Commit-metadata leakage only if that leakage is clearly documented.

**Classification**  
Provisional v0.1 permission; transparency condition; metadata privacy.

---

# 59. Public and private commit streams

## REM-07-405 — Public Commit stream separation

**Source**  
Section 59: “A future implementation may separate” public repository commits.

**Requirement**  
A future implementation MAY separate public Repository Commits into a distinct Commit stream.

**Classification**  
Future architecture permission; public state; disclosure control.

---

## REM-07-406 — Private Commit stream separation

**Source**  
Section 59: “A future implementation may separate” private repository commits.

**Requirement**  
A future implementation MAY separate private Repository Commits into a distinct Commit stream.

**Classification**  
Future architecture permission; private state; disclosure control.

---

## REM-07-407 — Identity-authority stream separation

**Source**  
Section 59: “A future implementation may separate” identity-authority commits.

**Requirement**  
A future implementation MAY separate Identity-authority Commits into a distinct Commit stream.

**Classification**  
Future architecture permission; high-authority state; disclosure control.

---

## REM-07-408 — Qualified single logical v0.1 history

**Source**  
Section 59: “Relay v0.1 may use one logical repository history while keeping private operation contents encrypted.”

**Requirement**  
Relay v0.1 MAY use one logical Repository history only while keeping private Operation contents encrypted.

**Classification**  
Provisional v0.1 architecture; encryption condition; logical history.

---

## REM-07-409 — No permanent public-observability requirement

**Source**  
Section 59: “The architecture should not permanently require all activity to be publicly observable.”

**Requirement**  
Relay architecture SHOULD NOT permanently require all Repository activity to be publicly observable.

**Classification**  
Privacy architecture; public-observability boundary; future evolution.

---

# 60. Verification API

## REM-07-410 — Read Repository Head operation

**Source**  
Section 60: “A compliant provider should expose operations equivalent to” Read Repository Head.

**Requirement**  
A compliant Provider SHOULD expose an operation equivalent to reading the Repository Head.

**Classification**  
Recommended Verification API operation; head discovery; interoperability.

---

## REM-07-411 — Read Commit operation

**Source**  
Section 60: “A compliant provider should expose operations equivalent to” Read commit.

**Requirement**  
A compliant Provider SHOULD expose an operation equivalent to reading a Commit.

**Classification**  
Recommended Verification API operation; history access; interoperability.

---

## REM-07-412 — List post-Head Commits operation

**Source**  
Section 60: “A compliant provider should expose operations equivalent to” List commits after a known head.

**Requirement**  
A compliant Provider SHOULD expose an operation equivalent to listing Commits after a known Head.

**Classification**  
Recommended Verification API operation; incremental verification; interoperability.

---

## REM-07-413 — Verify Commit operation

**Source**  
Section 60: “A compliant provider should expose operations equivalent to” Verify commit.

**Requirement**  
A compliant Provider SHOULD expose an operation equivalent to verifying a Commit.

**Classification**  
Recommended Verification API operation; Commit verification; interoperability.

---

## REM-07-414 — Read Record proof operation

**Source**  
Section 60: “A compliant provider should expose operations equivalent to” Read record proof.

**Requirement**  
A compliant Provider SHOULD expose an operation equivalent to reading a Relay Record proof.

**Classification**  
Recommended Verification API operation; selective verification; interoperability.

---

## REM-07-415 — Read Checkpoint operation

**Source**  
Section 60: “A compliant provider should expose operations equivalent to” Read checkpoint.

**Requirement**  
A compliant Provider SHOULD expose an operation equivalent to reading a Checkpoint.

**Classification**  
Recommended Verification API operation; snapshot verification; interoperability.

---

## REM-07-416 — Read Witness statements operation

**Source**  
Section 60: “A compliant provider should expose operations equivalent to” Read witness statements.

**Requirement**  
A compliant Provider SHOULD expose an operation equivalent to reading Witness statements.

**Classification**  
Recommended Verification API operation; independent evidence; interoperability.

---

## REM-07-417 — Report Fork status operation

**Source**  
Section 60: “A compliant provider should expose operations equivalent to” Report fork status.

**Requirement**  
A compliant Provider SHOULD expose an operation equivalent to reporting Fork status.

**Classification**  
Recommended Verification API operation; Fork transparency; interoperability.

---

## REM-07-418 — Transport and endpoint design remains deferred

**Source**  
Section 60: “The exact transport and endpoint design will be defined later.”

**Requirement**  
**Non-normative Editorial Boundary:** the exact Verification API transport and endpoint design remains deferred to a later protocol decision.

**Classification**  
Non-normative; unresolved interface design; transport neutrality.

**Notes**  
No endpoint path, method or transport is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 56–60; Section 61 and later offline-verification requirements are excluded.
- Retention labels, leakage examples and protection approaches remain illustrative.
- Exact Verification API transport and endpoints remain deferred.

## Numbering verification

- Previous endpoint: `REM-07-390`.
- Current range: `REM-07-391` through `REM-07-418`.
- Twenty-eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Post-erasure evidence, privacy qualifications and each Verification API operation remain independently traceable.
- Documentation and encryption conditions remain explicit.

## Normative-language verification

- Retention-mode disclosure remains `SHOULD`.
- False full-history claims remain prohibited.
- Post-erasure metadata remains optional while existence evidence retains its defined boundary.
- Initial metadata leakage and one-history v0.1 designs remain qualified `MAY` permissions.
- Permanent public observability remains discouraged.
- Verification API capabilities remain `SHOULD`; transport remains unresolved.

## Non-normative and provisional verification

- Retention labels, privacy risks, mitigation techniques and transport design remain non-normative.
- Relay v0.1 metadata leakage and single-history permissions retain their qualifications.
- No API transport, endpoint syntax or stream architecture is selected.

## Editorial verification

- Content erasure remains compatible with evidence that a hashed version existed.
- A hash cannot reconstruct erased content.
- Verification claims remain bounded by retained evidence.
- Private Operation content remains protected even under a single logical history.
