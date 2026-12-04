# EA-05-07 — Commit and Verification Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Commit and Verification

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

---

## Abstract

This document is the canonical Commit and Verification Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-07 Parts 1–66 and preserves bidirectional traceability to REM-07 and the authoritative Commit and Verification Model.

The twelve Section 87 open design questions remain explicitly unresolved and generate no normative identifiers. The fourteen non-modal Section 88 provisional assumptions remain unnumbered, and the four explicit modal Section 88 decisions remain visibly provisional at REL-COM-335 through REL-COM-338. Earlier provisional requirements and the encrypted-Blob design issue also retain their source-defined status.

## Catalogue statistics

| Measure | Value |
|---|---:|
| Source sections | 89 |
| REM entries accounted for | 656 |
| Catalogue parts | 66 |
| Normative requirements | 339 |
| Requirement range | REL-COM-001 through REL-COM-339 |
| Open design questions carried forward | 12 |
| Non-modal provisional assumptions carried forward | 14 |
| Visibly provisional catalogue requirements | 6 |

## Table of contents

1. Commit Foundations, Verification Scope and Trust Boundaries
2. Core Components and Operation Baseline
3. Operation Validation and Rejection Classification
4. Commit Definition and Atomic Acceptance
5. Canonical Ordering and Genesis Commit
6. Commit Identifier and Signed-Field Sensitivity
7. Canonical Serialisation
8. Content Hashes and Cryptographic Agility
9. Repository State Roots and Efficient Proof Architecture
10. Inclusion and Absence Proofs
11. Commit Signature Coverage and Evidence
12. Signing Authority and Key Separation
13. Provider Attestation and Application Submission Evidence
14. Commit Authorisation Patterns
15. Commit Time and Sequence Semantics
16. Clock Uncertainty and Temporal Metadata
17. Historical Identity and Key Authority
18. Key Revocation and Retroactive Compromise
19. Commit Acceptance, Rejection and Stale-Head Recovery
20. Batch Commits and Resource Limits
21. System-Generated Commits and Deterministic State
22. Verification Modes and Full Verification
23. Checkpoint Definition and Trust
24. Checkpoint Purpose and Trust Policy
25. Witness Role and Observation Evidence
26. Witness Privacy and Data Minimisation
27. Multiple Witnesses and Ordinary Validity
28. Provider Equivocation and Fork Definition
29. Valid-Looking Forks and Detection
30. Fork Response and Resolution Commit
31. Branch Preservation and Merge Resolution
32. Repository Pruning and Verification Preservation
33. Verification-Retention Disclosure and Claim Accuracy
34. Deleted-Content Verification Evidence
35. Commit-Metadata Privacy Qualification
36. Public and Private Commit-Stream Boundaries
37. Verification API Capabilities
38. Offline Export Verification
39. Independent Verification Tooling
40. Verification Failure Classes
41. Verification Warnings and Result Distinctions
42. Historical Schema Verification
43. Schema-Publisher Disappearance
44. Blob Integrity Verification
45. Encrypted-Blob Hash Semantics
46. Verification During Migration
47. Source and Destination Migration Comparison
48. Verification Receipt Semantics
49. Optional External Checkpoint Anchoring
50. Transparency Log Scope
51. Repository-Local Authority and Consensus Boundaries
52. Provider-Trust Reduction Boundaries
53. Local-First Commit Compatibility
54. Multi-Device Commit Submission
55. Multi-Party Commit Authority
56. High-Authority Commit Classification
57. Recovery Commit Requirements
58. Repository Termination Evidence
59. Verification and Moderation Separation
60. Verification and Factual-Truth Boundary
61. Required Relay v0.1 Commit Operations
62. Commit Invariants
63. End-to-End Compliance Scenario
64. Open Design Question Register
65. Provisional v0.1 Decision Register
66. Core Independent Verification Principle

---

<!-- Part 1 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 1 — Commit Foundations, Verification Scope and Trust Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the constitutional foundation of Relay Commit and Verification.

It establishes the minimum properties of a Relay Commit, the integrity and continuity outcomes the model must provide, the questions independent verification must be able to answer, the infrastructure dependencies Relay must avoid, and the claims that cryptographic verification cannot establish without additional evidence.

This catalogue part is generated from the completed and verified REM-07 extraction series. The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 1–3 and verified REM-07 requirements `REM-07-001` through `REM-07-041`.

It defines normative requirements governing:

- signed, ordered and independently verifiable Commits;
- accepted Repository changes;
- authorisation, alteration, current-state, migration, copy-consistency and fork verification;
- Repository integrity and continuity;
- architecture neutrality;
- attributable acceptance, ordering and resulting-state evidence;
- optional verification conclusions;
- factual-truth and provenance boundaries; and
- additional evidence for claims outside ordinary Relay verification.

Sections 4 and later are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-COM-001

### Title

Relay Commit Integrity Properties

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Commit **MUST** be cryptographically signed, occupy a defined position in an ordered Relay Repository history, be independently verifiable, and represent one or more changes accepted into that Repository.

### Rationale

A Commit is an accepted, attributable history entry rather than an unsigned proposal or Application-local operation. Signature, ordering and verifiability establish the minimum basis for canonical Repository history.

### Source

- REM-07-001
- REM-07-002
- REM-07-003
- REM-07-004
- `design-notes/07-commit-and-verification-model.md`, Section 1

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-02
- AI-03

---

## REL-COM-002

### Title

Independent Repository Verification Outcomes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Commit and Verification Model **MUST** enable an independent party to determine:

1. whether a Repository change was authorised;
2. whether Relay Records have been altered;
3. which Repository state is current;
4. whether migration preserved Repository history;
5. whether two Repository copies are consistent; and
6. whether conflicting Repository histories exist.

### Rationale

Independent verification reduces reliance on a Provider's unsupported claims and makes authority, integrity, continuity, migration and fork status externally testable.

### Source

- REM-07-006
- REM-07-007
- REM-07-008
- REM-07-009
- REM-07-010
- REM-07-011
- `design-notes/07-commit-and-verification-model.md`, Section 1

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-10
- AI-01
- AI-04
- AI-06

---

## REL-COM-003

### Title

Verification Infrastructure Neutrality

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay verification **MUST NOT** require:

1. a blockchain;
2. a cryptocurrency;
3. proof of work;
4. proof of stake;
5. global transaction consensus; or
6. one central verification authority.

### Rationale

Relay requires cryptographic verification, not a prescribed economic, consensus or central-authority infrastructure. This preserves implementation freedom and Repository-scoped verification.

### Source

- REM-07-012
- REM-07-013
- REM-07-014
- REM-07-015
- REM-07-016
- REM-07-017
- `design-notes/07-commit-and-verification-model.md`, Section 1

### Related Invariants

- CI-03
- CI-08
- CI-11
- CI-12

---

## REL-COM-004

### Title

Repository Integrity and Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Commit and Verification Model **MUST** establish Relay Repository integrity and continuity.

### Rationale

Integrity makes unauthorised or altered state detectable. Continuity links current state to authorised history across ordinary operation, Provider replacement and recovery.

### Source

- REM-07-018
- REM-07-019
- `design-notes/07-commit-and-verification-model.md`, Section 2

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02
- AI-04

---

## REL-COM-005

### Title

Verification Does Not Prove Factual Truth

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** represent Commit verification alone as proof that the factual content of every Relay Record is true.

### Rationale

Cryptographic provenance establishes acceptance and integrity, not the real-world truth of the accepted statement.

### Source

- REM-07-021
- `design-notes/07-commit-and-verification-model.md`, Section 2

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-006

### Title

Acceptance, Ordering and Resulting-State Evidence

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay verification **MUST** be capable of establishing:

1. which Repository authority accepted a particular change;
2. the order in which that change was accepted; and
3. the Repository state produced by the accepted change.

### Rationale

A verifiable history must bind each accepted change to authority, sequence and outcome. Integrity evidence without those properties cannot establish canonical Repository evolution.

### Source

- REM-07-022
- REM-07-023
- REM-07-024
- `design-notes/07-commit-and-verification-model.md`, Section 2

### Related Invariants

- CI-06
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02
- AI-03

---

## REL-COM-007

### Title

Commit Provenance Verification Capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay verification **MAY** establish that:

1. a Commit belongs to the stated Relay Repository;
2. the Commit was signed by valid authority;
3. the Commit follows a particular previous Commit; and
4. the listed Operations match their declared hashes.

### Rationale

These conclusions allow a verifier to test Repository membership, authority, ancestry and Operation integrity without extending the result into unrelated truth claims.

### Source

- REM-07-025
- REM-07-026
- REM-07-027
- REM-07-028
- `design-notes/07-commit-and-verification-model.md`, Section 3

### Related Invariants

- CI-06
- CI-07
- CI-08
- CI-10
- AI-02

---

## REL-COM-008

### Title

Content, Export and Migration Verification Capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay verification **MAY** establish that:

1. a Relay Record version was included in a valid Commit;
2. a Blob matches its declared Content Identifier;
3. a Repository export matches its declared Repository Head; and
4. a migrated Repository matches its source state.

### Rationale

These conclusions extend independent verification from Commit provenance to Record inclusion, Blob integrity, export consistency and migration continuity.

### Source

- REM-07-029
- REM-07-030
- REM-07-031
- REM-07-032
- `design-notes/07-commit-and-verification-model.md`, Section 3

### Related Invariants

- CI-03
- CI-05
- CI-08
- CI-09
- CI-10
- AI-04

---

## REL-COM-009

### Title

Historical Identity-Authority Verification

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay verification **MAY** establish that an Identity Document was valid when a Commit was created.

### Rationale

Historical validity allows verification to respect key rotation and authority changes without applying only the current Identity Document retroactively.

### Source

- REM-07-033
- `design-notes/07-commit-and-verification-model.md`, Section 3

### Related Invariants

- CI-01
- CI-02
- CI-06
- CI-08
- CI-10

---

## REL-COM-010

### Title

Verification Claim Boundaries

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** represent Relay verification alone as automatically establishing:

1. that a statement inside a Relay Record is factually correct;
2. that the human Controller personally created the content;
3. that the Controller understood an Application's behaviour;
4. that a Provider complied with every privacy promise;
5. that a public timestamp proves an exact real-world event time;
6. that a Relay Record was created without AI assistance; or
7. that a credential issuer is trustworthy.

### Rationale

Cryptographic validity concerns provenance, authority, integrity and continuity. Authorship, understanding, privacy conduct, wall-clock truth, production method, issuer reputation and factual correctness require separate evidence.

### Source

- REM-07-034
- REM-07-035
- REM-07-036
- REM-07-037
- REM-07-038
- REM-07-039
- REM-07-040
- `design-notes/07-commit-and-verification-model.md`, Section 3

### Related Invariants

- CI-06
- CI-08
- CI-10
- CI-11
- AI-10

---

## REL-COM-011

### Title

Additional Evidence for Excluded Claims

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A system claiming factual correctness, personal authorship, informed understanding, privacy compliance, exact real-world time, absence of AI assistance or issuer trustworthiness **MUST** rely on additional evidence or an applicable trust system beyond ordinary Relay verification.

### Rationale

The requirement prevents provenance evidence from being stretched into unsupported truth or conduct claims while allowing specialised evidence and trust systems to address those questions.

### Source

- REM-07-041
- `design-notes/07-commit-and-verification-model.md`, Section 3

### Related Invariants

- CI-08
- CI-10
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

## REM-07-005 — Illustrative Commit Operations

The source's examples of creating, updating, deleting and restoring Records; attaching or detaching Blobs; changing visibility or Repository metadata; and resolving conflicts remain non-normative. They generate no `REL-COM` identifier in this part.

## REM-07-020 — Illustrative Provider Threats

The source's examples of record alteration, migration omission, timestamp rewriting, fabricated Application actions, inconsistent histories and false export-completeness claims remain non-normative threat analysis. They generate no `REL-COM` identifier in this part.

---

# 5. Consolidation and Traceability Record

The catalogue consolidates only requirements that express the same verification obligation or boundary at the same normative strength.

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-001 | REM-07-001–004 | Signed, ordered, verifiable and accepted-change properties combined as the minimum Commit definition |
| REL-COM-002 | REM-07-006–011 | Six mandatory independent-verification outcomes retained as an enumerated set |
| REL-COM-003 | REM-07-012–017 | Six prohibited infrastructure dependencies combined without narrowing architecture neutrality |
| REL-COM-004 | REM-07-018–019 | Integrity and continuity retained as the model's paired purpose |
| REL-COM-006 | REM-07-022–024 | Authority, order and resulting state combined as acceptance evidence |
| REL-COM-007 | REM-07-025–028 | Four source-defined `MAY` provenance conclusions combined without promotion |
| REL-COM-008 | REM-07-029–032 | Four source-defined `MAY` content, export and migration conclusions combined without promotion |
| REL-COM-010 | REM-07-034–040 | Seven verification overclaim prohibitions retained as an enumerated boundary |

`REM-07-005` and `REM-07-020` are explicitly accounted for as non-normative material. Every other identifier from `REM-07-001` through `REM-07-041` appears in at least one Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 1–3 are covered.
- REM coverage begins at `REM-07-001` and ends at `REM-07-041`.
- No Section 4 requirement is included.
- All 41 REM identifiers are normatively represented or explicitly accounted for.

### Numbering verification

- First catalogue identifier: `REL-COM-001`.
- Final catalogue identifier in this part: `REL-COM-011`.
- The sequence is continuous and unique.

### Normative-strength verification

- Commit properties and mandatory verification outcomes remain `MUST`.
- Infrastructure exclusions and claim boundaries remain `MUST NOT`.
- Source-defined verification capabilities remain `MAY`.
- Consolidation does not promote an optional capability into a mandatory implementation outcome.

### Status verification

- The covered range contains no open design question or provisional v0.1 decision.
- Non-normative operation and threat examples have not been promoted into catalogue requirements.

### Traceability verification

Every catalogue requirement cites one or more verified REM-07 identifiers and the authoritative design-note section. Consolidated requirements retain all contributing REM identifiers.

---

# Editorial Review Notes

Part 1 establishes the Commit and Verification subsystem's controlling boundary: Relay makes accepted Repository history independently verifiable without requiring blockchain infrastructure and without representing cryptographic provenance as factual truth.

The Sections 1–3 boundary forms a coherent foundational unit and ends before Section 4 introduces the detailed component inventory.

This part is ready for founder review and later assembly into the eventual `EA-05-07 — Commit and Verification Requirements Catalogue v1.0`.

---

<!-- Part 2 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 2 — Core Components and Operation Baseline

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the required component vocabulary of the Commit and Verification Model and the Relay v0.1 Operation baseline.

It identifies the components the model must define and support, establishes an Operation as one requested Repository change, preserves the extensible recommended operation-type baseline, and specifies the information every Operation must identify.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 4–5 and verified REM-07 requirements `REM-07-042` through `REM-07-075`.

It defines normative requirements governing:

- the fourteen core Commit and Verification components;
- the semantic boundary of one Operation;
- eleven recommended Relay v0.1 Operation types; and
- seven mandatory Operation information elements.

Section 6 and later validation requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-COM-012

### Title

Commit and Verification Core Components

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Commit and Verification Model **MUST** define and support:

1. Operation;
2. Relay Commit;
3. Commit Identifier;
4. Previous Commit Reference;
5. Repository Head;
6. Content Hash;
7. Commit Signature;
8. Authorising Key;
9. Authenticated Repository Structure;
10. Verification Proof;
11. Checkpoint;
12. Witness;
13. Fork; and
14. Resolution Commit.

### Rationale

The component set supplies the vocabulary required to represent requested changes, accepted history, cryptographic identity, authority, current state, authenticated evidence, acceleration, observation and conflict resolution.

### Source

- REM-07-042
- REM-07-043
- REM-07-044
- REM-07-045
- REM-07-046
- REM-07-047
- REM-07-048
- REM-07-049
- REM-07-050
- REM-07-051
- REM-07-052
- REM-07-053
- REM-07-054
- REM-07-055
- `design-notes/07-commit-and-verification-model.md`, Section 4

### Related Invariants

- CI-06
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02
- AI-03
- AI-06

---

## REL-COM-013

### Title

Single Requested Change per Operation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Operation **MUST** represent one requested change to a Relay Repository.

### Rationale

An Operation describes a request rather than an accepted history entry. Keeping its requested change explicit allows independent validation before one or more Operations are accepted atomically through a Commit.

### Source

- REM-07-056
- `design-notes/07-commit-and-verification-model.md`, Section 5

### Related Invariants

- CI-06
- CI-07
- AI-02
- AI-03

---

## REL-COM-014

### Title

Relay v0.1 Operation-Type Baseline

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay v0.1 **SHOULD** support at least the following Operation types:

1. `create`;
2. `update`;
3. `delete`;
4. `restore`;
5. `attach-blob`;
6. `detach-blob`;
7. `change-visibility`;
8. `change-audience`;
9. `change-rights`;
10. `supersede`; and
11. `resolve-conflict`.

### Rationale

The list supplies a practical v0.1 baseline across Record lifecycle, Blob association, visibility, audience, rights, supersession and conflict handling while “at least” preserves an extensible Operation vocabulary.

### Source

- REM-07-057
- REM-07-058
- REM-07-059
- REM-07-060
- REM-07-061
- REM-07-062
- REM-07-063
- REM-07-064
- REM-07-065
- REM-07-066
- REM-07-067
- `design-notes/07-commit-and-verification-model.md`, Section 5

### Related Invariants

- CI-05
- CI-06
- CI-07
- CI-12
- AI-02
- AI-07

---

## REL-COM-015

### Title

Operation Information Requirements

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Operation **MUST** identify:

1. its Operation type;
2. its target Relay Record or collection;
3. the expected current Repository state, where applicable;
4. the resulting content or its Content Hash;
5. the submitting Application or authority;
6. the relevant Permission Grant; and
7. its Operation-specific conditions.

### Rationale

These information elements make the requested change targetable, attributable and independently validatable while preserving the source alternatives and the “where applicable” qualification for expected state.

### Source

- REM-07-068
- REM-07-069
- REM-07-070
- REM-07-071
- REM-07-072
- REM-07-073
- REM-07-074
- `design-notes/07-commit-and-verification-model.md`, Section 5

### Related Invariants

- CI-05
- CI-06
- CI-07
- CI-08
- AI-02
- AI-03
- AI-07

---

# 4. Non-Normative Material Accounting

## REM-07-075 — Illustrative Operation JSON

The example update Operation and its illustrative field names remain non-normative. It does not select a canonical serialisation or constrain equivalent protocol representations, and it generates no `REL-COM` identifier.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-012 | REM-07-042–055 | Fourteen source-defined core components retained as one complete enumerated component requirement |
| REL-COM-013 | REM-07-056 | Operation definition retained one-to-one |
| REL-COM-014 | REM-07-057–067 | Eleven baseline Operation types consolidated at their shared `SHOULD` strength; “at least” retains extensibility |
| REL-COM-015 | REM-07-068–074 | Seven mandatory Operation information elements consolidated with alternatives and applicability qualification retained |

`REM-07-075` is explicitly accounted for as non-normative material. Every other identifier from `REM-07-042` through `REM-07-074` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 4–5 are covered.
- REM coverage begins at `REM-07-042` and ends at `REM-07-075`.
- No Section 6 validation requirement is included.
- All 34 REM identifiers are normatively represented or explicitly accounted for.

### Numbering verification

- Previous catalogue endpoint: `REL-COM-011`.
- Current range: `REL-COM-012` through `REL-COM-015`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Core components and Operation information remain `MUST`.
- The v0.1 Operation baseline remains `SHOULD`.
- “At least”, “where applicable”, content-or-hash and Application-or-authority alternatives remain visible.

### Status verification

- The covered range contains no open design question or provisional v0.1 decision.
- The illustrative JSON remains non-normative and does not select canonical field names or serialisation.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-07 identifiers and the authoritative design-note section.

---

# Editorial Review Notes

Part 2 establishes the complete component inventory and Operation baseline without importing the validation process defined in Section 6.

The Sections 4–5 boundary is coherent: it completes the model vocabulary and requested-change structure before the Repository evaluates acceptance.

This part is ready for founder review and later assembly into the eventual `EA-05-07 — Commit and Verification Requirements Catalogue v1.0`.

---

<!-- Part 3 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 3 — Operation Validation and Rejection Classification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the checks a Relay Repository must complete before accepting an Operation into a Commit and preserves the distinction between policy rejection and protocol-invalid authority.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 6 and verified REM-07 requirements `REM-07-076` through `REM-07-082`.

Section 7 and later Commit-structure requirements are intentionally deferred.

---

# 3. Requirements

---

## REL-COM-016

### Title

Pre-Acceptance Operation Validation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Before accepting an Operation into a Commit, a Relay Repository **MUST** validate that:

1. the Operation follows the required protocol format;
2. the resulting Relay Record satisfies its declared Schema;
3. the submitter has permission to perform the Operation;
4. the Operation is compatible with the current Repository state; and
5. the Operation does not violate applicable Repository or Provider policy.

### Rationale

Acceptance must be conditioned on structural, Schema, authority, state and policy validity. Combining the checks in one gate preserves their shared pre-acceptance timing without treating any category as optional.

### Source

- REM-07-076
- REM-07-077
- REM-07-078
- REM-07-079
- REM-07-081
- `design-notes/07-commit-and-verification-model.md`, Section 6

### Related Invariants

- CI-06
- CI-07
- CI-11
- AI-02
- AI-03
- AI-07
- AI-09

---

## REL-COM-017

### Title

Policy and Authority Rejection Distinction

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A policy-based Operation rejection **MUST** remain distinguishable from rejection caused by protocol-invalid authority.

### Rationale

A policy refusal and an authority failure have different protocol and compliance meanings. Conflating them would misstate whether the submitter lacked authority or the Provider declined an otherwise authorised request under policy.

### Source

- REM-07-082
- `design-notes/07-commit-and-verification-model.md`, Section 6.5

### Related Invariants

- CI-06
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

## REM-07-080 — Illustrative State-Validity Checks

Current expected version, unused Record Key, existing target, deleted-key non-reuse and singleton-constraint checks remain non-normative examples. They do not limit other state-validity rules and generate no `REL-COM` identifier.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-016 | REM-07-076–079, REM-07-081 | Five mandatory checks consolidated under their shared pre-acceptance gate |
| REL-COM-017 | REM-07-082 | Policy/authority rejection distinction retained one-to-one |

`REM-07-080` is explicitly accounted for as non-normative. All seven entries in the covered range are represented.

---

# 6. Editorial QA

### Coverage verification

- Source Section 6 is covered.
- REM coverage is `REM-07-076`–`082`.
- No Section 7 requirement is included.

### Numbering verification

- Previous endpoint: `REL-COM-015`.
- Current range: `REL-COM-016`–`017`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- All five validation categories remain `MUST`.
- The policy/authority rejection distinction remains mandatory.
- The state-validation examples remain non-normative.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-07 identifiers and the authoritative design-note subsection.

---

# Editorial Review Notes

Part 3 completes the Operation acceptance gate before the catalogue begins defining a Commit as an accepted atomic history entry.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 4 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 4 — Commit Definition and Atomic Acceptance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines a Relay Commit as an accepted atomic group of validated Operations and requires all-or-nothing application.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 7–8 and verified REM-07 requirements `REM-07-083` through `REM-07-091`.

The exact Commit serialisation remains explicitly provisional. Section 9 ordering requirements are deferred.

---

# 3. Requirements

---

## REL-COM-018

### Title

Commit as Accepted Atomic Operation Group

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Commit **MUST** represent its contained Operations as one atomic group, contain only Operations that passed applicable validation, and represent Operations accepted into Relay Repository history.

### Rationale

A Commit is not merely a batch or proposal. It is a validated, accepted and atomic history entry whose Operations share one acceptance outcome.

### Source

- REM-07-083
- REM-07-084
- REM-07-085
- `design-notes/07-commit-and-verification-model.md`, Section 7

### Related Invariants

- CI-07
- CI-10
- AI-02
- AI-03

---

## REL-COM-019

### Title

All-or-Nothing Commit Application

**Level:** Architectural

**Normative Keyword:** **MUST / MUST NOT**

### Statement

All Operations in a Commit **MUST** be accepted together or fail together. A Relay Repository **MUST NOT** apply only part of a Commit while representing that Commit as valid.

### Rationale

Atomicity prevents a Commit identifier or signature from appearing to authorise a state transition different from the one actually applied.

### Source

- REM-07-088
- REM-07-089
- REM-07-090
- `design-notes/07-commit-and-verification-model.md`, Section 8

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-02
- AI-03
- AI-10

---

# 4. Non-Normative and Provisional Material Accounting

## REM-07-086 — Illustrative Commit JSON

The example Commit representation remains non-normative and does not select final field names, nesting or canonical serialisation.

## REM-07-087 — Provisional Commit Serialisation

