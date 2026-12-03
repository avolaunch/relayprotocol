# REM-07 Part 1 — Commit and Verification Requirement Extraction Matrix (Sections 1–5)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 1–5 of `design-notes/07-commit-and-verification-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. No requirements from earlier chat-generated drafts have been retained.

---

## Extraction scope

This part covers:

1. Definition
2. Purpose
3. What verification proves
4. Core components
5. Operation

Requirement identifiers begin with `REM-07-001`.

---

# 1. Definition

## REM-07-001 — Commit signature property

**Source**  
Section 1: “A Relay Commit is a signed, ordered and verifiable statement...”

**Requirement**  
A Relay Commit MUST be cryptographically signed.

**Classification**  
Core object definition; signature; authorisation.

---

## REM-07-002 — Commit ordering property

**Source**  
Section 1: “A Relay Commit is a signed, ordered and verifiable statement...”

**Requirement**  
A Relay Commit MUST occupy a defined position in an ordered Relay Repository history.

**Classification**  
Core object definition; commit ordering; repository continuity.

---

## REM-07-003 — Commit verifiability property

**Source**  
Section 1: “A Relay Commit is a signed, ordered and verifiable statement...”

**Requirement**  
A Relay Commit MUST be independently verifiable.

**Classification**  
Core object definition; independent verification; repository integrity.

---

## REM-07-004 — Commit records accepted repository changes

**Source**  
Section 1: a Relay Commit is a statement “that one or more changes have been accepted into a Relay Repository.”

**Requirement**  
A Relay Commit MUST represent one or more changes accepted into a Relay Repository.

**Classification**  
Core object definition; repository acceptance; canonical state.

**Notes**  
The definition distinguishes an accepted Commit from an unaccepted operation or application-local proposal.

---

## REM-07-005 — Commit-operation examples are non-normative

**Source**  
Section 1 lists creating, updating, deleting and restoring records; attaching or detaching blobs; changing visibility or repository metadata; and resolving conflicts as operations a Commit may contain.

**Requirement**  
**Non-normative Example:** a Relay Commit may contain operations that create, update, delete or restore a record; attach or detach a blob; change record visibility or repository metadata; or resolve a conflict.

**Classification**  
Non-normative; illustrative operation categories; Commit contents.

**Notes**  
The list is introduced by “such as” and does not close the operation vocabulary or independently mandate every example.

---

## REM-07-006 — Authorisation verification capability

**Source**  
Section 1: the model allows an independent party to determine “whether a repository change was authorised”.

**Requirement**  
The Commit and Verification Model MUST enable an independent party to determine whether a repository change was authorised.

**Classification**  
Independent verification; authorisation; Provider trust reduction.

---

## REM-07-007 — Record-alteration verification capability

**Source**  
Section 1: the model allows an independent party to determine “whether records have been altered”.

**Requirement**  
The Commit and Verification Model MUST enable an independent party to determine whether records have been altered.

**Classification**  
Independent verification; integrity; Provider trust reduction.

---

## REM-07-008 — Current-state verification capability

**Source**  
Section 1: the model allows an independent party to determine “which repository state is current”.

**Requirement**  
The Commit and Verification Model MUST enable an independent party to determine which repository state is current.

**Classification**  
Independent verification; canonical state; Provider trust reduction.

---

## REM-07-009 — Migration-history verification capability

**Source**  
Section 1: the model allows an independent party to determine “whether migration preserved repository history”.

**Requirement**  
The Commit and Verification Model MUST enable an independent party to determine whether a migration preserved repository history.

**Classification**  
Independent verification; migration integrity; Provider trust reduction.

---

## REM-07-010 — Repository-copy consistency verification capability

**Source**  
Section 1: the model allows an independent party to determine “whether two copies of a repository are consistent”.

**Requirement**  
The Commit and Verification Model MUST enable an independent party to determine whether two copies of a repository are consistent.

**Classification**  
Independent verification; repository consistency; Provider trust reduction.

---

## REM-07-011 — Conflicting-history verification capability

**Source**  
Section 1: the model allows an independent party to determine “whether conflicting histories exist”.

**Requirement**  
The Commit and Verification Model MUST enable an independent party to determine whether conflicting repository histories exist.

**Classification**  
Independent verification; fork detection; Provider trust reduction.

---

## REM-07-012 — No blockchain dependency

**Source**  
Section 1: “Relay uses cryptographic verification without requiring” a blockchain.

