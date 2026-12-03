# REM-07 Part 2 — Commit and Verification Requirement Extraction Matrix (Sections 6–10)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 6–10 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-075`.

---

## Extraction scope

This part covers:

6. Operation validation
7. Commit
8. Commit atomicity
9. Commit ordering
10. Initial commit

Requirement identifiers continue at `REM-07-076`.

---

# 6. Operation validation

## REM-07-076 — Pre-acceptance structural validation

**Source**  
Section 6 requires repository validation before an Operation is accepted; Section 6.1 requires the Operation to follow the protocol format.

**Requirement**  
Before accepting an Operation into a Commit, a Relay Repository MUST validate that the Operation follows the required protocol format.

**Classification**  
Mandatory pre-acceptance validation; structural validity; protocol format.

---

## REM-07-077 — Pre-acceptance schema validation

**Source**  
Section 6 requires repository validation before acceptance; Section 6.2 requires the resulting record to satisfy its declared schema.

**Requirement**  
Before accepting an Operation into a Commit, a Relay Repository MUST validate that the resulting Relay Record satisfies its declared Schema.

**Classification**  
Mandatory pre-acceptance validation; schema validity; Record conformance.

---

## REM-07-078 — Pre-acceptance authority validation

**Source**  
Section 6 requires repository validation before acceptance; Section 6.3 requires the submitter to have permission.

**Requirement**  
Before accepting an Operation into a Commit, a Relay Repository MUST validate that the submitter has permission to perform the Operation.

**Classification**  
Mandatory pre-acceptance validation; authority validity; Permission Grant.

---

## REM-07-079 — Pre-acceptance state validation

**Source**  
Section 6 requires repository validation before acceptance; Section 6.4 requires compatibility with current repository state.

**Requirement**  
Before accepting an Operation into a Commit, a Relay Repository MUST validate that the Operation is compatible with the current repository state.

**Classification**  
Mandatory pre-acceptance validation; state validity; concurrency.

---

## REM-07-080 — State-validity examples are non-normative

**Source**  
Section 6.4 gives current expected version, unused Record Key, existing target, non-reuse of a deleted Record Key and respected singleton constraints as examples of state validity.

**Requirement**  
**Non-normative Example:** state validation may check that the expected version is current, the Record Key is unused, the target Record exists, a deleted Record Key is not reused and singleton constraints are respected.

**Classification**  
Non-normative; illustrative state checks; Operation validation.

**Notes**  
The examples do not limit other state-validity rules.

---

## REM-07-081 — Pre-acceptance policy validation

**Source**  
Section 6 requires repository validation before acceptance; Section 6.5 requires the Operation not to violate applicable repository or Provider policy.

**Requirement**  
Before accepting an Operation into a Commit, a Relay Repository MUST validate that the Operation does not violate applicable Repository or Provider policy.

**Classification**  
Mandatory pre-acceptance validation; policy validity; Provider policy.

---

## REM-07-082 — Policy rejection remains distinguishable

**Source**  
Section 6.5: “Policy rejection must remain distinguishable from protocol-invalid authority.”

**Requirement**  
A policy-based Operation rejection MUST remain distinguishable from rejection caused by protocol-invalid authority.

**Classification**  
Error classification; policy boundary; authority validation.

---

# 7. Commit

## REM-07-083 — Commit atomicity in definition

**Source**  
Section 7: “A Commit is an atomic group of validated operations accepted into the repository history.”

**Requirement**  
A Relay Commit MUST represent its contained Operations as one atomic group.

**Classification**  
Core object definition; atomicity; Commit structure.

---

## REM-07-084 — Commit contains validated operations

**Source**  
Section 7: “A Commit is an atomic group of validated operations...”

**Requirement**  
A Relay Commit MUST contain only Operations that have passed the applicable validation requirements.

**Classification**  
Core object definition; validated Operations; acceptance.

---

## REM-07-085 — Commit acceptance into repository history

**Source**  
Section 7: a Commit is a group of validated Operations “accepted into the repository history.”

**Requirement**  
A Relay Commit MUST represent Operations accepted into the Relay Repository history.

**Classification**  
Core object definition; canonical history; acceptance.

---

## REM-07-086 — Commit JSON is non-normative

**Source**  
Section 7 provides an example JSON Commit containing repository, version, previous Commit, creation time, Operations, resulting State Root, authorisation and signature fields.

**Requirement**  
**Non-normative Example:** a Commit may be represented with repository, Commit version, previous-Commit, creation-time, Operation, resulting-State-Root, authorisation and signature data.

**Classification**  
Non-normative; illustrative JSON; Commit representation.

