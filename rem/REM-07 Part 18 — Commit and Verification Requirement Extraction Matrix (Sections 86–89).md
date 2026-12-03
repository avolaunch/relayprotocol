# REM-07 Part 18 — Commit and Verification Requirement Extraction Matrix (Sections 86–89)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 86–89 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part completes the REM-07 extraction sequence after `REM-07-598`.

---

## Extraction scope

This part covers Sections 86–89: Compliance scenario, open design questions, provisional v0.1 decisions and the core verification principle.

Requirement identifiers continue at `REM-07-599`.

---

# 86. Compliance scenario

## REM-07-599 — Basic implementation passes compliance scenario

**Source**  
Section 86: “A basic Commit and Verification implementation should pass the following test.”

**Requirement**  
A basic Commit and Verification implementation SHOULD pass the complete Section 86 compliance scenario.

**Classification**  
Recommended compliance scenario; end-to-end verification; v0.1.

---

## REM-07-600 — Scenario creates and signs Genesis Commit

**Source**  
Section 86, Genesis: Alice's Repository creates and signs Genesis Commit 1.

**Requirement**  
**Compliance Scenario Condition:** the Repository creates and signs Genesis Commit 1 for Alice's Relay Identity and Repository.

**Classification**  
Compliance scenario; Genesis Commit; Repository creation.

---

## REM-07-601 — Scenario submits valid Record creation

**Source**  
Section 86, Record creation: Application A submits a valid request to create the identified Relay Record.

**Requirement**  
**Compliance Scenario Condition:** Application A submits a valid request to create a Relay Record in Alice's Repository.

**Classification**  
Compliance scenario; Record creation; Application submission.

---

## REM-07-602 — Scenario validates Schema

**Source**  
Section 86, Record creation: the Repository validates the Schema.

**Requirement**  
**Compliance Scenario Condition:** the Repository validates the Relay Record's Schema.

**Classification**  
Compliance scenario; Schema validation; Record acceptance.

---

## REM-07-603 — Scenario validates Permission Grant

**Source**  
Section 86, Record creation: the Repository validates the Permission Grant.

**Requirement**  
**Compliance Scenario Condition:** the Repository validates the applicable Permission Grant.

**Classification**  
Compliance scenario; Permission Grant; Application authority.

---

## REM-07-604 — Scenario validates Record Key

**Source**  
Section 86, Record creation: the Repository validates the Record Key.

**Requirement**  
**Compliance Scenario Condition:** the Repository validates the Relay Record Key.

**Classification**  
Compliance scenario; Record Key; Record identity.

---

## REM-07-605 — Scenario validates Content Hash

**Source**  
Section 86, Record creation: the Repository validates the Content Hash.

**Requirement**  
**Compliance Scenario Condition:** the Repository validates the Relay Record Content Hash.

**Classification**  
Compliance scenario; Content Hash; Record integrity.

---

## REM-07-606 — Scenario validates current Repository Head

**Source**  
Section 86, Record creation: the Repository validates the current Repository Head.

**Requirement**  
**Compliance Scenario Condition:** the Repository validates the current Repository Head before accepting the creation operation.

**Classification**  
Compliance scenario; Repository Head; concurrency control.

---

## REM-07-607 — Scenario accepts Commit 2

**Source**  
Section 86, Record creation: “Commit 2 is accepted.”

**Requirement**  
**Compliance Scenario Condition:** the valid Record-creation operation is accepted in Commit 2.

**Classification**  
Compliance scenario; Commit acceptance; Record creation.

---

## REM-07-608 — Independent verifier obtains required evidence

**Source**  
Section 86, Independent verification: the verifier retrieves Genesis Commit 1, Commit 2, Identity Document history, the Record and the inclusion proof.

**Requirement**  
**Compliance Scenario Condition:** an independent verifier obtains Genesis Commit 1, Commit 2, the Identity Document history, the Relay Record and its inclusion proof.

**Classification**  
Compliance scenario; independent verification; verification inputs.

---

## REM-07-609 — Independent verifier confirms inclusion

**Source**  
Section 86: the verifier confirms that the Record is included in Commit 2's resulting Repository state.

**Requirement**  
**Compliance Scenario Condition:** the independent verifier confirms that the Relay Record is included in Commit 2's resulting Repository state.

**Classification**  
Compliance scenario; inclusion proof; resulting state.

---

