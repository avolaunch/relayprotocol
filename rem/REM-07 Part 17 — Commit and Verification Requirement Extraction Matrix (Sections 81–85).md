# REM-07 Part 17 — Commit and Verification Requirement Extraction Matrix (Sections 81–85)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 81–85 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-541`.

---

## Extraction scope

This part covers Sections 81–85: Repository termination, verification/moderation separation, verification/factual-truth separation, required v0.1 Commit operations and Commit invariants.

Requirement identifiers continue at `REM-07-542`.

---

# 81. Repository termination commit

## REM-07-542 — Termination uses high-authority final event

**Source**  
Section 81: “A repository termination should be represented by a high-authority final commit or identity event.”

**Requirement**  
Repository termination SHOULD be represented by a high-authority final Relay Commit or identity event.

**Classification**  
Recommended termination representation; high authority; final event.

---

## REM-07-543 — Archived status indication permitted

**Source**  
Section 81: a termination event may indicate “repository archived.”

**Requirement**  
A Repository-termination Commit or identity event MAY indicate that the Repository is archived.

**Classification**  
Optional termination metadata; archive status; Repository lifecycle.

---

## REM-07-544 — Erased status indication permitted

**Source**  
Section 81: a termination event may indicate “repository erased.”

**Requirement**  
A Repository-termination Commit or identity event MAY indicate that the Repository is erased.

**Classification**  
Optional termination metadata; erasure status; Repository lifecycle.

---

## REM-07-545 — Identity termination indication permitted

**Source**  
Section 81: a termination event may indicate “identity terminated.”

**Requirement**  
A Repository-termination Commit or identity event MAY indicate that the associated identity is terminated.

**Classification**  
Optional termination metadata; identity lifecycle; Repository lifecycle.

---

## REM-07-546 — Final Repository Head indication permitted

**Source**  
Section 81: a termination event may indicate the “final Repository Head.”

**Requirement**  
A Repository-termination Commit or identity event MAY identify the final Repository Head.

**Classification**  
Optional termination metadata; final Head; continuity evidence.

---

## REM-07-547 — Residual verification-data indication permitted

**Source**  
Section 81: a termination event may indicate “residual verification data.”

**Requirement**  
A Repository-termination Commit or identity event MAY identify residual verification data.

**Classification**  
Optional termination metadata; verification evidence; Repository lifecycle.

---

## REM-07-548 — No-further-Commits indication permitted

**Source**  
Section 81: a termination event may indicate “no further commits permitted.”

**Requirement**  
A Repository-termination Commit or identity event MAY indicate that no further Relay Commits are permitted.

**Classification**  
Optional termination metadata; finality; Repository lifecycle.

---

## REM-07-549 — Terminated Repository Identifier not reassigned

**Source**  
Section 81: “A terminated Repository Identifier must not later be assigned to a different identity.”

**Requirement**  
A terminated Repository Identifier MUST NOT later be assigned to a different identity.

**Classification**  
Identifier permanence; anti-reassignment; termination invariant.

---

# 82. Verification and moderation

## REM-07-550 — Cryptographic validity does not imply policy acceptability

**Source**  
Section 82 states that a cryptographically valid Record may still violate law, Provider policy, community standards or Application rules.

**Requirement**  
An implementation MUST NOT treat cryptographic validity as proof that a Relay Record complies with law, Provider policy, community standards or Application rules.

**Classification**  
Verification boundary; moderation; legal and policy compliance.

---

## REM-07-551 — Verification and moderation remain separate

**Source**  
Section 82: “Verification and moderation are separate.”

**Requirement**  
An implementation MUST treat cryptographic verification and content moderation as separate processes.

**Classification**  
Concern separation; verification; moderation.

---

## REM-07-552 — Authentic-but-hidden statement is non-normative

**Source**  
Section 82 gives an example statement that a Record is authentic to the Repository but hidden under policy.

**Requirement**  
**Non-normative Example:** an Application may accurately describe a Record as authentic to its Repository while separately stating that the Record is hidden under Application policy.

**Classification**  
Non-normative; user-facing explanation; moderation.

---

## REM-07-553 — Moderation removal not cryptographic invalidity

**Source**  
Section 82: an Application “should not represent moderation removal as cryptographic invalidity.”

**Requirement**  
An Application SHOULD NOT represent removal by moderation as cryptographic invalidity.

**Classification**  
Recommended claim boundary; moderation; cryptographic validity.

---

# 83. Verification and factual truth

## REM-07-554 — Signature proves provenance, not factual truth

**Source**  
Section 83 states that a signed assertion proves only that the relevant authority signed or accepted the statement.