**Notes**  
Example field names, values and nesting do not select the final canonical serialisation.

---

## REM-07-087 — Exact Commit serialisation remains provisional

**Source**  
Section 7: “The exact serialisation remains provisional.”

**Requirement**  
The exact Relay Commit serialisation MUST remain explicitly marked provisional until selected through a later documented protocol decision.

**Classification**  
Provisional design status; Commit serialisation; editorial boundary.

**Notes**  
This preserves the source status and does not select JSON or another encoding.

---

# 8. Commit atomicity

## REM-07-088 — Atomic acceptance of all Operations

**Source**  
Section 8: “All operations in a commit must either: be accepted together...”

**Requirement**  
All Operations in a Commit MUST be accepted together.

**Classification**  
Commit atomicity; all-or-nothing acceptance; repository state.

---

## REM-07-089 — Atomic failure of all Operations

**Source**  
Section 8: all Operations in a Commit must either be accepted together “or fail together.”

**Requirement**  
If a Commit cannot be accepted in full, all of its Operations MUST fail together.

**Classification**  
Commit atomicity; all-or-nothing failure; rollback.

---

## REM-07-090 — No partial application represented as valid

**Source**  
Section 8: “A repository must not apply only part of a commit while representing the commit as valid.”

**Requirement**  
A Relay Repository MUST NOT apply only part of a Commit while representing that Commit as valid.

**Classification**  
Commit atomicity; partial-application prohibition; claim accuracy.

---

## REM-07-091 — Atomic-workflow example is non-normative

**Source**  
Section 8 illustrates a Commit containing article creation, cover-image attachment and project-index update where image-validation failure prevents silent partial application.

**Requirement**  
**Non-normative Example:** if validation of one Operation in a multi-Operation Commit fails, the Repository does not silently apply the remaining article or index changes as a valid Commit.

**Classification**  
Non-normative; illustrative atomic workflow; validation failure.

---

# 9. Commit ordering

## REM-07-092 — Previous canonical Commit reference

**Source**  
Section 9: “Each non-initial commit must identify the previous canonical commit.”

**Requirement**  
Each non-initial Relay Commit MUST identify the previous canonical Commit.

**Classification**  
Commit ordering; previous-Commit reference; canonical continuity.

---

## REM-07-093 — Commit-chain notation is non-normative

**Source**  
Section 9 illustrates ordered history as “Commit A → Commit B → Commit C”.

**Requirement**  
**Non-normative Example:** a linear canonical Commit history may be illustrated as Commit A followed by Commit B followed by Commit C.

**Classification**  
Non-normative; illustrative ordering; Commit chain.

---

## REM-07-094 — Next Commit references current predecessor

**Source**  
Section 9: Commit C is valid as the next canonical Commit only if “it references Commit B”.

**Requirement**  
A candidate next canonical Commit MUST reference its immediate canonical predecessor.

**Classification**  
Commit ordering; ancestry; continuity.

---

## REM-07-095 — Referenced predecessor is current Head

**Source**  
Section 9: Commit C is valid as the next canonical Commit only if “Commit B is the current Repository Head”.

**Requirement**  
The previous Commit referenced by a candidate next canonical Commit MUST be the current Repository Head.

**Classification**  
Stale-head prevention; canonical ordering; Repository Head.

---

## REM-07-096 — Next Commit authority is valid

**Source**  
Section 9: Commit C is valid as the next canonical Commit only if “its authority is valid”.

**Requirement**  
A candidate next canonical Commit MUST have valid authority.

**Classification**  
Commit validity; authority; canonical acceptance.

---

## REM-07-097 — Next Commit Operations pass validation

**Source**  
Section 9: Commit C is valid as the next canonical Commit only if “its operations pass validation”.

**Requirement**  
Every Operation in a candidate next canonical Commit MUST pass applicable validation.

**Classification**  
Commit validity; Operation validation; canonical acceptance.

---

## REM-07-098 — Ordered repository history

**Source**  
Section 9: “This creates an ordered repository history.”

**Requirement**  
A Relay Repository MUST maintain its canonical Commit history in an ordered form determined by previous-Commit references.

**Classification**  
Repository history; ordering; canonical continuity.

---

# 10. Initial commit

## REM-07-099 — First Commit is Genesis Commit

**Source**  
Section 10: “The first repository commit is the Genesis Commit.”

**Requirement**  
The first Commit in a Relay Repository MUST be designated the Genesis Commit.

**Classification**  
Genesis definition; initial Commit; repository history.

---

## REM-07-100 — Genesis has no previous repository Commit

