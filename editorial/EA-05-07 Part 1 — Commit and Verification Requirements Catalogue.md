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
