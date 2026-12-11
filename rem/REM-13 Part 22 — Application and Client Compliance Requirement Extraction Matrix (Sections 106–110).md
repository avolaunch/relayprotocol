# REM-13 Part 22 — Application and Client Compliance Requirement Extraction Matrix (Sections 106–110)

## Document status

**Canonical editorial extraction**

This document extracts non-compliant-example evidence from Sections 106–110 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-261`.

---

## Extraction scope

This part accounts for five non-compliant examples concerning AI-purpose separation, save-state accuracy, revocation, Identifier portability and hidden collaborative state.

Requirement identifiers continue at `REM-13-262`.

---

## REM-13-262 — Hidden training is a non-compliant example

**Source**  
Section 106 describes an AI Client using private notes for general model training after requesting only summarisation Permission.

**Requirement**  
**Non-normative Non-Compliant Example:** using private notes for general model training after requesting Permission only to summarise them violates AI-purpose separation.

**Classification**  
Non-normative; non-compliant example; AI; summarisation; general training; purpose separation.

---

## REM-13-263 — False save status is a non-compliant example

**Source**  
Section 107 describes showing a change as published while it exists only in a local queue and lacks Repository acceptance.

**Requirement**  
**Non-normative Non-Compliant Example:** presenting a locally queued, Repository-unaccepted change as published is not compliant state representation.

**Classification**  
Non-normative; non-compliant example; local queue; publication status; Repository acceptance.

---

## REM-13-264 — Revocation retaliation is a non-compliant example

**Source**  
Section 108 describes deleting previously created Records after the user revokes access.

**Requirement**  
**Non-normative Non-Compliant Example:** deleting Records previously created through an Application after the user revokes access violates Repository authority.

**Classification**  
Non-normative; non-compliant example; revocation; Record deletion; Repository authority.

---

## REM-13-265 — Proprietary identity substitution is a non-compliant example

**Source**  
Section 109 describes an Application that retains only its internal user identifier and cannot reconnect after Provider migration.

**Requirement**  
**Non-normative Non-Compliant Example:** retaining only an Application-internal user identifier and failing to reconnect to the same Relay Identity after Provider migration is not Relay Identity compatibility.

**Classification**  
Non-normative; non-compliant example; internal identifier; Relay Identity; Provider migration.

---

## REM-13-266 — Hidden non-portable collaboration is a non-compliant example

**Source**  
Section 110 describes a false full-portability claim while comments, revisions and collaborator roles remain in an inaccessible private database.

**Requirement**  
**Non-normative Non-Compliant Example:** claiming full Relay portability while storing all comments, revisions and collaborator roles in an inaccessible private database is not full feature portability.

**Classification**  
Non-normative; non-compliant example; collaboration; portability claim; private database.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 106–110; Section 111 and later open design questions are excluded.
- Every entry remains explicitly non-normative and non-compliant-example evidence.
- No AI workflow, interface wording, deletion mechanism, Identifier form or collaboration Schema is selected.

## Numbering verification

- Previous endpoint: `REM-13-261`.
- Current range: `REM-13-262` through `REM-13-266`.
- Five identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five source examples remain accounted for.
- Each violation remains linked to its applicable purpose, state, authority, identity or portability boundary.

## Normative-language verification

- No example is promoted into a new ordinary requirement.
- Existing purpose-separation, Repository-acceptance, Repository-authority, stable-Identifier and portability controls remain the governing rules.

## Non-normative verification

- Literal data, state labels, identifiers and collaborative feature categories remain illustrative.

## Editorial verification

- The examples preserve the difference between source evidence and normative requirements.
- Hidden training remains distinct from authorised summarisation.
- Revocation does not become Record-deletion authority.