The exact Relay Commit serialisation remains explicitly provisional pending a later documented protocol decision. No encoding is selected and no ordinary `REL-COM` conformance identifier is created from this editorial status marker.

## REM-07-091 — Illustrative Atomic Workflow

The article, cover-image and project-index workflow remains a non-normative example of all-or-nothing failure and generates no catalogue identifier.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-018 | REM-07-083–085 | Atomic, validated and accepted Commit-definition properties combined |
| REL-COM-019 | REM-07-088–090 | Acceptance, failure and partial-validity prohibition combined with both operative keywords declared |

`REM-07-086`, `087` and `091` are explicitly accounted for without inventing normative serialisation.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 7–8 are covered.
- REM coverage is `REM-07-083`–`091`.
- No Section 9 ordering requirement is included.

### Numbering verification

- Previous endpoint: `REL-COM-017`.
- Current range: `REL-COM-018`–`019`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Commit definition and atomic application remain mandatory.
- The partial-validity prohibition remains `MUST NOT`.
- Exact serialisation remains provisional and unresolved.

### Traceability verification

All nine REM entries are normatively represented or explicitly accounted for.

---

# Editorial Review Notes

Part 4 completes Commit definition and atomicity without selecting the provisional serialisation.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 5 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 5 — Canonical Ordering and Genesis Commit

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines canonical Commit ordering, next-Commit eligibility and the Genesis Commit that anchors Repository history.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 9–10 and verified REM-07 requirements `REM-07-092` through `REM-07-110`.

Section 11 Commit-Identifier requirements are deferred.

---

# 3. Requirements

---

## REL-COM-020

### Title

Canonical Predecessor Ordering

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Each non-initial Relay Commit **MUST** identify and reference its immediate previous canonical Commit, and a Relay Repository **MUST** maintain canonical Commit history in the order determined by those references.

### Rationale

Explicit predecessor linkage supplies deterministic ancestry and prevents canonical history from being inferred solely from timestamps or Provider presentation.

### Source

- REM-07-092
- REM-07-094
- REM-07-098
- `design-notes/07-commit-and-verification-model.md`, Section 9

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-021

### Title

Next Canonical Commit Eligibility

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

For a candidate Commit to become the next canonical Commit:

1. its referenced predecessor **MUST** be the current Repository Head;
2. the candidate Commit **MUST** have valid authority; and
3. every contained Operation **MUST** pass applicable validation.

### Rationale

The current-Head, authority and validation conditions prevent stale, unauthorised or invalid candidates from extending canonical Repository history.

### Source

- REM-07-095
- REM-07-096
- REM-07-097
- `design-notes/07-commit-and-verification-model.md`, Section 9

### Related Invariants

- CI-06
- CI-07
- AI-01
- AI-02
- AI-03

---

## REL-COM-022

### Title

Genesis Commit History Anchor

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

The first Commit in a Relay Repository **MUST** be the Genesis Commit and **MUST NOT** identify a previous Commit in that Repository. The Genesis Commit **MUST** provide the history anchor for later Repository verification.

### Rationale

A no-predecessor Genesis Commit gives each Repository history an unambiguous origin and verification anchor.

### Source

- REM-07-099
- REM-07-100
- REM-07-110
- `design-notes/07-commit-and-verification-model.md`, Section 10

### Related Invariants

- CI-05
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-023

### Title

Genesis Commit Information

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Genesis Commit **SHOULD** identify:

1. the Repository Identifier;
2. the associated Relay Identifier;
3. the initial Repository format;
4. the initial Schema rules;
5. its creation time;
6. the initial Identity Document reference;
7. the initial authority; and
8. the initial Repository Head.

### Rationale

The recommended Genesis information establishes Repository identity, format, Schema, time, historical authority and initial canonical state without converting the source's recommendations into mandatory fields.

### Source

- REM-07-101
- REM-07-102
- REM-07-103
- REM-07-104
- REM-07-105
- REM-07-106
- REM-07-107
- REM-07-108
- `design-notes/07-commit-and-verification-model.md`, Section 10

### Related Invariants

- CI-01
- CI-02
- CI-05
- CI-06
- CI-07
- CI-10
- AI-01

---

# 4. Non-Normative Material Accounting

## REM-07-093 — Illustrative Commit Chain

The “Commit A → Commit B → Commit C” notation remains a non-normative illustration and generates no catalogue identifier.

## REM-07-109 — Illustrative Genesis JSON

The Genesis JSON remains non-normative and does not select canonical field names or serialisation.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-020 | REM-07-092, 094, 098 | Predecessor identification, immediate ancestry and ordered history combined |
| REL-COM-021 | REM-07-095–097 | Current Head, valid authority and Operation validation retained as distinct eligibility conditions |
| REL-COM-022 | REM-07-099–100, 110 | First-Commit designation, no-predecessor rule and verification anchor combined with both keywords declared |
| REL-COM-023 | REM-07-101–108 | Eight recommended Genesis fields consolidated at `SHOULD` strength |

All nineteen covered REM entries are normatively represented or explicitly accounted for.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 9–10 are covered.
- REM coverage is `REM-07-092`–`110`.
- No Section 11 requirement is included.

### Numbering verification

- Previous endpoint: `REL-COM-019`.
- Current range: `REL-COM-020`–`023`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Ordering and next-Commit eligibility remain mandatory.
- Genesis no-predecessor status remains `MUST NOT`.
- Genesis information remains `SHOULD`.
- Illustrative notation and JSON remain non-normative.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-07 identifiers and the authoritative source section.

---

# Editorial Review Notes

Part 5 completes the first ten source sections and establishes the canonical history root and extension rules.

This part is ready for founder review and later canonical assembly.

---

<!-- Part 6 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 6 — Commit Identifier and Signed-Field Sensitivity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Commit Identifier derivation, signed-field sensitivity and permitted signature handling within the eventual canonical format.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 11 and verified REM-07 requirements `REM-07-111` through `REM-07-121`. Section 12 canonical-serialisation rules are deferred.

---

# 3. Requirements

---

## REL-COM-024

### Title

Deterministic Commit Identifier Derivation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Commit Identifier **SHOULD** be derived from a deterministic cryptographic hash of the Commit's canonical representation.

### Rationale

Deterministic derivation allows independent parties to reproduce the identifier from the same canonical Commit while retaining the source's recommended rather than mandatory strength.

### Source

- REM-07-111
- `design-notes/07-commit-and-verification-model.md`, Section 11

### Related Invariants

- CI-08
- CI-10
- AI-02

---

## REL-COM-025

### Title

Signed-Field Identifier Sensitivity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If any signed Commit field changes, the Commit Identifier **MUST** change, including a change to:

1. the Operation list;
2. the previous-Commit reference;
3. the Repository Identifier;
4. the resulting Repository State Root;
5. authorisation data;
6. the signed timestamp; or
7. the protocol version.

### Rationale

Identifier sensitivity binds the Commit's cryptographic identity to its accepted changes, ancestry, Repository, resulting state, authority, time metadata and protocol interpretation.

### Source

- REM-07-113
- REM-07-114
- REM-07-115
- REM-07-116
- REM-07-117
- REM-07-118
- REM-07-119
- REM-07-120
- `design-notes/07-commit-and-verification-model.md`, Section 11

### Related Invariants

- CI-05
- CI-06
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-026

### Title

Canonical Signature-Handling Rule

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The chosen canonical format **MAY** exclude the signature itself from the hashed signing payload or define another explicit signature-handling rule.

### Rationale

The model permits different circularity-safe signature treatments but requires the eventual format to make the treatment explicit rather than leaving implementations to hash different representations.

### Source

- REM-07-121
- `design-notes/07-commit-and-verification-model.md`, Section 11

### Related Invariants

- CI-06
- CI-08
- CI-10
- AI-02

---

# 4. Non-Normative Material Accounting

## REM-07-112 — Illustrative Commit Identifier

The `sha256:4be1...` form remains non-normative and does not mandate SHA-256 or a textual digest syntax.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-024 | REM-07-111 | Identifier derivation retained at `SHOULD` |
| REL-COM-025 | REM-07-113–120 | General sensitivity rule and seven listed signed-field cases consolidated |
| REL-COM-026 | REM-07-121 | Both permitted signature-handling approaches retained without selection |

All eleven REM entries are represented or explicitly accounted for.

---

# 6. Editorial QA

- Covered source: Section 11; `REM-07-111`–`121`.
- Previous endpoint: `REL-COM-023`; current range: `REL-COM-024`–`026`.
- Identifier derivation remains `SHOULD`; sensitivity remains `MUST`; signature handling remains `MAY`.
- The example digest remains non-normative.
- No Section 12 encoding rule is imported.

---

# Editorial Review Notes

Part 6 binds Commit identity to the signed representation without prematurely selecting the canonical encoding or signature layout.

---

<!-- Part 7 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 7 — Canonical Serialisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines deterministic canonical serialisation for hashing and signing while preserving representation neutrality until Relay v0.1 selects or defines its encoding.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 12 and verified REM-07 requirements `REM-07-122` through `REM-07-135`. Section 13 Content Hash requirements are deferred.

---

# 3. Requirements

---

## REL-COM-027

### Title

Deterministic Commit Bytes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Commit representations used for cryptographic hashing **MUST** be deterministic, and the same logical Commit **MUST** produce the same bytes before hashing and signing.

### Rationale

Independent hashing and signature verification require implementations to derive identical bytes from the same logical Commit.

### Source

- REM-07-122
- REM-07-123
- `design-notes/07-commit-and-verification-model.md`, Section 12

### Related Invariants

- CI-08
- CI-10
- AI-02

---

## REL-COM-028

### Title

Canonical Serialisation Rules

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay canonical serialisation rules **MUST** define:

1. field ordering;
2. string encoding;
3. number representation;
4. date formatting;
5. Unicode normalisation;
6. omitted-value treatment;
7. null-value treatment;
8. array treatment; and
9. binary-reference treatment.

### Rationale

These dimensions can otherwise produce different byte sequences for logically equivalent data, breaking identifier, hash and signature interoperability.

### Source

- REM-07-124
- REM-07-125
- REM-07-126
- REM-07-127
- REM-07-128
- REM-07-129
- REM-07-130
- REM-07-131
- REM-07-132
- `design-notes/07-commit-and-verification-model.md`, Section 12

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12
- AI-02
- AI-09

---

## REL-COM-029

### Title

Developer-Facing JSON Representation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** use JSON as a developer-facing Commit representation.

### Rationale

Developer-facing JSON can improve implementation usability without making ordinary JSON serialisation the canonical signed byte representation.

### Source

- REM-07-133
- `design-notes/07-commit-and-verification-model.md`, Section 12

### Related Invariants

- CI-12

---

## REL-COM-030

### Title

Unconstrained JSON Is Not Canonical

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat ordinary unconstrained JSON serialisation alone as a sufficiently deterministic canonical Commit representation.

### Rationale

JSON does not independently settle ordering, encoding, number, Unicode, omission or null rules and therefore cannot ensure reproducible bytes without an additional canonical profile.

### Source

- REM-07-134
- `design-notes/07-commit-and-verification-model.md`, Section 12

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-031

### Title

Relay v0.1 Canonical Encoding Decision

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay v0.1 **MUST** select or define a canonical encoding.

### Rationale

Interoperable Commit identifiers and signatures require one reproducible v0.1 encoding decision even though the authoritative source has not yet selected the encoding.

### Source

- REM-07-135
- `design-notes/07-commit-and-verification-model.md`, Section 12

### Related Invariants

- CI-08
- CI-10
- CI-12
- AI-02

---

# 4. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-027 | REM-07-122–123 | Deterministic representation and identical-byte outcome combined |
| REL-COM-028 | REM-07-124–132 | Nine required canonicalisation dimensions consolidated |
| REL-COM-029 | REM-07-133 | Developer-facing JSON permission retained |
| REL-COM-030 | REM-07-134 | Unconstrained-JSON prohibition retained |
| REL-COM-031 | REM-07-135 | v0.1 encoding-selection obligation retained without selecting an answer |

All fourteen covered REM entries appear in a Source field.

---

# 5. Editorial QA

- Covered source: Section 12; `REM-07-122`–`135`.
- Previous endpoint: `REL-COM-026`; current range: `REL-COM-027`–`031`.
- Determinism and encoding selection remain `MUST`.
- JSON remains permitted only as a developer-facing representation; unconstrained JSON remains insufficient.
- No canonical encoding is invented.
- No Section 13 requirement is included.

---

# Editorial Review Notes

Part 7 defines the interoperability constraints an eventual encoding must satisfy while leaving the encoding choice unresolved.

---

<!-- Part 8 -->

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

---

<!-- Part 9 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 9 — Repository State Roots and Efficient Proof Architecture

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Repository State Root semantics and the relationship between Commit-chain ordering and efficient authenticated Repository proofs.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 16–17 and verified REM-07 requirements `REM-07-157` through `REM-07-171`. Detailed Inclusion Proof requirements begin in the next part.

---

# 3. Requirements

---

## REL-COM-043

### Title

Repository State Root Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Repository State Root **MUST** cryptographically summarise the Relay Repository state produced after a Commit.

### Rationale

The State Root binds a Commit to the resulting Repository state and provides a compact verification target.

### Source

- REM-07-157
- `design-notes/07-commit-and-verification-model.md`, Section 16

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-044

### Title

Repository State Root Verification Capabilities

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Repository State Root **SHOULD** allow verification:

1. that a particular Relay Record belongs to the represented state;
2. that a particular Relay Record is absent, where Absence Proofs are supported;
3. that an exported Repository matches the declared state;
4. whether two Providers hold the same Repository state; and
5. whether migration transferred the complete Repository state.

### Rationale

The capabilities connect the State Root to Record inclusion, qualified absence, export integrity, Provider comparison and migration completeness while preserving the source's recommendation strength.

### Source

- REM-07-158
- REM-07-159
- REM-07-160
- REM-07-161
- REM-07-162
- `design-notes/07-commit-and-verification-model.md`, Section 16

### Related Invariants

- CI-03
- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-COM-045

### Title

Authenticated State-Root Structure

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository State Root **MAY** be produced by a deterministic authenticated data structure.

### Rationale

The permission enables efficient proof architectures without selecting one data structure as the Relay v0.1 design.

### Source

- REM-07-163
- `design-notes/07-commit-and-verification-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

## REL-COM-046

### Title

Commit-Chain Ordering Verification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A hash-linked Commit chain **MUST** enable verification of Commit ordering.

### Rationale

The chain establishes history sequence even where a separate authenticated state structure is needed for efficient Record-level proofs.

### Source

- REM-07-165
- `design-notes/07-commit-and-verification-model.md`, Section 17

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-02

---

## REL-COM-047

### Title

Full-History Replay Qualification

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A verifier **MAY** need to replay the complete Commit history when verifying a Relay Record from a chain without an efficient authenticated Repository structure.

### Rationale

The qualification distinguishes proof of Commit ordering from efficient proof of a particular Record's presence in current state.

### Source

- REM-07-166
- `design-notes/07-commit-and-verification-model.md`, Section 17

### Related Invariants

- CI-08
- CI-10

---

## REL-COM-048

### Title

Efficient Record Proof Support

**Level:** Architectural

**Normative Keyword:** **MAY / SHOULD**

### Statement

An authenticated Repository structure **MAY** provide efficient proofs about Repository state. An efficient Repository proof **SHOULD** be verifiable without downloading the complete Repository, and Relay v0.1 **SHOULD** support efficient Relay Record inclusion verification.

### Rationale

Selective proof verification reduces bandwidth and replay cost while retaining the source's distinction between architectural permission and recommended v0.1 capability.

### Source

- REM-07-167
- REM-07-168
- REM-07-170
- `design-notes/07-commit-and-verification-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

## REL-COM-049

### Title

Forward-Compatible Initial Repository Structure

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The first reference implementation **MAY** use a simpler Repository structure only if it remains compatible with later optimisation.

### Rationale

Initial simplicity is permitted, but not at the cost of blocking later efficient proof architecture.

### Source

- REM-07-171
- `design-notes/07-commit-and-verification-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-07-164`: Merkle tree, Merkle search tree, Merkle DAG and deterministic authenticated index remain illustrative; none is selected.
- `REM-07-169`: the named Record-at-Head proof claim remains a non-normative example.

---

# 5. Editorial QA

- Covered source: Sections 16–17; `REM-07-157`–`171`.
- Previous endpoint: `REL-COM-042`; current range: `REL-COM-043`–`049`.
- All fifteen REM entries are represented or explicitly accounted for.
- “Where supported” and later-optimisation qualifications remain explicit.
- No authenticated data structure is selected.
- Section 18 proof fields are not imported.

---

# Editorial Review Notes

Part 9 binds canonical state to a compact cryptographic root while separating ordered history from efficient selective verification.

---

<!-- Part 10 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 10 — Inclusion and Absence Proofs

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider-independent Inclusion Proofs and authenticated-structure-dependent Absence Proofs.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 18–19 and verified REM-07 requirements `REM-07-172` through `REM-07-183`. Commit Signature requirements are deferred.

---

# 3. Requirements

---

## REL-COM-050

### Title

Inclusion Proof Semantics

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Inclusion Proof **MUST** demonstrate that a Relay Record or Record version is represented in a specified Repository State Root.

### Rationale

The proof binds a particular Record representation to a cryptographically summarised Repository state.

### Source

- REM-07-172
- `design-notes/07-commit-and-verification-model.md`, Section 18

### Related Invariants

- CI-05
- CI-08
- CI-10
- AI-01

---

## REL-COM-051

### Title

Inclusion Proof Information

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

An Inclusion Proof **SHOULD** identify:

1. the Repository Identifier;
2. the Repository Head;
3. the Record URI;
4. the Record version or Content Hash;
5. the proof path; and
6. the verification algorithm.

### Rationale

The information binds the proof to Repository, state, Record, representation, authenticated path and algorithm while retaining the source's recommended strength.

### Source

- REM-07-173
- REM-07-174
- REM-07-175
- REM-07-176
- REM-07-177
- REM-07-178
- `design-notes/07-commit-and-verification-model.md`, Section 18

### Related Invariants

- CI-05
- CI-08
- CI-10
- AI-01

---

## REL-COM-052

### Title

Provider-Independent Inclusion Verification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An Inclusion Proof **MUST** enable a verifier to confirm Relay Record inclusion without trusting the serving Provider.

### Rationale

Provider-independent verification is the controlling value of the proof rather than merely a Provider-generated assertion of inclusion.

### Source

- REM-07-179
- `design-notes/07-commit-and-verification-model.md`, Section 18

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-COM-053

### Title

Absence Proof Semantics

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Absence Proof **MUST** demonstrate that no active Relay Record exists at the specified Repository position in the specified state.

### Rationale

Absence verification requires a state-bound negative claim rather than a Provider's unsupported statement that no Record was found.

### Source

- REM-07-180
- `design-notes/07-commit-and-verification-model.md`, Section 19

### Related Invariants

- CI-08
- CI-10
- AI-01

---

## REL-COM-054

### Title

Authenticated-Structure-Dependent Absence Verification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Absence Proof **MUST** be defined and verified according to the authenticated data structure that produces the applicable Repository State Root.

### Rationale

Negative proof semantics depend on the structure's ordering, indexing and proof algorithm and cannot be interpreted independently of it.

### Source

- REM-07-182
- `design-notes/07-commit-and-verification-model.md`, Section 19

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-055

### Title

Optional Relay v0.1 Absence Proof Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay v0.1 **MAY** make Absence Proof support optional.

### Rationale

The permission bounds initial implementation complexity without redefining Inclusion Proof support or selecting an authenticated structure.

### Source

- REM-07-183
- `design-notes/07-commit-and-verification-model.md`, Section 19

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-07-181` remains a non-normative list of possible Absence Proof uses and generates no catalogue identifier.

---

# 5. Editorial QA

- Covered source: Sections 18–19; `REM-07-172`–`183`.
- Previous endpoint: `REL-COM-049`; current range: `REL-COM-050`–`055`.
- All twelve REM entries are represented or explicitly accounted for.
- Inclusion fields remain `SHOULD`; Provider independence remains `MUST`.
- Absence Proof structure dependency remains mandatory; v0.1 support remains optional.
- Section 20 is not included.

---

# Editorial Review Notes

Part 10 preserves the distinction between positive inclusion and structure-dependent absence verification.

---

<!-- Part 11 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 11 — Commit Signature Coverage and Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part requires every Relay Commit to carry a valid cryptographic signature, defines the information bound by that signature, and states the evidence the signature provides.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 20 and verified REM-07 requirements `REM-07-184` through `REM-07-192`. Section 21 signing-authority requirements are deferred.

---

# 3. Requirements

---

## REL-COM-056

### Title

Valid Commit Signature

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Every Relay Commit **MUST** contain a valid cryptographic signature.

### Rationale

A Commit requires cryptographic evidence of authorisation before it can function as an accepted canonical history entry.

### Source

- REM-07-184
- `design-notes/07-commit-and-verification-model.md`, Section 20

### Related Invariants

- CI-02
- CI-06
- CI-07
- CI-08
- CI-10
- AI-02

---

## REL-COM-057

### Title

Commit Signature Coverage

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Commit Signature **MUST** bind into the signed Commit representation:

1. the Repository;
2. the previous-Commit reference;
3. the Operation set;
4. the resulting Repository State Root;
5. authorisation information;
6. timestamp or sequence information; and
7. the protocol version.

### Rationale

The signature must cover Repository identity, ancestry, requested changes, resulting state, authority, ordering metadata and protocol interpretation so none can change without invalidating the signed representation.

### Source

- REM-07-185
- REM-07-186
- REM-07-187
- REM-07-188
- REM-07-189
- REM-07-190
- REM-07-191
- `design-notes/07-commit-and-verification-model.md`, Section 20

### Related Invariants

- CI-05
- CI-06
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02
- AI-03

---

## REL-COM-058

### Title

Private-Key Authorisation Evidence

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A valid Commit Signature **MUST** provide cryptographic evidence that the holder of the relevant private key authorised the signed Commit representation.

### Rationale

The signature proves control of the relevant private key over the exact signed representation; broader identity, intent and factual-truth claims remain subject to separate authority and evidence rules.

### Source

- REM-07-192
- `design-notes/07-commit-and-verification-model.md`, Section 20

### Related Invariants

- CI-02
- CI-06
- CI-08
- CI-10
- AI-10

---

# 4. Editorial QA

- Covered source: Section 20; `REM-07-184`–`192`.
- Previous endpoint: `REL-COM-055`; current range: `REL-COM-056`–`058`.
- All nine REM entries appear in a Source field.
- Signature presence, coverage and evidence remain mandatory.
- The evidence statement remains limited to the relevant private key and signed representation.
- Section 21 authority rules are not imported.

---

# Editorial Review Notes

Part 11 completes signature mechanics before the catalogue turns to which keys possess valid signing authority.

---

<!-- Part 12 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 12 — Signing Authority and Key Separation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines permitted Commit-signing authority paths and separates Identity keys from ordinary Repository keys.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 21–22 and verified REM-07 requirements `REM-07-193` through `REM-07-205`. Provider-signing rules are deferred.

---

# 3. Requirements

---

## REL-COM-059

### Title

Permitted Commit Signing Paths

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Commit **MAY** be signed through:

1. an active Identity signing key;
2. a Repository signing key authorised by the Relay Identity;
3. a delegated Application key operating only within its valid Permission Grant;
4. a multi-party authority satisfying a defined threshold; or
5. a Recovery Authority during an authorised recovery operation.

### Rationale

The model supports direct, delegated, threshold and recovery authority while retaining the grant, threshold and authorised-recovery conditions of each path.

### Source

- REM-07-193
- REM-07-194
- REM-07-195
- REM-07-196
- REM-07-197
- `design-notes/07-commit-and-verification-model.md`, Section 21

### Related Invariants

- CI-02
- CI-06
- CI-07
- CI-08
- AI-02

---

## REL-COM-060

### Title

Commit Authority-Path Identification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A Relay Commit **MUST** identify the authority path used to sign it.

### Rationale

A verifier must be able to determine which direct, delegated, threshold or recovery rule supplied Commit authority.

### Source

- REM-07-198
- `design-notes/07-commit-and-verification-model.md`, Section 21

### Related Invariants

- CI-02
- CI-06
- CI-08
- AI-10

---

## REL-COM-061

### Title

Identity and Repository Key Separation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** distinguish Identity keys from Repository keys.

### Rationale

Key-role separation limits the consequences of ordinary Repository-key compromise and reserves high-authority identity changes for appropriate authority.

### Source

- REM-07-199
- `design-notes/07-commit-and-verification-model.md`, Section 22

### Related Invariants

- CI-01
- CI-02
- CI-06
- CI-11

---

## REL-COM-062

### Title

Ordinary Repository Commit Key

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Repository key **SHOULD** be usable for ordinary Relay Repository Commits.

### Rationale

Delegating routine signing avoids requiring the highest-authority Identity key for every ordinary state change.

### Source

- REM-07-201
- `design-notes/07-commit-and-verification-model.md`, Section 22

### Related Invariants

- CI-02
- CI-06
- CI-07
- AI-02

---

## REL-COM-063

### Title

Repository-Key Rotation Without Identity Change

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A Repository key **MAY** be rotated without changing the Relay Identity.

### Rationale

Operational key lifecycle must not force replacement of the persistent protocol identity.

### Source

- REM-07-202
- `design-notes/07-commit-and-verification-model.md`, Section 22

### Related Invariants

- CI-01
- CI-05
- CI-10

---

## REL-COM-064

### Title

Repository-Key Compromise Authority Boundary

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

Compromise of a Repository key **SHOULD NOT** automatically authorise:

1. migration of the Relay Identity;
2. replacement of the Recovery Authority; or
3. transfer of Relay Identity control.

### Rationale

An ordinary Repository key must not silently carry the high-authority powers needed to relocate, recover or transfer the identity.

### Source

- REM-07-203
- REM-07-204
- REM-07-205
- `design-notes/07-commit-and-verification-model.md`, Section 22

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-06
- CI-11
- AI-04

---

# 4. Non-Normative Material Accounting

`REM-07-200` remains a non-normative list of illustrative high-authority Identity-key uses and generates no catalogue identifier.

---

# 5. Editorial QA

- Covered source: Sections 21–22; `REM-07-193`–`205`.
- Previous endpoint: `REL-COM-058`; current range: `REL-COM-059`–`064`.
- All thirteen REM entries are represented or explicitly accounted for.
- Grant, threshold and authorised-recovery conditions remain explicit.
- Key distinction and ordinary-key use remain `SHOULD`; compromise boundaries remain `SHOULD NOT`.
- No Section 23 Provider attestation is included.

---

# Editorial Review Notes

Part 12 permits flexible signing while applying least-authority separation to routine Repository keys.

---

<!-- Part 13 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 13 — Provider Attestation and Application Submission Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates optional Provider attestation and Application submission provenance from Identity authority and canonical Repository acceptance.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 23–24 and verified REM-07 requirements `REM-07-206` through `REM-07-219`. Section 25 authorisation patterns are deferred.

---

# 3. Requirements

---

## REL-COM-065

### Title

Provider Commit Attestation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY** countersign or attest that it accepted and served a Commit.

### Rationale

Provider attestation can supply service evidence without becoming the source of Identity authority.

### Source

- REM-07-206
- `design-notes/07-commit-and-verification-model.md`, Section 23

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-COM-066

### Title

Provider Signature Does Not Replace Identity Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider signature **MUST NOT** replace Relay Identity authority.

### Rationale

A hosting Provider may attest to its service actions but cannot acquire ownership or constitutional authority merely by signing.

### Source

- REM-07-207
- `design-notes/07-commit-and-verification-model.md`, Section 23

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-06
- CI-11

---

## REL-COM-067

### Title

Provider Attestation Evidence

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

A Provider attestation **MAY** provide evidence of:

1. when the Provider accepted the Commit;
2. which Repository state the Provider served;
3. whether the Provider performed validation; and
4. which service version processed the Commit.

### Rationale

The evidence remains limited to Provider acceptance and service conduct rather than Identity authority or universal truth.

### Source

- REM-07-208
- REM-07-209
- REM-07-210
- REM-07-211
- `design-notes/07-commit-and-verification-model.md`, Section 23

### Related Invariants

- CI-08
- CI-10
- CI-11
- AI-10

---

## REL-COM-068

### Title

Post-Provider Historical Verification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A user's Relay Repository history **MUST** remain verifiable after the user leaves the Provider.

### Rationale

Provider replaceability is incomplete if historical verification depends permanently on the former Provider.

### Source

- REM-07-212
- `design-notes/07-commit-and-verification-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- CI-10
- AI-04