**Requirement**  
Relay verification MUST NOT require a blockchain.

**Classification**  
Cryptographic verification; architecture neutrality; implementation freedom.

---

## REM-07-013 — No cryptocurrency dependency

**Source**  
Section 1: “Relay uses cryptographic verification without requiring” cryptocurrency.

**Requirement**  
Relay verification MUST NOT require a cryptocurrency.

**Classification**  
Cryptographic verification; economic-system independence; implementation freedom.

---

## REM-07-014 — No proof-of-work dependency

**Source**  
Section 1: “Relay uses cryptographic verification without requiring” proof of work.

**Requirement**  
Relay verification MUST NOT require proof of work.

**Classification**  
Cryptographic verification; consensus independence; implementation freedom.

---

## REM-07-015 — No proof-of-stake dependency

**Source**  
Section 1: “Relay uses cryptographic verification without requiring” proof of stake.

**Requirement**  
Relay verification MUST NOT require proof of stake.

**Classification**  
Cryptographic verification; consensus independence; implementation freedom.

---

## REM-07-016 — No global-consensus dependency

**Source**  
Section 1: “Relay uses cryptographic verification without requiring” global transaction consensus.

**Requirement**  
Relay verification MUST NOT require global transaction consensus.

**Classification**  
Cryptographic verification; repository-scoped verification; implementation freedom.

---

## REM-07-017 — No central-verification-authority dependency

**Source**  
Section 1: “Relay uses cryptographic verification without requiring” one central verification authority.

**Requirement**  
Relay verification MUST NOT require one central verification authority.

**Classification**  
Cryptographic verification; decentralised verification; implementation freedom.

---

# 2. Purpose

## REM-07-018 — Repository integrity purpose

**Source**  
Section 2: “The Commit and Verification Model exists to establish repository integrity and continuity.”

**Requirement**  
The Commit and Verification Model MUST establish Relay Repository integrity.

**Classification**  
Core model purpose; repository integrity; cryptographic verification.

---

## REM-07-019 — Repository continuity purpose

**Source**  
Section 2: “The Commit and Verification Model exists to establish repository integrity and continuity.”

**Requirement**  
The Commit and Verification Model MUST establish Relay Repository continuity.

**Classification**  
Core model purpose; repository continuity; ordered history.

---

## REM-07-020 — Provider-threat examples are non-normative

**Source**  
Section 2 lists record alteration, migration omission, timestamp rewriting, fabricated application actions, inconsistent histories and false completeness claims as risks without the model.

**Requirement**  
**Non-normative Example:** the model protects against a Provider altering stored records, omitting records during migration, rewriting historical timestamps, fabricating application actions, serving different histories to different observers or claiming an incomplete export is complete.

**Classification**  
Non-normative; illustrative threat model; Provider misbehaviour.

**Notes**  
The examples explain the model's purpose and do not assert that every Provider performs these actions.

---

## REM-07-021 — Verification does not prove factual truth

**Source**  
Section 2: “The model does not attempt to prove that the factual content of every record is true.”

**Requirement**  
An implementation MUST NOT represent Commit verification alone as proof that the factual content of every Relay Record is true.

**Classification**  
Verification boundary; factual truth; claim accuracy.

---

## REM-07-022 — Repository-authority acceptance proof

**Source**  
Section 2: the model proves that “a particular repository authority accepted a particular change...”

**Requirement**  
Verification MUST be capable of establishing which repository authority accepted a particular change.

**Classification**  
Acceptance proof; attributable authority; repository integrity.

---

## REM-07-023 — Accepted-change ordering proof

**Source**  
Section 2: the model proves that a repository authority accepted a change “in a particular order”.

**Requirement**  
Verification MUST be capable of establishing the order in which a particular repository change was accepted.

**Classification**  
Ordering proof; repository history; continuity.

---

## REM-07-024 — Resulting repository-state proof

**Source**  
Section 2: the model proves acceptance “producing a particular repository state.”

**Requirement**  
Verification MUST be capable of establishing the repository state produced by an accepted change.

**Classification**  
State proof; deterministic outcome; repository integrity.

---

# 3. What verification proves

## REM-07-025 — Stated-repository membership

**Source**  
Section 3: “Relay verification may establish that” a commit belongs to the stated repository.

**Requirement**  
Relay verification MAY establish that a Commit belongs to the stated Relay Repository.