## REM-07-610 — Scenario accepts update in Commit 3

**Source**  
Section 86, Record update: Application B updates the post against Commit 2 and Commit 3 is accepted.

**Requirement**  
**Compliance Scenario Condition:** Application B updates the Relay Record against Commit 2 and the Repository accepts the update in Commit 3.

**Classification**  
Compliance scenario; Record update; Commit acceptance.

---

## REM-07-611 — Record URI remains unchanged after update

**Source**  
Section 86, Record update: “The Record URI remains unchanged.”

**Requirement**  
**Compliance Scenario Condition:** the Relay Record URI remains unchanged after the update accepted in Commit 3.

**Classification**  
Compliance scenario; stable Record URI; update identity.

---

## REM-07-612 — Stale-Head submission rejected

**Source**  
Section 86, Stale update: Application A expects Commit 2 while the Repository is at Commit 3, and the stale submission is rejected.

**Requirement**  
**Compliance Scenario Condition:** the Repository rejects Application A's update because its expected Head is Commit 2 while the current Repository Head is Commit 3.

**Classification**  
Compliance scenario; stale Head; concurrency rejection.

---

## REM-07-613 — Key rotation recorded in Commit 4

**Source**  
Section 86, Key rotation: Alice rotates the Repository signing key and Commit 4 records the authorised delegation change.

**Requirement**  
**Compliance Scenario Condition:** Commit 4 records Alice's authorised Repository-signing-key delegation change.

**Classification**  
Compliance scenario; key rotation; authority delegation.

---

## REM-07-614 — Earlier Commits retain historical validity

**Source**  
Section 86, Key rotation: earlier Commits remain valid under the former key's historical validity period.

**Requirement**  
**Compliance Scenario Condition:** Commits preceding the key rotation remain valid under the former key's historical validity period.

**Classification**  
Compliance scenario; historical key authority; Commit validity.

---

## REM-07-615 — Migration export occurs at Commit 4

**Source**  
Section 86, Migration: “The repository is exported at Commit 4.”

**Requirement**  
**Compliance Scenario Condition:** the Repository is exported at Commit 4.

**Classification**  
Compliance scenario; migration export; export Head.

---

## REM-07-616 — Destination verifies Commit chain

**Source**  
Section 86, Migration: Provider B independently verifies the Commit chain.

**Requirement**  
**Compliance Scenario Condition:** Destination Provider B independently verifies the exported Commit chain.

**Classification**  
Compliance scenario; migration verification; Commit chain.

---

## REM-07-617 — Destination verifies signatures

**Source**  
Section 86, Migration: Provider B independently verifies signatures.

**Requirement**  
**Compliance Scenario Condition:** Destination Provider B independently verifies the exported Commit signatures.

**Classification**  
Compliance scenario; migration verification; signatures.

---

## REM-07-618 — Destination verifies Records

**Source**  
Section 86, Migration: Provider B independently verifies Records.

**Requirement**  
**Compliance Scenario Condition:** Destination Provider B independently verifies the exported Relay Records.

**Classification**  
Compliance scenario; migration verification; Records.

---

## REM-07-619 — Destination verifies State Root

**Source**  
Section 86, Migration: Provider B independently verifies the State Root.

**Requirement**  
**Compliance Scenario Condition:** Destination Provider B independently verifies the exported Repository State Root.

**Classification**  
Compliance scenario; migration verification; State Root.

---

## REM-07-620 — Destination verifies Blobs

**Source**  
Section 86, Migration: Provider B independently verifies Blobs.

**Requirement**  
**Compliance Scenario Condition:** Destination Provider B independently verifies the exported Blobs.

**Classification**  
Compliance scenario; migration verification; Blob integrity.

---

## REM-07-621 — Destination verifies final Repository Head

**Source**  
Section 86, Migration: Provider B independently verifies the final Repository Head.

**Requirement**  
**Compliance Scenario Condition:** Destination Provider B independently verifies the export's final Repository Head.

**Classification**  
Compliance scenario; migration verification; final Head.

---

## REM-07-622 — Destination reports same canonical state

**Source**  
Section 86, Migration: “Provider B reports the same canonical state.”

**Requirement**  
**Compliance Scenario Condition:** Destination Provider B reports the same canonical Repository state as the export.

**Classification**  
Compliance scenario; state equivalence; migration result.

---

## REM-07-623 — Conflicting successors produce detected fork