---

## REL-COM-069

### Title

Application-Signed Operation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** sign an Operation that it submits.

### Rationale

A submission signature can preserve Application provenance before Repository validation and acceptance.

### Source

- REM-07-213
- `design-notes/07-commit-and-verification-model.md`, Section 24

### Related Invariants

- CI-04
- CI-06
- CI-08
- AI-02

---

## REL-COM-070

### Title

Application Submission Evidence

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

An Application submission signature **MAY** provide evidence of:

1. which Application prepared the Operation;
2. which installation submitted it; and
3. whether the Operation was altered in transit.

### Rationale

The signature supports submission provenance and transit integrity without proving Repository acceptance.

### Source

- REM-07-214
- REM-07-215
- REM-07-216
- `design-notes/07-commit-and-verification-model.md`, Section 24

### Related Invariants

- CI-04
- CI-08
- CI-10
- AI-10

---

## REL-COM-071

### Title

Validated Inclusion of Application-Signed Operation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Repository **MAY** include an Application-signed Operation in an Identity-authorised Commit after applicable validation.

### Rationale

Layered signatures preserve Application provenance while canonical authority remains with the validated Repository Commit.

### Source

- REM-07-217
- `design-notes/07-commit-and-verification-model.md`, Section 24

### Related Invariants

- CI-02
- CI-04
- CI-06
- CI-07
- AI-02

---

## REL-COM-072

### Title

Submission and Acceptance Proof Separation

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** distinguish proof of Application submission from proof of Repository acceptance.

### Rationale

The two signatures prove different events and authorities and must not be collapsed into one provenance claim.

### Source

- REM-07-218
- `design-notes/07-commit-and-verification-model.md`, Section 24

### Related Invariants

- CI-04
- CI-06
- CI-07
- AI-02
- AI-10

---

## REL-COM-073

### Title

Application Signature Alone Is Not Canonical

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat an Application submission signature alone as making an Operation canonical.

### Rationale

Canonical state arises from authorised Repository acceptance, not merely from Application submission.

### Source

- REM-07-219
- `design-notes/07-commit-and-verification-model.md`, Section 24

### Related Invariants

- CI-04
- CI-06
- CI-07
- AI-01
- AI-02

---

# 4. Editorial QA

- Covered source: Sections 23–24; `REM-07-206`–`219`.
- Previous endpoint: `REL-COM-064`; current range: `REL-COM-065`–`073`.
- All fourteen REM entries appear in a Source field.
- Provider and Application evidence remain optional and bounded.
- Provider signatures do not replace Identity authority.
- Application submission remains distinct from canonical acceptance.
- Section 25 is not included.

---

# Editorial Review Notes

Part 13 preserves layered provenance while keeping constitutional and canonical authority separate from service and submission signatures.

---

<!-- Part 14 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 14 — Commit Authorisation Patterns

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines permitted direct, delegated, Application-scoped and threshold Commit-authorisation patterns and requires their authority paths to remain inspectable.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 25 and verified REM-07 requirements `REM-07-220` through `REM-07-228`. Section 26 timestamp requirements are deferred.

---

# 3. Requirements

---

## REL-COM-074

### Title

Direct Identity Signing Pattern

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support a direct Identity signing pattern in which the Relay Identity signs each Commit.

### Rationale

Direct signing remains available for deployments that choose direct Identity authority without making it the universal pattern.

### Source

- REM-07-220
- `design-notes/07-commit-and-verification-model.md`, Section 25.1

### Related Invariants

- CI-02
- CI-06
- CI-07
- AI-02

---

## REL-COM-075

### Title

Delegated Repository Signing Pattern

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support delegated Repository signing in which the Relay Identity authorises a Repository key operated by a Provider or user device.

### Rationale

Delegation supports routine managed or device-based operation while preserving Identity-authorised key scope.

### Source

- REM-07-222
- `design-notes/07-commit-and-verification-model.md`, Section 25.2

### Related Invariants

- CI-02
- CI-03
- CI-06
- CI-07
- AI-02

---

## REL-COM-076

### Title

Application-Scoped Signing Pattern

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support Application-scoped signing in which an Application signs Operations using a delegated key.

### Rationale

Application-scoped signing preserves submission provenance and bounded delegated operation without making the Application the canonical Repository authority.

### Source

- REM-07-224
- `design-notes/07-commit-and-verification-model.md`, Section 25.3

### Related Invariants

- CI-04
- CI-06
- CI-07
- AI-02

---

## REL-COM-077

### Title

Application-Scoped Grant Validation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Repository **MUST** validate the applicable Permission Grant before accepting an Application-scoped signed Operation.

### Rationale

The delegated key proves signature control, while the Permission Grant determines whether the requested Operation falls within authorised scope.

### Source

- REM-07-225
- `design-notes/07-commit-and-verification-model.md`, Section 25.3

### Related Invariants

- CI-04
- CI-06
- CI-07
- AI-02

---

## REL-COM-078

### Title

Threshold Signing Pattern

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support threshold signing in which several authorised parties approve a high-authority Commit.

### Rationale

Threshold authority permits multi-party control for sensitive decisions without imposing it on ordinary Commit processing.

### Source

- REM-07-226
- `design-notes/07-commit-and-verification-model.md`, Section 25.4

### Related Invariants

- CI-02
- CI-06
- CI-07

---

## REL-COM-079

### Title

Inspectable Commit Authority Path

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A Relay Commit **MUST** make its authority path inspectable.

### Rationale

A verifier must be able to determine which authorisation pattern and rule produced the Commit's authority.

### Source

- REM-07-228
- `design-notes/07-commit-and-verification-model.md`, Section 25

### Related Invariants

- CI-02
- CI-06
- CI-08
- AI-10

---

# 4. Non-Normative Material Accounting

- `REM-07-221`: direct-signing deployment uses remain illustrative.
- `REM-07-223`: delegated-signing deployment uses remain illustrative.
- `REM-07-227`: threshold-signing suitability examples remain illustrative.

No suitability example generates a `REL-COM` identifier or selects one mandatory Relay v0.1 pattern.

---

# 5. Editorial QA

- Covered source: Section 25; `REM-07-220`–`228`.
- Previous endpoint: `REL-COM-073`; current range: `REL-COM-074`–`079`.
- All nine REM entries are represented or explicitly accounted for.
- All four patterns remain `MAY`.
- Grant validation and authority-path inspection remain `MUST`.
- No pattern is selected as mandatory.
- Section 26 is not included.

---

# Editorial Review Notes

Part 14 completes the authorisation-pattern catalogue while preserving authority transparency and bounded delegation.

---

<!-- Part 15 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 15 — Commit Time and Sequence Semantics

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Commit timestamp evidence, distinguishes sources of time claims, and keeps optional sequence metadata subordinate to cryptographic ancestry.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 26–27 and verified REM-07 requirements `REM-07-229` through `REM-07-240`. Clock uncertainty is deferred to Part 16.

---

# 3. Requirements

---

## REL-COM-080

### Title

Commit Timestamp

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Commit **SHOULD** include a timestamp.

### Rationale

Timestamp metadata assists audit and observation while remaining distinct from cryptographic ancestry and exact real-world time proof.

### Source

- REM-07-229
- `design-notes/07-commit-and-verification-model.md`, Section 26

### Related Invariants

- CI-08
- CI-10

---

## REL-COM-081

### Title

Self-Declared Timestamp Evidence Boundary

**Level:** Compliance

**Normative Keyword:** **MUST / MUST NOT**

### Statement

An ordinary self-declared Commit timestamp **MUST** be treated as evidence only that the signer included the timestamp value and **MUST NOT** be represented as independent proof of exact real-world creation time.

### Rationale

A signed time claim establishes inclusion and attribution, not independent clock accuracy.

### Source

- REM-07-230
- REM-07-231
- `design-notes/07-commit-and-verification-model.md`, Section 26

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-082

### Title

Commit Time-Claim Classification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** distinguish:

1. signer-claimed Commit time;
2. Provider-observed time;
3. Witness-observed time; and
4. externally anchored time.

### Rationale

Different time sources provide different evidence and must not be collapsed into one undifferentiated timestamp claim.

### Source

- REM-07-232
- REM-07-233
- REM-07-234
- REM-07-235
- `design-notes/07-commit-and-verification-model.md`, Section 26

### Related Invariants

- CI-08
- CI-10
- CI-11
- AI-10

---

## REL-COM-083

### Title

Optional Monotonic Commit Sequence

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Repository **MAY** use a monotonically increasing Commit sequence number in addition to cryptographic hashes.

### Rationale

Sequence metadata can assist operational processing without replacing cryptographic ordering evidence.

### Source

- REM-07-236
- `design-notes/07-commit-and-verification-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-06

---

## REL-COM-084

### Title

Authoritative Cryptographic Ordering

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The cryptographic previous-Commit reference **MUST** remain the authoritative Repository ordering mechanism.

### Rationale

Canonical order derives from signed ancestry rather than mutable counters or clocks.

### Source

- REM-07-239
- `design-notes/07-commit-and-verification-model.md`, Section 27

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-085

### Title

Sequence Number Alone Is Not Proof

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat a Commit sequence number alone as sufficient cryptographic proof of ordering or validity.

### Rationale

A counter can support operations but lacks the signed ancestry and authority evidence needed for canonical verification.

### Source

- REM-07-240
- `design-notes/07-commit-and-verification-model.md`, Section 27

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

- `REM-07-237`: the example sequence value remains illustrative.
- `REM-07-238`: synchronisation, debugging, gap detection, pagination and Event-delivery uses remain non-normative examples.

---

# 5. Editorial QA

- Covered source: Sections 26–27; `REM-07-229`–`240`.
- Previous endpoint: `REL-COM-079`; current range: `REL-COM-080`–`085`.
- All twelve REM entries are represented or explicitly accounted for.
- Timestamp inclusion and time distinctions remain `SHOULD`.
- Sequence metadata remains `MAY`.
- Cryptographic ancestry remains authoritative and sequence-only proof remains prohibited.
- Section 28 is not included.

---

# Editorial Review Notes

Part 15 preserves useful temporal and sequence metadata without overstating either as cryptographic truth.

---

<!-- Part 16 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 16 — Clock Uncertainty and Temporal Metadata

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines clock-tolerance requirements, optional temporal observations, and ancestry-first Repository ordering.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 28 and verified REM-07 requirements `REM-07-241` through `REM-07-247`. Historical Identity authority begins in Part 17.

---

# 3. Requirements

---

## REL-COM-086

### Title

Clock Inaccuracy Tolerance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Commit verification **MUST** account for the possibility that Provider and device clocks are inaccurate.

### Rationale

Distributed clocks cannot be assumed exact, so verification must not derive canonical validity from an unrealistic clock-accuracy premise.

### Source

- REM-07-241
- `design-notes/07-commit-and-verification-model.md`, Section 28

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-087

### Title

Small Timestamp Difference Is Not Invalidity Proof

**Level:** Compliance

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** treat small timestamp differences alone as proof that a Commit is invalid.

### Rationale

Minor clock skew is expected and does not independently establish malformed authority, ancestry or state.

### Source

- REM-07-242
- `design-notes/07-commit-and-verification-model.md`, Section 28

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-088

### Title

Optional Temporal Observation Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Relay Protocol **MAY** record:

1. signer-claimed time;
2. Provider-received time;
3. Witness-observed time; and
4. clock source, where available.

### Rationale

Multiple observations can strengthen auditability while preserving the provenance and availability qualification of each value.

### Source

- REM-07-243
- REM-07-244
- REM-07-245
- REM-07-246
- `design-notes/07-commit-and-verification-model.md`, Section 28

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-COM-089

### Title

Ancestry-First Canonical Ordering

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Repository **MUST** establish canonical ordering primarily through Commit ancestry rather than timestamps.

### Rationale

Signed predecessor linkage remains authoritative despite missing, skewed or conflicting clocks.

### Source

- REM-07-247
- `design-notes/07-commit-and-verification-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

# 4. Editorial QA

- Covered source: Section 28; `REM-07-241`–`247`.
- Previous endpoint: `REL-COM-085`; current range: `REL-COM-086`–`089`.
- All seven REM entries appear in a Source field.
- Clock inaccuracy remains a mandatory verification consideration.
- Small timestamp differences remain insufficient at `SHOULD NOT`.
- Temporal observations remain optional and clock source remains qualified by availability.
- Section 29 is not included.

---

# Editorial Review Notes

Part 16 makes temporal evidence useful without allowing clock uncertainty to displace cryptographic ancestry.

---

<!-- Part 17 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 17 — Historical Identity and Key Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines verification against Identity authority valid at signing time and the historical interpretation of rotated or revoked keys.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 29–30 and verified REM-07 requirements `REM-07-248` through `REM-07-257`. Section 31 revocation-effect requirements are deferred.

---

# 3. Requirements

---

## REL-COM-090

### Title

Signing-Time Identity Authority Verification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Every Relay Commit **MUST** be verifiable against the Relay Identity authority that was valid when the Commit was signed.

### Rationale

Historical Commit validity depends on authority at acceptance time rather than only the current key set.

### Source

- REM-07-248
- `design-notes/07-commit-and-verification-model.md`, Section 29

### Related Invariants

- CI-01
- CI-02
- CI-06
- CI-08
- CI-10

---

## REL-COM-091

### Title

Historical Identity Authority Reference

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Commit **SHOULD** reference the relevant Identity Document version or provide enough key-validity information to resolve the authority valid at signing time.

### Rationale

The alternatives permit direct document-version binding or equivalent historical authority resolution.

### Source

- REM-07-249
- `design-notes/07-commit-and-verification-model.md`, Section 29

### Related Invariants

- CI-01
- CI-02
- CI-06
- CI-08
- CI-10

---

## REL-COM-092

### Title

Post-Rotation Identity Authority Verification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Identity authority references **MUST** support later Commit verification after signing keys have rotated.

### Rationale

Key rotation must not erase the evidence needed to verify valid earlier history.

### Source

- REM-07-251
- `design-notes/07-commit-and-verification-model.md`, Section 29

### Related Invariants

- CI-01
- CI-08
- CI-10

---

## REL-COM-093

### Title

Revoked Key Historical Validity

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A revoked key **MAY** remain valid evidence for a Commit created during the key's valid authority period.

### Rationale

Revocation ordinarily ends future authority and does not necessarily invalidate correctly authorised earlier Commits.

### Source

- REM-07-252
- `design-notes/07-commit-and-verification-model.md`, Section 30

### Related Invariants

- CI-02
- CI-08
- CI-10

---

## REL-COM-094

### Title

Historical Key-Authority Determination

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Historical key verification **MUST** determine:

1. when the signing key became valid;
2. when the signing key was revoked;
3. whether the Commit falls within the key's authority period; and
4. whether revocation was declared retroactive because of compromise.

### Rationale

Historical authority requires the complete validity interval and any retroactive compromise declaration rather than a present-state key lookup.

### Source

- REM-07-253
- REM-07-254
- REM-07-255
- REM-07-256
- `design-notes/07-commit-and-verification-model.md`, Section 30

### Related Invariants

- CI-02
- CI-06
- CI-08
- CI-10
- AI-10

---

## REL-COM-095

### Title

Current Key Status Is Insufficient

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Relay Protocol **MUST NOT** determine historical Commit authority solely from whether the signing key is currently active.

### Rationale

A current-status-only test would reject valid pre-rotation history or miss a retroactive compromise determination.

### Source

- REM-07-257
- `design-notes/07-commit-and-verification-model.md`, Section 30

### Related Invariants

- CI-02
- CI-08
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-250` remains an illustrative Identity Document hash reference and does not select canonical field names or representation.

---

# 5. Editorial QA

- Covered source: Sections 29–30; `REM-07-248`–`257`.
- Previous endpoint: `REL-COM-089`; current range: `REL-COM-090`–`095`.
- All ten REM entries are represented or explicitly accounted for.
- Signing-time authority and post-rotation verification remain mandatory.
- Identity Document or equivalent key-validity information remains an alternative at `SHOULD`.
- A revoked key's historical validity remains conditional.
- Current key status alone remains prohibited.
- Section 31 is not included.

---

# Editorial Review Notes

Part 17 preserves valid history across key rotation and revocation while allowing retroactive compromise declarations to affect historical authority.

---

<!-- Part 18 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 18 — Key Revocation and Retroactive Compromise

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part distinguishes prospective key revocation from retroactive compromise declarations and protects Repository history from silent rewriting.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 31 and verified REM-07 requirements `REM-07-258` through `REM-07-264`. Commit acceptance requirements begin in Part 19.

---

# 3. Requirements

---

## REL-COM-096

### Title

Prospective Key Revocation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support prospective key revocation.

### Rationale

Prospective revocation ends future signing authority without automatically changing the validity of earlier Commit history.

### Source

- REM-07-258
- `design-notes/07-commit-and-verification-model.md`, Section 31

### Related Invariants

- CI-02
- CI-06
- CI-10

---

## REL-COM-097

### Title

Prospective Revocation Effect

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

After prospective revocation takes effect, the revoked key **MUST** be invalid for future Commits and the revocation **MUST NOT** invalidate Commits that were valid before it took effect.

### Rationale

The rule terminates future authority while preserving correctly authorised history.

### Source

- REM-07-259
- REM-07-260
- `design-notes/07-commit-and-verification-model.md`, Section 31

### Related Invariants

- CI-02
- CI-07
- CI-10

---

## REL-COM-098

### Title

Retroactive Compromise Declaration

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support a Controller declaration that a signing key was compromised retroactively from a specified point.

### Rationale

A Controller needs a transparent mechanism to challenge potentially unauthorised history after discovering earlier compromise.

### Source

- REM-07-261
- `design-notes/07-commit-and-verification-model.md`, Section 31

### Related Invariants

- CI-02
- CI-06
- CI-10

---

## REL-COM-099

### Title

Potentially Unauthorised Post-Compromise Commits

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

A retroactive compromise declaration **MAY** identify Commits after a specified point as potentially unauthorised.

### Rationale

“Potentially” preserves uncertainty until the affected history is resolved through the applicable authority process.

### Source

- REM-07-262
- `design-notes/07-commit-and-verification-model.md`, Section 31

### Related Invariants

- CI-02
- CI-06
- CI-08
- CI-10

---

## REL-COM-100

### Title

Explicit Compromise Resolution Without Silent Rewrite

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

A Repository fork or recovery event created by retroactive compromise **MUST** be resolved explicitly, and retroactive key invalidation **MUST NOT** silently rewrite Relay Repository history.

### Rationale

Compromise handling must expose contested history and its resolution rather than replace the historical record invisibly.

### Source

- REM-07-263
- REM-07-264
- `design-notes/07-commit-and-verification-model.md`, Section 31

### Related Invariants

- CI-02
- CI-07
- CI-08
- CI-10
- AI-01
- AI-10

---

# 4. Editorial QA

- Covered source: Section 31; `REM-07-258`–`264`.
- Previous endpoint: `REL-COM-095`; current range: `REL-COM-096`–`100`.
- All seven REM entries appear in a Source field.
- Prospective and retroactive revocation remain distinct.
- Earlier valid Commits remain valid under prospective revocation.
- Retroactive scope retains “potentially unauthorised”.
- Explicit resolution and no-silent-rewrite requirements remain mandatory.
- Section 32 is not included.

---

# Editorial Review Notes

Part 18 preserves both security response and transparent historical continuity after key compromise.

---

<!-- Part 19 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 19 — Commit Acceptance, Rejection and Stale-Head Recovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider validation before Commit acceptance, canonical-state effects of acceptance and rejection, and safe stale-Head recovery.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 32–34 and verified REM-07 requirements `REM-07-265` through `REM-07-282`. Batch Commit rules are deferred.

---

# 3. Requirements

---

## REL-COM-101

### Title

Provider Pre-Acceptance Commit Validation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Before accepting a Commit, a Provider **MUST** validate:

1. Repository identity;
2. the expected previous Commit;
3. Operation structure;
4. applicable Schema rules;
5. Commit authorisation;
6. signing-key validity;
7. applicable Permission Grant validity;
8. applicable state constraints;
9. the resulting Repository State Root; and
10. the Commit Signature.

### Rationale

Canonical acceptance must follow complete structural, authority, key, permission, state and cryptographic validation.

### Source

- REM-07-265
- REM-07-266
- REM-07-267
- REM-07-268
- REM-07-269
- REM-07-270
- REM-07-271
- REM-07-272
- REM-07-273
- REM-07-274
- `design-notes/07-commit-and-verification-model.md`, Section 32

### Related Invariants

- CI-06
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02
- AI-03
- AI-09

---

## REL-COM-102

### Title

Acceptance Advances Repository Head

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Commit acceptance **MUST** move the Repository Head to the accepted Commit Identifier.

### Rationale

Acceptance establishes the new canonical history endpoint and resulting Repository state.

### Source

- REM-07-275
- `design-notes/07-commit-and-verification-model.md`, Section 32

### Related Invariants

- CI-07
- AI-01
- AI-02
- AI-03

---

## REL-COM-103

### Title

Rejected Commit Does Not Alter Canonical State

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A rejected Commit **MUST NOT** alter canonical Relay Repository state.

### Rationale

Rejection must leave the canonical Head and state unchanged.

### Source

- REM-07-276
- `design-notes/07-commit-and-verification-model.md`, Section 33

### Related Invariants

- CI-07
- AI-01
- AI-02
- AI-03

---

## REL-COM-104

### Title

Protocol and Policy Rejection Distinction

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Commit-rejection response **SHOULD** distinguish protocol failure from Provider-policy rejection where doing so is safe.

### Rationale

The distinction supports accurate diagnosis and compliance claims while retaining the source's safety qualification.

### Source

- REM-07-278
- `design-notes/07-commit-and-verification-model.md`, Section 33

### Related Invariants

- CI-06
- CI-11
- AI-10

---

## REL-COM-105

### Title

No Automatic Stale-Head Acceptance

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Commit prepared against an earlier Repository Head **MUST NOT** be accepted automatically.

### Rationale

Automatic acceptance could overwrite newer canonical changes or validate an Operation against obsolete state.

### Source

- REM-07-279
- `design-notes/07-commit-and-verification-model.md`, Section 34

### Related Invariants

- CI-07
- AI-01
- AI-02
- AI-03

---

## REL-COM-106

### Title

Application Stale-Head Recovery

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

After stale-Head rejection, the Application **MUST** refresh Repository state and then reconstruct the Operation, merge changes where appropriate, or request conflict resolution before resubmission.

### Rationale

Refreshing first ensures the Application responds to current state; the remaining actions stay disjunctive and merging remains qualified by appropriateness.

### Source

- REM-07-281
- `design-notes/07-commit-and-verification-model.md`, Section 34

### Related Invariants

- CI-04
- CI-07
- AI-01
- AI-02
- AI-03

---

## REL-COM-107

### Title

Stale-Head Silent-Overwrite Prevention

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Stale-Head handling **MUST** prevent silent overwriting of newer canonical Repository state.

### Rationale

Concurrency handling must expose and resolve conflicts rather than silently discard intervening accepted changes.

### Source

- REM-07-282
- `design-notes/07-commit-and-verification-model.md`, Section 34

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-03

---

# 4. Non-Normative Material Accounting

- `REM-07-277`: illustrative Commit-rejection classes remain non-normative.
- `REM-07-280`: the Head B/Head C stale-state example remains non-normative.

---

# 5. Editorial QA

- Covered source: Sections 32–34; `REM-07-265`–`282`.
- Previous endpoint: `REL-COM-100`; current range: `REL-COM-101`–`107`.
- All eighteen REM entries are represented or explicitly accounted for.
- All ten pre-acceptance validation classes remain present.
- Rejection cannot alter canonical state.
- Policy distinction retains “where safe”.
- Recovery alternatives remain disjunctive and merging remains qualified.
- Section 35 is not included.

---

# Editorial Review Notes

Part 19 ensures canonical state advances only after complete validation and remains protected from rejection and stale writes.

---

<!-- Part 20 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 20 — Batch Commits and Resource Limits

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits atomic multi-Operation Commits while preserving bounded resource use and reasonable Provider limits.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 35 and verified REM-07 requirements `REM-07-283` through `REM-07-288`. Section 36 system-generated Commit requirements are deferred.

---

# 3. Requirements

---

## REL-COM-108

### Title

Batch Commit Permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Commit **MAY** contain several Operations.

### Rationale

Multi-Operation Commits support atomic workflows and shared acceptance without requiring every change to use a separate Commit.

### Source

- REM-07-283
- `design-notes/07-commit-and-verification-model.md`, Section 35

### Related Invariants

- CI-07
- AI-02
- AI-03

---

## REL-COM-109

### Title

No Single-Operation-Only Requirement

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** require exactly one Operation per Commit.

### Rationale

A universal single-Operation restriction would prevent source-authorised batching and atomic workflows.

### Source

- REM-07-286
- `design-notes/07-commit-and-verification-model.md`, Section 35

### Related Invariants

- CI-12
- AI-02
- AI-03

---

## REL-COM-110

### Title

No Unbounded Commit Size

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** permit unbounded Commit size.

### Rationale

Unbounded Commits can undermine validation, failure handling, audit review and synchronisation resilience.

### Source

- REM-07-287
- `design-notes/07-commit-and-verification-model.md`, Section 35

### Related Invariants

- CI-12
- AI-03
- AI-06

---

## REL-COM-111

### Title

Reasonable Provider Commit Limits

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

Providers **MAY** define reasonable Commit-size or Operation-count limits.

### Rationale

Provider limits can protect service resources while the reasonableness qualification prevents this permission from becoming arbitrary protocol lock-in.

### Source

- REM-07-288
- `design-notes/07-commit-and-verification-model.md`, Section 35

### Related Invariants

- CI-03
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-07-284`: batching benefits remain illustrative.
- `REM-07-285`: large-Commit trade-offs remain illustrative.

