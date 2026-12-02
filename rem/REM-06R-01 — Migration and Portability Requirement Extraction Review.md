# REM-06R-01 — Migration and Portability Requirement Extraction Review

## Document status

**Canonical requirement-extraction review**

This document reviews the completed REM-06 extraction series against the authoritative source model, `design-notes/06-migration-and-portability-model.md`.

The review covers all eighteen extraction parts, Sections 1–89 and identifiers `REM-06-001` through `REM-06-604`.

The source model is authoritative. The extraction matrices do not override source wording where the two differ.

---

# 1. Review objectives

The review verifies:

1. complete source-section coverage;
2. continuous and unique requirement numbering;
3. traceability to source statements;
4. preservation of `MAY`, `SHOULD`, `MUST` and negative modal strength;
5. absence of unsupported normative promotion;
6. absence of material omission;
7. correct decomposition of independently testable lists;
8. preservation of technical, legal and policy qualifications;
9. preservation of non-normative examples;
10. preservation of unresolved questions;
11. preservation of provisional Relay v0.1 decisions;
12. separation of extraction defects from acceptable editorial explanation.

The review does not redesign the Migration and Portability Model or resolve its open questions.

---

# 2. Coverage and numbering audit

| Parts | Source sections | Requirement range | Result |
|---|---:|---:|---|
| 1–4 | 1–20 | REM-06-001–153 | Covered |
| 5–8 | 21–40 | REM-06-154–274 | Covered |
| 9–12 | 41–60 | REM-06-275–384 | Covered |
| 13–16 | 61–80 | REM-06-385–521 | Covered |
| 17–18 | 81–89 | REM-06-522–604 | Covered |

## Numbering result

- 604 identifiers are present.
- The sequence is continuous from `REM-06-001` through `REM-06-604`.
- No duplicate identifier is present.
- Every entry contains **Source**, **Requirement** and **Classification**.

## Section coverage result

All numbered source sections are represented. Section 89's editorial hand-off to the Commit and Verification Model is correctly excluded as a Migration and Portability requirement.

---

# 3. Overall assessment

REM-06 is structurally complete and substantively faithful across the great majority of its 604 entries.

The review confirmed correct treatment of:

- definitions and declarative invariants;
- independently testable compound lists;
- conditional blob, rollback, legal and jurisdictional rules;
- migration-fork and split-brain safeguards;
- non-normative examples and worked scenarios;
- all twelve Section 87 open questions;
- all eighteen Section 88 provisional decisions;
- the final Provider-replaceability principle.

Two local normative-expression defects require targeted remediation before catalogue generation.

---

# 4. Findings

## REM-06R-F01 — Maximum-one-writer invariant is expressed as permission

**Affected entry**  
`REM-06-562`

**Source evidence**  
Section 84 introduces fifteen rules that “must always remain true”. Invariant 7 states:

> Only one provider may accept canonical writes after cutover unless an explicit multi-provider protocol is used.

**Current extraction issue**  
The requirement says:

> Only one Provider MAY accept canonical writes after cutover unless an explicit multi-provider protocol is used.

Uppercase `MAY` reads as a permission granted to one Provider. It does not directly encode the invariant's maximum-one constraint and can be misread as optional single-writer behaviour.

**Required remediation**  
Express the invariant as a prohibition on multiple canonical writers:

> After cutover, an implementation MUST NOT permit more than one Provider to accept canonical writes unless an explicit multi-provider protocol is used.

**Severity**  
Material normative-expression defect; local remediation only.

---

## REM-06R-F02 — Provisional disclosure decision loses explicit MUST strength

**Affected entry**  
`REM-06-602`

**Source evidence**  
Section 88 provisionally assumes:

> loss of unreplicated recent commits must be disclosed

**Current extraction issue**  
The requirement says that Relay v0.1 “provisionally assumes” disclosure but omits the source's explicit `MUST`.

Provisional status and normative strength are independent. A provisional decision may still contain a mandatory rule within the current working baseline.

**Required remediation**  
Retain both properties:

> **Provisional — Relay v0.1:** loss of unreplicated recent commits MUST be disclosed.