**Source**  
Section 86, Fork detection: Providers A and B accept Commits 5A and 5B referencing Commit 4, and the system detects a fork.

**Requirement**  
**Compliance Scenario Condition:** conflicting Commits 5A and 5B that both reference Commit 4 produce a detected Repository fork.

**Classification**  
Compliance scenario; fork detection; conflicting successors.

---

## REM-07-624 — Resolution Commit resolves detected fork

**Source**  
Section 86: Alice issues a Resolution Commit selecting or reconciling the valid changes.

**Requirement**  
**Compliance Scenario Condition:** Alice issues a Resolution Commit that selects or reconciles valid changes after the detected fork.

**Classification**  
Compliance scenario; fork resolution; controller authority.

---

## REM-07-625 — Scenario objective excludes silent trust failures

**Source**  
Section 86: the objective is satisfied if events occur without undetected alteration, silent overwriting or dependence on one Provider's claims.

**Requirement**  
The basic compliance scenario SHOULD complete without undetected alteration, silent overwriting or dependence on one Provider's claims.

**Classification**  
Compliance objective; independent verification; integrity and continuity.

---

# 87. Open design questions

## REM-07-626 — Canonical encoding remains open

**Source**  
Section 87.1 asks whether Commits should use canonical JSON, CBOR, DAG-CBOR or another deterministic encoding.

**Requirement**  
**Open Question:** which deterministic canonical encoding Relay Commits should use remains unresolved.

**Classification**  
Open Question; canonical encoding; Commit serialisation.

---

## REM-07-627 — Authenticated data structure remains open

**Source**  
Section 87.2 asks which authenticated structure best supports Record proofs, efficient updates, partial synchronisation and implementation simplicity.

**Requirement**  
**Open Question:** the authenticated data structure balancing Record proofs, efficient updates, partial synchronisation and implementation simplicity remains unresolved.

**Classification**  
Open Question; authenticated data structure; State Root.

---

## REM-07-628 — Repository signing-key custody remains open

**Source**  
Section 87.3 asks whether the Repository Commit key should usually be user-held, Provider-operated under delegation, device-held or configurable.

**Requirement**  
**Open Question:** the usual custody model for the Repository Commit key remains unresolved.

**Classification**  
Open Question; signing model; key custody.

---

## REM-07-629 — Individual Record signatures remain open

**Source**  
Section 87.4 asks when a Record should be individually signed in addition to Commit-level signing.

**Requirement**  
**Open Question:** when individual Record signatures should supplement Commit-level signing remains unresolved.

**Classification**  
Open Question; Record signature; Commit signature.

---

## REM-07-630 — Checkpoint frequency and authority remain open

**Source**  
Section 87.5 asks how frequently Providers should create checkpoints and who should sign them.

**Requirement**  
**Open Question:** checkpoint frequency and checkpoint-signing authority remain unresolved.

**Classification**  
Open Question; checkpoint policy; signing authority.

---

## REM-07-631 — Minimum pruning evidence remains open

**Source**  
Section 87.6 asks what minimum information must remain for a Provider to claim Relay v0.1 compliance.

**Requirement**  
**Open Question:** the minimum information that must survive historical pruning for a Provider to claim Relay v0.1 compliance remains unresolved.

**Classification**  
Open Question; historical pruning; Provider compliance.

---

## REM-07-632 — Witnessing requirement remains open

**Source**  
Section 87.7 asks whether independent witnessing should be recommended, required for high-value identities or entirely optional.

**Requirement**  
**Open Question:** the required, recommended or optional status of independent witnessing remains unresolved.

**Classification**  
Open Question; witnessing; high-value identity.

---

## REM-07-633 — Trusted timestamp profile remains open

**Source**  
Section 87.8 asks whether Relay should specify an optional trusted timestamp profile.

**Requirement**  
**Open Question:** whether Relay should specify an optional trusted timestamp profile remains unresolved.

**Classification**  
Open Question; timestamping; optional profile.

---

## REM-07-634 — Hash-algorithm profile remains open

**Source**  
Section 87.9 asks which hash algorithms v0.1 should require and which should remain optional.

**Requirement**  
**Open Question:** the required and optional Relay v0.1 hash-algorithm profile remains unresolved.

**Classification**  
Open Question; hash algorithm; cryptographic agility.

---

## REM-07-635 — Encrypted Blob identity remains open

