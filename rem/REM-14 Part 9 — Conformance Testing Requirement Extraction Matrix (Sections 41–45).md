# REM-14 Part 9 — Conformance Testing Requirement Extraction Matrix (Sections 41–45)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 41–45 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-079`.

---

## Extraction scope

This part covers Manifest changes, Application replacement, canonical Record completeness, local-save status and Application shutdown.

Requirement identifiers continue at `REM-14-080`.

---

## REM-14-080 — No silent grant expansion after Manifest change

**Source**  
Section 41 defines or requires the associated conformance outcome.

**Requirement**  
When an Application Manifest changes from AI inference only to general model training, existing Permission Grants **MUST NOT** silently expand.

**Classification**  
Application conformance; Application Manifest; AI inference; model training; Permission Grant; prohibition.

---

## REM-14-081 — Re-authorisation after material Manifest change

**Source**  
Section 41 defines or requires the associated conformance outcome.

**Requirement**  
A change from AI inference only to general model training **MUST** require re-authorisation.

**Classification**  
Application conformance; Application Manifest; AI purpose; re-authorisation.

---

## REM-14-082 — Application replacement interoperability

**Source**  
Section 42 defines or requires the associated conformance outcome.

**Requirement**  
After one Application creates and updates a Record, another Application connecting independently **MUST** be able to read the Record, edit a supported field, preserve extensions, retain the Record URI and continue Event synchronisation without requiring the original Application.

**Classification**  
Application conformance; Application replacement; Record; extension; Record URI; Event synchronisation.

---

## REM-14-083 — Canonical Record Rule failure condition

**Source**  
Section 43 defines or requires the associated conformance outcome.

**Requirement**  
An Application **MUST** fail the Canonical Record Rule test if material work is silently held only in an inaccessible internal database while the feature is represented as portable.

**Classification**  
Application conformance; Canonical Record Rule; material work; internal database; portability; failure.

---

## REM-14-084 — Offline local-save status

**Source**  
Section 44 defines or requires the associated conformance outcome.

**Requirement**  
When an Application loses network access and the user edits a Record, the interface **MUST NOT** represent the change as canonical until Repository acceptance occurs.

**Classification**  
Application conformance; offline edit; local save; canonicality; Repository acceptance; prohibition.

---

## REM-14-085 — Application shutdown continuity

**Source**  
Section 45 defines or requires the associated conformance outcome.

**Requirement**  
When an Application is disabled or removed, canonical Records **MUST** remain accessible, extension Schemas **MUST** remain resolvable or bundled, Permission Grants **MUST** remain revocable and another Application **MUST** be able to continue supported operations.

**Classification**  
Application conformance; shutdown; canonical Record; extension Schema; revocation; Application replacement.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Each test precondition remains attached to its required observable outcome. Distinct rejection, preservation and continuity effects remain separately traceable where they carry independent conformance consequences.

---

# Non-normative material accounting

Sections 41–45 define test scenarios and expected outcomes. Scenario labels, fixture versions, actor names and procedural sequencing remain contextual and create no additional protocol requirement.

---

# Open-question and provisional accounting

Sections 41–45 contain no explicit open design question and no explicit provisional marker.

No wire format, algorithm, fixture representation, storage design or implementation architecture is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 41–45.
- Every required observable outcome in those sections remains represented.

## Numbering verification

- Previous endpoint: `REM-14-079`.
- Current range: `REM-14-080` through `REM-14-085`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- All source “must”, “must not” and “may” effects retain **MUST**, **MUST NOT** and **MAY**.
- Conditional test preconditions remain explicit.
- No test scenario is promoted beyond its source scope.

## Non-normative verification

- Scenario actors and fixture details remain contextual.
- No example value becomes mandatory.

## Editorial verification

- Required rejection, preservation, continuity and verification outcomes remain independently traceable.
- Canonical state and authority boundaries retain their source meaning.