No fixed size or Operation-count limit is invented.

---

# 5. Editorial QA

- Covered source: Section 35; `REM-07-283`–`288`.
- Previous endpoint: `REL-COM-107`; current range: `REL-COM-108`–`111`.
- All six REM entries are represented or explicitly accounted for.
- Batching remains optional.
- Single-Operation-only and unbounded-size designs remain discouraged at `SHOULD NOT`.
- Provider limits remain optional and qualified as reasonable.
- Section 36 is not included.

---

# Editorial Review Notes

Part 20 balances atomic batching with implementation and service-resource safety.

---

<!-- Part 21 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 21 — System-Generated Commits and Deterministic State

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the authority and attribution required for Provider-generated Commits and the deterministic derivation of canonical Repository state.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 36–37 and verified REM-07 requirements `REM-07-289` through `REM-07-295`. Verification modes begin in Part 22.

---

# 3. Requirements

---

## REL-COM-112

### Title

Provider-Generated Commit Permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** generate a Commit when acting under valid delegated authority.

### Rationale

System operation is permitted only as an exercise of authority delegated through the Relay model, not as inherent Provider ownership.

### Source

- REM-07-289
- `design-notes/07-commit-and-verification-model.md`, Section 36

### Related Invariants

- CI-02
- CI-03
- CI-06
- CI-07
- CI-11
- AI-02

---

## REL-COM-113

### Title

System-Generated Commit Delegated Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A system-generated Commit **MUST** have valid delegated authority.

### Rationale

Automation does not remove the requirement for explicit and limited authority over canonical Repository changes.

### Source

- REM-07-291
- `design-notes/07-commit-and-verification-model.md`, Section 36

### Related Invariants

- CI-02
- CI-06
- CI-07
- AI-02

---

## REL-COM-114

### Title

Provider-Generated Commit Attribution

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A Provider-generated Commit **MUST** identify the Provider as submitter and state the authority used.

### Rationale

Attribution and authority traceability allow independent review of the Provider's automated action.

### Source

- REM-07-292
- REM-07-293
- `design-notes/07-commit-and-verification-model.md`, Section 36

### Related Invariants

- CI-06
- CI-08
- CI-10
- CI-11
- AI-10

---

## REL-COM-115

### Title

Cross-Implementation Deterministic State

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Given the same Genesis Commit, ordered valid Commits, Schemas and deterministic rules, two compliant implementations **SHOULD** derive the same canonical Relay Repository state.

### Rationale

Equivalent verified inputs should produce interoperable canonical state across implementations.

### Source

- REM-07-294
- `design-notes/07-commit-and-verification-model.md`, Section 37

### Related Invariants

- CI-07
- CI-08
- CI-09
- CI-10
- AI-01
- AI-03
- AI-09

---

## REL-COM-116

### Title

Non-Deterministic Behaviour Excluded from Protocol State

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Non-deterministic or Application-specific Schema behaviour **MUST NOT** affect protocol-level Repository state calculation.

### Rationale

Application interpretation cannot make canonical protocol state vary between otherwise compliant implementations.

### Source

- REM-07-295
- `design-notes/07-commit-and-verification-model.md`, Section 37

### Related Invariants

- CI-04
- CI-07
- CI-09
- CI-11
- AI-01
- AI-09

---

# 4. Non-Normative Material Accounting

`REM-07-290` remains a non-normative list of illustrative Provider-generated actions and generates no catalogue identifier.

---

# 5. Editorial QA

- Covered source: Sections 36–37; `REM-07-289`–`295`.
- Previous endpoint: `REL-COM-111`; current range: `REL-COM-112`–`116`.
- All seven REM entries are represented or explicitly accounted for.
- Provider generation remains conditional on valid delegation.
- Submitter and authority attribution remain mandatory.
- Cross-implementation equivalence remains `SHOULD`.
- Application-specific non-determinism remains excluded at `MUST NOT`.
- Section 38 is not included.

---

# Editorial Review Notes

Part 21 permits authorised automation without allowing Provider authority or non-deterministic Application behaviour to redefine canonical state.

---

<!-- Part 22 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 22 — Verification Modes and Full Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Full, Snapshot, Record, Export and Migration verification modes, their mandatory controls, and their assurance boundaries.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 38–39 and verified REM-07 requirements `REM-07-296` through `REM-07-315`. Checkpoints are defined in Part 23.

---

# 3. Requirements

---

## REL-COM-117

### Title

Relay Verification Modes

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** support Full, Snapshot, Record, Export and Migration verification modes.

### Rationale

The modes provide complete-history, trusted-Checkpoint, selective-Record, export-integrity and migration-equivalence assurance profiles.

### Source

- REM-07-296
- REM-07-302
- REM-07-306
- REM-07-308
- REM-07-310
- `design-notes/07-commit-and-verification-model.md`, Section 38

### Related Invariants

- CI-03
- CI-08
- CI-10
- AI-04

---

## REL-COM-118

### Title

Full Verification Controls

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Full verification **MUST** check:

1. the complete Commit history;
2. every Commit Signature;
3. every Operation;
4. every resulting Repository State Root; and
5. all Relay Records and Blobs.

### Rationale

Full verification derives its assurance from comprehensive history, authority, operation, state and content checking.

### Source

- REM-07-297
- REM-07-298
- REM-07-299
- REM-07-300
- REM-07-301
- `design-notes/07-commit-and-verification-model.md`, Section 38.1

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-02
- AI-03

---

## REL-COM-119

### Title

Snapshot Verification Controls

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Snapshot verification **MUST** validate the selected trusted Checkpoint, all Commits after that Checkpoint, and the current Repository state.

### Rationale

Snapshot verification relies on an explicit trust anchor and verifies every later transition to current state.

### Source

- REM-07-303
- REM-07-304
- REM-07-305
- `design-notes/07-commit-and-verification-model.md`, Section 38.2

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-120

### Title

Record Verification Control

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Record verification **MUST** check the selected Relay Record against a Repository Head using an Inclusion Proof.

### Rationale

Selective verification remains bound to a specific canonical state and authenticated proof.

### Source

- REM-07-307
- `design-notes/07-commit-and-verification-model.md`, Section 38.3

### Related Invariants

- CI-05
- CI-08
- CI-10
- AI-01

---

## REL-COM-121

### Title

Export Verification Control

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Export verification **MUST** confirm that the Repository export matches its manifest and declared Repository Head.

### Rationale

The manifest and Head bind the exported material to its claimed scope and canonical state.

### Source

- REM-07-309
- `design-notes/07-commit-and-verification-model.md`, Section 38.4

### Related Invariants

- CI-03
- CI-08
- CI-10
- AI-04

---

## REL-COM-122

### Title

Migration Verification Control

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration verification **MUST** confirm that the imported Repository state matches the source state.

### Rationale

Destination activation requires independent state equivalence rather than trust in transfer completion claims.

### Source

- REM-07-311
- `design-notes/07-commit-and-verification-model.md`, Section 38.5

### Related Invariants

- CI-03
- CI-08
- CI-10
- AI-04

---

## REL-COM-123

### Title

Use-Case-Proportionate Verification

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay use case **MAY** require a verification level appropriate to its assurance needs.

### Rationale

Different operations and risk profiles can justify different verification cost and assurance without changing each mode's declared controls.

### Source

- REM-07-312
- `design-notes/07-commit-and-verification-model.md`, Section 38

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-COM-124

### Title

Full Verification Assurance Level

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Full verification **SHOULD** be treated as the strongest independent Relay Repository verification mode.

### Rationale

Its comprehensive checks provide stronger independent assurance than modes scoped to a Checkpoint, Record, export or migration comparison.

### Source

- REM-07-313
- `design-notes/07-commit-and-verification-model.md`, Section 39

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-125

### Title

Reference Full-Verification Interface

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Relay reference implementation **SHOULD** provide a command or service capable of Full verification.

### Rationale

A reference interface makes the strongest verification mode implementable, testable and available to independent users and tools.

### Source

- REM-07-315
- `design-notes/07-commit-and-verification-model.md`, Section 39

### Related Invariants

- CI-08
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-07-314` remains a non-normative list of possible Full-verification inputs and retains the source observation that complete verification may be expensive for large Repositories.

---

# 5. Editorial QA

- Covered source: Sections 38–39; `REM-07-296`–`315`.
- Previous endpoint: `REL-COM-116`; current range: `REL-COM-117`–`125`.
- All twenty REM entries are represented or explicitly accounted for.
- Mode support remains `SHOULD`; controls within a selected mode remain `MUST`.
- Snapshot trust remains explicit rather than universal.
- Use-case variation remains `MAY`.
- Full-verification inputs remain illustrative.
- Section 40 is not included.

---

# Editorial Review Notes

Part 22 preserves proportional verification while defining exactly what each selected mode must check.

---

<!-- Part 23 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 23 — Checkpoint Definition and Trust

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines a Checkpoint as a signed Repository-state assertion and preserves the verifier's choice to trust it for incremental validation.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 40 and verified REM-07 requirements `REM-07-316` through `REM-07-318`. Section 41 Checkpoint-purpose requirements are deferred.

---

# 3. Requirements

---

## REL-COM-126

### Title

Checkpoint Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Checkpoint **MUST** be a signed assertion about Relay Repository state at a specified Commit Identifier.

### Rationale

The definition binds the asserted state to a precise history position and signing authority.

### Source

- REM-07-316
- `design-notes/07-commit-and-verification-model.md`, Section 40

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-127

### Title

Trusted Checkpoint Incremental Validation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A verifier **MAY** select a trusted Checkpoint and validate only Commits after that Checkpoint.

### Rationale

The optimisation is explicitly a verifier trust decision and does not silently make every Checkpoint universally trusted.

### Source

- REM-07-318
- `design-notes/07-commit-and-verification-model.md`, Section 40

### Related Invariants

- CI-08
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

`REM-07-317` remains illustrative Checkpoint JSON and does not select field names, nesting or canonical representation.

---

# 5. Editorial QA

- Covered source: Section 40; `REM-07-316`–`318`.
- Previous endpoint: `REL-COM-125`; current range: `REL-COM-126`–`127`.
- All three REM entries are represented or explicitly accounted for.
- Checkpoint definition remains mandatory.
- Trust remains a verifier decision at `MAY`.
- Example JSON remains non-normative.
- Section 41 is not included.

---

# Editorial Review Notes

Part 23 enables incremental verification without obscuring the trust assumption introduced by the selected Checkpoint.

---

<!-- Part 24 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 24 — Checkpoint Purpose and Trust Policy

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines optional Checkpoint purposes, history-transparency constraints, permitted signers and verifier-controlled trust policy.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 41–42 and verified REM-07 requirements `REM-07-319` through `REM-07-333`. Witness requirements begin in Part 25.

---

# 3. Requirements

---

## REL-COM-128

### Title

Checkpoint Purposes

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Checkpoint **MAY** support:

1. faster verification;
2. backup validation;
3. migration verification;
4. Repository recovery;
5. cryptographic algorithm upgrade;
6. pruning old operational history; and
7. independent witnessing.

### Rationale

The purposes describe optional uses of a signed state assertion without requiring every Checkpoint to serve every use.

### Source

- REM-07-319
- REM-07-320
- REM-07-321
- REM-07-322
- REM-07-323
- REM-07-324
- REM-07-325
- `design-notes/07-commit-and-verification-model.md`, Section 41

### Related Invariants

- CI-03
- CI-08
- CI-10
- CI-12
- AI-04

---

## REL-COM-129

### Title

Checkpoint Cannot Conceal Invalid History

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Checkpoint **MUST NOT** conceal a known Repository fork or known invalid history.

### Rationale

Verification optimisation cannot become a mechanism for hiding known conflicts or invalid state transitions.

### Source

- REM-07-326
- `design-notes/07-commit-and-verification-model.md`, Section 41

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-10

---

## REL-COM-130

### Title

Permitted Checkpoint Signers

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Checkpoint **MAY** be signed by:

1. the Relay Identity;
2. the active Provider;
3. an independent backup Provider;
4. a Witness service; or
5. several authorised parties.

### Rationale

Multiple signer models support different assurance and trust policies without establishing one mandatory global authority.

### Source

- REM-07-327
- REM-07-328
- REM-07-329
- REM-07-330
- REM-07-331
- `design-notes/07-commit-and-verification-model.md`, Section 42

### Related Invariants

- CI-02
- CI-03
- CI-06
- CI-08
- CI-11

---

## REL-COM-131

### Title

Verifier Checkpoint-Signature Policy

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A verifier **MUST** be able to determine which Checkpoint signatures it requires.

### Rationale

Checkpoint trust belongs to the verifier's assurance policy rather than being imposed universally by one signer or service.

### Source

- REM-07-332
- `design-notes/07-commit-and-verification-model.md`, Section 42

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-COM-132

### Title

No Mandatory Global Checkpoint Service

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

The Relay Protocol **SHOULD NOT** require all users to trust one global Checkpoint service.

### Rationale

A compulsory global trust point would undermine independent verification and replaceable infrastructure.

### Source

- REM-07-333
- `design-notes/07-commit-and-verification-model.md`, Section 42

### Related Invariants

- CI-03
- CI-08
- CI-11
- CI-12

---

# 4. Editorial QA

- Covered source: Sections 41–42; `REM-07-319`–`333`.
- Previous endpoint: `REL-COM-127`; current range: `REL-COM-128`–`132`.
- All fifteen REM entries appear in Source fields.
- Purposes and signer options remain `MAY`.
- Known invalid history cannot be concealed.
- Verifier signature policy remains autonomous.
- Global-service trust remains discouraged rather than silently mandated.
- Section 43 is not included.

---

# Editorial Review Notes

Part 24 makes Checkpoints useful across verification, migration and recovery without centralising trust or hiding known history defects.

---

<!-- Part 25 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 25 — Witness Role and Observation Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the independent Witness role, optional detection capabilities, non-ownership boundary and time-qualified observation evidence.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 43–44 and verified REM-07 requirements `REM-07-334` through `REM-07-342`. Witness privacy is deferred to Part 26.

---

# 3. Requirements

---

## REL-COM-133

### Title

Witness Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Witness **MUST** be an independent service capable of observing and signing a Repository state or Commit.

### Rationale

Independence and signed observation distinguish Witness evidence from the active Provider's own service assertion.

### Source

- REM-07-334
- `design-notes/07-commit-and-verification-model.md`, Section 43

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-COM-134

### Title

Witness Detection Capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Witness **MAY** help detect:

1. Provider equivocation;
2. hidden Repository forks;
3. retroactive history rewriting; and
4. inconsistent Repository states served to different observers.

### Rationale

Independent observation can reveal split views and rewritten history without making every Witness responsible for every detection function.

### Source

- REM-07-335
- REM-07-336
- REM-07-337
- REM-07-338
- `design-notes/07-commit-and-verification-model.md`, Section 43

### Related Invariants

- CI-08
- CI-10
- CI-11
- AI-01
- AI-10

---

## REL-COM-135

### Title

Witness Non-Ownership and Non-Control

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Witness **MUST NOT** be treated as owning the Relay Repository it observes and **MUST NOT** control the Repository merely because it observes or signs Repository state.

### Rationale

Observation and evidence do not transfer Controller or Provider authority to the Witness.

### Source

- REM-07-339
- REM-07-340
- `design-notes/07-commit-and-verification-model.md`, Section 43

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-11

---

## REL-COM-136

### Title

Witness Observation Evidence

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A valid Witness statement **MUST** provide evidence that the Witness observed the stated Commit by the stated time according to the Witness's own clock.

### Rationale

The statement proves a signed observation qualified by the Witness's clock, not independent exact real-world time.

### Source

- REM-07-342
- `design-notes/07-commit-and-verification-model.md`, Section 44

### Related Invariants

- CI-08
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-341` remains illustrative Witness-statement JSON and does not select canonical fields or representation.

---

# 5. Editorial QA

- Covered source: Sections 43–44; `REM-07-334`–`342`.
- Previous endpoint: `REL-COM-132`; current range: `REL-COM-133`–`136`.
- All nine REM entries are represented or explicitly accounted for.
- Witness detection remains optional.
- Observation does not confer ownership or control.
- Time evidence retains the Witness-own-clock qualification.
- Section 45 is not included.

---

# Editorial Review Notes

Part 25 makes Witnesses useful independent observers without converting observation into authority or exact-time proof.

---

<!-- Part 26 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 26 — Witness Privacy and Data Minimisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part protects private Repository activity from automatic public Witness disclosure and requires content-minimised state-existence attestation.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 45 and verified REM-07 requirements `REM-07-343` through `REM-07-345`. Section 46 and later fork requirements are deferred.

---

# 3. Requirements

---

## REL-COM-137

### Title

No Automatic Public Witness Disclosure

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

Private Repository activity **SHOULD NOT** be disclosed automatically to public Witnesses.

### Rationale

Witnessing can strengthen integrity evidence without making private Repository activity publicly observable by default.

### Source

- REM-07-343
- `design-notes/07-commit-and-verification-model.md`, Section 45

### Related Invariants

- CI-06
- CI-11
- AI-07

---

## REL-COM-138

### Title

Content-Minimised State-Existence Attestation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Witnessing of Repository-state existence **MUST NOT** require disclosure of Relay Record contents.

### Rationale

A Witness can attest to cryptographic state evidence without receiving the underlying private content.

### Source

- REM-07-345
- `design-notes/07-commit-and-verification-model.md`, Section 45

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-07

---

# 4. Non-Normative Material Accounting

`REM-07-344` remains a non-normative list of privacy-preserving witnessing approaches. No Repository Head, State Root, Commit Identifier or encrypted-commitment disclosure mechanism is selected.

---

# 5. Editorial QA

- Covered source: Section 45; `REM-07-343`–`345`.
- Previous endpoint: `REL-COM-136`; current range: `REL-COM-137`–`138`.
- All three REM entries are represented or explicitly accounted for.
- Automatic public disclosure retains `SHOULD NOT`.
- Record-content disclosure remains prohibited as a prerequisite.
- No witnessing disclosure mechanism is selected.
- Section 46 is not included.

---

# Editorial Review Notes

Part 26 preserves independent witnessing while applying privacy-by-default and content-minimisation boundaries.

---

<!-- Part 27 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 27 — Multiple Witnesses and Ordinary Validity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits multiple independent Witnesses while ensuring Relay v0.1 does not require witnessing for ordinary Repository validity.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 46 and verified REM-07 requirements `REM-07-346` through `REM-07-349`. Provider equivocation begins in Part 28.

---

# 3. Requirements

---

## REL-COM-139

### Title

Multiple Independent Witnesses

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A user **MAY** choose several independent Witnesses.

### Rationale

Witness plurality allows the user to diversify observation evidence without imposing a universal Witness set.

### Source

- REM-07-346
- `design-notes/07-commit-and-verification-model.md`, Section 46

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-COM-140

### Title

Relay v0.1 Witness Support

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay v0.1 **SHOULD** permit Witness services and Witness statements.

### Rationale

The recommendation enables independent observation in v0.1 while leaving use optional.

### Source

- REM-07-348
- `design-notes/07-commit-and-verification-model.md`, Section 46

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-COM-141

### Title

Witnessing Not Required for Ordinary Validity

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay v0.1 **SHOULD NOT** require Witness participation for ordinary Relay Repository validity.

### Rationale

Repository validity must not depend on one additional external service layer for ordinary operation.

### Source

- REM-07-349
- `design-notes/07-commit-and-verification-model.md`, Section 46

### Related Invariants

