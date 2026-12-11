# REM-13R-01 — Application and Client Compliance Requirement Extraction Review

## Document status

**Canonical requirement-extraction review**

This document reviews the completed REM-13 extraction series against the authoritative source model, `design-notes/13-application-and-client-compliance-model.md`.

The review covers all twenty-five extraction parts, Sections 1–124 and identifiers `REM-13-001` through `REM-13-288`.

The source model is authoritative. The extraction matrices do not override source wording where the two differ.

---

# 1. Review objectives

The review verifies:

1. complete source-section coverage;
2. continuous and unique requirement numbering;
3. traceability to source statements;
4. preservation of mandatory, recommended, permitted and negative modal strength;
5. absence of unsupported normative promotion;
6. absence of material omission;
7. preservation of Application replaceability and canonical user continuity;
8. preservation of Permission, Record, Relationship, Event, AI, Automation, import, export, security and privacy controls;
9. preservation of local, derived, portable, canonical and non-portable state distinctions;
10. preservation of non-normative scenarios and non-compliant examples;
11. preservation of unresolved questions;
12. preservation of provisional Relay v0.1 decisions;
13. independent traceability of all twenty Application invariants;
14. preservation of first-party and third-party ownership parity; and
15. separation of the Application and Client Compliance Model from the Conformance Testing handoff.

The review does not redesign the Application and Client Compliance Model or resolve its open questions.

---

# 2. Coverage and numbering audit

| Parts | Source sections | Requirement range | Entries |
|---|---:|---:|---:|
| 1–5 | 1–25 | REM-13-001–079 | 79 |
| 6–10 | 26–50 | REM-13-080–140 | 61 |
| 11–15 | 51–75 | REM-13-141–189 | 49 |
| 16–20 | 76–100 | REM-13-190–237 | 48 |
| 21–25 | 101–124 | REM-13-238–288 | 51 |
| **Total** | **1–124** | **REM-13-001–288** | **288** |

## Numbering result

- 288 identifiers are present.
- The sequence is continuous from `REM-13-001` through `REM-13-288`.
- No duplicate identifier is present.
- No duplicate title is present after the two title-remediation commits.
- No duplicate requirement text is present.
- Every numbered entry contains **Source**, **Requirement** and **Classification**.
- All part ranges and QA endpoints agree with the cross-file sequence.
- Parts 23–24 correctly allocate no identifiers because their source blocks contain only unresolved questions.

## Section coverage result

All 124 source sections are represented.

Section 124's core Application principle is extracted. Its closing handoff to the Relay Conformance Testing Model remains non-normative editorial context.

---

# 3. Review findings and remediation

The cross-file review initially identified three title collisions:

- the ordinary and provisional profile-specific compliance entries;
- the triggered-authority requirement and corresponding invariant; and
- the ordinary and provisional disappearance-continuity entries.

The collisions affected titles only. Identifiers, source references, requirements, classifications and normative strength were already distinct.

They were remediated in two tightly scoped commits:

- `b82be2a688ab47e58e281b9e473eaa89085a4c00`; and
- `31d7bca3855ce164dd43a2145890270dfea97360`.

Post-remediation verification confirms no duplicate identifier, title or requirement text remains. No substantive extraction defect remains open.

---

# 4. Overall assessment

REM-13 is structurally complete and substantively faithful across all 288 entries.

The review confirmed correct treatment of:

- Relay-compatible Application and Client definitions;
- Application and Client distinctions, installations and profiles;
- Application replaceability and experience-layer freedom;
- canonical, portable, derived, temporary and non-portable state;
- concealed canonical substitutes and reduced representations;
- stable Application Identity and signed versioned Manifests;
- limited, explicit and revocable Permission behaviour;
- revocation response and canonical Record survival;
- stable protocol identifiers and Record URI preservation;
- local drafts, pending operations and Repository acceptance;
- optimistic concurrency and stale-update handling;
- deletion, restoration and historical deletion Events;
- unsupported Schemas, preserve-only support and round-trip safety;
- portable extensions, proprietary formats and graceful degradation;
- local state, derived data and canonicalisation;
- behavioural profiles and Relationship portability;
- Event subscriptions, duplicate safety, authoritative confirmation and gap recovery;
- offline support, Provider migration, caching and retention;
- AI-purpose separation, provenance and context minimisation;
- Automation authority, attribution and loop prevention;
- import provenance, export completeness and verification boundaries;
- credential, redirect, installation and local-storage security;
- incident response and compromised-Application recovery;
- purpose limitation, data minimisation, onward sharing and role separation;
- moderation, presentation integrity and canonical source references;
- shutdown, disappearance and Schema continuity;
- conformance-test scope, round-trip and replacement testing;
- all twenty Application invariants;
- the Publishing Application compliance scenario;
- eight non-compliant examples;
- all twelve open design questions;
- all twenty-one provisional Application decisions; and
- the Section 124 core Application principle.

---

# 5. Normative-strength review

## Mandatory requirements

Source “must”, “does not”, “cannot”, “only when” and invariant statements retain mandatory force. These include:

