# REM-12 Part 5 — Provider Compliance Requirement Extraction Matrix (Sections 21–25)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 21–25 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-060`.

---

## Extraction scope

This part covers deletion-state accuracy, fork handling, independent verification, Provider-independent standard export and complete-export contents.

Requirement identifiers continue at `REM-12-061`.

---

## REM-12-061 — Deletion-state distinction

**Source**  
Section 21 lists states the Provider must distinguish.

**Requirement**  
A Provider **MUST** distinguish between:

1. an active Record;
2. a hidden Record;
3. a logically deleted Record;
4. a content-erased Record;
5. a Provider-restricted Record;
6. a legally withheld Record; and
7. an unavailable Record.

**Classification**  
Provider compliance; deletion state; state distinction.

---

## REM-12-062 — No display-based deletion claim

**Source**  
Section 21 states that the Provider must not report content as deleted merely because it has stopped displaying it.

**Requirement**  
A Provider **MUST NOT** report content as deleted merely because the Provider has stopped displaying it.

**Classification**  
Provider compliance; deletion accuracy; reporting prohibition.

---

## REM-12-063 — Repository-fork detection and reporting

**Source**  
Section 22 states that the Provider must detect and report Repository forks.

**Requirement**  
A Provider **MUST** detect and report Repository forks.

**Classification**  
Repository compliance; fork detection; fork reporting.

---

## REM-12-064 — No unsupported canonical-branch selection

**Source**  
Section 22 states that, during an unresolved fork, the Provider must not silently choose a canonical branch without a valid resolution basis.

**Requirement**  
During an unresolved fork, a Provider **MUST NOT** silently choose a canonical branch without a valid resolution basis.

**Classification**  
Repository compliance; unresolved fork; canonical branch; resolution basis.

---

## REM-12-065 — Fork-safety support

**Source**  
Section 22 lists fork-handling capabilities the Provider should support.

**Requirement**  
A Provider **SHOULD** support:

1. read-only safety mode;
2. branch inspection;
3. Resolution Commit processing; and
4. Controller-authorised reconciliation.

**Classification**  
Repository compliance; fork handling; recommended capabilities.

---

## REM-12-066 — Independent-verification information exposure

**Source**  
Section 23 lists information the Provider must expose for independent verification.

**Requirement**  
A Provider **MUST** expose sufficient information for an independent verifier to check:

1. the Identity Document chain;
2. Commit ancestry;
3. Commit signatures;
4. Repository state;
5. Records;
6. Blobs;
7. export integrity; and
8. migration integrity.

**Classification**  
Provider compliance; independent verification; information exposure.

---

## REM-12-067 — Provider-controlled dashboard insufficiency

**Source**  
Section 23 states that a Provider-controlled dashboard alone is not independent verification.

**Requirement**  
A Provider-controlled dashboard alone **MUST NOT** be treated as independent verification.

**Classification**  
Provider compliance; independent verification; dashboard limitation.

---

## REM-12-068 — Provider-independent standard export

**Source**  
Section 24 states that a compliant Provider must support a documented Provider-independent Relay export.

**Requirement**  
A compliant Provider **MUST** support a documented Provider-independent Relay export.

**Classification**  
Export compliance; standard export; Provider independence.

---

## REM-12-069 — No source-Provider dependency for export use

**Source**  
Section 24 lists dependencies that a compliant export must not require.

**Requirement**  
A compliant Relay export **MUST NOT** require:

1. proprietary Provider software to read;
2. an active paid subscription to verify;
3. an Application-specific account;
4. access to undocumented internal APIs; or
5. continued operation of the source Provider.

**Classification**  
Export compliance; Provider independence; dependency prohibition.

---

## REM-12-070 — Complete-export contents

**Source**  
Section 25 lists content that a complete export must include or validly reference.

**Requirement**  
A complete Relay export **MUST** include or validly reference:

1. the Relay Identifier;
2. the Repository Identifier;
3. Identity Document information;
4. Repository metadata;
5. the current Repository Head;
6. Commit history required by the declared profile;
7. Records;
8. Tombstones;
9. Blobs or a Blob manifest;
10. Schemas or verifiable Schema references;
11. Application Grant metadata required for continuity;
12. integrity data;
13. an export manifest; and
14. a completeness declaration.

**Classification**  
Export compliance; complete export; required contents.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 21–25; Section 26 and later completeness-declaration requirements are excluded.
- No deletion-state encoding, fork-resolution algorithm, verification interface, export serialisation or transport is selected.
- Fork-safety support remains a recommendation, while fork detection, disclosure and resolution-basis controls remain mandatory.
- Complete-export history and Grant metadata remain qualified by the declared profile and continuity need.

## Numbering verification

- Previous endpoint: `REM-12-060`.
- Current range: `REM-12-061` through `REM-12-070`.
- Ten identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All deletion states, fork controls, independent-verification inputs, export-independence constraints and complete-export contents remain represented.
- Dashboard insufficiency remains separate from the positive information-exposure requirement.

## Normative-language verification

- Deletion claims remain distinct from display suppression.
- Unresolved forks cannot be silently canonicalised without a valid resolution basis.
- Fork-safety capabilities retain source-level **SHOULD** strength.
- Independent verification is not reduced to a Provider-controlled view.
- Standard exports remain Provider-independent and complete exports retain the source-qualified content set.

## Non-normative verification

- No illustrative workflow, implementation choice or exhaustive encoding has been introduced.
- Listed states, verifier inputs, prohibited dependencies and complete-export contents remain source-derived rather than editorial examples.

## Editorial verification

- Repository, Record, Commit, Tombstone, Blob, Schema, Application Grant and Identifier terminology follows established capitalisation.
- “Include or validly reference” and all declared-profile or continuity qualifications remain intact.
- No unsupported requirement about fork resolution, export format or deletion semantics has been added.