- CI-03
- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-07-347` remains a non-normative explanation of resilience benefits and does not create a dependency on a Provider, registry, jurisdiction or implementation.

---

# 5. Editorial QA

- Covered source: Section 46; `REM-07-346`–`349`.
- Previous endpoint: `REL-COM-138`; current range: `REL-COM-139`–`141`.
- All four REM entries are represented or explicitly accounted for.
- Multiple-Witness choice remains `MAY`.
- v0.1 Witness support remains `SHOULD`.
- Ordinary validity remains independent at `SHOULD NOT`.
- Section 47 is not included.

---

# Editorial Review Notes

Part 27 permits diversified independent evidence without making witnessing a universal validity dependency.

---

<!-- Part 28 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 28 — Provider Equivocation and Fork Definition

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider equivocation and Repository Forks and requires Fork detection and surfacing.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 47–48 and verified REM-07 requirements `REM-07-350` through `REM-07-358`. Canonical-branch ambiguity and detailed detection follow in Part 29.

---

# 3. Requirements

---

## REL-COM-142

### Title

Provider Equivocation Definition

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Provider equivocation **MUST** be understood as serving different claimed canonical Repository histories to different observers.

### Rationale

The definition identifies inconsistent served history rather than relying on a generic Provider-error label.

### Source

- REM-07-350
- `design-notes/07-commit-and-verification-model.md`, Section 47

### Related Invariants

- CI-07
- CI-08
- CI-10
- CI-11
- AI-01
- AI-10

---

## REL-COM-143

### Title

Incompatible Heads as Hidden-Fork Evidence

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

If two served Repository Heads cannot exist in one linear history, a verifier **MAY** treat them as evidence of a hidden Fork.

### Rationale

Incompatible Heads provide an ancestry-based indicator without declaring that every observed difference is automatically a proven malicious act.

### Source

- REM-07-352
- `design-notes/07-commit-and-verification-model.md`, Section 47

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01

---

## REL-COM-144

### Title

Equivocation Exposure Through Witnesses and Cross-Checks

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Witness statements and cross-checks **MAY** expose Provider equivocation.

### Rationale

Comparing independent observations can reveal split views while leaving the detection architecture flexible.

### Source

- REM-07-353
- `design-notes/07-commit-and-verification-model.md`, Section 47

### Related Invariants

- CI-08
- CI-10
- CI-11
- AI-10

---

## REL-COM-145

### Title

Repository Fork Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Fork **MUST** be identified when two distinct Commits claim the same previous Commit.

### Rationale

Sibling successor claims create conflicting candidate continuations of one Repository history point.

### Source

- REM-07-354
- `design-notes/07-commit-and-verification-model.md`, Section 48

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-146

### Title

Mandatory Fork Detection

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay implementation **MUST** detect a Repository Fork.

### Rationale

Conflicting histories cannot be handled safely if they remain technically invisible.

### Source

- REM-07-357
- `design-notes/07-commit-and-verification-model.md`, Section 48

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-06

---

## REL-COM-147

### Title

Mandatory Fork Surfacing

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A Relay implementation **MUST** surface a detected Repository Fork.

### Rationale

Detection without disclosure could still allow silent branch selection or misleading canonical-state claims.

### Source

- REM-07-358
- `design-notes/07-commit-and-verification-model.md`, Section 48

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-10

---

# 4. Non-Normative Material Accounting

- `REM-07-351`: incompatible Heads remain an illustrative equivocation example.
- `REM-07-355`: the sibling-Commit diagram remains illustrative.
- `REM-07-356`: the Fork-cause list remains non-normative and non-exhaustive.

---

# 5. Editorial QA

- Covered source: Sections 47–48; `REM-07-350`–`358`.
- Previous endpoint: `REL-COM-141`; current range: `REL-COM-142`–`147`.
- All nine REM entries are represented or explicitly accounted for.
- Hidden-Fork evidence remains `MAY`.
- Fork detection and surfacing remain separately mandatory.
- No cause or malicious-intent inference is invented.
- Section 49 is not included.

---

# Editorial Review Notes

Part 28 makes split histories detectable and visible without overclaiming the cause of every Fork.

---

<!-- Part 29 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 29 — Valid-Looking Forks and Detection

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines canonical ambiguity when both Fork branches appear cryptographically valid and specifies the detailed ancestry test and Provider disclosure behaviour.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 49–50 and verified REM-07 requirements `REM-07-359` through `REM-07-365`. Section 51 Fork-state requirements are deferred.

---

# 3. Requirements

---

## REL-COM-148

### Title

Cryptographically Valid Fork Branches

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Both branches of a Repository Fork **MAY** contain cryptographically valid signatures.

### Rationale

Signature validity can establish authority over each signed representation without resolving which competing history is canonical.

### Source

- REM-07-359
- `design-notes/07-commit-and-verification-model.md`, Section 49

### Related Invariants

- CI-06
- CI-07
- CI-08
- CI-10
- AI-01

---

## REL-COM-149

### Title

Cryptographic Validity Alone Cannot Select Branch

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** select a canonical Fork branch solely because that branch is cryptographically valid.

### Rationale

Canonical selection can require authority and lifecycle evidence beyond signature validity.

### Source

- REM-07-360
- `design-notes/07-commit-and-verification-model.md`, Section 49

### Related Invariants

- CI-02
- CI-06
- CI-07
- CI-08
- AI-01
- AI-10

---

## REL-COM-150

### Title

Contextual Fork Resolution

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Fork resolution **MAY** depend on applicable authority and lifecycle context beyond cryptographic validity.

### Rationale

The permission preserves the relevance of migration, revocation, activation, Controller and recovery context without selecting a universal resolution policy.

### Source

- REM-07-361
- `design-notes/07-commit-and-verification-model.md`, Section 49

### Related Invariants

- CI-02
- CI-03
- CI-06
- CI-07
- AI-01
- AI-04

---

## REL-COM-151

### Title

Detailed Fork Detection Test

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A verifier **MUST** detect a Fork when two distinct Commits in the same Repository reference the same previous Commit and neither Commit descends from the other.

### Rationale

Repository identity, shared predecessor and non-descendance together define the conflicting-history condition precisely.

### Source

- REM-07-363
- `design-notes/07-commit-and-verification-model.md`, Section 50

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-152

### Title

Provider Fork-Status Disclosure

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Providers **SHOULD** expose detected Repository Fork status.

### Rationale

Status disclosure lets Controllers, Applications and verifiers respond to canonical ambiguity.

### Source

- REM-07-364
- `design-notes/07-commit-and-verification-model.md`, Section 50

### Related Invariants

- CI-07
- CI-08
- CI-10
- CI-11
- AI-10

---

## REL-COM-153

### Title

No Silent Fork-Branch Selection

**Level:** Compliance

**Normative Keyword:** **SHOULD NOT**

### Statement

Providers **SHOULD NOT** silently select one Fork branch without exposing the Fork.

### Rationale

Silent selection would conceal canonical ambiguity and could enable equivocation or loss of valid changes.

### Source

- REM-07-365
- `design-notes/07-commit-and-verification-model.md`, Section 50

### Related Invariants

- CI-07
- CI-08
- CI-10
- CI-11
- AI-01
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-362` remains a non-normative, non-exhaustive list of possible Fork-resolution factors. No authority rule is selected here.

---

# 5. Editorial QA

- Covered source: Sections 49–50; `REM-07-359`–`365`.
- Previous endpoint: `REL-COM-147`; current range: `REL-COM-148`–`153`.
- All seven REM entries are represented or explicitly accounted for.
- Signature validity does not become canonical selection.
- Contextual resolution remains `MAY` and unresolved.
- The detailed detection test retains all three conditions.
- Provider disclosure remains `SHOULD`; silent selection remains `SHOULD NOT`.
- Section 51 is not included.

---

# Editorial Review Notes

Part 29 preserves canonical ambiguity until an applicable authority process resolves a valid-looking Fork.

---

<!-- Part 30 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 30 — Fork Response and Resolution Commit

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines optional containment during unresolved high-risk Forks and the explicit canonical outcome and actions of a Resolution Commit.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 51–52 and verified REM-07 requirements `REM-07-366` through `REM-07-377`. Branch preservation begins in Part 31.

---

# 3. Requirements

---

## REL-COM-154

### Title

High-Risk Unresolved-Fork Controls

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During an unresolved high-risk Fork, a Provider **MAY**:

1. permit read-only access;
2. reject ordinary writes;
3. require Controller review; and
4. isolate suspicious branches.

### Rationale

The controls allow risk containment while canonical authority remains unresolved without requiring one response for every Fork.

### Source

- REM-07-367
- REM-07-368
- REM-07-369
- REM-07-370
- `design-notes/07-commit-and-verification-model.md`, Section 51

### Related Invariants

- CI-02
- CI-07
- CI-08
- CI-11
- AI-01

---

## REL-COM-155

### Title

Resolution Commit Canonical Outcome

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Resolution Commit **MUST** explicitly identify the canonical outcome of a Repository Fork.

### Rationale

Resolution must make the authoritative outcome visible rather than allowing silent or ambiguous branch selection.

### Source

- REM-07-371
- `design-notes/07-commit-and-verification-model.md`, Section 52

### Related Invariants

- CI-02
- CI-06
- CI-07
- CI-08
- AI-01
- AI-02

---

## REL-COM-156

### Title

Resolution Commit Actions

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Resolution Commit **MAY**:

1. select one Fork branch;
2. merge compatible Relay Records from different branches;
3. invalidate unauthorised Commits;
4. restore from a trusted Checkpoint; or
5. rotate compromised keys.

### Rationale

The actions support selection, reconciliation, authority enforcement and recovery without prescribing one universal Fork-resolution algorithm.

### Source

- REM-07-372
- REM-07-373
- REM-07-374
- REM-07-375
- REM-07-376
- `design-notes/07-commit-and-verification-model.md`, Section 52

### Related Invariants

- CI-02
- CI-06
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

# 4. Non-Normative Material Accounting

- `REM-07-366`: illustrative Fork-state labels remain non-canonical and non-exhaustive.
- `REM-07-377`: Resolution Commit JSON remains illustrative and does not select canonical representation.

---

# 5. Editorial QA

- Covered source: Sections 51–52; `REM-07-366`–`377`.
- Previous endpoint: `REL-COM-153`; current range: `REL-COM-154`–`156`.
- All twelve REM entries are represented or explicitly accounted for.
- High-risk controls remain optional.
- The canonical outcome remains explicit and mandatory.
- Resolution actions remain `MAY`.
- No state vocabulary or merge algorithm is selected.
- Section 53 is not included.

---

# Editorial Review Notes

Part 30 contains unresolved-Fork risk while requiring the eventual canonical outcome to be explicit.

---

<!-- Part 31 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 31 — Branch Preservation and Merge Resolution

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates rejected-branch historical evidence from canonical state and defines evidence-preserving and Controller-approved merge resolution.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 53–54 and verified REM-07 requirements `REM-07-378` through `REM-07-386`. Repository pruning is deferred to Part 32.

---

# 3. Requirements

---

## REL-COM-157

### Title

Rejected Branch Historical Evidence

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A rejected Fork branch **MAY** remain available as historical evidence.

### Rationale

Preserving the rejected branch can support audit, dispute and compromise analysis without making it canonical.

### Source

- REM-07-378
- `design-notes/07-commit-and-verification-model.md`, Section 53

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-158

### Title

Rejected Branch Is Not Canonical

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A rejected Fork branch **MUST NOT** continue to be served as canonical Repository state.

### Rationale

Historical availability must remain distinct from authoritative current state.

### Source

- REM-07-379
- `design-notes/07-commit-and-verification-model.md`, Section 53

### Related Invariants

- CI-07
- AI-01
- AI-10

---

## REL-COM-159

### Title

Fork Resolution Evidence Preservation

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Fork resolution **SHOULD** preserve sufficient information to establish:

1. that the Fork existed;
2. which Commits were affected; and
3. why a branch was rejected or reconciled.

### Rationale

Resolution evidence makes the canonical decision and its impact independently reviewable.

### Source

- REM-07-380
- REM-07-381
- REM-07-382
- `design-notes/07-commit-and-verification-model.md`, Section 53

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-10

---

## REL-COM-160

### Title

Legitimate-Branch Merge Resolution

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Where both Fork branches contain legitimate changes, a Resolution Commit **MAY** create a new state incorporating both branches.

### Rationale

A valid resolution need not discard legitimate independent changes merely because they arose on competing branches.

### Source

- REM-07-383
- `design-notes/07-commit-and-verification-model.md`, Section 54

### Related Invariants

- CI-02
- CI-07
- AI-01
- AI-03

---

## REL-COM-161

### Title

Controller-Approved Preservation of Both Branches

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Controller-approved Resolution Commit **MAY** preserve legitimate changes from both Fork branches.

### Rationale

Controller approval supplies the authority needed to reconcile valid changes into one new canonical state.

### Source

- REM-07-385
- `design-notes/07-commit-and-verification-model.md`, Section 54

### Related Invariants

- CI-02
- CI-06
- CI-07
- AI-01
- AI-03

---

## REL-COM-162

### Title

Explicit Same-Record Conflict Resolution

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Conflicting edits to the same Relay Record **MUST** be resolved through explicit merge or branch selection.

### Rationale

Same-Record conflicts cannot be combined implicitly without risking silent data loss or ambiguous canonical content.

### Source

- REM-07-386
- `design-notes/07-commit-and-verification-model.md`, Section 54

### Related Invariants

- CI-02
- CI-05
- CI-07
- AI-01
- AI-03

---

# 4. Non-Normative Material Accounting

`REM-07-384` remains a non-normative example of compatible changes on different branches and does not define a merge algorithm.

---

# 5. Editorial QA

- Covered source: Sections 53–54; `REM-07-378`–`386`.
- Previous endpoint: `REL-COM-156`; current range: `REL-COM-157`–`162`.
- All nine REM entries are represented or explicitly accounted for.
- Historical evidence remains distinct from canonical service.
- Resolution evidence retains `SHOULD`.
- Controller approval remains explicit.
- Same-Record conflicts require explicit merge or selection.
- Section 55 is not included.

---

# Editorial Review Notes

Part 31 preserves rejected history for audit while ensuring only an explicitly resolved branch or merge becomes canonical.

---

<!-- Part 32 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 32 — Repository Pruning and Verification Preservation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits operational pruning only where the declared verification capability survives and excludes an indefinite hot-storage mandate from Relay v0.1.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 55 and verified REM-07 requirements `REM-07-387` through `REM-07-390`. Section 56 pruning-declaration requirements are deferred.

---

# 3. Requirements

---

## REL-COM-163

### Title

Repository Pruning Permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Providers **MAY** prune old operational Repository data subject to preservation of the verification capability required by the declared verification model.

### Rationale

Storage optimisation is permitted only when it does not silently remove the verification guarantees the Repository claims to provide.

### Source

- REM-07-387
- `design-notes/07-commit-and-verification-model.md`, Section 55

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-164

### Title

Pruning Preserves Declared Current-State Verification

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Repository pruning **MUST NOT** destroy the ability to verify current state to the extent required by the declared verification model.

### Rationale

A Provider cannot claim a verification model while deleting the evidence needed to satisfy it.

### Source

- REM-07-388
- `design-notes/07-commit-and-verification-model.md`, Section 55

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-165

### Title

No Indefinite Hot-Storage Mandate

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay v0.1 **SHOULD NOT** require indefinite hot storage of every prior Relay Record body.

### Rationale

Historical verification can use preserved integrity evidence and archival mechanisms without requiring every old body to remain continuously hot.

### Source

- REM-07-390
- `design-notes/07-commit-and-verification-model.md`, Section 55

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-07-389` remains a non-normative list of possible pruning and archival approaches. No retention, Checkpoint or independent-archive architecture is selected.

---

# 5. Editorial QA

- Covered source: Section 55; `REM-07-387`–`390`.
- Previous endpoint: `REL-COM-162`; current range: `REL-COM-163`–`165`.
- All four REM entries are represented or explicitly accounted for.
- Pruning remains conditional on verification preservation.
- The declared-verification-model qualification remains explicit.
- Indefinite hot storage remains outside the v0.1 recommendation.
- No archival architecture is invented.
- Section 56 is not included.

---

# Editorial Review Notes

Part 32 permits storage efficiency without allowing pruning to invalidate the Repository's declared verification guarantees.

---

<!-- Part 33 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 33 — Verification-Retention Disclosure and Claim Accuracy

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part makes a Repository's verification-retention posture discoverable and prevents claims of full historical verification where the evidence required to support them has been discarded.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 56 and verified REM-07 requirements `REM-07-391` through `REM-07-393`.

---

# 3. Requirements

---

## REL-COM-166

### Title

Verification-Retention Mode Disclosure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Repository **SHOULD** disclose its verification-retention mode.

### Rationale

Verifiers need an accurate statement of retained evidence to understand which historical and current-state verification claims the Repository can support.

### Source

- REM-07-391
- `design-notes/07-commit-and-verification-model.md`, Section 56

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-167

### Title

No Unsupported Full-History Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** claim full historical verification when data required for that verification has been discarded.

### Rationale

Verification claims must remain bounded by the evidence actually retained rather than overstating a pruned Repository's capabilities.

### Source

- REM-07-393
- `design-notes/07-commit-and-verification-model.md`, Section 56

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-392` gives full, checkpointed, metadata-only and limited history as illustrative retention labels. These examples do not establish a closed canonical enumeration.

---

# 5. Editorial QA

- Covered source: Section 56; `REM-07-391`–`393`.
- Previous endpoint: `REL-COM-165`; current range: `REL-COM-166`–`167`.
- All three REM entries are represented or explicitly accounted for.
- Disclosure remains `SHOULD`; the prohibition on unsupported full-history claims remains `MUST NOT`.
- Retention-mode examples remain non-normative and non-exhaustive.
- No retention vocabulary or verification model is newly selected.

---

# Editorial Review Notes

Part 33 couples transparent retention disclosure with a strict boundary on claims, without converting illustrative retention labels into protocol vocabulary.

---

<!-- Part 34 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 34 — Deleted-Content Verification Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves verifiable evidence that erased content existed while maintaining the boundary that retained hashes and metadata do not reconstruct the erased content.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 57 and verified REM-07 requirements `REM-07-394` through `REM-07-401`.

---

# 3. Requirements

---

## REL-COM-168

### Title

Optional Post-Erasure Verification Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

After content erasure, a Relay Repository **MAY** retain:

- the Record URI;
- the deleted Record version number;
- the prior Content Hash;
- the deletion Commit;
- a tombstone; and
- the authorising authority.

### Rationale

Limited identity, integrity and authority metadata can preserve deletion traceability without requiring retention of the erased Record body.

### Source

- REM-07-394
- REM-07-395
- REM-07-396
- REM-07-397
- REM-07-398
- REM-07-399
- `design-notes/07-commit-and-verification-model.md`, Section 57

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-169

### Title

Deleted-Version Existence Proof

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Post-erasure verification evidence **MUST** be capable of proving that a version with the recorded Content Hash existed without retaining the erased content itself.

### Rationale

Relay must reconcile deletion with independently checkable evidence of prior version existence while preserving the erasure outcome.

### Source

- REM-07-400
- `design-notes/07-commit-and-verification-model.md`, Section 57

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

## REL-COM-170

### Title

No Hash-Based Reconstruction Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** represent a retained Content Hash as enabling reconstruction of deleted content.

### Rationale

A Content Hash is integrity and existence evidence, not a reversible copy of the erased content.

### Source

- REM-07-401
- `design-notes/07-commit-and-verification-model.md`, Section 57

### Related Invariants

- CI-08
- CI-09
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. The optional retained fields are normative permissions, not a mandatory tombstone schema or minimum retention set.

---

# 5. Editorial QA

- Covered source: Section 57; `REM-07-394`–`401`.
- Previous endpoint: `REL-COM-167`; current range: `REL-COM-168`–`170`.
- All eight REM entries are represented.
- Six same-strength, same-context retention permissions are consolidated without changing `MAY` strength or making the list mandatory.
- Existence proof remains mandatory and explicitly excludes retention of erased content.
- The reconstruction boundary remains a separate `MUST NOT` claim-control requirement.
- No tombstone schema, retention duration or proof format is invented.

---

# Editorial Review Notes

Part 34 preserves deletion verifiability without weakening erasure or treating a retained hash as recoverable content.

---

<!-- Part 35 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 35 — Commit-Metadata Privacy Qualification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves the qualified Relay v0.1 permission to accept some Commit-metadata leakage only where that leakage is made explicit.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 58 and verified REM-07 requirements `REM-07-402` through `REM-07-404`.

---

# 3. Requirements

---

## REL-COM-171

### Title

Documented Initial Commit-Metadata Leakage

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1:** Relay v0.1 **MAY** initially accept some Commit-metadata leakage only if that leakage is clearly documented.

### Rationale

Early implementations may not eliminate every metadata side channel, but affected parties and verifiers must be able to understand the privacy exposure rather than encountering an undisclosed limitation.

### Source

- REM-07-404
- `design-notes/07-commit-and-verification-model.md`, Section 58

### Related Invariants

- CI-08
- CI-09
- AI-09
- AI-10

---

# 4. Non-Normative Material Accounting

- `REM-07-402` illustrates that Commit metadata may expose timing, Record counts, Application use, Relationship activity or Repository growth even when content is encrypted.
- `REM-07-403` illustrates possible protections including encrypted Operation details, padding, batched timing, private Witness arrangements and separated streams.

Neither list is exhaustive, and no protection mechanism is selected as mandatory architecture.

---

# 5. Editorial QA

- Covered source: Section 58; `REM-07-402`–`404`.
- Previous endpoint: `REL-COM-170`; current range: `REL-COM-171`.
- All three REM entries are represented or explicitly accounted for.
- The permission remains both provisional to v0.1 and conditioned on clear documentation.
- Leakage examples and mitigation approaches remain non-normative.
- No privacy control, Witness arrangement or stream architecture is selected.

---

# Editorial Review Notes

Part 35 records a narrow, transparent v0.1 accommodation; it does not normalize undocumented leakage or weaken content-encryption requirements.

---

<!-- Part 36 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 36 — Public and Private Commit-Stream Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves future Commit-stream separation options, records the qualified single-history permission for Relay v0.1 and prevents permanent architectural dependence on public observability of all activity.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 59 and verified REM-07 requirements `REM-07-405` through `REM-07-409`.

---

# 3. Requirements

---

## REL-COM-172

### Title

Future Commit-Stream Separation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A future implementation **MAY** separate each of the following into a distinct Commit stream:

- public Repository Commits;
- private Repository Commits; and
- Identity-authority Commits.

### Rationale

Future deployments may need different disclosure and verification treatments for public, private and high-authority state.

### Source

- REM-07-405
- REM-07-406
- REM-07-407
- `design-notes/07-commit-and-verification-model.md`, Section 59

### Related Invariants

- CI-08
- CI-09
- AI-09
- AI-10

---

## REL-COM-173

### Title

Qualified Single Logical v0.1 History

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1:** Relay v0.1 **MAY** use one logical Repository history only while keeping private Operation contents encrypted.

### Rationale

A single logical history can simplify the initial architecture, but it cannot remove the confidentiality boundary around private Operation contents.

### Source

- REM-07-408
- `design-notes/07-commit-and-verification-model.md`, Section 59

### Related Invariants

- CI-08
- CI-09
- AI-09
- AI-10

---

## REL-COM-174

### Title

No Permanent Universal Public Observability

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay architecture **SHOULD NOT** permanently require all Repository activity to be publicly observable.

### Rationale

The protocol must retain room for private activity and future disclosure controls rather than embedding universal public observability as a permanent constraint.

### Source

- REM-07-409
- `design-notes/07-commit-and-verification-model.md`, Section 59

### Related Invariants

- CI-08
- CI-09
- AI-09
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. The future separation permission does not choose a stream topology, access model or migration mechanism.

---

# 5. Editorial QA

- Covered source: Section 59; `REM-07-405`–`409`.
- Previous endpoint: `REL-COM-171`; current range: `REL-COM-172`–`174`.
- All five REM entries are represented.
- Three same-strength future separation permissions are consolidated without selecting separation for v0.1.
- The single-history permission remains provisional and expressly conditioned on encryption of private Operation contents.
- The public-observability boundary retains `SHOULD NOT`.
- No stream architecture or endpoint design is invented.

---

# Editorial Review Notes

Part 36 permits an initially simple logical history without making universal public observability permanent or exposing private Operation contents.

---

<!-- Part 37 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 37 — Verification API Capabilities

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the recommended provider capabilities needed for interoperable verification while leaving exact transport and endpoint design to a later protocol decision.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 60 and verified REM-07 requirements `REM-07-410` through `REM-07-418`.

---

# 3. Requirements

---

## REL-COM-175

### Title

Read Repository Head Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reading the Repository Head.

### Rationale

This capability supports interoperable head discovery without prescribing a transport or endpoint shape.

### Source

- REM-07-410
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-176

### Title

Read Commit Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reading a Commit.

### Rationale

This capability supports interoperable history access without prescribing a transport or endpoint shape.

### Source

- REM-07-411
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-177

### Title

List Post-Head Commits Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to listing Commits after a known Head.

### Rationale

This capability supports interoperable incremental verification without prescribing a transport or endpoint shape.

### Source

- REM-07-412
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-178

### Title

Verify Commit Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to verifying a Commit.

### Rationale

This capability supports interoperable Commit verification without prescribing a transport or endpoint shape.

### Source

- REM-07-413
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-179

### Title

Read Record Proof Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reading a Relay Record proof.

### Rationale

This capability supports interoperable selective verification without prescribing a transport or endpoint shape.

### Source

- REM-07-414
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-180

### Title

