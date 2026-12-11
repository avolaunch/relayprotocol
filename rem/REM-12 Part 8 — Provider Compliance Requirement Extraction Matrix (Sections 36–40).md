# REM-12 Part 8 — Provider Compliance Requirement Extraction Matrix (Sections 36–40)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 36–40 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-090`.

---

## Extraction scope

This part covers Migration Receipts, emergency restoration, open third-party Application access, first-party neutrality and Permission Grant enforcement.

Requirement identifiers continue at `REM-12-091`.

---

## REM-12-091 — Migration Receipt support

**Source**  
Section 36 lists information the source and destination should produce or support in a Migration Receipt.

**Requirement**  
The source and destination Providers **SHOULD** produce or support a Migration Receipt containing:

1. the source;
2. the destination;
3. migration scope;
4. the initial snapshot head;
5. the final Repository Head;
6. the verification result;
7. activation time;
8. the residual source-data policy;
9. Grant continuity status;
10. unsupported items; and
11. signatures.

**Classification**  
Migration compliance; Migration Receipt; recommended evidence.

---

## REM-12-092 — Emergency restoration support

**Source**  
Section 37 states that a compliant Full Relay Provider must support restoration from a verified recovery export or replica.

**Requirement**  
A compliant Full Relay Provider **MUST** support restoration from a verified recovery export or replica.

**Classification**  
Recovery compliance; Full Relay Provider; emergency restoration.

---

## REM-12-093 — Recovered-state disclosure

**Source**  
Section 37 lists recovered-state facts the Provider must accurately disclose.

**Requirement**  
A compliant Full Relay Provider **MUST** accurately disclose:

1. the last recovered Repository Head;
2. any missing Commit range;
3. any missing Blobs;
4. unresolved conflicts; and
5. the restored Identity state.

**Classification**  
Recovery compliance; recovered state; accuracy disclosure.

---

## REM-12-094 — No false continuity claim after loss

**Source**  
Section 37 states that the Provider must not claim complete continuity where data was lost.

**Requirement**  
A Provider **MUST NOT** claim complete continuity where data was lost.

**Classification**  
Recovery compliance; continuity claim; data loss; prohibition.

---

## REM-12-095 — Compatible third-party Application access

**Source**  
Section 38 states that a compliant Provider must permit compatible third-party Applications to request access through documented interfaces.

**Requirement**  
A compliant Provider **MUST** permit compatible third-party Applications to request access through documented interfaces.

**Classification**  
Application access compliance; third-party Application; documented interface.

---

## REM-12-096 — Permitted Application-access controls

**Source**  
Section 38 lists controls a Provider may require for Application access.

**Requirement**  
A Provider **MAY** require:

1. an Application Manifest;
2. security controls;
3. callback registration;
4. rate limits;
5. user approval;
6. abuse prevention; and
7. conformance with relevant protocol requirements.

**Classification**  
Application access compliance; access controls; permission.

---

## REM-12-097 — No first-party-only Application access

**Source**  
Section 38 states that a Provider must not restrict access solely to its own first-party Applications.

**Requirement**  
A Provider **MUST NOT** restrict Application access solely to its own first-party Applications.

**Classification**  
Application access compliance; third-party access; first-party restriction prohibition.

---

## REM-12-098 — No undisclosed first-party protocol advantage

**Source**  
Section 39 prohibits hidden protocol access for a first-party Application, subject to listed exceptions.

**Requirement**  
A Provider’s first-party Application **MUST NOT** receive hidden protocol access unavailable to equivalent third-party Applications, except for:

1. necessary Provider administration;
2. explicitly disclosed integrated-service features; and
3. security-sensitive internal operations that are not Application capabilities.

**Classification**  
Application access compliance; first-party neutrality; hidden access; qualified prohibition.

---

## REM-12-099 — Optional-feature distinction

**Source**  
Section 39 states that optional first-party features must remain distinguishable from mandatory hosting operations.

**Requirement**  
Optional first-party features **MUST** remain distinguishable from mandatory hosting operations.

**Classification**  
Application access compliance; first-party feature; hosting operation; distinction.

---

## REM-12-100 — Permission Grant enforcement dimensions

**Source**  
Section 40 lists the dimensions according to which the Provider must enforce Permission Grants.

**Requirement**  
A Provider **MUST** enforce Permission Grants according to:

1. resource;
2. action;
3. duration;
4. purpose, where technically enforceable;
5. installation;
6. user-present or background mode; and
7. revocation state.

**Classification**  
Permission compliance; Permission Grant; enforcement dimensions.

---

## REM-12-101 — No broader access token than Grant

**Source**  
Section 40 states that the Provider must not issue broader access tokens than the approved Grant.

**Requirement**  
A Provider **MUST NOT** issue an access token broader than the approved Permission Grant.

**Classification**  
Permission compliance; access token; Permission Grant; scope prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 36–40; Section 41 and later partial-approval requirements are excluded.
- No Migration Receipt encoding, recovery transport, Application protocol, access-token format or Grant representation is selected.
- Migration Receipt support retains source-level **SHOULD** strength.
- First-party neutrality retains every source-listed exception, and purpose enforcement remains qualified by technical enforceability.

## Numbering verification

- Previous endpoint: `REM-12-090`.
- Current range: `REM-12-091` through `REM-12-101`.
- Eleven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All Migration Receipt fields, recovery disclosures, third-party access controls, neutrality constraints and Permission Grant dimensions remain represented.
- Application-access permission controls remain separate from the mandatory open-access and first-party-neutrality rules.

## Normative-language verification

- Migration Receipt production or support remains recommended rather than mandatory.
- Emergency restoration and accurate loss disclosure remain mandatory for the qualified Provider role.
- Compatible third-party Applications can request access through documented interfaces.
- First-party Applications receive no hidden protocol advantage beyond the source-listed exceptions.
- Access tokens cannot exceed approved Permission Grants.

## Non-normative verification

- No illustrative migration, recovery, Application-access or token workflow has been introduced.
- Source-listed Receipt fields, recovery disclosures, access controls and neutrality exceptions remain source-derived lists rather than editorial examples.

## Editorial verification

- Migration Receipt, Repository Head, Commit, Blob, Identity, Application, Application Manifest, Permission Grant and Provider terminology follows established capitalisation.
- “Compatible,” “equivalent,” “necessary,” “explicitly disclosed,” and “where technically enforceable” qualifications remain intact.
- No unsupported compatibility test, privileged interface or Grant-enforcement mechanism has been added.
