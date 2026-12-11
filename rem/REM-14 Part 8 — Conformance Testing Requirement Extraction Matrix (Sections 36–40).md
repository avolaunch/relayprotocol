# REM-14 Part 8 — Conformance Testing Requirement Extraction Matrix (Sections 36–40)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 36–40 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-073`.

---

## Extraction scope

This part covers Resolution Commit effects, Permission minimisation, unauthorised actions, grant expansion and revocation.

Requirement identifiers continue at `REM-14-074`.

---

## REM-14-074 — Resolution Commit outcomes

**Source**  
Section 36 defines or requires the associated conformance outcome.

**Requirement**  
After a Controller issues a valid Resolution Commit, the implementation **MUST** designate the resolved canonical branch, preserve fork evidence, reject further use of the invalid branch and resume canonical Commits from the resolved state.

**Classification**  
Repository conformance; Resolution Commit; Controller; canonical branch; fork evidence; invalid branch.

---

## REM-14-075 — Approved-capability minimisation

**Source**  
Section 37 defines or requires the associated conformance outcome.

**Requirement**  
When a user approves only a subset of requested scopes, the issued Permission Grant and access token **MUST** include only the approved capabilities.

**Classification**  
Application conformance; Permission minimisation; scope; Permission Grant; access token.

---

## REM-14-076 — Unauthorised deletion failure

**Source**  
Section 38 defines or requires the associated conformance outcome.

**Requirement**  
A deletion request made without delete authority **MUST** fail.

**Classification**  
Application conformance; unauthorised action; delete authority; failure.

---

## REM-14-077 — No canonical effect from unauthorised failure

**Source**  
Section 38 defines or requires the associated conformance outcome.

**Requirement**  
Failure of an unauthorised deletion request **MUST NOT** alter canonical state.

**Classification**  
Application conformance; unauthorised action; canonical state; prohibition.

---

## REM-14-078 — No self-expansion of Permission Grant

**Source**  
Section 39 defines or requires the associated conformance outcome.

**Requirement**  
The system **MUST** reject an Application attempt to expand its own Permission Grant.

**Classification**  
Application conformance; Permission expansion; Application; Permission Grant; rejection.

---

## REM-14-079 — Revocation outcomes

**Source**  
Section 40 defines or requires the associated conformance outcome.

**Requirement**  
After a Permission Grant is revoked, new tokens **MUST** be refused, refresh **MUST** fail, delegated keys **MUST** fail, protected Events **MUST** stop, Repository writes **MUST** fail and existing Records **MUST** remain.

**Classification**  
Application conformance; revocation; token; delegated key; Event; Repository write; existing Record.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Each test precondition remains attached to its required observable outcome. Distinct rejection, preservation and continuity effects remain separately traceable where they carry independent conformance consequences.

---

# Non-normative material accounting

Sections 36–40 define test scenarios and expected outcomes. Scenario labels, fixture versions, actor names and procedural sequencing remain contextual and create no additional protocol requirement.

---

# Open-question and provisional accounting

Sections 36–40 contain no explicit open design question and no explicit provisional marker.

No wire format, algorithm, fixture representation, storage design or implementation architecture is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 36–40.
- Every required observable outcome in those sections remains represented.

## Numbering verification

- Previous endpoint: `REM-14-073`.
- Current range: `REM-14-074` through `REM-14-079`.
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