Read Checkpoint Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reading a Checkpoint.

### Rationale

This capability supports interoperable snapshot verification without prescribing a transport or endpoint shape.

### Source

- REM-07-415
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-181

### Title

Read Witness Statements Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reading Witness statements.

### Rationale

This capability supports interoperable independent verification evidence without prescribing a transport or endpoint shape.

### Source

- REM-07-416
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-182

### Title

Report Fork Status Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A compliant Provider **SHOULD** expose an operation equivalent to reporting Fork status.

### Rationale

This capability supports interoperable Fork transparency without prescribing a transport or endpoint shape.

### Source

- REM-07-417
- `design-notes/07-commit-and-verification-model.md`, Section 60

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-418` records the unresolved editorial boundary: exact Verification API transport and endpoint design will be defined later. No endpoint path, method, encoding or transport is selected here.

---

# 5. Editorial QA

- Covered source: Section 60; `REM-07-410`–`418`.
- Previous endpoint: `REL-COM-174`; current range: `REL-COM-175`–`182`.
- All nine REM entries are represented or explicitly accounted for.
- Each of the eight recommended capabilities remains independently traceable.
- Every capability retains `SHOULD` and the source phrase “operation equivalent to”.
- Exact transport and endpoint design remains unresolved and non-normative.
- No path, method, encoding, pagination rule or response schema is invented.

---

# Editorial Review Notes

Part 37 establishes a transport-neutral verification capability surface and preserves each operation as a separately auditable recommendation.

---

<!-- Part 38 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 38 — Offline Export Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part makes Repository exports verifiable independently of the former Provider when the verifier possesses the necessary verification material.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 61 and verified REM-07 requirements `REM-07-419` through `REM-07-426`.

---

# 3. Requirements

---

## REL-COM-183

### Title

Provider-Independent Export Verification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Repository export **MUST** be verifiable without contacting the former Provider when the verifier possesses the required verification material.

### Rationale

A user must be able to assess exported state after leaving a Provider rather than depending on the former Provider's continued operation or cooperation.

### Source

- REM-07-419
- `design-notes/07-commit-and-verification-model.md`, Section 61

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-184

### Title

Offline Verification Material Prerequisites

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

For offline export verification, the verifier **MUST** possess:

- the export package;
- the required Identity Documents;
- the required Schemas;
- the required public keys;
- the required revocation information; and
- the required trusted Checkpoints where Checkpoints are used.

### Rationale

Offline verification is possible only when the verifier has the exported data and the historical authority, interpretation and integrity material needed to validate it.

### Source

- REM-07-420
- REM-07-421
- REM-07-422
- REM-07-423
- REM-07-424
- REM-07-425
- `design-notes/07-commit-and-verification-model.md`, Section 61

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12
- AI-10

---

## REL-COM-185

### Title

Offline Verification as Provider-Independence Capability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Commit and Verification Model **MUST** support offline verification as a Provider-independence capability.

### Rationale

Provider replaceability requires verification to survive departure from, or failure of, the former Provider.

### Source

- REM-07-426
- `design-notes/07-commit-and-verification-model.md`, Section 61

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. The prerequisite list does not select packaging, retrieval or trust-distribution mechanisms.

---

# 5. Editorial QA

- Covered source: Section 61; `REM-07-419`–`426`.
- Previous endpoint: `REL-COM-182`; current range: `REL-COM-183`–`185`.
- All eight REM entries are represented.
- Six same-context verification prerequisites are consolidated without weakening `MUST`.
- The “where Checkpoints are used” qualification remains explicit.
- Former-Provider independence remains conditional on possession of required verification material.
- No export format, key-distribution mechanism or Checkpoint requirement is invented.

---

# Editorial Review Notes

Part 38 makes offline verification a concrete portability property while retaining its material prerequisites and conditional Checkpoint scope.

---

<!-- Part 39 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 39 — Independent Verification Tooling

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part establishes support for verification tooling independent of the Repository Provider and connects its output to demonstrable portability.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 62 and verified REM-07 requirements `REM-07-427` through `REM-07-430`.

---

# 3. Requirements

---

## REL-COM-186

### Title

Independent Repository-Verification Tool Support

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** support an independent Repository-verification tool.

### Rationale

Independent tooling reduces reliance on Provider assertions and makes verification results reproducible outside the serving implementation.

### Source

- REM-07-427
- `design-notes/07-commit-and-verification-model.md`, Section 62

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-187

### Title

Verifier Operational Independence

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An independent verification tool **MUST NOT** be operated by the Provider of the Repository being verified.

### Rationale

Operational separation is necessary for the tool to provide evidence independent of the party whose Repository implementation and claims are under examination.

### Source

- REM-07-428
- `design-notes/07-commit-and-verification-model.md`, Section 62

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-10

---

## REL-COM-188

### Title

Portability Assessment Evidence

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

An independent verification tool **SHOULD** provide evidence usable to assess Relay portability.

### Rationale

Portability is stronger when a separate verifier can evaluate the exported Repository rather than relying only on a successful transfer claim.

### Source

- REM-07-430
- `design-notes/07-commit-and-verification-model.md`, Section 62

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

`REM-07-429` illustrates reporting Repository identity, Commit history, current Head, content counts, signature failures, missing Commits, unknown Schemas and detected Forks. It does not define a mandatory report schema or exhaustive field set.

---

# 5. Editorial QA

- Covered source: Section 62; `REM-07-427`–`430`.
- Previous endpoint: `REL-COM-185`; current range: `REL-COM-186`–`188`.
- All four REM entries are represented or explicitly accounted for.
- Tool support and portability evidence retain `SHOULD`.
- Provider operation of a purportedly independent verifier remains prohibited.
- Example report contents remain non-normative.
- No verifier implementation, output schema or certification authority is selected.

---

# Editorial Review Notes

Part 39 distinguishes independently operated verification from Provider self-attestation and keeps report shape open.

---

<!-- Part 40 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 40 — Verification Failure Classes

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part establishes clear, semantically distinct verification failure classes and prevents diagnostic information from being collapsed into a generic invalid-Repository response.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 63 and verified REM-07 requirements `REM-07-431` through `REM-07-440`.

---

# 3. Requirements

---

## REL-COM-189

### Title

Clear Verification-Failure Grouping

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** group verification failures into clear error classes.

### Rationale

Clear grouping supports interoperable diagnostics, remediation and comparison of verifier results.

### Source

- REM-07-431
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-190

### Title

Content Hash Mismatch Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify content that does not match its hash as a Content Hash mismatch failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-432
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-191

### Title

Authority Validity Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify an invalid Signature or Permission Grant as an authority validity failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-433
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-192

### Title

History Continuity Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify missing or inconsistent Commit ancestry as a history continuity failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-434
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-193

### Title

State Integrity Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify resulting state that does not match the declared State Root as a state integrity failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-435
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-194

### Title

Identity Authority Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify a signing key that was not valid for the Relay Identity as an Identity authority failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-436
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-195

### Title

Export Completeness Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify missing required Records, Commits or Blobs as an export completeness failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-437
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-196

### Title

Schema Validity Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify Record content that does not match its declared Schema as a Schema validity failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-438
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-197

### Title

Fork Detection Failure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** classify competing Repository histories as a Fork detection failure rather than as an unrelated failure class.

### Rationale

A stable semantic class makes the failure diagnosable and distinguishable from other verification defects.

### Source

- REM-07-439
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-198

### Title

No Generic Invalid-Repository Collapse

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

A verifier **SHOULD NOT** collapse distinct verification failures into one generic `invalid repository` response.

### Rationale

A generic result hides whether integrity, authority, continuity, state, identity, completeness, Schema or Fork evidence failed.

### Source

- REM-07-440
- `design-notes/07-commit-and-verification-model.md`, Section 63

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. This part defines semantic failure distinctions without selecting error codes or wire serialisation.

---

# 5. Editorial QA

- Covered source: Section 63; `REM-07-431`–`440`.
- Previous endpoint: `REL-COM-188`; current range: `REL-COM-189`–`198`.
- All ten REM entries are represented.
- Each failure class remains independently traceable.
- Classification requirements retain `SHOULD`; generic collapse retains `SHOULD NOT`.
- The defined mappings preserve integrity, authority, continuity, state, identity, completeness, Schema and Fork distinctions.
- No error code, response schema or transport representation is invented.

---

# Editorial Review Notes

Part 40 preserves diagnostic specificity while remaining neutral about serialisation and implementation details.

---

<!-- Part 41 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 41 — Verification Warnings and Result Distinctions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits non-invalidating findings to be reported as warnings and keeps cryptographic failure, incomplete evidence, unsupported interpretation and policy warning semantically distinct.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 64 and verified REM-07 requirements `REM-07-441` through `REM-07-446`.

---

# 3. Requirements

---

## REL-COM-199

### Title

Non-Invalidating Warning Classification

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A verifier **MAY** classify a finding as a warning rather than a verification failure where the finding does not invalidate the verified claim.

### Rationale

Verification results should reflect the consequence of a finding rather than treating every limitation or policy concern as cryptographic invalidity.

### Source

- REM-07-441
- `design-notes/07-commit-and-verification-model.md`, Section 64

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-200

### Title

Cryptographic Failure Distinction

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** distinguish cryptographic failure from the other verification-result categories.

### Rationale

Separate result semantics prevent unlike findings from being treated as equivalent and support proportionate interpretation.

### Source

- REM-07-443
- `design-notes/07-commit-and-verification-model.md`, Section 64

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-201

### Title

Incomplete Evidence Distinction

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** distinguish incomplete evidence from the other verification-result categories.

### Rationale

Separate result semantics prevent unlike findings from being treated as equivalent and support proportionate interpretation.

### Source

- REM-07-444
- `design-notes/07-commit-and-verification-model.md`, Section 64

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-202

### Title

Unsupported Interpretation Distinction

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** distinguish unsupported interpretation from the other verification-result categories.

### Rationale

Separate result semantics prevent unlike findings from being treated as equivalent and support proportionate interpretation.

### Source

- REM-07-445
- `design-notes/07-commit-and-verification-model.md`, Section 64

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-203

### Title

Policy Warning Distinction

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A verifier **SHOULD** distinguish policy warning from the other verification-result categories.

### Rationale

Separate result semantics prevent unlike findings from being treated as equivalent and support proportionate interpretation.

### Source

- REM-07-446
- `design-notes/07-commit-and-verification-model.md`, Section 64

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-442` illustrates warnings for unknown Schemas, unwitnessed historical time, historically valid old algorithms, intentionally omitted Blobs and self-declared Application provenance. The list is non-exhaustive and does not prescribe warning codes.

---

# 5. Editorial QA

- Covered source: Section 64; `REM-07-441`–`446`.
- Previous endpoint: `REL-COM-198`; current range: `REL-COM-199`–`203`.
- All six REM entries are represented or explicitly accounted for.
- Warning treatment remains conditional on the finding not invalidating the verified claim.
- Each result category remains independently traceable at `SHOULD`.
- Warning examples remain non-normative.
- No output schema, severity scale or code serialisation is invented.

---

# Editorial Review Notes

Part 41 prevents warnings and evidence limitations from being silently conflated with cryptographic failure.

---

<!-- Part 42 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 42 — Historical Schema Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part binds historical Record validation to the Schema version applicable at acceptance time, protects historical validity from unintended retroactive change and states the recommended properties that make Schemas independently verifiable.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 65 and verified REM-07 requirements `REM-07-447` through `REM-07-452`.

---

# 3. Requirements

---

## REL-COM-204

### Title

Historical Schema-Version Validation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A verifier **MUST** validate a Relay Record against the Schema version applicable when that Record was accepted.

### Rationale

Historical validity must be evaluated using the interpretation rules in force for the accepted Record rather than only the latest Schema.

### Source

- REM-07-447
- `design-notes/07-commit-and-verification-model.md`, Section 65

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

## REL-COM-205

### Title

No Unspecified Retroactive Schema Invalidation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A later Schema change **MUST NOT** retroactively invalidate a historical Relay Record unless the Schema explicitly defines that behaviour.

### Rationale

Schema evolution must not silently rewrite the validity of accepted history, while preserving an explicitly declared retroactivity rule.

### Source

- REM-07-448
- `design-notes/07-commit-and-verification-model.md`, Section 65

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-206

### Title

Independently Verifiable Schema Properties

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Schema **SHOULD** be:

- versioned;
- integrity-addressed;
- retrievable; and
- attributable to its publisher.

### Rationale

These properties allow a verifier to identify, obtain, authenticate and attribute the exact Schema used for historical validation.

### Source

- REM-07-449
- REM-07-450
- REM-07-451
- REM-07-452
- `design-notes/07-commit-and-verification-model.md`, Section 65

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. The recommended properties do not select a Schema registry, addressing algorithm, retrieval protocol or publisher-identity mechanism.

---

# 5. Editorial QA

- Covered source: Section 65; `REM-07-447`–`452`.
- Previous endpoint: `REL-COM-203`; current range: `REL-COM-204`–`206`.
- All six REM entries are represented.
- Historical validation remains `MUST` and tied to the Schema version applicable at acceptance.
- The retroactivity prohibition preserves the explicit-Schema-definition exception.
- Four same-subject `SHOULD` properties are consolidated without changing their strength.
- No Schema registry, retrieval protocol, integrity algorithm or attribution mechanism is invented.

---

# Editorial Review Notes

Part 42 preserves historical interpretation and controlled Schema evolution while keeping discovery and transport choices open.

---

<!-- Part 43 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 43 — Schema-Publisher Disappearance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves historical Records and their verifiability when a Schema publisher disappears, and prevents an Application from invalidating user Records merely by deleting an online Schema definition.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 66 and verified REM-07 requirements `REM-07-453` through `REM-07-456`.

---

# 3. Requirements

---

## REL-COM-207

### Title

Historical Record Survival After Schema-Publisher Disappearance

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Historical Relay Records **MUST** remain both preservable and verifiable if their Schema publisher disappears.

### Rationale

A user's accepted history cannot depend on the continued operation of an Application or Schema publisher.

### Source

- REM-07-453
- REM-07-454
- `design-notes/07-commit-and-verification-model.md`, Section 66

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- CI-12

---

## REL-COM-208

### Title

Durable Schema Evidence in Exports

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Repository export **SHOULD** include at least one of:

- the applicable Schema;
- a verifiable copy of the applicable Schema; or
- a stable integrity-addressed reference to the applicable Schema.

### Rationale

Portable verification requires durable access to the interpretation material used by historical Records, while allowing equivalent forms of Schema evidence.

### Source

- REM-07-455
- `design-notes/07-commit-and-verification-model.md`, Section 66

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- CI-12

---

## REL-COM-209

### Title

No Record Invalidation by Online Schema Deletion

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

An Application **SHOULD NOT** be able to invalidate user Relay Records by deleting its online Schema definition.

### Rationale

Application-controlled online availability must not become unilateral control over the validity of user history.

### Source

- REM-07-456
- `design-notes/07-commit-and-verification-model.md`, Section 66

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. The alternative forms of Schema evidence are normative options and do not select a Schema registry or retrieval mechanism.

---

# 5. Editorial QA

- Covered source: Section 66; `REM-07-453`–`456`.
- Previous endpoint: `REL-COM-206`; current range: `REL-COM-207`–`209`.
- All four REM entries are represented.
- Preservation and verifiability remain co-equal `MUST` outcomes.
- Export evidence retains three alternatives rather than becoming a cumulative requirement.
- Application deletion retains `SHOULD NOT`.
- No Schema registry, persistence service or retrieval protocol is invented.

---

# Editorial Review Notes

Part 43 prevents disappearance or deletion of an online Schema source from erasing the durability or verifiability of accepted user history.

---

<!-- Part 44 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 44 — Blob Integrity Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Blob-integrity verification controls and keeps cryptographic integrity distinct from claims about content safety, malware or content policy.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 67 and verified REM-07 requirements `REM-07-457` through `REM-07-464`.

---

# 3. Requirements

---

## REL-COM-210

### Title

Blob Content-Hash Recalculation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A verifier **MUST** recalculate a Blob's Content Hash when cryptographically verifying the Blob.

### Rationale

Independent recalculation establishes whether the Blob bytes match their asserted integrity identifier.

### Source

- REM-07-457
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-211

### Title

Blob Hash-Algorithm Confirmation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Blob verifier **SHOULD** confirm the hash algorithm.

### Rationale

This confirmation preserves the corresponding integrity or reference evidence as an independently auditable Blob-verification control.

### Source

- REM-07-458
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-212

### Title

Blob Byte-Length Confirmation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Blob verifier **SHOULD** confirm the Blob byte length.

### Rationale

This confirmation preserves the corresponding integrity or reference evidence as an independently auditable Blob-verification control.

### Source

- REM-07-459
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-213

### Title

Declared Blob Media-Type Confirmation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Blob verifier **SHOULD** confirm the Blob media type where declared.

### Rationale

This confirmation preserves the corresponding integrity or reference evidence as an independently auditable Blob-verification control.

### Source

- REM-07-460
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-214

### Title

Blob Content-Hash Confirmation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Blob verifier **SHOULD** confirm the Blob Content Hash.

### Rationale

This confirmation preserves the corresponding integrity or reference evidence as an independently auditable Blob-verification control.

### Source

- REM-07-461
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-215

### Title

Blob Record-Reference Confirmation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Blob verifier **SHOULD** confirm the Relay Record references to the Blob.

### Rationale

This confirmation preserves the corresponding integrity or reference evidence as an independently auditable Blob-verification control.

### Source

- REM-07-462
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-216

### Title

No Media-Type Safety Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A verifier **MUST NOT** represent a declared Blob media type alone as proof of content safety.

### Rationale

Media-type metadata describes an asserted format; it does not demonstrate that the content is safe to process or consume.

### Source

- REM-07-463
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-217

### Title

Blob Integrity Separate from Malware and Policy Checks

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** distinguish Blob-integrity verification from malware and content-policy checks.

### Rationale

A Blob can match its expected hash while remaining unsafe or contrary to policy; these outcomes require separate semantics.

### Source

- REM-07-464
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. This part does not prescribe malware engines, content-policy rules or media-sniffing behaviour.

---

# 5. Editorial QA

- Covered source: Section 67; `REM-07-457`–`464`.
- Previous endpoint: `REL-COM-209`; current range: `REL-COM-210`–`217`.
- All eight REM entries are represented.
- Each recommended Blob confirmation remains independently traceable.
- The media-type confirmation preserves the “where declared” qualification.
- Hash recalculation remains `MUST`; media type alone remains insufficient for safety claims.
- Integrity, malware and policy checks remain distinct.
- No scanning or content-policy mechanism is invented.

---

# Editorial Review Notes

Part 44 defines what Blob integrity establishes and, equally importantly, what it does not establish.

---

<!-- Part 45 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 45 — Encrypted-Blob Hash Semantics

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft — Open Design Issue Preserved

---

# 1. Purpose

This part records the mandatory need to define encrypted-Blob hash semantics while preserving the unresolved choice between plaintext, ciphertext and dual identity.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 68 and verified REM-07 requirements `REM-07-465` through `REM-07-469`.

---

# 3. Requirements

---

## REL-COM-218

### Title

Encrypted-Blob Permanent-Hash Semantics

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Unresolved design requirement:** the Relay Protocol **MUST** define whether an encrypted Blob's permanent hash applies to plaintext, ciphertext or both.

### Rationale

Verification, equality disclosure, re-encryption and storage identity cannot be implemented interoperably until the hash target is explicitly defined.

### Source

- REM-07-465
- REM-07-469
- `design-notes/07-commit-and-verification-model.md`, Section 68

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-219

### Title

Separate Plaintext and Ciphertext Identifiers

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Unresolved design space:** Relay **MAY** define separate identifiers for plaintext content identity and ciphertext storage identity.

### Rationale

Separate identifiers are a permitted approach to distinguish stable content identity from the representation that may change when encrypted content is re-encrypted.

### Source

- REM-07-467
- `design-notes/07-commit-and-verification-model.md`, Section 68

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

- `REM-07-466` records non-normative trade-offs: plaintext hashing improves content identity but may disclose equality; ciphertext hashing preserves storage confidentiality but changes on re-encryption.
- `REM-07-468` gives `plaintextContentHash` and `ciphertextStorageHash` only as illustrative field names.
- `REM-07-469` remains an explicit Open Question. No plaintext, ciphertext or dual-hash design is selected.

---

# 5. Editorial QA

- Covered source: Section 68; `REM-07-465`–`469`.
- Previous endpoint: `REL-COM-217`; current range: `REL-COM-218`–`219`.
- All five REM entries are represented or explicitly accounted for.
- The protocol-level obligation to define semantics retains `MUST`.
- Separate identifiers remain a `MAY`, not a selected solution.
- Trade-offs and example field names remain non-normative.
- The open question and unresolved status are visible in metadata, statements and accounting.
- No encrypted-Blob identity design is invented.

---

# Editorial Review Notes

Part 45 catalogues the obligation and permitted design space without resolving the founder-level encrypted-Blob hash choice.

---

<!-- Part 46 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 46 — Verification During Migration

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the Destination Provider's mandatory pre-activation verification set and prohibits activation after a critical verification failure.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 69 and verified REM-07 requirements `REM-07-470` through `REM-07-480`.

---

# 3. Requirements

---

## REL-COM-220

### Title

Export Manifest Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the export manifest.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-470
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-221

### Title

Identity Document Chain Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the Identity Document chain.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-471
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-222

### Title

Genesis Commit Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the Genesis Commit.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-472
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-223

### Title

Commit Ancestry Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify Commit ancestry.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-473
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-224

### Title

Migration Signature Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify all applicable signatures.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-474
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-225

### Title

Resulting Repository State Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the resulting Repository state.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-475
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-226

### Title

Migrated Record Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the migrated Relay Records.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-476
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-227

### Title

Migrated Tombstone Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the migrated tombstones.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-477
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-228

### Title

Migrated Blob Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the migrated Blobs.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-478
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-229

### Title

Final Repository Head Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Before migration activation, the Destination Provider **MUST** verify the final Repository Head.

### Rationale

This check contributes independently traceable evidence that the migrated Repository is complete, continuous, authorised and internally consistent before it becomes active.

### Source

- REM-07-479
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-230

### Title

Critical Verification Failure Activation Gate

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Migration activation **MUST NOT** occur if critical verification fails.

### Rationale

A Destination Provider cannot safely activate state whose critical integrity, authority, continuity or completeness checks have failed.

### Source

- REM-07-480
- `design-notes/07-commit-and-verification-model.md`, Section 69

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. This part does not define verification order, error serialisation or the complete taxonomy of critical failures.

---

# 5. Editorial QA

- Covered source: Section 69; `REM-07-470`–`480`.
- Previous endpoint: `REL-COM-219`; current range: `REL-COM-220`–`230`.
- All eleven REM entries are represented.
- All ten Destination Provider checks remain independently traceable and retain `MUST`.
- Every check remains explicitly pre-activation.
- The critical-failure gate remains `MUST NOT`.
- No check is reduced to a recommendation or inferred as optional.
- No verification order, failure code or activation workflow is invented.

---

# Editorial Review Notes

Part 46 makes verified migration state a prerequisite for activation and preserves each destination-side check as a separately auditable obligation.

---

<!-- Part 47 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 47 — Source and Destination Migration Comparison

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines recommended cross-Provider comparison values and establishes that cryptographic roots provide stronger migration evidence than count equality alone.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 70 and verified REM-07 requirements `REM-07-481` through `REM-07-487`.

---

# 3. Requirements

---

## REL-COM-231

### Title

Repository Identifier Comparison

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Before migration activation, the Source and Destination Providers **SHOULD** report the same Repository Identifier.

### Rationale

Agreement supplies independently traceable cross-Provider evidence that the Destination represents the intended migrated Repository state.

### Source

- REM-07-481
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-232

### Title

Final Repository Head Comparison

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Before migration activation, the Source and Destination Providers **SHOULD** report the same final Repository Head.

### Rationale

Agreement supplies independently traceable cross-Provider evidence that the Destination represents the intended migrated Repository state.

### Source

- REM-07-482
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-233

### Title

Repository State Root Comparison

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Before migration activation, the Source and Destination Providers **SHOULD** report the same Repository State Root.

### Rationale

Agreement supplies independently traceable cross-Provider evidence that the Destination represents the intended migrated Repository state.

### Source

- REM-07-483
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-234

### Title

Record Count Comparison

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Before migration activation, the Source and Destination Providers **SHOULD** report the same Record count.

### Rationale

Agreement supplies independently traceable cross-Provider evidence that the Destination represents the intended migrated Repository state.

### Source

- REM-07-484
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-235

### Title

Blob Manifest Root Comparison

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Before migration activation, the Source and Destination Providers **SHOULD** report the same Blob manifest root.

### Rationale

Agreement supplies independently traceable cross-Provider evidence that the Destination represents the intended migrated Repository state.

### Source

- REM-07-485
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-236

### Title

