# REM-07 Part 16 — Commit and Verification Requirement Extraction Matrix (Sections 76–80)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 76–80 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-511`.

---

## Extraction scope

This part covers Sections 76–80: Local-first commits, multi-device commits, multi-party commits, high-authority commit types and Recovery Commit.

Requirement identifiers continue at `REM-07-512`.

---

# 76. Local-first commits

## REM-07-512 — Future local commit creation permitted

**Source**  
Section 76: “A future Relay client may create commits locally before synchronising with a provider.”

**Requirement**  
A future Relay client MAY create Relay Commits locally before synchronising them with a Provider.

**Classification**  
Future capability; local-first operation; synchronisation.

---

## REM-07-513 — Local-first benefits are non-normative

**Source**  
Section 76 lists offline use, direct user signing, reduced provider authority and local backup as benefits.

**Requirement**  
**Non-normative Design Analysis:** local-first commits can support offline use, direct user signing, reduced Provider authority and local backup.

**Classification**  
Non-normative; local-first benefits; future design.

---

## REM-07-514 — Local-first challenges are non-normative

**Source**  
Section 76 lists conflict handling, key storage, multi-device synchronisation and stale Repository Heads as challenges.

**Requirement**  
**Non-normative Design Analysis:** local-first commits require attention to conflict handling, key storage, multi-device synchronisation and stale Repository Heads.

**Classification**  
Non-normative; local-first risks; future design.

---

## REM-07-515 — Local-first operation not required in v0.1

**Source**  
Section 76: “Relay v0.1 should not require local-first operation...”

**Requirement**  
Relay v0.1 SHOULD NOT require local-first operation.

**Classification**  
Version scope; implementation freedom; local-first operation.

---

## REM-07-516 — Commit format remains local-first compatible

**Source**  
Section 76: the Relay v0.1 commit format “should not prevent” local-first operation.

**Requirement**  
The Relay v0.1 Commit format SHOULD NOT prevent future local-first operation.

**Classification**  
Forward compatibility; Commit format; local-first operation.

---

# 77. Multi-device commits

## REM-07-517 — Multiple devices may submit operations

**Source**  
Section 77: “Several devices may submit repository operations.”

**Requirement**  
Multiple devices MAY submit operations to a Relay Repository.

**Classification**  
Multi-device operation; submission; implementation permission.

---

## REM-07-518 — Device-specific authentication credential permitted

**Source**  
Section 77: each device may have “its own authentication credential.”

**Requirement**  
Each submitting device MAY have its own authentication credential.

**Classification**  
Device authentication; credential separation; multi-device operation.

---

## REM-07-519 — Delegated device key permitted

**Source**  
Section 77: each device may have “a delegated device key.”

**Requirement**  
Each submitting device MAY have a delegated device key.

**Classification**  
Key delegation; device authority; multi-device operation.

---

## REM-07-520 — Limited device scopes permitted

**Source**  
Section 77: each device may have “limited scopes.”

**Requirement**  
Each submitting device MAY be restricted to limited authority scopes.

**Classification**  
Least authority; device scope; multi-device operation.

---

## REM-07-521 — Device revocation state permitted

**Source**  
Section 77: each device may have “revocation state.”

**Requirement**  
Each submitting device MAY have an independently represented revocation state.

**Classification**  
Revocation; device lifecycle; multi-device operation.

---

## REM-07-522 — One canonical Commit sequence retained

**Source**  
Section 77: “The repository still maintains one canonical commit sequence.”

**Requirement**  
A multi-device Relay Repository MUST maintain one canonical Commit sequence.

**Classification**  
Canonical history; Commit ordering; multi-device operation.

---

## REM-07-523 — Concurrent submissions resolve against current Head

**Source**  
Section 77: “Concurrent submissions must be resolved against the current Repository Head.”

**Requirement**  
Concurrent Repository-operation submissions MUST be resolved against the current Repository Head.

**Classification**  
Concurrency control; Repository Head; multi-device operation.

---

# 78. Multi-party commits

## REM-07-524 — Multiple approvals permitted

**Source**  
Section 78: “An organisation may require multiple approvals for certain commits.”

**Requirement**  
An organisation MAY require multiple approvals for specified Relay Commit types.

**Classification**  
Multi-party authority; approval policy; organisational control.

---

## REM-07-525 — Migration approval is non-normative example

**Source**  
Section 78 gives “Two directors must approve repository migration” as an example.

**Requirement**  
**Non-normative Example:** an organisational authority rule may require approval from two directors for Repository migration.

**Classification**  
Non-normative; threshold approval; migration.

---

## REM-07-526 — Multiple Commit signatures permitted

**Source**  
Section 78: “A commit may contain” multiple signatures.

**Requirement**  
A Relay Commit MAY contain multiple signatures as evidence of multi-party approval.

**Classification**  
Multi-party evidence; signatures; Commit structure.

---

## REM-07-527 — Threshold-signature proof permitted

**Source**  
Section 78: “A commit may contain” threshold-signature proof.

**Requirement**  
A Relay Commit MAY contain a threshold-signature proof as evidence of multi-party approval.

**Classification**  
Multi-party evidence; threshold signature; Commit structure.

---

## REM-07-528 — Completed approval-record reference permitted

**Source**  
Section 78: “A commit may contain” a reference to a completed approval record.

**Requirement**  
A Relay Commit MAY contain a reference to a completed approval record as evidence of multi-party approval.

**Classification**  
Multi-party evidence; approval record; Commit structure.

---