**Classification**  
Verification capability; repository membership; independent evidence.

---

## REM-07-026 — Valid-authority signature

**Source**  
Section 3: “Relay verification may establish that” a commit was signed by valid authority.

**Requirement**  
Relay verification MAY establish that a Commit was signed by valid authority.

**Classification**  
Verification capability; signature authority; independent evidence.

---

## REM-07-027 — Previous-commit continuity

**Source**  
Section 3: “Relay verification may establish that” a commit follows a particular previous commit.

**Requirement**  
Relay verification MAY establish that a Commit follows a particular previous Commit.

**Classification**  
Verification capability; commit ancestry; independent evidence.

---

## REM-07-028 — Operation-hash consistency

**Source**  
Section 3: “Relay verification may establish that” the listed operations match their hashes.

**Requirement**  
Relay verification MAY establish that listed operations match their declared hashes.

**Classification**  
Verification capability; operation integrity; independent evidence.

---

## REM-07-029 — Record-version inclusion

**Source**  
Section 3: “Relay verification may establish that” a record version was included in a valid commit.

**Requirement**  
Relay verification MAY establish that a Relay Record version was included in a valid Commit.

**Classification**  
Verification capability; record inclusion; independent evidence.

---

## REM-07-030 — Blob-content consistency

**Source**  
Section 3: “Relay verification may establish that” a blob matches its declared content identifier.

**Requirement**  
Relay verification MAY establish that a Blob matches its declared content identifier.

**Classification**  
Verification capability; blob integrity; independent evidence.

---

## REM-07-031 — Export-head consistency

**Source**  
Section 3: “Relay verification may establish that” a repository export matches a declared Repository Head.

**Requirement**  
Relay verification MAY establish that a Repository export matches its declared Repository Head.

**Classification**  
Verification capability; export verification; independent evidence.

---

## REM-07-032 — Migrated-state consistency

**Source**  
Section 3: “Relay verification may establish that” a migrated repository matches its source state.

**Requirement**  
Relay verification MAY establish that a migrated Relay Repository matches its source state.

**Classification**  
Verification capability; migration verification; independent evidence.

---

## REM-07-033 — Historical Identity Document validity

**Source**  
Section 3: “Relay verification may establish that” an Identity Document was valid when a commit was created.

**Requirement**  
Relay verification MAY establish that an Identity Document was valid when a Commit was created.

**Classification**  
Verification capability; historical authority; independent evidence.

---

## REM-07-034 — No automatic factual-correctness proof

**Source**  
Section 3: “Verification does not automatically establish that” a statement inside a record is factually correct.

**Requirement**  
An implementation MUST NOT represent Relay verification alone as automatically establishing that a statement inside a Relay Record is factually correct.

**Classification**  
Verification boundary; factual truth; claim accuracy.

---

## REM-07-035 — No automatic human-authorship proof

**Source**  
Section 3: “Verification does not automatically establish that” the human controller personally created the content.

**Requirement**  
An implementation MUST NOT represent Relay verification alone as automatically establishing that the human Controller personally created the content.

**Classification**  
Verification boundary; authorship; claim accuracy.

---

## REM-07-036 — No automatic informed-understanding proof

**Source**  
Section 3: “Verification does not automatically establish that” the controller understood an application’s behaviour.

**Requirement**  
An implementation MUST NOT represent Relay verification alone as automatically establishing that the Controller understood an Application's behaviour.

**Classification**  
Verification boundary; informed consent; claim accuracy.

---

## REM-07-037 — No automatic privacy-compliance proof

**Source**  
Section 3: “Verification does not automatically establish that” a provider complied with every privacy promise.

**Requirement**  
An implementation MUST NOT represent Relay verification alone as automatically establishing that a Provider complied with every privacy promise.

**Classification**  
Verification boundary; privacy compliance; claim accuracy.

---

## REM-07-038 — No exact-time proof from public timestamp

**Source**  
Section 3: “Verification does not automatically establish that” a public timestamp proves the event occurred at an exact real-world moment.

**Requirement**  
An implementation MUST NOT represent Relay verification alone as automatically establishing that an event occurred at an exact real-world moment solely because a public timestamp exists.

**Classification**  
Verification boundary; timestamp limits; claim accuracy.

---

## REM-07-039 — No automatic absence-of-AI proof

**Source**  
Section 3: “Verification does not automatically establish that” a record was created without AI assistance.