Count Equality Is Not Sufficient Migration Proof

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat equal Record or Blob counts alone as sufficient proof of migrated-state equality.

### Rationale

Equal counts can conceal missing, substituted or altered content and therefore cannot establish state equality without stronger integrity evidence.

### Source

- REM-07-486
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-237

### Title

Cryptographic Roots as Stronger Migration Evidence

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Migration comparison **SHOULD** use cryptographic roots as stronger evidence than count equality.

### Rationale

State and manifest roots bind the compared content more strongly than aggregate counts and better expose altered or substituted state.

### Source

- REM-07-487
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. This part does not define comparison transport, reporting format or a new root-construction algorithm.

---

# 5. Editorial QA

- Covered source: Section 70; `REM-07-481`–`487`.
- Previous endpoint: `REL-COM-230`; current range: `REL-COM-231`–`237`.
- All seven REM entries are represented.
- All five cross-Provider values remain independently traceable and retain `SHOULD`.
- Count equality remains expressly insufficient at `MUST NOT`.
- Cryptographic roots remain recommended as stronger evidence, not described as the only comparison.
- No comparison API, report schema or root algorithm is invented.

---

# Editorial Review Notes

Part 47 preserves cross-Provider consistency checks while preventing aggregate counts from being mistaken for cryptographic equality.

---

<!-- Part 48 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 48 — Verification Receipt Semantics

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits signed verification receipts, requires them to bind a result to the performed check and prevents them from being represented as eternal guarantees of Repository truth.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 71 and verified REM-07 requirements `REM-07-488` through `REM-07-491`.

---

# 3. Requirements

---

## REL-COM-238

### Title

Signed Verification Receipt

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A verification process **MAY** produce a signed verification receipt.

### Rationale

A signed receipt can make the verifier's result portable and attributable without making receipts mandatory for every verification.

### Source

- REM-07-488
- `design-notes/07-commit-and-verification-model.md`, Section 71

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-239

### Title

Receipt Binding to Performed Check

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A verification receipt **MUST** identify or otherwise bind the verification result to what was checked.

### Rationale

A result has evidentiary meaning only when its scope and verified subject can be determined.

### Source

- REM-07-490
- `design-notes/07-commit-and-verification-model.md`, Section 71

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-240

### Title

No Eternal-Truth Receipt Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** represent a verification receipt as an eternal guarantee of Repository truth.

### Rationale

A receipt records a bounded verification event and cannot guarantee all future state, evidence or external facts.

### Source

- REM-07-491
- `design-notes/07-commit-and-verification-model.md`, Section 71

### Related Invariants

- CI-08
- CI-09
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-489` illustrates receipt fields for Repository, verified Head, verified State Root, mode, time, verifier, result and signature. It does not define a canonical receipt schema.

---

# 5. Editorial QA

- Covered source: Section 71; `REM-07-488`–`491`.
- Previous endpoint: `REL-COM-237`; current range: `REL-COM-238`–`240`.
- All four REM entries are represented or explicitly accounted for.
- Receipt production remains optional.
- Scope binding remains mandatory.
- The “not an eternal guarantee” boundary remains an explicit prohibition.
- Example JSON fields remain non-normative; no receipt schema is invented.

---

# Editorial Review Notes

Part 48 supports portable verification evidence while preserving its temporal and evidentiary limits.

---

<!-- Part 49 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 49 — Optional External Checkpoint Anchoring

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits external checkpoint anchoring while keeping it optional and preserving infrastructure neutrality.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 72 and verified REM-07 requirements `REM-07-492` through `REM-07-495`.

---

# 3. Requirements

---

## REL-COM-241

### Title

External Checkpoint Anchoring Permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository **MAY** anchor a Checkpoint in an external system.

### Rationale

External anchoring can add independent timestamp or publication evidence without becoming a baseline dependency.

### Source

- REM-07-492
- `design-notes/07-commit-and-verification-model.md`, Section 72

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-242

### Title

No Mandatory External Anchoring

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay implementations and Repository controllers **MUST NOT** be required to use external Checkpoint anchoring.

### Rationale

External anchoring is an optional strengthening mechanism, not a prerequisite for Relay participation or Repository control.

### Source

- REM-07-494
- `design-notes/07-commit-and-verification-model.md`, Section 72

### Related Invariants

- CI-08
- CI-09
- CI-11

---

## REL-COM-243

### Title

External Anchoring Infrastructure Neutrality

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require one specific external anchoring infrastructure.

### Rationale

Infrastructure neutrality avoids protocol dependence on a single external operator, technology or governance system.

### Source

- REM-07-495
- `design-notes/07-commit-and-verification-model.md`, Section 72

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-493` lists public transparency logs, trusted timestamp services, institutional archives, distributed ledgers and public blockchains as examples only. No option is selected or privileged.

---

# 5. Editorial QA

- Covered source: Section 72; `REM-07-492`–`495`.
- Previous endpoint: `REL-COM-240`; current range: `REL-COM-241`–`243`.
- All four REM entries are represented or explicitly accounted for.
- Anchoring remains `MAY`.
- Mandatory use and single-infrastructure dependence remain prohibited.
- Infrastructure examples remain non-normative.
- No anchoring provider, ledger or timestamp service is selected.

---

# Editorial Review Notes

Part 49 permits stronger external evidence without turning Relay into a blockchain- or infrastructure-dependent protocol.

---

<!-- Part 50 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 50 — Transparency Log Scope

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits append-only public logging of selected verification and identity evidence while preserving data minimisation for Record contents.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 73 and verified REM-07 requirements `REM-07-496` through `REM-07-498`.

---

# 3. Requirements

---

## REL-COM-244

### Title

Transparency Log Recording Permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Transparency Log **MAY** record Repository Checkpoints or Identity Document updates in an append-only public structure.

### Rationale

Public append-only evidence can support independent detection of inconsistent published history without requiring all Repository data to be public.

### Source

- REM-07-496
- `design-notes/07-commit-and-verification-model.md`, Section 73

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-245

### Title

Record Contents Not Required in Transparency Log

**Level:** Architectural

**Normative Keyword:** **NOT REQUIRED**

### Statement

A Transparency Log is **NOT REQUIRED** to contain Relay Record contents.

### Rationale

Checkpoint and authority evidence can be made transparent without publishing the underlying user content.

### Source

- REM-07-498
- `design-notes/07-commit-and-verification-model.md`, Section 73

### Related Invariants

- CI-08
- CI-09
- AI-09
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-497` records non-normative security analysis that a Transparency Log can help detect hidden rewrites, inconsistent Identity Documents, Provider equivocation and backdated changes. These benefits are not guaranteed outcomes.

---

# 5. Editorial QA

- Covered source: Section 73; `REM-07-496`–`498`.
- Previous endpoint: `REL-COM-243`; current range: `REL-COM-244`–`245`.
- All three REM entries are represented or explicitly accounted for.
- Transparency Log use remains optional.
- Record contents remain not required.
- Detection benefits remain non-normative analysis rather than guaranteed properties.
- No Transparency Log implementation, operator or data schema is selected.

---

# Editorial Review Notes

Part 50 preserves a data-minimised transparency option without requiring publication of Relay Record content.

---

<!-- Part 51 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 51 — Repository-Local Authority and Consensus Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part keeps ordinary Repository history under Repository-specific authority, rejects global consensus for every event and limits any consensus need to narrow authority and continuity questions.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 74 and verified REM-07 requirements `REM-07-499` through `REM-07-502`.

---

# 3. Requirements

---

## REL-COM-246

### Title

Repository-Specific History Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Repository history **MUST** remain controlled according to the authority applicable to that individual Repository rather than by global transaction consensus.

### Rationale

Relay models independently controlled histories, not one globally ordered transaction system.

### Source

- REM-07-499
- `design-notes/07-commit-and-verification-model.md`, Section 74

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-10

---

## REL-COM-247

### Title

No Global Consensus for Ordinary Repository Events

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require global network consensus for every post, update or private Relay Record.

### Rationale

Ordinary Repository events do not require worldwide agreement and may include private state unsuitable for global publication.

### Source

- REM-07-500
- `design-notes/07-commit-and-verification-model.md`, Section 74

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-09

---

## REL-COM-248

### Title

Narrow Consensus Scope

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Any consensus requirement in this model **MUST** be limited to authority or continuity questions such as:

- which Identity authority is valid;
- which Repository Head the controller recognises; or
- whether a migration cutover occurred.

### Rationale

Only questions that determine legitimate authority or continuity need shared resolution in this model.

### Source

- REM-07-501
- `design-notes/07-commit-and-verification-model.md`, Section 74

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-249

### Title

Signed Authority as Consensus Alternative

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** resolve scoped Identity-authority, Repository-Head and migration-cutover questions through signed Identity authority instead of global network consensus.

### Rationale

Signed authority can provide attributable resolution for the narrow questions that affect Repository legitimacy and continuity.

### Source

- REM-07-502
- `design-notes/07-commit-and-verification-model.md`, Section 74

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

The examples under the narrow-consensus requirement illustrate its permitted scope; they do not introduce a global consensus mechanism or an exhaustive authority-resolution protocol.

---

# 5. Editorial QA

- Covered source: Section 74; `REM-07-499`–`502`.
- Previous endpoint: `REL-COM-245`; current range: `REL-COM-246`–`249`.
- All four REM entries are represented.
- Repository-specific authority remains mandatory.
- Global consensus for ordinary events remains prohibited.
- Any consensus need remains limited to authority or continuity.
- Signed Identity authority remains a permitted alternative, not a mandatory mechanism.
- No consensus protocol or network is invented.

---

# Editorial Review Notes

Part 51 makes global consensus unnecessary for ordinary Relay activity while retaining a narrow path for resolving authority and continuity.

---

<!-- Part 52 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 52 — Provider-Trust Reduction Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part states the bounded protection supplied by cryptographic verification: it reduces but does not eliminate Provider trust, primarily protects integrity and continuity, and requires additional safeguards for availability and privacy.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 75 and verified REM-07 requirements `REM-07-503` through `REM-07-511`.

---

# 3. Requirements

---

## REL-COM-250

### Title

No Elimination-of-Provider-Trust Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** represent the Commit and Verification Model as eliminating all trust in a Provider.

### Rationale

Cryptographic evidence constrains undetected misconduct but cannot ensure service availability, policy fairness, deletion of every copy or truthful legal conduct.

### Source

- REM-07-503
- `design-notes/07-commit-and-verification-model.md`, Section 75

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-10

---

## REL-COM-251

### Title

Bounded Cryptographic Protection Description

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** describe cryptographic verification primarily as protection against undetected alteration and false continuity claims.

### Rationale

This wording accurately bounds the guarantee and prevents integrity evidence from being presented as a complete solution to all Provider risks.

### Source

- REM-07-510
- `design-notes/07-commit-and-verification-model.md`, Section 75

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-252

### Title

Additional Availability and Privacy Safeguards

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** use safeguards beyond cryptographic verification to address availability and privacy.

### Rationale

Integrity and continuity evidence cannot by itself prevent service refusal, loss, censorship, unauthorised retention or privacy exposure.

### Source

- REM-07-511
- `design-notes/07-commit-and-verification-model.md`, Section 75

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-09
- AI-10

---

# 4. Non-Normative Material Accounting

The following remain non-normative residual-risk statements rather than protocol permissions:

- `REM-07-504`: a Provider may refuse service;
- `REM-07-505`: a Provider may delay writes;
- `REM-07-506`: a Provider may censor Records under its policy;
- `REM-07-507`: a Provider may lose unreplicated data;
- `REM-07-508`: a Provider may retain unauthorised copies; and
- `REM-07-509`: a Provider may misrepresent legal compliance.

These statements do not grant protocol permission for misconduct.

---

# 5. Editorial QA

- Covered source: Section 75; `REM-07-503`–`511`.
- Previous endpoint: `REL-COM-249`; current range: `REL-COM-250`–`252`.
- All nine REM entries are represented or explicitly accounted for.
- Provider-trust elimination remains a prohibited claim.
- Protection remains qualified as primarily addressing undetected alteration and false continuity.
- Availability and privacy retain an explicit additional-safeguards requirement.
- Each residual Provider risk remains non-normative analysis, not an invented permission.
- No availability or privacy mechanism is selected.

---

# Editorial Review Notes

Part 52 accurately limits the security claim of cryptographic verification and keeps operational, privacy and legal risks visible.

---

<!-- Part 53 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 53 — Local-First Commit Compatibility

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits future local Commit creation without requiring local-first operation in Relay v0.1, while preserving forward compatibility in the v0.1 Commit format.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 76 and verified REM-07 requirements `REM-07-512` through `REM-07-516`.

---

# 3. Requirements

---

## REL-COM-253

### Title

Future Local Commit Creation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A future Relay client **MAY** create Relay Commits locally before synchronising them with a Provider.

### Rationale

The architecture may support offline and user-controlled creation without imposing that capability on the initial version.

### Source

- REM-07-512
- `design-notes/07-commit-and-verification-model.md`, Section 76

### Related Invariants

- CI-08
- CI-09
- CI-11

---

## REL-COM-254

### Title

No Required Local-First Operation in v0.1

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay v0.1 **SHOULD NOT** require local-first operation.

### Rationale

The initial protocol can remain implementable without solving every local conflict, key-storage and multi-device synchronisation concern.

### Source

- REM-07-515
- `design-notes/07-commit-and-verification-model.md`, Section 76

### Related Invariants

- CI-08
- CI-09
- CI-11

---

## REL-COM-255

### Title

v0.1 Commit Format Local-First Compatibility

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

The Relay v0.1 Commit format **SHOULD NOT** prevent future local-first operation.

### Rationale

Avoiding a format-level barrier preserves an evolutionary path to offline and direct user-signed Commit creation.

### Source

- REM-07-516
- `design-notes/07-commit-and-verification-model.md`, Section 76

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-07-513` records possible benefits: offline use, direct user signing, reduced Provider authority and local backup.
- `REM-07-514` records challenges: conflict handling, key storage, multi-device synchronisation and stale Repository Heads.

Both lists remain non-normative design analysis.

---

# 5. Editorial QA

- Covered source: Section 76; `REM-07-512`–`516`.
- Previous endpoint: `REL-COM-252`; current range: `REL-COM-253`–`255`.
- All five REM entries are represented or explicitly accounted for.
- Local creation remains a future `MAY`.
- v0.1 local-first operation remains not required.
- Format forward compatibility remains `SHOULD NOT prevent`.
- Benefits and challenges remain non-normative.
- No synchronisation or conflict algorithm is selected.

---

# Editorial Review Notes

Part 53 keeps Relay v0.1 implementable while protecting the future local-first design path.

---

<!-- Part 54 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 54 — Multi-Device Commit Submission

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits multi-device submission and device-specific authority controls while retaining one canonical Commit sequence and current-Head concurrency resolution.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 77 and verified REM-07 requirements `REM-07-517` through `REM-07-523`.

---

# 3. Requirements

---

## REL-COM-256

### Title

Multiple Device Operation Submission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Multiple devices **MAY** submit operations to a Relay Repository.

### Rationale

Repository use may span several authorised devices without granting each device an independent history.

### Source

- REM-07-517
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- CI-11

---

## REL-COM-257

### Title

Device-Specific Authentication Credential

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Each submitting device **MAY** have its own authentication credential.

### Rationale

Independent device authority and lifecycle controls can reduce shared-credential risk without making one device model mandatory.

### Source

- REM-07-518
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-258

### Title

Delegated Device Key

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Each submitting device **MAY** have a delegated device key.

### Rationale

Independent device authority and lifecycle controls can reduce shared-credential risk without making one device model mandatory.

### Source

- REM-07-519
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-259

### Title

Limited Device Authority Scopes

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Each submitting device **MAY** be restricted to limited authority scopes.

### Rationale

Independent device authority and lifecycle controls can reduce shared-credential risk without making one device model mandatory.

### Source

- REM-07-520
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-260

### Title

Independent Device Revocation State

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Each submitting device **MAY** have an independently represented revocation state.

### Rationale

Independent device authority and lifecycle controls can reduce shared-credential risk without making one device model mandatory.

### Source

- REM-07-521
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-261

### Title

Single Canonical Multi-Device Commit Sequence

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A multi-device Relay Repository **MUST** maintain one canonical Commit sequence.

### Rationale

Multiple submitters must not create competing canonical histories for the same Repository.

### Source

- REM-07-522
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-262

### Title

Concurrent Submission Resolution Against Current Head

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Concurrent Repository-operation submissions **MUST** be resolved against the current Repository Head.

### Rationale

Resolution against the current Head preserves ancestry and prevents stale concurrent submissions from silently bypassing canonical ordering.

### Source

- REM-07-523
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. Device-specific controls remain optional and do not define a credential or revocation format.

---

# 5. Editorial QA

- Covered source: Section 77; `REM-07-517`–`523`.
- Previous endpoint: `REL-COM-255`; current range: `REL-COM-256`–`262`.
- All seven REM entries are represented.
- Device credentials, delegated keys, scopes and revocation state remain separate optional controls.
- One canonical sequence and current-Head resolution retain `MUST`.
- No device credential, delegation or conflict-resolution mechanism is invented.

---

# Editorial Review Notes

Part 54 permits device diversity without fragmenting the Repository's canonical history.

---

<!-- Part 55 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 55 — Multi-Party Commit Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits organisational multi-approval policies and several evidence forms while requiring the satisfied authority rule to remain identifiable.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 78 and verified REM-07 requirements `REM-07-524` through `REM-07-529`.

---

# 3. Requirements

---

## REL-COM-263

### Title

Multiple Approvals for Specified Commit Types

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An organisation **MAY** require multiple approvals for specified Relay Commit types.

### Rationale

Organisational authority may require collective approval for actions with elevated consequences.

### Source

- REM-07-524
- `design-notes/07-commit-and-verification-model.md`, Section 78

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-264

### Title

Multiple Commit Signatures

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Commit **MAY** contain multiple signatures as evidence of multi-party approval.

### Rationale

This evidence form can demonstrate satisfaction of organisational authority without being selected as the sole multi-party mechanism.

### Source

- REM-07-526
- `design-notes/07-commit-and-verification-model.md`, Section 78

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-265

### Title

Threshold-Signature Proof

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Commit **MAY** contain a threshold-signature proof as evidence of multi-party approval.

### Rationale

This evidence form can demonstrate satisfaction of organisational authority without being selected as the sole multi-party mechanism.

### Source

- REM-07-527
- `design-notes/07-commit-and-verification-model.md`, Section 78

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-266

### Title

Completed Approval-Record Reference

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Commit **MAY** contain a reference to a completed approval record as evidence of multi-party approval.

### Rationale

This evidence form can demonstrate satisfaction of organisational authority without being selected as the sole multi-party mechanism.

### Source

- REM-07-528
- `design-notes/07-commit-and-verification-model.md`, Section 78

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-267

### Title

Satisfied Multi-Party Authority Rule Identification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Protocol **MUST** identify which authority rule a multi-party Commit satisfied.

### Rationale

A verifier must be able to connect approval evidence to the governing authority rule rather than infer validity from signatures alone.

### Source

- REM-07-529
- `design-notes/07-commit-and-verification-model.md`, Section 78

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-525` illustrates a two-director approval rule for Repository migration. It does not establish a default threshold or mandatory organisational policy.

---

# 5. Editorial QA

- Covered source: Section 78; `REM-07-524`–`529`.
- Previous endpoint: `REL-COM-262`; current range: `REL-COM-263`–`267`.
- All six REM entries are represented or explicitly accounted for.
- Multi-approval policy and all three evidence forms remain optional.
- Each evidence form remains independently traceable.
- Authority-rule identification retains `MUST`.
- The two-director example remains non-normative.
- No signature or threshold mechanism is selected.

---

# Editorial Review Notes

Part 55 permits several multi-party evidence forms while keeping their governing authority rule explicit and verifiable.

---

<!-- Part 56 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 56 — High-Authority Commit Classification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part recommends special classification for Commit types exercising elevated Repository authority and permits stronger authority requirements than for ordinary content Commits.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 79 and verified REM-07 requirements `REM-07-530` through `REM-07-532`.

---

# 3. Requirements

---

## REL-COM-268

### Title

Special Classification of Elevated-Authority Commits

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** specially classify Commit types that exercise elevated Repository authority.

### Rationale

Explicit classification helps implementations and verifiers apply appropriate authority and review controls to consequential Repository actions.

### Source

- REM-07-530
- `design-notes/07-commit-and-verification-model.md`, Section 79

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-269

### Title

Stronger Authority for High-Authority Commits

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A specially classified high-authority Commit **MAY** require stronger authority than an ordinary content Commit.

### Rationale

Actions affecting Repository origin, recovery, migration, keys or termination may justify stronger authorisation than routine content changes.

### Source

- REM-07-532
- `design-notes/07-commit-and-verification-model.md`, Section 79

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-531` illustrates possible high-authority types: `repository-genesis`, `fork-resolution`, `recovery`, `migration-cutover`, `repository-key-delegation`, `repository-key-revocation` and `repository-termination`. The list is not a closed canonical enumeration.

---

# 5. Editorial QA

- Covered source: Section 79; `REM-07-530`–`532`.
- Previous endpoint: `REL-COM-267`; current range: `REL-COM-268`–`269`.
- All three REM entries are represented or explicitly accounted for.
- Special classification retains `SHOULD`.
- Stronger authority remains `MAY`.
- Example type names remain non-normative and non-exhaustive.
- No authority threshold or canonical type registry is invented.

---

# Editorial Review Notes

Part 56 exposes elevated authority as a distinct verification concern without prematurely fixing the type taxonomy or threshold rules.

---

<!-- Part 57 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 57 — Recovery Commit Requirements

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits a Recovery Commit to establish new canonical state after compromise or Provider failure, recommends traceable recovery metadata and requires transparency about lost or rejected history.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 80 and verified REM-07 requirements `REM-07-533` through `REM-07-541`.

---

# 3. Requirements

---

## REL-COM-270

### Title

Recovery Commit Establishes New Canonical State

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Recovery Commit **MAY** establish a new canonical Repository state after compromise or Provider failure.

### Rationale

Recovery needs an attributable protocol transition when prior canonical operation can no longer be trusted or continued.

### Source

- REM-07-533
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-271

### Title

Recovery Commit Identifies Trusted Prior Checkpoint

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the trusted prior Checkpoint.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-534
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-272

### Title

Recovery Commit Identifies Recovered Repository Head

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the recovered Repository Head.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-535
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-273

### Title

Recovery Commit Identifies Missing or Invalidated Commits

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify missing or invalidated Relay Commits.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-536
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-274

### Title

Recovery Commit Identifies New Recovery Keys

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the new keys established by recovery.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-537
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-275

### Title

Recovery Commit Identifies Recovery Authority

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the authority under which recovery occurred.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-538
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-276

### Title

Recovery Commit Identifies Recovery Reason

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the reason for recovery.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-539
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-277

### Title

Recovery Commit Identifies Resulting Repository State

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the resulting Repository state.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-540
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-278

### Title

Transparency About Lost or Rejected History

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Recovery **MUST** preserve transparency about any lost or rejected Repository history.

### Rationale

Recovery cannot become a mechanism for silently erasing evidence of gaps, compromise or rejected canonical history.

### Source

- REM-07-541
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. Recommended metadata does not prescribe a Recovery Commit serialisation or recovery authority mechanism.

---

# 5. Editorial QA

- Covered source: Section 80; `REM-07-533`–`541`.
- Previous endpoint: `REL-COM-269`; current range: `REL-COM-270`–`278`.
- All nine REM entries are represented.
- Recovery state establishment remains `MAY`.
- All seven metadata recommendations remain independently traceable at `SHOULD`.
- Lost or rejected history transparency retains `MUST`.
- No recovery workflow, authority mechanism or serialisation is invented.

---

# Editorial Review Notes

Part 57 permits canonical recovery while preventing the recovery event from concealing damaged, missing or rejected history.

---

<!-- Part 58 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 58 — Repository Termination Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part recommends a high-authority final termination event, permits explicit terminal-state indications and prohibits reassignment of a terminated Repository Identifier to a different Identity.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 81 and verified REM-07 requirements `REM-07-542` through `REM-07-549`.

---

# 3. Requirements

---

## REL-COM-279

### Title

High-Authority Repository Termination Event

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Repository termination **SHOULD** be represented by a high-authority final Relay Commit or Identity event.

### Rationale

A consequential terminal transition should be attributable, final and distinguishable from ordinary content activity.

### Source

- REM-07-542
- `design-notes/07-commit-and-verification-model.md`, Section 81

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-280

### Title

Termination Event Indicates Archived Status

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository-termination Commit or Identity event **MAY** indicate that the Repository is archived.

### Rationale

This optional indication can make the Repository's terminal status and remaining verification boundary explicit.

### Source

- REM-07-543
- `design-notes/07-commit-and-verification-model.md`, Section 81

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-281

### Title

