# REM-12 Part 22 — Provider Compliance Requirement Extraction Matrix (Sections 106–110)

## Document status

**Canonical editorial extraction**

This document accounts for Sections 106–110 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part follows the REM-12 sequence endpoint at `REM-12-229`.

---

## Extraction scope

Sections 106–109 are non-compliant examples. Section 110 is an unresolved design question about the minimum service set required for use of the unqualified “Relay Provider” term.

No normative requirement identifiers are allocated in this part.

---

## Source-accounting record

### Section 106 — First-party lock-in

The section describes a Provider that permits only its own Application to create or update Records and classifies that behaviour as non-compliant with Application-access requirements.

**Editorial treatment:** Non-compliant example; no new requirement extracted.

### Section 107 — Hidden AI processing

The section describes use of private hosted Records for general model training without a separately declared role and valid authority and classifies that behaviour as violating role and Permission compliance.

**Editorial treatment:** Non-compliant example; no new requirement extracted.

### Section 108 — Migration without cutover integrity

The section describes continued writes at source and destination without fork controls after Repository copying and classifies that behaviour as non-compliant migration.

**Editorial treatment:** Non-compliant example; no new requirement extracted.

### Section 109 — Unverifiable export

The section describes an export lacking hashes, Commits and a declared Repository Head that requires Provider software for interpretation and classifies that behaviour as failing independent-export compliance.

**Editorial treatment:** Non-compliant example; no new requirement extracted.

### Section 110 — Minimum compliance profile

The section asks which service set an operator must implement before using the unqualified term “Relay Provider” instead of a specialised profile name.

**Editorial treatment:** Unresolved design question; no service set or terminology threshold selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 106–110; Section 111 and later open questions are excluded.
- All four non-compliant examples are explicitly accounted for.
- The minimum-compliance-profile question remains unresolved.
- No example has been promoted into a duplicate normative requirement.

## Numbering verification

- Previous endpoint: `REM-12-229`.
- Current part allocates no requirement identifiers.
- Next available identifier remains `REM-12-230`.

## Traceability verification

- Each source section has an explicit editorial treatment.
- First-party lock-in, hidden AI processing, cutover-integrity failure and unverifiable export remain traceable as non-compliant examples.
- The unqualified “Relay Provider” threshold remains traceable as an open question.

## Normative-language verification

- No new normative language has been created from examples or questions.
- Existing requirements governing third-party access, declared roles, valid authority, fork control, export integrity and Provider independence remain unaffected.

## Non-normative verification

- Sections 106–109 remain non-compliant examples.
- No example-specific implementation detail is treated as an exhaustive definition of non-compliance.

## Open-question verification

- No answer is selected for the minimum service set required to use “Relay Provider” without qualification.
- No specialised profile name, operation set or accreditation threshold is inferred.

## Editorial verification

- Provider, Relay Provider, Application, Record, Permission, Repository, Commit and Repository Head terminology follows established capitalisation.
- No unrelated source material or Section 111+ content has been imported.