**Requirement**  
An implementation MUST NOT represent Relay verification alone as automatically establishing that a Relay Record was created without AI assistance.

**Classification**  
Verification boundary; AI provenance; claim accuracy.

---

## REM-07-040 — No automatic issuer-trust proof

**Source**  
Section 3: “Verification does not automatically establish that” a credential issuer is trustworthy.

**Requirement**  
An implementation MUST NOT represent Relay verification alone as automatically establishing that a credential issuer is trustworthy.

**Classification**  
Verification boundary; issuer trust; claim accuracy.

---

## REM-07-041 — Additional-evidence requirement for excluded claims

**Source**  
Section 3: excluded factual, authorship, understanding, privacy, time, AI-assistance and issuer-trust claims “require additional evidence or trust systems.”

**Requirement**  
A system claiming an excluded Section 3 property MUST rely on additional evidence or an applicable trust system beyond ordinary Relay verification.

**Classification**  
Evidence boundary; trust systems; verification scope.

**Notes**  
This requirement does not prescribe one evidence or trust architecture.

---

# 4. Core components

## REM-07-042 — Operation component

**Source**  
Section 4 lists **Operation** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Operation component.

**Classification**  
Core component; requested repository change; model completeness.

---

## REM-07-043 — Commit component

**Source**  
Section 4 lists **Commit** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Commit component.

**Classification**  
Core component; accepted atomic history entry; model completeness.

---

## REM-07-044 — Commit Identifier component

**Source**  
Section 4 lists **Commit Identifier** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Commit Identifier component.

**Classification**  
Core component; cryptographic commit identity; model completeness.

---

## REM-07-045 — Previous Commit Reference component

**Source**  
Section 4 lists **Previous Commit Reference** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Previous Commit Reference component.

**Classification**  
Core component; history linkage; model completeness.

---

## REM-07-046 — Repository Head component

**Source**  
Section 4 lists **Repository Head** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Repository Head component.

**Classification**  
Core component; canonical current state; model completeness.

---

## REM-07-047 — Content Hash component

**Source**  
Section 4 lists **Content Hash** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Content Hash component.

**Classification**  
Core component; content integrity; model completeness.

---

## REM-07-048 — Commit Signature component

**Source**  
Section 4 lists **Commit Signature** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Commit Signature component.

**Classification**  
Core component; signed authorisation; model completeness.

---

## REM-07-049 — Authorising Key component

**Source**  
Section 4 lists **Authorising Key** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Authorising Key component.

**Classification**  
Core component; authority evidence; model completeness.

---

## REM-07-050 — Authenticated Repository Structure component

**Source**  
Section 4 lists **Authenticated Repository Structure** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Authenticated Repository Structure component.

**Classification**  
Core component; state authentication; model completeness.

---

## REM-07-051 — Verification Proof component

**Source**  
Section 4 lists **Verification Proof** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Verification Proof component.

**Classification**  
Core component; independent evidence; model completeness.

---

## REM-07-052 — Checkpoint component

**Source**  
Section 4 lists **Checkpoint** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Checkpoint component.

**Classification**  
Core component; verification acceleration and recovery; model completeness.

---

## REM-07-053 — Witness component

**Source**  
Section 4 lists **Witness** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Witness component.

**Classification**  
Core component; independent observation; model completeness.

---

## REM-07-054 — Fork component

**Source**  
Section 4 lists **Fork** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Fork component.

**Classification**  
Core component; conflicting history; model completeness.

---

## REM-07-055 — Resolution Commit component

**Source**  
Section 4 lists **Resolution Commit** as a core component of the Commit and Verification Model.

**Requirement**  
The Commit and Verification Model MUST define and support the Resolution Commit component.

**Classification**  
Core component; fork resolution; model completeness.

---

# 5. Operation

## REM-07-056 — Operation describes one requested repository change

**Source**  
Section 5: “An Operation describes one requested repository change.”

**Requirement**  
An Operation MUST represent one requested change to a Relay Repository.

**Classification**  
Core object definition; requested change; repository operation.

**Notes**  
Acceptance into canonical history occurs through Commit processing rather than merely by creating an Operation.

---

## REM-07-057 — Create operation

**Source**  
Section 5: “Relay v0.1 should support at least” the `create` operation.

**Requirement**  
Relay v0.1 SHOULD support the `create` operation type.

**Classification**  
Recommended v0.1 operation; record creation; operation extensibility.