**Requirement**  
A valid signature on a Relay Record MUST be treated as proof that the relevant authority signed or accepted the statement, not as proof that the statement is factually true.

**Classification**  
Verification boundary; provenance; factual truth.

---

## REM-07-555 — Factual-trust evidence is non-normative

**Source**  
Section 83 states that factual trust may require an external credential, issuer reputation, supporting evidence, independent verification or dispute records.

**Requirement**  
**Non-normative Trust Analysis:** evaluating factual trust may require external credentials, issuer reputation, supporting evidence, independent verification or dispute records.

**Classification**  
Non-normative; factual trust; external evidence.

---

## REM-07-556 — Provenance not presented as universal truth

**Source**  
Section 83: “Relay must avoid presenting cryptographic provenance as universal truth.”

**Requirement**  
Relay implementations MUST NOT present cryptographic provenance as universal factual truth.

**Classification**  
Mandatory claim boundary; provenance; factual truth.

---

# 84. Required v0.1 commit operations

## REM-07-557 — Create Genesis Commit supported

**Source**  
Section 84 required v0.1 operation: “Create Genesis Commit.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support creating a Genesis Commit.

**Classification**  
Required v0.1 operation; Repository creation; Genesis Commit.

---

## REM-07-558 — Validate operation supported

**Source**  
Section 84 required v0.1 operation: “Validate operation.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support validating a Repository operation.

**Classification**  
Required v0.1 operation; operation validation; Commit creation.

---

## REM-07-559 — Create Commit supported

**Source**  
Section 84 required v0.1 operation: “Create commit.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support creating a Relay Commit.

**Classification**  
Required v0.1 operation; Commit creation; conformance.

---

## REM-07-560 — Sign Commit supported

**Source**  
Section 84 required v0.1 operation: “Sign commit.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support signing a Relay Commit.

**Classification**  
Required v0.1 operation; signature; Commit authority.

---

## REM-07-561 — Verify Commit signature supported

**Source**  
Section 84 required v0.1 operation: “Verify commit signature.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support verifying a Relay Commit signature.

**Classification**  
Required v0.1 operation; signature verification; Commit validity.

---

## REM-07-562 — Calculate Commit Identifier supported

**Source**  
Section 84 required v0.1 operation: “Calculate Commit Identifier.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support calculating a Commit Identifier.

**Classification**  
Required v0.1 operation; Commit Identifier; content addressing.

---

## REM-07-563 — Read previous Commit supported

**Source**  
Section 84 required v0.1 operation: “Read previous commit.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support reading the previous Relay Commit.

**Classification**  
Required v0.1 operation; history traversal; Commit chain.

---

## REM-07-564 — Read Repository Head supported

**Source**  
Section 84 required v0.1 operation: “Read Repository Head.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support reading the Repository Head.

**Classification**  
Required v0.1 operation; Repository Head; state discovery.

---

## REM-07-565 — Advance Repository Head supported

**Source**  
Section 84 required v0.1 operation: “Advance Repository Head.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support advancing the Repository Head.

**Classification**  
Required v0.1 operation; Repository Head; state transition.

---

## REM-07-566 — Reject stale-Head Commit supported

**Source**  
Section 84 required v0.1 operation: “Reject stale-head commit.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support rejecting a stale-Head Relay Commit.

**Classification**  
Required v0.1 operation; concurrency; stale Head.

---

## REM-07-567 — Calculate Repository State Root supported

**Source**  
Section 84 required v0.1 operation: “Calculate Repository State Root.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support calculating the Repository State Root.

**Classification**  
Required v0.1 operation; State Root; Repository integrity.

---

## REM-07-568 — Generate Record inclusion proof supported

**Source**  
Section 84 required v0.1 operation: “Generate record inclusion proof.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support generating a Relay Record inclusion proof.

**Classification**  
Required v0.1 operation; inclusion proof; Record verification.

---

## REM-07-569 — Verify Record inclusion proof supported

**Source**  
Section 84 required v0.1 operation: “Verify record inclusion proof.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support verifying a Relay Record inclusion proof.

**Classification**  
Required v0.1 operation; inclusion proof verification; Record integrity.

---

## REM-07-570 — Create checkpoint supported

**Source**  
Section 84 required v0.1 operation: “Create checkpoint.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support creating a Repository checkpoint.

**Classification**  
Required v0.1 operation; checkpoint; Repository history.

---

## REM-07-571 — Verify checkpoint supported

**Source**  
Section 84 required v0.1 operation: “Verify checkpoint.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support verifying a Repository checkpoint.