**Source**  
Section 10: “It has no previous repository commit.”

**Requirement**  
A Genesis Commit MUST NOT identify a previous Commit in the same Relay Repository.

**Classification**  
Genesis structure; history root; previous-Commit absence.

---

## REM-07-101 — Genesis Repository Identifier

**Source**  
Section 10: the Genesis Commit “should identify” the Repository Identifier.

**Requirement**  
A Genesis Commit SHOULD identify the Repository Identifier.

**Classification**  
Recommended Genesis field; repository identity; initial verification.

---

## REM-07-102 — Genesis Relay Identifier

**Source**  
Section 10: the Genesis Commit “should identify” the associated Relay Identifier.

**Requirement**  
A Genesis Commit SHOULD identify the associated Relay Identifier.

**Classification**  
Recommended Genesis field; identity association; initial verification.

---

## REM-07-103 — Genesis repository format

**Source**  
Section 10: the Genesis Commit “should identify” the initial repository format.

**Requirement**  
A Genesis Commit SHOULD identify the initial Repository format.

**Classification**  
Recommended Genesis field; format version; initial verification.

---

## REM-07-104 — Genesis schema rules

**Source**  
Section 10: the Genesis Commit “should identify” the initial schema rules.

**Requirement**  
A Genesis Commit SHOULD identify the initial Schema rules.

**Classification**  
Recommended Genesis field; schema baseline; initial verification.

---

## REM-07-105 — Genesis creation time

**Source**  
Section 10: the Genesis Commit “should identify” the creation time.

**Requirement**  
A Genesis Commit SHOULD identify its creation time.

**Classification**  
Recommended Genesis field; temporal metadata; initial verification.

---

## REM-07-106 — Genesis Identity Document reference

**Source**  
Section 10: the Genesis Commit “should identify” the initial Identity Document reference.

**Requirement**  
A Genesis Commit SHOULD identify the initial Identity Document reference.

**Classification**  
Recommended Genesis field; historical authority; initial verification.

---

## REM-07-107 — Genesis authority

**Source**  
Section 10: the Genesis Commit “should identify” the initial authority.

**Requirement**  
A Genesis Commit SHOULD identify the initial authority.

**Classification**  
Recommended Genesis field; authorisation; initial verification.

---

## REM-07-108 — Genesis Repository Head

**Source**  
Section 10: the Genesis Commit “should identify” the initial Repository Head.

**Requirement**  
A Genesis Commit SHOULD identify the initial Repository Head.

**Classification**  
Recommended Genesis field; canonical state; initial verification.

---

## REM-07-109 — Genesis JSON is non-normative

**Source**  
Section 10 provides an example Genesis Commit with repository, null previous Commit, genesis type, Identity Document, resulting State Root and signature fields.

**Requirement**  
**Non-normative Example:** a Genesis Commit may be represented using repository, null previous-Commit, genesis-type, Identity Document, resulting-State-Root and signature data.

**Classification**  
Non-normative; illustrative JSON; Genesis representation.

**Notes**  
The example does not select canonical field names or serialisation.

---

## REM-07-110 — Genesis anchors later verification

**Source**  
Section 10: “The Genesis Commit anchors later repository verification.”

**Requirement**  
The Genesis Commit MUST provide the history anchor for later verification of the Relay Repository.

**Classification**  
Verification anchor; Genesis Commit; repository continuity.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 6–10.
- Section 11 and later identifier, serialisation, hashing and cryptographic requirements are excluded.
- The provisional exact-serialisation marker from Section 7 remains explicit.

## Numbering verification

- Previous endpoint: `REM-07-075`.
- Current range: `REM-07-076` through `REM-07-110`.
- Thirty-five identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Operation-validation categories, next-Commit validity conditions and Genesis fields remain independently traceable.
- Applicability and alternative-value qualifications remain intact.

## Normative-language verification

- All five pre-acceptance validation categories retain mandatory strength.
- The policy/authority rejection distinction remains `MUST`.
- Atomic acceptance, failure and no-partial-validity rules retain mandatory strength.
- Genesis fields retain source `SHOULD` strength.
- No example JSON or notation is promoted into canonical encoding.

## Non-normative and provisional verification

- State-validity examples, Commit JSON, atomic workflow, Commit-chain notation and Genesis JSON remain non-normative.
- Exact Commit serialisation remains explicitly provisional and no encoding is selected.

## Editorial verification

- A Commit remains an atomic group of validated Operations accepted into ordered Repository history.
- The previous-Commit reference and current-Head condition remain distinct checks.
- The Genesis Commit remains the no-predecessor history anchor.