**Source**  
Section 87.10 asks whether permanent Blob identity should use plaintext, ciphertext or a layered model.

**Requirement**  
**Open Question:** whether permanent encrypted-Blob identity uses plaintext, ciphertext or a layered model remains unresolved.

**Classification**  
Open Question; encrypted Blob; Content Hash.

---

## REM-07-636 — Fork-resolution authority remains open

**Source**  
Section 87.11 asks which authority rules govern resolution after key compromise, Provider equivocation or split-brain migration.

**Requirement**  
**Open Question:** authority rules for fork resolution after key compromise, Provider equivocation or split-brain migration remain unresolved.

**Classification**  
Open Question; fork resolution; authority policy.

---

## REM-07-637 — Local-first v0.1 complexity remains open

**Source**  
Section 87.12 asks how much complexity v0.1 should accept for offline and multi-device Commit creation.

**Requirement**  
**Open Question:** the complexity Relay v0.1 should accept to support offline and multi-device Commit creation remains unresolved.

**Classification**  
Open Question; local-first operation; version scope.

---

# 88. Provisional decisions for v0.1

## REM-07-638 — Signed hash-linked history provisionally assumed

**Source**  
Section 88 provisional decision: Commits form a signed hash-linked history.

**Requirement**  
**Provisional v0.1 Decision:** Relay Commits form a signed hash-linked history.

**Classification**  
Provisional; Commit chain; signed history.

---

## REM-07-639 — Single predecessor provisionally assumed

**Source**  
Section 88 provisional decision: every Commit references one previous canonical Commit.

**Requirement**  
**Provisional v0.1 Decision:** every non-Genesis Relay Commit references one previous canonical Relay Commit.

**Classification**  
Provisional; predecessor reference; canonical history.

---

## REM-07-640 — Single canonical Head provisionally assumed

**Source**  
Section 88 provisional decision: one canonical Repository Head exists at a time.

**Requirement**  
**Provisional v0.1 Decision:** one canonical Repository Head exists at a time.

**Classification**  
Provisional; Repository Head; canonical state.

---

## REM-07-641 — Atomic operations provisionally assumed

**Source**  
Section 88 provisional decision: operations are applied atomically.

**Requirement**  
**Provisional v0.1 Decision:** operations in an accepted Relay Commit are applied atomically.

**Classification**  
Provisional; atomicity; state transition.

---

## REM-07-642 — Content hashing provisionally assumed

**Source**  
Section 88 provisional decision: Record content and Blobs use cryptographic hashes.

**Requirement**  
**Provisional v0.1 Decision:** Relay Record content and Blobs use cryptographic hashes.

**Classification**  
Provisional; content integrity; cryptographic hash.

---

## REM-07-643 — Resulting State Root provisionally assumed

**Source**  
Section 88 provisional decision: Commits contain or reference a resulting Repository State Root.

**Requirement**  
**Provisional v0.1 Decision:** each Relay Commit contains or references a resulting Repository State Root.

**Classification**  
Provisional; State Root; Commit structure.

---

## REM-07-644 — Authority separation provisionally assumed

**Source**  
Section 88 provisional decision: Repository authority is distinct from Application submission authority.

**Requirement**  
**Provisional v0.1 Decision:** Repository authority is distinct from Application submission authority.

**Classification**  
Provisional; authority separation; Application submission.

---

## REM-07-645 — Delegated Repository key provisionally permitted

**Source**  
Section 88 provisional decision: ordinary Repository signing may use a delegated Repository key.

**Requirement**  
**Provisional v0.1 Decision:** ordinary Repository signing MAY use a delegated Repository key.

**Classification**  
Provisional; key delegation; ordinary Commit.

---

## REM-07-646 — Stronger high-authority control provisionally assumed

**Source**  
Section 88 provisional decision: high-authority Commits require stronger identity authority.

**Requirement**  
**Provisional v0.1 Decision:** high-authority Relay Commits require stronger identity authority than ordinary Commits.

**Classification**  
Provisional; high-authority Commit; identity authority.

---

## REM-07-647 — Historical key validity provisionally retained

**Source**  
Section 88 provisional decision: historical key validity is retained for verification.

**Requirement**  
**Provisional v0.1 Decision:** historical key-validity evidence is retained for verification.

**Classification**  
Provisional; historical authority; key rotation.

---

## REM-07-648 — Stale-Head rejection provisionally assumed

