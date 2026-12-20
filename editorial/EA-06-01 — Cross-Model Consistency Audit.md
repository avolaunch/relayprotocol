# EA-06-01 — Cross-Model Consistency Audit

**Editorial Programme:** EA-06 — Consistency Audit  
**Scope:** Design Models 01–15 and their canonical EA-05 catalogues  
**Status:** In progress — structural and initial semantic pass  
**Audit rule:** Canonical requirements and source models remain unchanged during this audit. Findings and proposed dispositions are recorded first.

## 1. Purpose

This audit checks whether the completed model-by-model documentation agrees across subsystem boundaries. It compares the authoritative design models, consolidated requirements catalogues, canonical terminology, invariant references and requirement cross-references.

The EA-05 completion table records that each model has completed its extraction, review, catalogue and canonicalisation stages. EA-06 checks how those completed artefacts fit together.

## 2. Scope and initial checks

The initial pass covered all 15 authoritative design models and all 15 consolidated EA-05 catalogues.

| Check | Result |
|---|---|
| Design models present | 15 of 15 |
| Consolidated catalogues present | 15 of 15 |
| Catalogue requirement identifiers | 4,327 unique identifiers |
| Identifier sequence within each catalogue | Continuous; no gaps or duplicates detected |
| Cross-catalogue requirement references | No unresolved `REL-*` identifiers detected |
| Invariant references | All references fall within the indexed `CI-01`–`CI-12` and `AI-01`–`AI-10` sets |
| Explicit normative-count statistics | Matched extracted identifier counts in all catalogues that publish the statistic |

These checks confirm numbering and reference integrity. They do not by themselves establish that source requirements have been mapped completely or that similar requirements agree in meaning and strength.

## 3. Initial findings

### EA06-F01 — REM-02 remediation rows are not represented in EA-05-02

The REM-02 remediation addendum contains source-backed normative rows from `RREM-0233` through `RREM-0282`, including encryption, application obligations, export completeness, migration activation, fork handling, availability and the deleted-Blob invariant. The addendum also correctly keeps open questions and provisional assumptions outside the normative set.

The canonical EA-05-02 catalogue contains `REL-REP-001`–`REL-REP-119`; its source references end at `RREM-0224` and contain no references to the addendum. The original catalogue was restored unchanged after the REM reconstruction, so this remains an open traceability question.

**Disposition needed:** For each normative addendum row, determine whether it is already covered by an existing `REL-REP` entry, should be mapped as a source crosswalk, or needs a separately versioned catalogue revision. Do not treat editorial, open-question, source-definition or provisional rows as new normative requirements.

### EA06-F02 — Authority-bearing Relationship strength needs reconciliation

In the Relationship catalogue, `REL-REL-075` says the model **MAY** support Relationship Types that convey limited authority, citing source Section 8. `REL-REL-182` says the model **MUST** support authority-bearing relationship types, citing `REM-05-251` and Section 24.

Section 24 describes cases where relationships grant authority and says such relationships must specify capabilities, scope, duration, approval, revocation, evidence and redelegation. It does not explicitly require implementations to support such relationship types. The two catalogue statements therefore need a source-level interpretation and modal-strength reconciliation.

**Proposed disposition:** Preserve the optional support boundary from Section 8, while expressing mandatory conditions for any authority-bearing relationship type that an implementation does support.

### EA06-F03 — Exact duplicate Repository export requirements

`REL-REP-014` and `REL-REP-084` have the same title and identical statement: every Relay Repository **MUST** support protocol-defined export. They cite different source rows and appear in separate catalogue parts.

**Disposition needed:** Confirm whether the second entry provides distinct section traceability that should remain as a cross-reference, or whether one requirement should be canonical and the other point to it.

### EA06-F04 — Canonical Commit terminology is not applied consistently

EA-04 lists **Commit** as the canonical term and says to avoid **Relay Commit**, except potentially on first introduction. The EA-05-07 consolidated catalogue contains 46 occurrences of “Relay Commit,” including 37 requirement entries.

**Disposition needed:** Check each use against the EA-04 rule. Preserve a longer form only where a specific distinction is needed and document that exception; otherwise use the canonical term.

### EA06-F05 — Identity catalogue approval status is ambiguous

The consolidated EA-05-01 file ends with **Founder Review Draft**, an approval checklist with eight unchecked items and wording that the catalogue becomes canonical upon approval. The Master Index lists the Identity catalogue as canonical v1.0.

This may reflect different meanings of “canonical”: an assembled canonical artefact versus founder-approved publication status.

**Disposition needed:** Clarify the status vocabulary in the catalogue and index. The audit does not infer founder approval from the existence of a v1.0 filename.

### EA06-F06 — EA-05-01 and EA-05-02 catalogue review records are not separately archived

The editorial directory contains standalone catalogue review files for EA-05-03 through EA-05-15, but none named EA-05R-01 or EA-05R-02. The project status table records both EA review stages as complete.

**Disposition needed:** Confirm whether the review evidence is embedded in the catalogue parts or retained in another authoritative record. If so, link it from the index; if not, archive the completed review record without reopening the canonical catalogues.

### EA06-F07 — Controller terminology differs from the canonical terminology map

EA-04 lists **Controller** as canonical and marks **Identity Controller** as an avoid/retire form when treated as a separate defined term. The Ecosystem Roles Model defines an **Identity Controller** role in Section 5, and EA-05-11 contains ten requirements using the term.

**Disposition needed:** Decide whether the Ecosystem Roles Model is intentionally defining a distinct role, or whether it should use the EA-04 canonical term **Controller**. Align the model, catalogue and terminology map according to that decision.

### EA06-F08 — Export completeness classifications differ across catalogues

`REL-MIG-120` permits a completeness label using “another protocol-defined classification” beyond the seven listed categories. `REL-PRV-067` provides the same seven categories as a closed list. The corresponding source text in Migration Section 18 and Provider Compliance Section 26 lists the same seven categories and does not state the additional open-ended option.

**Disposition needed:** Determine whether the catalogue's additional category option is intended. If not, align `REL-MIG-120` with the seven source-listed categories; if it is, record the source basis and make the provider requirement consistent.

## 4. Repeated-title and overlap scan

A scan of the 4,327 catalogue requirements found 19 groups with repeated titles. These are not automatically defects: most have different statements or operate at different layers, such as a rule and its conformance test. The one exact duplicate statement found is recorded as EA06-F03. The authority-bearing relationship pair and export-completeness pair have separate source and modal-strength issues recorded as EA06-F02 and EA06-F08.

Other repeated-title groups are retained as candidate overlaps for the remaining semantic pass. Their disposition must preserve cross-model boundaries where one catalogue defines a protocol rule and another states a provider, application or test obligation.

## 5. Next audit work

Continue the semantic cross-model pass over these boundaries:

1. identity authority, application/client and provider roles;
2. repository, record and Commit authority;
3. permissions, relationship authority and revocation;
4. migration, synchronisation, discovery and repository availability;
5. schema evolution, unknown-data preservation and event delivery;
6. provider/application obligations, conformance and governance.

Then record any additional findings, assign dispositions, and prepare a remediation plan. EA-06 remains in progress until each finding is resolved or explicitly accepted as an editorial decision.
