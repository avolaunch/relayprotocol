# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 63 — End-to-End Compliance Scenario

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves the complete Section 86 end-to-end compliance test without generalising its fixture-specific actors, Commit numbers or sequence into new protocol mechanisms.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 86 and verified REM-07 requirements `REM-07-599` through `REM-07-625`.

---

# 3. Requirements

---

## REL-COM-334

### Title

Basic End-to-End Compliance Scenario

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A basic Commit and Verification implementation **SHOULD** pass the complete Section 86 compliance scenario, and the scenario **SHOULD** complete without undetected alteration, silent overwriting or dependence on one Provider's claims.

### Rationale

The scenario exercises creation, update, concurrency rejection, historical key authority, migration, independent verification, Fork detection and explicit resolution as one interoperable path.

### Source

- REM-07-599
- REM-07-625
- `design-notes/07-commit-and-verification-model.md`, Section 86

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

# 4. Compliance Scenario Condition Accounting

The following are fixture-specific conditions of the complete scenario under `REL-COM-334`; they remain independently traceable and are not generalised into additional protocol requirements:

- `REM-07-600`: Repository creates and signs Genesis Commit 1 for Alice's Identity and Repository.
- `REM-07-601`: Application A submits a valid Record-creation request.
- `REM-07-602`: Repository validates the Schema.
- `REM-07-603`: Repository validates the Permission Grant.
- `REM-07-604`: Repository validates the Record Key.
- `REM-07-605`: Repository validates the Content Hash.
- `REM-07-606`: Repository validates the current Head before acceptance.
- `REM-07-607`: Valid creation is accepted in Commit 2.
- `REM-07-608`: Independent verifier obtains Genesis Commit 1, Commit 2, Identity Document history, the Record and inclusion proof.
- `REM-07-609`: Independent verifier confirms Record inclusion in Commit 2's resulting state.
- `REM-07-610`: Application B updates against Commit 2 and Commit 3 is accepted.
- `REM-07-611`: Record URI remains unchanged after update.
- `REM-07-612`: Application A's stale Commit-2 Head submission is rejected at Commit 3.
- `REM-07-613`: Commit 4 records Alice's authorised Repository-signing-key delegation change.
- `REM-07-614`: Earlier Commits remain valid under the former key's historical validity period.
- `REM-07-615`: Repository is exported at Commit 4.
- `REM-07-616`: Destination Provider B independently verifies the Commit chain.
- `REM-07-617`: Destination Provider B independently verifies signatures.
- `REM-07-618`: Destination Provider B independently verifies Records.
- `REM-07-619`: Destination Provider B independently verifies the State Root.
- `REM-07-620`: Destination Provider B independently verifies Blobs.
- `REM-07-621`: Destination Provider B independently verifies the final Head.
- `REM-07-622`: Destination Provider B reports the same canonical state.
- `REM-07-623`: Conflicting Commits 5A and 5B referencing Commit 4 produce a detected Fork.
- `REM-07-624`: Alice issues a Resolution Commit selecting or reconciling valid changes.

---

# 5. Editorial QA

- Covered source: Section 86; `REM-07-599`–`625`.
- Previous endpoint: `REL-COM-333`; current endpoint: `REL-COM-334`.
- All twenty-seven REM entries are represented or explicitly accounted for.
- The scenario and its objective retain `SHOULD`.
- All twenty-five scenario conditions remain source ordered and independently traceable.
- Alice, Applications A and B, Providers A and B, and Commit numbers remain test fixtures.
- No scenario condition is generalised into a new protocol mechanism.

---

# Editorial Review Notes

Part 63 preserves the complete end-to-end test as one conformance scenario while retaining every fixture-specific condition.