**Notes**  
The phrase “at least” leaves the operation vocabulary extensible and does not weaken support for the listed baseline operation.

---

## REM-07-058 — Update operation

**Source**  
Section 5: “Relay v0.1 should support at least” the `update` operation.

**Requirement**  
Relay v0.1 SHOULD support the `update` operation type.

**Classification**  
Recommended v0.1 operation; record update; operation extensibility.

**Notes**  
The phrase “at least” leaves the operation vocabulary extensible and does not weaken support for the listed baseline operation.

---

## REM-07-059 — Delete operation

**Source**  
Section 5: “Relay v0.1 should support at least” the `delete` operation.

**Requirement**  
Relay v0.1 SHOULD support the `delete` operation type.

**Classification**  
Recommended v0.1 operation; record deletion; operation extensibility.

**Notes**  
The phrase “at least” leaves the operation vocabulary extensible and does not weaken support for the listed baseline operation.

---

## REM-07-060 — Restore operation

**Source**  
Section 5: “Relay v0.1 should support at least” the `restore` operation.

**Requirement**  
Relay v0.1 SHOULD support the `restore` operation type.

**Classification**  
Recommended v0.1 operation; record restoration; operation extensibility.

**Notes**  
The phrase “at least” leaves the operation vocabulary extensible and does not weaken support for the listed baseline operation.

---

## REM-07-061 — Attach-blob operation

**Source**  
Section 5: “Relay v0.1 should support at least” the `attach-blob` operation.

**Requirement**  
Relay v0.1 SHOULD support the `attach-blob` operation type.

**Classification**  
Recommended v0.1 operation; Blob association; operation extensibility.

**Notes**  
The phrase “at least” leaves the operation vocabulary extensible and does not weaken support for the listed baseline operation.

---

## REM-07-062 — Detach-blob operation

**Source**  
Section 5: “Relay v0.1 should support at least” the `detach-blob` operation.

**Requirement**  
Relay v0.1 SHOULD support the `detach-blob` operation type.

**Classification**  
Recommended v0.1 operation; Blob disassociation; operation extensibility.

**Notes**  
The phrase “at least” leaves the operation vocabulary extensible and does not weaken support for the listed baseline operation.

---

## REM-07-063 — Change-visibility operation

**Source**  
Section 5: “Relay v0.1 should support at least” the `change-visibility` operation.

**Requirement**  
Relay v0.1 SHOULD support the `change-visibility` operation type.

**Classification**  
Recommended v0.1 operation; visibility; operation extensibility.

**Notes**  
The phrase “at least” leaves the operation vocabulary extensible and does not weaken support for the listed baseline operation.

---

## REM-07-064 — Change-audience operation

**Source**  
Section 5: “Relay v0.1 should support at least” the `change-audience` operation.

**Requirement**  
Relay v0.1 SHOULD support the `change-audience` operation type.

**Classification**  
Recommended v0.1 operation; audience; operation extensibility.

**Notes**  
The phrase “at least” leaves the operation vocabulary extensible and does not weaken support for the listed baseline operation.

---

## REM-07-065 — Change-rights operation

**Source**  
Section 5: “Relay v0.1 should support at least” the `change-rights` operation.

**Requirement**  
Relay v0.1 SHOULD support the `change-rights` operation type.

**Classification**  
Recommended v0.1 operation; rights metadata; operation extensibility.

**Notes**  
The phrase “at least” leaves the operation vocabulary extensible and does not weaken support for the listed baseline operation.

---

## REM-07-066 — Supersede operation

**Source**  
Section 5: “Relay v0.1 should support at least” the `supersede` operation.

**Requirement**  
Relay v0.1 SHOULD support the `supersede` operation type.

**Classification**  
Recommended v0.1 operation; record supersession; operation extensibility.

**Notes**  
The phrase “at least” leaves the operation vocabulary extensible and does not weaken support for the listed baseline operation.

---

## REM-07-067 — Resolve-conflict operation

**Source**  
Section 5: “Relay v0.1 should support at least” the `resolve-conflict` operation.

**Requirement**  
Relay v0.1 SHOULD support the `resolve-conflict` operation type.

**Classification**  
Recommended v0.1 operation; conflict resolution; operation extensibility.

**Notes**  
The phrase “at least” leaves the operation vocabulary extensible and does not weaken support for the listed baseline operation.

---

## REM-07-068 — Operation-type identification

**Source**  
Section 5: “An operation must identify” the operation type.