- Application replaceability and canonical continuity;
- Permission limitation and non-expansion;
- stable identifiers and Repository acceptance;
- unknown-field and unsupported-Schema preservation;
- conflict handling and revocation response;
- Relationship portability and authority;
- Event safety and resynchronisation;
- AI-purpose separation;
- background authority;
- export completeness and credential protection;
- purpose limitation and cross-role separation;
- disappearance resilience; and
- all twenty Application invariants.

## Recommended requirements

Source “should” statements retain recommendation strength, including:

- installation distinction;
- replacement capability for supported Schemas;
- portable-state classification;
- Permission explanations;
- reduced-grant operation where technically possible;
- concurrency, merge and source-labelling behaviour;
- extension documentation;
- user-expected continuity;
- derived-data and AI provenance;
- Event confirmation and recovery;
- cache freshness;
- installation isolation and device security;
- incident notification and compromise response;
- data minimisation;
- accurate hidden-Record presentation;
- exit planning and Schema continuity; and
- round-trip testing.

## Permissions

Source “may” statements remain permissions. They include:

- proprietary and differentiated experiences;
- profile-specific compliance;
- local drafts and offline changes;
- Application-local identifiers subordinate to protocol identifiers;
- extension Schemas and justified proprietary formats;
- local and derived state;
- moderation and presentation choices;
- AI and Automation actions within valid authority; and
- conformance-test scope.

Permissions do not create authority beyond the applicable Permission Grant, Controller approval, Repository acceptance, Schema, profile, purpose, law or explicit qualification.

## Negative requirements

Source prohibitions remain explicit. An Application does not acquire Identity, Record, Relationship, Repository or continuity ownership through access, interface, creation, caching, hosting, corporate integration or technical possession.

---

# 6. Non-normative material review

Twenty-six numbered entries remain explicitly non-normative. They account for:

- Application, Client, installation, profile, state and extension examples;
- interface, confirmation, Relationship and retention examples;
- the Publishing Application compliance fixture;
- the replacement-test fixture; and
- eight non-compliant examples.

No illustrative actor, Provider, Application, Identifier, Permission string, Schema name, Record version, interface status, payload, algorithm or implementation becomes normative.

---

# 7. Open-question review

All twelve questions in Sections 111–122 remain unresolved:

1. canonical completeness threshold;
2. non-portable feature-disclosure vocabulary;
3. common Schemas for rich editing;
4. client-side encryption interoperability;
5. Application Identity requirements for command-line and local Clients;
6. local-first authority;
7. Application certification;
8. proprietary-format obligations;
9. derived-profile consent;
10. AI Agent autonomy;
11. shutdown documentation obligations; and
12. legitimate first-party advantages.

No answer, threshold, vocabulary, encryption scheme, Identity exception, certification regime, consent rule, autonomy safeguard, escrow system or first-party advantage is invented.

Parts 23–24 preserve zero-identifier question accounting. Sections 121–122 remain unnumbered within Part 25.

---

# 8. Provisional-decision review

Twenty-one normative entries retain explicit provisional status as `REM-13-267` through `REM-13-287`.

They preserve the Section 123 assumptions covering:

- unified Application and Client scope;
- profile-specific claims;
- stable identity and signed Manifest;
- limited Permissions;
- stable protocol identifiers;
- portable canonical state where practical;
- non-portable-state disclosure;
- unknown-data preservation;
- draft and pending-operation distinction;
- conflict handling;
- revocation;
- moderation;
- AI-purpose separation;
- background authority;
- idempotent Events;
- gap resynchronisation;
- Provider migration;
- first-party parity;
- proprietary experience freedom;
- disappearance continuity; and
- honest portability classification.

No provisional entry is described as settled permanent design.

---

# 9. Invariants, minimum compliance and scenario review

## Minimum compliance

All thirteen Section 96 minimum obligations remain present in `REM-13-231`.

## Invariants

All twenty Section 101 invariants remain individually numbered and mandatory as `REM-13-238` through `REM-13-257`.

## Compliance scenario

Section 102 remains a non-normative end-to-end fixture covering limited Permissions, canonical article state, a documented extension, offline drafts, unknown-field preservation, stale updates, revocation, replacement, Provider migration and purpose-limited AI inference.

No literal actor, Application, Provider, Permission, Schema identifier, Record version or interface label is made normative.

---

# 10. Review verdict

## Result: VERIFIED

The REM-13 extraction series is complete, continuous, traceable and faithful to the authoritative Application and Client Compliance Model.

The review confirms:

- all 124 source sections are covered;
- `REM-13-001–288` are continuous and unique;
- no duplicate title or requirement text remains;
- all numbered entries contain the required fields;
- normative strength, conditions, exceptions and qualifications are preserved;
- twenty-six non-normative entries remain non-normative;
- all twelve open questions remain unresolved;
- all twenty-one provisional decisions remain visibly provisional;
- all twenty invariants remain independently traceable;
- first-party and third-party ownership parity remains intact; and
- the Conformance Testing handoff imports no Model 14 requirement.

REM-13 is ready to serve as the verified traceability basis for EA-05-13 catalogue drafting.

---

# Document status

**VERIFIED**