**Classification**  
Required v0.1 operation; checkpoint verification; Repository integrity.

---

## REM-07-572 — List Commits after known Head supported

**Source**  
Section 84 required v0.1 operation: “List commits after known head.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support listing Relay Commits after a known Repository Head.

**Classification**  
Required v0.1 operation; incremental history; synchronisation.

---

## REM-07-573 — Detect missing Commit supported

**Source**  
Section 84 required v0.1 operation: “Detect missing commit.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support detecting a missing Relay Commit.

**Classification**  
Required v0.1 operation; history completeness; gap detection.

---

## REM-07-574 — Detect fork supported

**Source**  
Section 84 required v0.1 operation: “Detect fork.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support detecting a Repository fork.

**Classification**  
Required v0.1 operation; fork detection; consistency.

---

## REM-07-575 — Report fork status supported

**Source**  
Section 84 required v0.1 operation: “Report fork status.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support reporting Repository fork status.

**Classification**  
Required v0.1 operation; fork reporting; consistency.

---

## REM-07-576 — Create Resolution Commit supported

**Source**  
Section 84 required v0.1 operation: “Create Resolution Commit.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support creating a Resolution Commit.

**Classification**  
Required v0.1 operation; fork resolution; canonical history.

---

## REM-07-577 — Verify Repository export supported

**Source**  
Section 84 required v0.1 operation: “Verify repository export.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support verifying a Repository export.

**Classification**  
Required v0.1 operation; export verification; portability.

---

## REM-07-578 — Verify migrated Repository supported

**Source**  
Section 84 required v0.1 operation: “Verify migrated repository.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support verifying a migrated Repository.

**Classification**  
Required v0.1 operation; migration verification; portability.

---

## REM-07-579 — Verify Blob hash supported

**Source**  
Section 84 required v0.1 operation: “Verify blob hash.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support verifying a Blob hash.

**Classification**  
Required v0.1 operation; Blob integrity; Content Hash.

---

## REM-07-580 — Verify historical key authority supported

**Source**  
Section 84 required v0.1 operation: “Verify historical key authority.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support verifying historical key authority.

**Classification**  
Required v0.1 operation; historical verification; key authority.

---

## REM-07-581 — Produce verification report supported

**Source**  
Section 84 required v0.1 operation: “Produce verification report.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support producing a verification report.

**Classification**  
Required v0.1 operation; verification output; auditability.

---

## REM-07-582 — Witnessing optional in first reference implementation

**Source**  
Section 84: “Witnessing ... may be optional in the first reference implementation.”

**Requirement**  
Witnessing MAY be optional in the first Relay reference implementation.

**Classification**  
Reference-implementation scope; optional feature; witnessing.

---

## REM-07-583 — Absence proofs optional in first reference implementation

**Source**  
Section 84: “... absence proofs may be optional in the first reference implementation.”

**Requirement**  
Absence proofs MAY be optional in the first Relay reference implementation.

**Classification**  
Reference-implementation scope; optional feature; absence proof.

---

# 85. Commit invariants

## REM-07-584 — Non-Genesis Commit references predecessor

**Source**  
Section 85, Invariant 1: “Every non-genesis canonical commit references the previous canonical commit.”

**Requirement**  
Every non-Genesis canonical Relay Commit MUST reference the previous canonical Relay Commit.

**Classification**  
Commit invariant; chain continuity; predecessor reference.

---

## REM-07-585 — Commit Identifier changes with signed contents

**Source**  
Section 85, Invariant 2: “A commit’s identifier changes if its signed contents change.”

**Requirement**  
A Relay Commit's identifier MUST change if its signed contents change.

**Classification**  
Commit invariant; content addressing; tamper evidence.

---

## REM-07-586 — Signature alone does not prove factual truth

**Source**  
Section 85, Invariant 3: “A valid signature does not by itself prove factual truth.”

**Requirement**  
A valid signature MUST NOT by itself be treated as proof of factual truth.

**Classification**  
Commit invariant; verification boundary; factual truth.

---

## REM-07-587 — Canonical Commit requires valid authority

**Source**  
Section 85, Invariant 4: “A commit cannot be canonical unless its authority was valid when accepted.”

**Requirement**  
A Relay Commit MUST NOT become canonical unless its authority was valid when the Commit was accepted.

**Classification**  
Commit invariant; authority validation; canonical history.

---

## REM-07-588 — Rejected Commit does not alter state

**Source**  
Section 85, Invariant 5: “A rejected commit does not alter repository state.”

**Requirement**  
A rejected Relay Commit MUST NOT alter Repository state.