**Source**  
Section 88 provisional decision: stale-Head submissions are rejected.

**Requirement**  
**Provisional v0.1 Decision:** stale-Head submissions are rejected.

**Classification**  
Provisional; concurrency control; stale Head.

---

## REM-07-649 — Explicit fork resolution provisionally assumed

**Source**  
Section 88 provisional decision: forks are detected and require explicit resolution.

**Requirement**  
**Provisional v0.1 Decision:** Repository forks are detected and require explicit resolution.

**Classification**  
Provisional; fork detection; fork resolution.

---

## REM-07-650 — Independently verifiable exports provisionally assumed

**Source**  
Section 88 provisional decision: exports are independently verifiable.

**Requirement**  
**Provisional v0.1 Decision:** Repository exports are independently verifiable.

**Classification**  
Provisional; export verification; portability.

---

## REM-07-651 — History checkpointing or archiving provisionally permitted

**Source**  
Section 88 provisional decision: full history may later be checkpointed or archived.

**Requirement**  
**Provisional v0.1 Decision:** full Repository history MAY later be checkpointed or archived.

**Classification**  
Provisional; history retention; checkpointing.

---

## REM-07-652 — Erasure with residual evidence provisionally permitted

**Source**  
Section 88 provisional decision: deleted content may be removed while hashes and tombstones remain.

**Requirement**  
**Provisional v0.1 Decision:** deleted content MAY be removed while hashes and tombstones remain as integrity evidence.

**Classification**  
Provisional; erasure; residual evidence.

---

## REM-07-653 — Witnesses and Transparency Logs provisionally optional

**Source**  
Section 88 provisional decision: external witnesses and Transparency Logs are optional.

**Requirement**  
**Provisional v0.1 Decision:** external witnesses and Transparency Logs remain optional.

**Classification**  
Provisional; optional infrastructure; witnessing and transparency.

---

## REM-07-654 — No blockchain or global consensus provisionally required

**Source**  
Section 88 provisional decision: no public blockchain or global consensus is required.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 does not require a public blockchain or global consensus.

**Classification**  
Provisional; infrastructure neutrality; consensus boundary.

---

## REM-07-655 — Provider-independent tooling provisionally mandatory

**Source**  
Section 88 provisional decision: “verification tooling must work independently of the active provider.”

**Requirement**  
**Provisional v0.1 Decision:** verification tooling MUST work independently of the active Provider.

**Classification**  
Provisional mandatory requirement; independent verification; Provider portability.

---

# 89. Core verification principle

## REM-07-656 — Independent verification replaces blind Provider trust

**Source**  
Section 89: Relay gives another Provider or independent tool a way to verify that a Provider preserved Repository history correctly.

**Requirement**  
The Commit and Verification Model MUST enable another Provider or an independent tool to verify whether Repository history was preserved correctly without depending solely on the active Provider's claims.

**Classification**  
Core verification principle; independent verification; Provider trust reduction.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 86–89 and completes the Commit and Verification design note.
- Compliance-scenario conditions remain scenario-specific rather than being generalised into new protocol mechanisms.
- All twelve open questions remain unresolved and all eighteen v0.1 assumptions remain explicitly provisional.

## Numbering verification

- Previous endpoint: `REM-07-598`.
- Current range: `REM-07-599` through `REM-07-656`.
- Fifty-eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Scenario validations and migration checks, all open questions and all provisional decisions remain independently traceable.
- Historical validity, optional infrastructure and active-Provider-independence qualifications remain explicit.

## Normative-language verification

- The end-to-end compliance scenario remains `SHOULD`.
- Open questions do not select an answer.
- Provisional decisions do not silently become final, while explicit source permissions and the Provider-independent-tooling `MUST` retain their strength.
- The core principle requires independently verifiable Repository history.

## Non-normative, unresolved and provisional verification

- Scenario-specific data and actors remain compliance-test fixtures.
- Twelve Section 87 questions remain marked **Open Question**.
- Eighteen Section 88 assumptions remain marked **Provisional v0.1 Decision**.
- No canonical encoding, authenticated data structure, key-custody model, hash profile or fork-resolution authority is invented.

## Editorial verification

- The compliance path covers creation, update, stale-Head rejection, key rotation, migration, fork detection and resolution.
- No public blockchain, global consensus, external witness or Transparency Log is made mandatory.
- REM-07 extraction now covers the complete authoritative design note, Sections 1–89.