**Severity**  
Material modal-strength defect; local remediation only.

---

# 5. Items reviewed and accepted

## 5.1 Declarative definitions and invariants

Declarative source statements were appropriately converted into testable requirements where the source defines migration, authority, continuity or a rule that must remain true. This includes stable identifiers, Repository Heads, Record URIs, destination verification and Provider replaceability.

## 5.2 Responsibilities expressed as lists

Source and Destination Provider responsibilities were decomposed into independently testable entries. The decomposition does not add new responsibility categories.

## 5.3 Conditional permissions

Conditional `MAY` rules retain their conditions, including deferred blob transfer, rollback windows, legal limits, service unbundling, collection migration and schema conversion.

## 5.4 Non-normative material

Illustrative migration reasons, replica roles, mirror benefits, retention reasons, checkpoints and compliance scenarios remain explicitly non-normative. They do not create independent conformance obligations.

## 5.5 Open design questions

`REM-06-574` through `REM-06-585` preserve all twelve Section 87 questions as unresolved **Open Question** entries. No answer is invented.

## 5.6 Provisional decisions

`REM-06-586` through `REM-06-603` visibly preserve Section 88's provisional status. Finding F02 concerns only the lost mandatory strength inside one provisional decision.

## 5.7 Worked compliance scenarios

The basic and emergency Alice scenarios are retained for traceability without converting scenario-specific identifiers, Providers or Repository Heads into protocol requirements.

---

# 6. Omission audit

No missing numbered source section or blocking conceptual omission was identified.

The audit specifically confirmed coverage of:

- normal, interrupted, emergency and rollback migration;
- repository, blob, application-grant and relationship continuity;
- provider disappearance, split brain and explicit fork resolution;
- encryption, schema preservation and legal restrictions;
- replication, mirrors and partial-service boundaries;
- user experience, exit planning and shutdown;
- required v0.1 operations, invariants, open questions and provisional decisions.

---

# 7. Duplication audit

Repeated concepts across operational sections, migration invariants and compliance scenarios are traceable reinforcement rather than conflicting duplicate requirements.

No duplicate identifier or contradictory duplicate obligation was found. Repetition should remain visible because later catalogue work may consolidate requirements only after preserving their multiple source locations.

---

# 8. Terminology audit

Controller, Source Provider, Destination Provider, Recovery Authority, Identity Document, Relay Identifier, Repository Identifier, Repository Head, Record URI, Permission Grant and Migration Receipt are used consistently.

Capitalisation differences inside quoted source text do not affect extracted terminology.

---

# 9. Severity summary

| Finding | Affected entry | Severity | Required action |
|---|---|---|---|
| REM-06R-F01 | REM-06-562 | Material | Restore maximum-one-writer invariant |
| REM-06R-F02 | REM-06-602 | Material | Restore explicit `MUST` within provisional decision |

No broad rewrite or renumbering is required.

---

# 10. Required remediation set

1. amend `REM-06-562` without changing its identifier, source attribution or explicit multi-provider exception;
2. amend `REM-06-602` without removing its provisional Relay v0.1 marker;
3. preserve all unaffected entries unchanged;
4. re-run full numbering, traceability, open-question and provisional-status checks;
5. create a short post-remediation verification review before catalogue generation.

---

# 11. Final review verdict

## Verdict: **Targeted remediation required before catalogue generation**

REM-06 is complete, continuously numbered and broadly faithful to the authoritative source. It has no missing source section, blocking conceptual omission or unresolved review ambiguity.

Two local defects could alter downstream conformance interpretation if carried into the Requirements Catalogue. They must be corrected and verified first.

---

# 12. Final editorial QA

This review has been checked for:

- all eighteen REM-06 parts and all 89 source sections;
- continuous range `REM-06-001` through `REM-06-604`;
- evidence-based findings tied to exact source wording;
- distinction between provisional status and normative strength;
- preservation of open questions and non-normative scenarios;
- explicit remediation for each defect;
- absence of invented requirements;
- a clear catalogue-readiness verdict.

No finding was added solely to increase finding count.