**Classification**  
Commit invariant; rejection; state integrity.

---

## REM-07-589 — Accepted Commit operations are atomic

**Source**  
Section 85, Invariant 6: “All operations in an accepted commit are applied atomically.”

**Requirement**  
All operations in an accepted Relay Commit MUST be applied atomically.

**Classification**  
Commit invariant; atomicity; state transition.

---

## REM-07-590 — Repository Head identifies one canonical Commit

**Source**  
Section 85, Invariant 7: “The Repository Head identifies one current canonical commit.”

**Requirement**  
The Repository Head MUST identify one current canonical Relay Commit.

**Classification**  
Commit invariant; Repository Head; canonical state.

---

## REM-07-591 — Conflicting successors create detectable fork

**Source**  
Section 85, Invariant 8: “Two conflicting successors to one commit create a detectable fork.”

**Requirement**  
Two conflicting successors to one Relay Commit MUST create a detectable fork.

**Classification**  
Commit invariant; fork detection; conflicting history.

---

## REM-07-592 — Provider attestation does not replace identity authority

**Source**  
Section 85, Invariant 9: “A provider may attest to a commit but may not replace identity authority.”

**Requirement**  
A Provider MAY attest to a Relay Commit but MUST NOT replace identity authority.

**Classification**  
Commit invariant; Provider role; identity authority.

---

## REM-07-593 — Historical Commits verifiable after migration

**Source**  
Section 85, Invariant 10: “Historical commits remain verifiable after provider migration.”

**Requirement**  
Historical Relay Commits MUST remain verifiable after Provider migration.

**Classification**  
Commit invariant; migration continuity; historical verification.

---

## REM-07-594 — Key rotation preserves earlier valid Commits

**Source**  
Section 85, Invariant 11: “Key rotation does not invalidate commits validly signed before rotation.”

**Requirement**  
Key rotation MUST NOT invalidate Relay Commits that were validly signed before rotation.

**Classification**  
Commit invariant; key rotation; historical validity.

---

## REM-07-595 — Erasure may retain minimum integrity evidence

**Source**  
Section 85, Invariant 12: “Deleted content may be erased while retaining minimum integrity evidence.”

**Requirement**  
Deleted content MAY be erased while minimum integrity evidence is retained.

**Classification**  
Commit invariant; erasure; minimum integrity evidence.

---

## REM-07-596 — Export matches declared Head and State Root

**Source**  
Section 85, Invariant 13: “A repository export must match its declared Repository Head and state root.”

**Requirement**  
A Repository export MUST match its declared Repository Head and State Root.

**Classification**  
Commit invariant; export integrity; cryptographic roots.

---

## REM-07-597 — Current-Provider-independent verification

**Source**  
Section 85, Invariant 14: “Verification must be possible independently of the current provider.”

**Requirement**  
Repository verification MUST be possible independently of the current Provider.

**Classification**  
Commit invariant; independent verification; Provider portability.

---

## REM-07-598 — Unknown Schemas do not prevent integrity preservation

**Source**  
Section 85, Invariant 15: “Unknown schemas may limit interpretation but must not prevent integrity preservation.”

**Requirement**  
An unknown Schema MAY limit interpretation of a Relay Record but MUST NOT prevent preservation of the Record's integrity evidence.

**Classification**  
Commit invariant; Schema independence; integrity preservation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 81–85; Section 86 and later compliance scenarios are excluded.
- The moderation statement and factual-trust evidence remain non-normative examples or analysis.
- All required v0.1 operations and all fifteen Commit invariants remain independently traceable.

## Numbering verification

- Previous endpoint: `REM-07-541`.
- Current range: `REM-07-542` through `REM-07-598`.
- Fifty-seven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Six optional termination indications, twenty-five required operations and fifteen invariants remain separately addressable.
- “First reference implementation”, moderation and factual-truth qualifications remain explicit.

## Normative-language verification

- A terminated Repository Identifier cannot be reassigned to another identity.
- Verification remains separate from moderation and factual truth.
- Every listed v0.1 operation remains `MUST`; witnessing and absence proofs remain optional only in the first reference implementation.
- Each invariant retains its original permission, prohibition or mandatory strength.

## Non-normative and qualification verification

- The authentic-but-hidden statement remains a non-normative example.
- External factual-trust evidence remains non-normative analysis.
- No moderation decision or factual claim is converted into a cryptographic-validity conclusion.

## Editorial verification

- Termination metadata remains optional while identifier non-reassignment remains mandatory.
- Required operation coverage is complete and individually traceable.
- Provider attestation does not displace identity authority.