**Requirement**  
An Operation MUST identify its operation type.

**Classification**  
Mandatory Operation field; operation semantics; validation.

---

## REM-07-069 — Operation-target identification

**Source**  
Section 5: “An operation must identify” the target record or collection.

**Requirement**  
An Operation MUST identify its target Relay Record or collection.

**Classification**  
Mandatory Operation field; resource targeting; validation.

---

## REM-07-070 — Expected-state identification

**Source**  
Section 5: “An operation must identify” the expected current state where applicable.

**Requirement**  
An Operation MUST identify the expected current repository state where applicable.

**Classification**  
Mandatory Operation field; optimistic concurrency; validation.

**Notes**  
The “where applicable” qualification is retained; not every Operation requires an expected-state value.

---

## REM-07-071 — Resulting-content identification

**Source**  
Section 5: “An operation must identify” the resulting content or content hash.

**Requirement**  
An Operation MUST identify the resulting content or its Content Hash.

**Classification**  
Mandatory Operation field; content integrity; validation.

**Notes**  
The source permits either the content or its hash according to the operation form.

---

## REM-07-072 — Submitting-actor identification

**Source**  
Section 5: “An operation must identify” the submitting application or authority.

**Requirement**  
An Operation MUST identify the submitting Application or authority.

**Classification**  
Mandatory Operation field; attribution; validation.

**Notes**  
The alternative preserves direct-authority and Application-mediated submission paths.

---

## REM-07-073 — Permission-Grant identification

**Source**  
Section 5: “An operation must identify” the relevant Permission Grant.

**Requirement**  
An Operation MUST identify the relevant Permission Grant.

**Classification**  
Mandatory Operation field; delegated authority; validation.

---

## REM-07-074 — Operation-condition identification

**Source**  
Section 5: “An operation must identify” the operation-specific conditions.

**Requirement**  
An Operation MUST identify its operation-specific conditions.

**Classification**  
Mandatory Operation field; validation conditions; validation.

---

## REM-07-075 — Operation JSON is non-normative

**Source**  
Section 5 provides an example JSON update Operation containing an operation type, Record URI, expected version, new Content Hash, submitting Application and Permission Grant.

**Requirement**  
**Non-normative Example:** an update Operation may be represented using fields for the operation type, Record URI, expected version, new Content Hash, submitting Application and Permission Grant.

**Classification**  
Non-normative; illustrative JSON; Operation representation.

**Notes**  
The example field names and values do not select the final canonical serialisation or constrain equivalent protocol representations.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 1–5 of `design-notes/07-commit-and-verification-model.md`.
- Section 6 and later validation, Commit structure, hashing, signing and lifecycle requirements are excluded.
- Later concepts are mentioned only where required to preserve an explicit boundary or qualification already stated in Sections 1–5.

## Numbering verification

- First requirement: `REM-07-001`.
- Final requirement: `REM-07-075`.
- Seventy-five identifiers are continuous, unique and ordered according to the source sections.
- No identifier was inherited from a prior draft.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Notes preserve extensibility, applicability and evidence-boundary qualifications.
- Each independently testable verification capability, boundary, core component, baseline Operation type and mandatory Operation field is separately traceable.

## Normative-language verification

- Source “must” statements remain `MUST`.
- Source “should support at least” operations remain `SHOULD` and retain extensibility.
- Source “may establish” verification capabilities remain `MAY`.
- Declarative definitions and component lists are expressed as testable model requirements without changing their substance.
- “Does not automatically establish” boundaries are expressed as prohibitions against overclaiming verification results.
- No blockchain, cryptocurrency, consensus or central-authority dependency is introduced.

## Non-normative verification

- The illustrative Commit-operation list at `REM-07-005` is retained as non-normative.
- The Provider-threat list at `REM-07-020` is retained as non-normative.
- The JSON Operation example at `REM-07-075` is retained as non-normative.
- Example values and field names are not promoted into canonical serialisation requirements.

## Editorial verification

- A Commit remains signed, ordered, verifiable and tied to accepted Repository changes.
- Repository integrity and continuity remain the model's purpose.
- Verification capabilities remain distinct from factual truth, human authorship, informed understanding, privacy compliance, exact real-world time, absence of AI assistance and issuer trust.
- All fourteen core components remain represented.
- All eleven recommended Relay v0.1 Operation types and all seven mandatory Operation fields remain individually traceable.