## REM-07-529 — Satisfied authority rule identified

**Source**  
Section 78: “The protocol must identify which authority rule was satisfied.”

**Requirement**  
The Relay Protocol MUST identify which authority rule a multi-party Commit satisfied.

**Classification**  
Authority traceability; verification; multi-party Commit.

---

# 79. High-authority commit types

## REM-07-530 — High-authority Commits specially classified

**Source**  
Section 79: “Some commits should be specially classified.”

**Requirement**  
Relay SHOULD specially classify Commit types that exercise elevated Repository authority.

**Classification**  
Commit classification; elevated authority; security control.

---

## REM-07-531 — High-authority types are non-normative examples

**Source**  
Section 79 lists `repository-genesis`, `fork-resolution`, `recovery`, `migration-cutover`, `repository-key-delegation`, `repository-key-revocation` and `repository-termination` as examples.

**Requirement**  
**Non-normative Examples:** specially classified high-authority Commit types may include `repository-genesis`, `fork-resolution`, `recovery`, `migration-cutover`, `repository-key-delegation`, `repository-key-revocation` and `repository-termination`.

**Classification**  
Non-normative; illustrative Commit types; high authority.

---

## REM-07-532 — Stronger authority permitted

**Source**  
Section 79: “These commits may require stronger authority than ordinary content commits.”

**Requirement**  
A specially classified high-authority Commit MAY require stronger authority than an ordinary content Commit.

**Classification**  
Authority escalation; high-authority Commit; policy permission.

---

# 80. Recovery commit

## REM-07-533 — Recovery Commit permitted

**Source**  
Section 80: “A Recovery Commit may establish a new canonical state after compromise or provider failure.”

**Requirement**  
A Recovery Commit MAY establish a new canonical Repository state after compromise or Provider failure.

**Classification**  
Recovery; canonical state; compromise response.

---

## REM-07-534 — Trusted prior checkpoint identified

**Source**  
Section 80: a Recovery Commit “should identify” the trusted prior checkpoint.

**Requirement**  
A Recovery Commit SHOULD identify the trusted prior checkpoint.

**Classification**  
Recommended Recovery metadata; checkpoint; recovery traceability.

---

## REM-07-535 — Recovered Repository Head identified

**Source**  
Section 80: a Recovery Commit “should identify” the recovered Repository Head.

**Requirement**  
A Recovery Commit SHOULD identify the recovered Repository Head.

**Classification**  
Recommended Recovery metadata; Repository Head; recovery traceability.

---

## REM-07-536 — Missing or invalidated Commits identified

**Source**  
Section 80: a Recovery Commit “should identify” missing or invalidated commits.

**Requirement**  
A Recovery Commit SHOULD identify missing or invalidated Relay Commits.

**Classification**  
Recommended Recovery metadata; history gap; invalidation.

---

## REM-07-537 — New keys identified

**Source**  
Section 80: a Recovery Commit “should identify” new keys.

**Requirement**  
A Recovery Commit SHOULD identify the new keys established by recovery.

**Classification**  
Recommended Recovery metadata; key rotation; recovery authority.

---

## REM-07-538 — Recovery authority identified

**Source**  
Section 80: a Recovery Commit “should identify” recovery authority.

**Requirement**  
A Recovery Commit SHOULD identify the authority under which recovery occurred.

**Classification**  
Recommended Recovery metadata; authority; recovery traceability.

---

## REM-07-539 — Recovery reason identified

**Source**  
Section 80: a Recovery Commit “should identify” reason.

**Requirement**  
A Recovery Commit SHOULD identify the reason for recovery.

**Classification**  
Recommended Recovery metadata; rationale; recovery traceability.

---

## REM-07-540 — Resulting state identified

**Source**  
Section 80: a Recovery Commit “should identify” resulting state.

**Requirement**  
A Recovery Commit SHOULD identify the resulting Repository state.

**Classification**  
Recommended Recovery metadata; resulting state; recovery traceability.

---

## REM-07-541 — Lost or rejected history remains transparent

**Source**  
Section 80: “Recovery must preserve transparency about any lost or rejected history.”

**Requirement**  
Recovery MUST preserve transparency about any lost or rejected Repository history.

**Classification**  
Mandatory recovery invariant; history transparency; auditability.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 76–80; Section 81 and later termination requirements are excluded.
- Local-first benefits and challenges and high-authority type names remain non-normative.
- Recovery metadata recommendations remain distinct from the mandatory history-transparency invariant.

## Numbering verification

- Previous endpoint: `REM-07-511`.
- Current range: `REM-07-512` through `REM-07-541`.
- Thirty identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Device credentials, scopes and revocation state; multi-party evidence forms; and all seven Recovery metadata fields remain independently traceable.
- Version, future-compatibility and stronger-authority qualifications remain explicit.

## Normative-language verification

- Relay v0.1 does not require local-first operation but remains format-compatible with it.
- Multi-device operation retains one canonical sequence and resolves concurrency against the current Head.
- Multi-party authority evidence remains optional while identification of the satisfied authority rule is mandatory.
- Recovery metadata remains `SHOULD`; transparency about lost or rejected history remains `MUST`.

## Non-normative and qualification verification

- Local-first benefit and challenge lists remain non-normative design analysis.
- The two-director example and high-authority type list remain non-normative.
- No particular multi-party signature mechanism is selected.

## Editorial verification

- No future local-first requirement is imposed on v0.1.
- Device authority does not create competing canonical Commit sequences.
- Recovery does not conceal lost or rejected history.