Termination Event Indicates Erased Status

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository-termination Commit or Identity event **MAY** indicate that the Repository is erased.

### Rationale

This optional indication can make the Repository's terminal status and remaining verification boundary explicit.

### Source

- REM-07-544
- `design-notes/07-commit-and-verification-model.md`, Section 81

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-282

### Title

Termination Event Indicates Identity Termination

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository-termination Commit or Identity event **MAY** indicate that the associated Identity is terminated.

### Rationale

This optional indication can make the Repository's terminal status and remaining verification boundary explicit.

### Source

- REM-07-545
- `design-notes/07-commit-and-verification-model.md`, Section 81

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-283

### Title

Termination Event Indicates Final Repository Head

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository-termination Commit or Identity event **MAY** indicate the final Repository Head.

### Rationale

This optional indication can make the Repository's terminal status and remaining verification boundary explicit.

### Source

- REM-07-546
- `design-notes/07-commit-and-verification-model.md`, Section 81

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-284

### Title

Termination Event Indicates Residual Verification Data

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository-termination Commit or Identity event **MAY** indicate residual verification data.

### Rationale

This optional indication can make the Repository's terminal status and remaining verification boundary explicit.

### Source

- REM-07-547
- `design-notes/07-commit-and-verification-model.md`, Section 81

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-285

### Title

Termination Event Indicates No Further Commits

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository-termination Commit or Identity event **MAY** indicate that no further Relay Commits are permitted.

### Rationale

This optional indication can make the Repository's terminal status and remaining verification boundary explicit.

### Source

- REM-07-548
- `design-notes/07-commit-and-verification-model.md`, Section 81

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-286

### Title

No Reassignment of Terminated Repository Identifier

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A terminated Repository Identifier **MUST NOT** later be assigned to a different Identity.

### Rationale

Identifier reassignment would create false continuity and allow a different Identity to inherit the terminated Repository's references or trust history.

### Source

- REM-07-549
- `design-notes/07-commit-and-verification-model.md`, Section 81

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. Optional termination indications do not define a mandatory termination schema.

---

# 5. Editorial QA

- Covered source: Section 81; `REM-07-542`–`549`.
- Previous endpoint: `REL-COM-278`; current range: `REL-COM-279`–`286`.
- All eight REM entries are represented.
- High-authority final representation retains `SHOULD`.
- All six indications remain separate `MAY` fields.
- Identifier reassignment to another Identity remains prohibited.
- No termination schema or retention policy is invented.

---

# Editorial Review Notes

Part 58 makes termination auditable while preserving Identifier continuity and optionality of terminal metadata.

---

<!-- Part 59 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 59 — Verification and Moderation Separation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates cryptographic validity from legal, policy and moderation decisions and prevents moderation removal from being misrepresented as cryptographic invalidity.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 82 and verified REM-07 requirements `REM-07-550` through `REM-07-553`.

---

# 3. Requirements

---

## REL-COM-287

### Title

Cryptographic Validity Does Not Establish Policy Acceptability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat cryptographic validity as proof that a Relay Record complies with law, Provider policy, community standards or Application rules.

### Rationale

Cryptography establishes integrity and authority evidence, not the legal or policy acceptability of content.

### Source

- REM-07-550
- `design-notes/07-commit-and-verification-model.md`, Section 82

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-288

### Title

Verification and Moderation Process Separation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** treat cryptographic verification and content moderation as separate processes.

### Rationale

Keeping the processes distinct preserves accurate verification results while allowing independent policy enforcement.

### Source

- REM-07-551
- `design-notes/07-commit-and-verification-model.md`, Section 82

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-289

### Title

No Moderation-as-Cryptographic-Invalidity Claim

**Level:** Compliance

**Normative Keyword:** **SHOULD NOT**

### Statement

An Application **SHOULD NOT** represent removal by moderation as cryptographic invalidity.

### Rationale

A Record may be authentic to its Repository while separately being hidden or removed under policy.

### Source

- REM-07-553
- `design-notes/07-commit-and-verification-model.md`, Section 82

### Related Invariants

- CI-08
- CI-09
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-552` illustrates an accurate user-facing distinction: a Record may be authentic to its Repository but hidden under Application policy. The wording is not a mandated message format.

---

# 5. Editorial QA

- Covered source: Section 82; `REM-07-550`–`553`.
- Previous endpoint: `REL-COM-286`; current range: `REL-COM-287`–`289`.
- All four REM entries are represented or explicitly accounted for.
- Legal and policy acceptability remain outside cryptographic validity.
- Verification and moderation remain mandatory separate processes.
- Moderation removal retains the `SHOULD NOT` claim boundary.
- The authentic-but-hidden statement remains non-normative.
- No moderation policy or workflow is selected.

---

# Editorial Review Notes

Part 59 prevents policy enforcement from corrupting the meaning of cryptographic verification.

---

<!-- Part 60 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 60 — Verification and Factual-Truth Boundary

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part limits signature and provenance claims to attributable acceptance and prevents cryptographic provenance from being presented as universal factual truth.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 83 and verified REM-07 requirements `REM-07-554` through `REM-07-556`.

---

# 3. Requirements

---

## REL-COM-290

### Title

Signature Establishes Provenance, Not Factual Truth

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A valid signature on a Relay Record **MUST** be treated as proof that the relevant authority signed or accepted the statement, not as proof that the statement is factually true.

### Rationale

Cryptographic verification establishes attributable provenance but cannot establish the truth of the signed assertion.

### Source

- REM-07-554
- `design-notes/07-commit-and-verification-model.md`, Section 83

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-291

### Title

No Universal-Truth Provenance Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

Relay implementations **MUST NOT** present cryptographic provenance as universal factual truth.

### Rationale

Presenting provenance as truth would overstate the guarantee and could mislead users about disputed or unsupported assertions.

### Source

- REM-07-556
- `design-notes/07-commit-and-verification-model.md`, Section 83

### Related Invariants

- CI-08
- CI-09
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-555` records that factual trust may require external credentials, issuer reputation, supporting evidence, independent verification or dispute records. These are illustrative evidence sources, not selected Relay mechanisms.

---

# 5. Editorial QA

- Covered source: Section 83; `REM-07-554`–`556`.
- Previous endpoint: `REL-COM-289`; current range: `REL-COM-290`–`291`.
- All three REM entries are represented or explicitly accounted for.
- Signature meaning remains limited to provenance or acceptance.
- Universal factual-truth claims remain prohibited.
- External factual-trust evidence remains non-normative.
- No credential, reputation or dispute mechanism is selected.

---

# Editorial Review Notes

Part 60 keeps cryptographic provenance strong and precise without confusing it with factual adjudication.

---

<!-- Part 61 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 61 — Required Relay v0.1 Commit Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part enumerates the required Relay v0.1 Commit and Verification operations and preserves the limited optionality of witnessing and absence proofs in the first reference implementation.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 84 and verified REM-07 requirements `REM-07-557` through `REM-07-583`.

---

# 3. Requirements

---

## REL-COM-292

### Title

Required v0.1 Operation: Create Genesis Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support creating a Genesis Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-557
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-293

### Title

Required v0.1 Operation: Validate Repository Operation

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support validating a Repository operation.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-558
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-294

### Title

Required v0.1 Operation: Create Relay Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support creating a Relay Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-559
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-295

### Title

Required v0.1 Operation: Sign Relay Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support signing a Relay Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-560
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-296

### Title

Required v0.1 Operation: Verify Commit Signature

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a Relay Commit signature.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-561
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-297

### Title

Required v0.1 Operation: Calculate Commit Identifier

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support calculating a Commit Identifier.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-562
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-298

### Title

Required v0.1 Operation: Read Previous Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support reading the previous Relay Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-563
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-299

### Title

Required v0.1 Operation: Read Repository Head

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support reading the Repository Head.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-564
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-300

### Title

Required v0.1 Operation: Advance Repository Head

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support advancing the Repository Head.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-565
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-301

### Title

Required v0.1 Operation: Reject Stale-Head Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support rejecting a stale-Head Relay Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-566
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-302

### Title

Required v0.1 Operation: Calculate Repository State Root

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support calculating the Repository State Root.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-567
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-303

### Title

Required v0.1 Operation: Generate Record Inclusion Proof

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support generating a Relay Record inclusion proof.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-568
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-304

### Title

Required v0.1 Operation: Verify Record Inclusion Proof

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a Relay Record inclusion proof.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-569
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-305

### Title

Required v0.1 Operation: Create Repository Checkpoint

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support creating a Repository Checkpoint.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-570
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-306

### Title

Required v0.1 Operation: Verify Repository Checkpoint

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a Repository Checkpoint.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-571
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-307

### Title

Required v0.1 Operation: List Commits After Known Head

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support listing Relay Commits after a known Repository Head.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-572
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-308

### Title

Required v0.1 Operation: Detect Missing Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support detecting a missing Relay Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-573
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-309

### Title

Required v0.1 Operation: Detect Repository Fork

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support detecting a Repository Fork.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-574
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-310

### Title

Required v0.1 Operation: Report Fork Status

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support reporting Repository Fork status.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-575
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-311

### Title

Required v0.1 Operation: Create Resolution Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support creating a Resolution Commit.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-576
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-312

### Title

Required v0.1 Operation: Verify Repository Export

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a Repository export.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-577
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-313

### Title

Required v0.1 Operation: Verify Migrated Repository

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a migrated Repository.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-578
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-314

### Title

Required v0.1 Operation: Verify Blob Hash

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying a Blob hash.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-579
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-315

### Title

Required v0.1 Operation: Verify Historical Key Authority

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support verifying historical key authority.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-580
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-316

### Title

Required v0.1 Operation: Produce Verification Report

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support producing a verification report.

### Rationale

This operation is part of the required Relay v0.1 Commit and Verification conformance surface.

### Source

- REM-07-581
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-317

### Title

Witnessing Optional in First Reference Implementation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Witnessing **MAY** be optional in the first Relay reference implementation.

### Rationale

The first reference implementation can defer witnessing without removing it from the wider architecture.

### Source

- REM-07-582
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-318

### Title

Absence Proofs Optional in First Reference Implementation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Absence proofs **MAY** be optional in the first Relay reference implementation.

### Rationale

The initial reference implementation can defer absence proofs while retaining the future verification capability.

### Source

- REM-07-583
- `design-notes/07-commit-and-verification-model.md`, Section 84

### Related Invariants

- CI-08
- CI-09
- CI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. Operation names define required capabilities, not transport endpoints or function signatures.

---

# 5. Editorial QA

- Covered source: Section 84; `REM-07-557`–`583`.
- Previous endpoint: `REL-COM-291`; current range: `REL-COM-292`–`318`.
- All twenty-seven REM entries are represented.
- All twenty-five required v0.1 operations remain independently traceable and retain `MUST`.
- Witnessing and absence-proof optionality remains limited to the first reference implementation.
- No required operation is weakened by the reference-implementation qualification.
- No API endpoint, function signature or serialisation is invented.

---

# Editorial Review Notes

Part 61 defines the complete v0.1 operational conformance surface while keeping two explicitly deferred reference-implementation features narrowly scoped.

---

<!-- Part 62 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 62 — Commit Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part catalogues the fifteen Commit invariants governing canonical ancestry, identifiers, authority, atomicity, Forks, migration, key rotation, erasure, exports, independent verification and unknown Schemas.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 85 and verified REM-07 requirements `REM-07-584` through `REM-07-598`.

---

# 3. Requirements

---

## REL-COM-319

### Title

Canonical Commit Predecessor Reference

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Every non-Genesis canonical Relay Commit **MUST** reference the previous canonical Relay Commit.

### Rationale

Preserves an unambiguous canonical ancestry chain.

### Source

- REM-07-584
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-320

### Title

Commit Identifier Changes with Signed Contents

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Commit's Identifier **MUST** change if its signed contents change.

### Rationale

Makes changes to signed Commit content detectable through its identifier.

### Source

- REM-07-585
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-321

### Title

Signature Does Not Establish Factual Truth

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A valid signature **MUST NOT** by itself be treated as proof of factual truth.

### Rationale

Preserves the boundary between provenance and truth.

### Source

- REM-07-586
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-322

### Title

Canonical Commit Requires Valid Acceptance-Time Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Commit **MUST NOT** become canonical unless its authority was valid when the Commit was accepted.

### Rationale

Prevents invalid authority from entering canonical history.

### Source

- REM-07-587
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-323

### Title

Rejected Commit Does Not Alter State

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A rejected Relay Commit **MUST NOT** alter Repository state.

### Rationale

Keeps failed transitions outside canonical state.

### Source

- REM-07-588
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-324

### Title

Accepted Commit Operations Are Atomic

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

All operations in an accepted Relay Commit **MUST** be applied atomically.

### Rationale

Prevents partially applied accepted Commits.

### Source

- REM-07-589
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-325

### Title

Repository Head Identifies One Canonical Commit

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Repository Head **MUST** identify one current canonical Relay Commit.

### Rationale

Provides a single current canonical history endpoint.

### Source

- REM-07-590
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-326

### Title

Conflicting Successors Create Detectable Fork

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Two conflicting successors to one Relay Commit **MUST** create a detectable Fork.

### Rationale

Ensures divergent histories cannot remain indistinguishable.

### Source

- REM-07-591
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-327

### Title

Provider Attestation Does Not Replace Identity Authority

**Level:** Constitutional

**Normative Keyword:** **MAY / MUST NOT**

### Statement

A Provider **MAY** attest to a Relay Commit but **MUST NOT** replace Identity authority.

### Rationale

Permits Provider evidence without transferring underlying Identity authority.

### Source

- REM-07-592
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-328

### Title

Historical Commit Verifiability After Migration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Historical Relay Commits **MUST** remain verifiable after Provider migration.

### Rationale

Preserves verification continuity across Provider replacement.

### Source

- REM-07-593
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-329

### Title

Key Rotation Preserves Earlier Valid Commits

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Key rotation **MUST NOT** invalidate Relay Commits that were validly signed before rotation.

### Rationale

Maintains acceptance-time validity across key lifecycle changes.

### Source

- REM-07-594
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-330

### Title

Erasure with Minimum Integrity Evidence

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Deleted content **MAY** be erased while minimum integrity evidence is retained.

### Rationale

Reconciles erasure with bounded historical verification evidence.

### Source

- REM-07-595
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-331

### Title

Export Matches Declared Head and State Root

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Repository export **MUST** match its declared Repository Head and State Root.

### Rationale

Binds exported state to its declared canonical endpoint and integrity root.

### Source

- REM-07-596
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-332

### Title

Current-Provider-Independent Verification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Repository verification **MUST** be possible independently of the current Provider.

### Rationale

Makes verification portable and reduces reliance on the serving Provider.

### Source

- REM-07-597
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-333

### Title

Unknown Schema Preserves Integrity Evidence

**Level:** Constitutional

**Normative Keyword:** **MAY / MUST NOT**

### Statement

An unknown Schema **MAY** limit interpretation of a Relay Record but **MUST NOT** prevent preservation of the Record's integrity evidence.

### Rationale

Separates semantic interpretability from preservation of integrity evidence.

### Source

- REM-07-598
- `design-notes/07-commit-and-verification-model.md`, Section 85

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. Each invariant preserves its source permission, obligation, prohibition and qualification.

---

# 5. Editorial QA

- Covered source: Section 85; `REM-07-584`–`598`.
- Previous endpoint: `REL-COM-318`; current range: `REL-COM-319`–`333`.
- All fifteen REM entries are represented by fifteen independently traceable catalogue requirements.
- Each invariant retains its original normative strength.
- Provider attestation preserves both the `MAY` and `MUST NOT` clauses.
- Unknown-Schema handling preserves both the interpretation `MAY` and integrity-preservation `MUST NOT`.
- No invariant is merged with a weaker or stronger requirement.
- No implementation mechanism is invented.

---

# Editorial Review Notes

Part 62 preserves the complete Commit invariant set as the constitutional boundary for implementations and later canonical drafting.

---

<!-- Part 63 -->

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

---

<!-- Part 64 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 64 — Open Design Question Register

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft — Open Questions Preserved

---

# 1. Purpose

This part preserves the twelve unresolved Section 87 design questions without selecting answers or creating normative catalogue requirements from undecided design space.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 87 and verified REM-07 requirements `REM-07-626` through `REM-07-637`.

---

# 3. Open Question Register

| Source | Unresolved question | Status |
|---|---|---|
| `REM-07-626` | Deterministic canonical Commit encoding (canonical JSON, CBOR, DAG-CBOR or another encoding). | Open Question |
| `REM-07-627` | Authenticated data structure balancing proofs, updates, partial synchronisation and simplicity. | Open Question |
| `REM-07-628` | Usual Repository Commit signing-key custody model. | Open Question |
| `REM-07-629` | When individual Record signatures supplement Commit-level signing. | Open Question |
| `REM-07-630` | Checkpoint frequency and checkpoint-signing authority. | Open Question |
| `REM-07-631` | Minimum evidence surviving pruning for Relay v0.1 compliance. | Open Question |
| `REM-07-632` | Required, recommended or optional status of independent witnessing. | Open Question |
| `REM-07-633` | Whether Relay specifies an optional trusted timestamp profile. | Open Question |
| `REM-07-634` | Required and optional v0.1 hash-algorithm profile. | Open Question |
| `REM-07-635` | Plaintext, ciphertext or layered permanent encrypted-Blob identity. | Open Question |
| `REM-07-636` | Fork-resolution authority after compromise, equivocation or split-brain migration. | Open Question |
| `REM-07-637` | v0.1 complexity accepted for offline and multi-device Commit creation. | Open Question |

---

# 4. Non-Normative Material Accounting

All twelve entries remain unresolved design questions. This part adds no `REL-COM` identifier because doing so would falsely present an undecided option as a normative requirement.

---

# 5. Editorial QA

- Covered source: Section 87; `REM-07-626`–`637`.
- Previous and current catalogue endpoint: `REL-COM-334`; no new catalogue identifier is introduced.
- All twelve REM entries are represented exactly once in the register.
- Every entry remains marked Open Question.
- No encoding, authenticated data structure, key-custody model, signature policy, Checkpoint policy, pruning minimum, witnessing status, timestamp profile, hash profile, encrypted-Blob identity, Fork authority or local-first complexity choice is selected.
- The existing encrypted-Blob question remains consistent with Part 45.

---

# Editorial Review Notes

Part 64 is an unresolved-question register, not a normative catalogue expansion. Founder decisions remain necessary before any of these choices can be canonicalised.

---

<!-- Part 65 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 65 — Provisional v0.1 Decision Register

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft — Provisional Decisions Preserved

---

# 1. Purpose

This part preserves all eighteen Section 88 v0.1 decisions as explicitly provisional. Consistent with established EA treatment, only decisions carrying an explicit RFC 2119 keyword generate catalogue identifiers; non-modal provisional assumptions remain traceable but unnumbered.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 88 and verified REM-07 requirements `REM-07-638` through `REM-07-655`.

---

# 3. Requirements

---

## REL-COM-335

### Title

Provisional Delegated Repository Signing Key

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1:** ordinary Repository signing **MAY** use a delegated Repository key.

### Rationale

Delegation is permitted for ordinary signing while the design continues to distinguish ordinary Repository authority from stronger high-authority control.

### Source

- REM-07-645
- `design-notes/07-commit-and-verification-model.md`, Section 88

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-336

### Title

Provisional History Checkpointing or Archiving

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1:** full Repository history **MAY** later be checkpointed or archived.

### Rationale

The provisional design permits future storage optimisation without deciding the checkpoint or archival mechanism.

### Source

- REM-07-651
- `design-notes/07-commit-and-verification-model.md`, Section 88

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

## REL-COM-337

### Title

Provisional Erasure with Residual Integrity Evidence

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1:** deleted content **MAY** be removed while hashes and tombstones remain as integrity evidence.

### Rationale

The provisional design reconciles content erasure with bounded evidence of prior existence and deletion.

### Source

- REM-07-652
- `design-notes/07-commit-and-verification-model.md`, Section 88

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-338

### Title

Provisional Active-Provider-Independent Verification Tooling

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional v0.1:** verification tooling **MUST** work independently of the active Provider.

### Rationale

Provider-independent tooling is the provisional implementation expression of Relay's core verification and portability objective.

### Source

- REM-07-655
- `design-notes/07-commit-and-verification-model.md`, Section 88

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

# 4. Provisional v0.1 Decision Register

| Source | Provisional decision | Catalogue treatment |
|---|---|---|
| `REM-07-638` | Commits form a signed hash-linked history. | Unnumbered non-modal provisional assumption. |
| `REM-07-639` | Every non-Genesis Commit references one previous canonical Commit. | Unnumbered non-modal provisional assumption. |
| `REM-07-640` | One canonical Repository Head exists at a time. | Unnumbered non-modal provisional assumption. |
| `REM-07-641` | Operations in an accepted Commit are applied atomically. | Unnumbered non-modal provisional assumption. |
| `REM-07-642` | Record content and Blobs use cryptographic hashes. | Unnumbered non-modal provisional assumption. |
| `REM-07-643` | Each Commit contains or references a resulting Repository State Root. | Unnumbered non-modal provisional assumption. |
| `REM-07-644` | Repository authority is distinct from Application submission authority. | Unnumbered non-modal provisional assumption. |
| `REM-07-645` | Ordinary Repository signing MAY use a delegated Repository key. | `REL-COM-335`; provisional `MAY`. |
| `REM-07-646` | High-authority Commits require stronger Identity authority than ordinary Commits. | Unnumbered non-modal provisional assumption. |
| `REM-07-647` | Historical key-validity evidence is retained for verification. | Unnumbered non-modal provisional assumption. |
| `REM-07-648` | Stale-Head submissions are rejected. | Unnumbered non-modal provisional assumption. |
| `REM-07-649` | Forks are detected and require explicit resolution. | Unnumbered non-modal provisional assumption. |
| `REM-07-650` | Repository exports are independently verifiable. | Unnumbered non-modal provisional assumption. |
| `REM-07-651` | Full Repository history MAY later be checkpointed or archived. | `REL-COM-336`; provisional `MAY`. |
| `REM-07-652` | Deleted content MAY be removed while hashes and tombstones remain. | `REL-COM-337`; provisional `MAY`. |
| `REM-07-653` | External witnesses and Transparency Logs remain optional. | Unnumbered non-modal provisional assumption. |
| `REM-07-654` | Relay v0.1 does not require a public blockchain or global consensus. | Unnumbered non-modal provisional assumption. |
| `REM-07-655` | Verification tooling MUST work independently of the active Provider. | `REL-COM-338`; provisional `MUST`. |

---

# 5. Editorial QA

- Covered source: Section 88; `REM-07-638`–`655`.
- Previous endpoint: `REL-COM-334`; current range: `REL-COM-335`–`338`.
- All eighteen REM entries are represented exactly once in the decision register.
- The four explicit modal decisions generate requirements with their source `MAY` or `MUST` strength.
- The fourteen non-modal decisions remain unnumbered provisional assumptions.
- Every entry remains visibly provisional to v0.1.
- No provisional decision is marked final or canonical.
- No blockchain, global consensus, Witness or Transparency Log requirement is invented.

---

# Editorial Review Notes

Part 65 preserves the complete v0.1 decision register while applying the established boundary between explicit modal requirements and unnumbered non-modal provisional assumptions.

---

<!-- Part 66 -->

# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 66 — Core Independent Verification Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part records the final core principle of the Commit and Verification Model: Repository history must be independently verifiable rather than accepted solely on the active Provider's claims.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 89 and verified REM-07 requirement `REM-07-656`.

---

# 3. Requirements

---

## REL-COM-339

### Title

Independent Verification of Preserved Repository History

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Commit and Verification Model **MUST** enable another Provider or an independent tool to verify whether Repository history was preserved correctly without depending solely on the active Provider's claims.

### Rationale

Independent verification replaces blind Provider trust with portable evidence of history integrity and continuity.

### Source

- REM-07-656
- `design-notes/07-commit-and-verification-model.md`, Section 89

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. The principle does not prescribe one verifier implementation, transport or evidence-distribution mechanism.

---

# 5. Editorial QA

- Covered source: Section 89; `REM-07-656`.
- Previous endpoint: `REL-COM-338`; current range and endpoint: `REL-COM-339`.
- The sole REM entry is represented.
- Provider and independent-tool verification paths remain alternatives.
- Independence remains qualified as not depending solely on the active Provider's claims.
- The requirement retains `MUST`.
- No verifier, transport or evidence mechanism is selected.

---

# Editorial Review Notes

Part 66 completes the EA-05-07 catalogue with the model's core trust-reduction principle.

---

# Canonical Assembly Record

- EA-05R-07 review status: Complete.
- Source coverage: Sections 1–89.
- REM coverage: REM-07-001 through REM-07-656.
- Requirement range: REL-COM-001 through REL-COM-339.
- All unresolved questions, provisional markers, non-normative accounting and material qualifications remain preserved.
- No open design question is resolved by this assembly.

# Document status

**Canonical v1.0**
