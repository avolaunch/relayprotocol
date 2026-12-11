# REM-12 Part 9 — Provider Compliance Requirement Extraction Matrix (Sections 41–45)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 41–45 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-101`.

---

## Extraction scope

This part covers partial scope approval, revocation enforcement, Application activity visibility, Application replacement and provisionally required event availability.

Requirement identifiers continue at `REM-12-102`.

---

## REM-12-102 — Partial scope approval

**Source**  
Section 41 states that, where the Application and protocol profile support it, the Provider must allow subset approval.

**Requirement**  
Where the Application and protocol profile support partial approval, a Provider **MUST** allow the Controller to approve a subset of requested scopes.

**Classification**  
Permission compliance; partial approval; Controller; qualified requirement.

---

## REM-12-103 — No unrelated optional all-or-nothing approval

**Source**  
Section 41 states that the Provider must not force all-or-nothing approval for unrelated optional capabilities.

**Requirement**  
A Provider **MUST NOT** force all-or-nothing approval for unrelated optional capabilities.

**Classification**  
Permission compliance; optional capability; bundled approval prohibition.

---

## REM-12-104 — Post-revocation access cessation

**Source**  
Section 42 lists activities the Provider must stop after revocation.

**Requirement**  
After revocation, a Provider **MUST** stop:

1. issuing new access tokens;
2. renewing access;
3. accepting delegated-key operations;
4. sending protected Events;
5. allowing background access; and
6. accepting operations under the revoked Permission Grant.

**Classification**  
Permission compliance; revocation; access cessation.

---

## REM-12-105 — No Record deletion by Grant revocation

**Source**  
Section 42 states that revocation must not delete Records previously created through the Application.

**Requirement**  
Revocation of a Permission Grant **MUST NOT** delete Records previously created through the Application.

**Classification**  
Permission compliance; revocation; Record preservation.

---

## REM-12-106 — Application activity visibility

**Source**  
Section 43 lists Application activity the Provider should allow the Controller to inspect.

**Requirement**  
A Provider **SHOULD** allow the Controller to inspect:

1. connected Applications;
2. granted scopes;
3. recent access;
4. recent Record changes;
5. background subscriptions;
6. active installations;
7. exports;
8. revocations; and
9. failed high-risk attempts.

**Classification**  
Application access compliance; activity visibility; Controller; recommendation.

---

## REM-12-107 — No creator-Application binding for canonical Records

**Source**  
Section 44 states that the Provider must not bind canonical Records to the Application that created them.

**Requirement**  
A Provider **MUST NOT** bind canonical Records to the Application that created them.

**Classification**  
Application replacement compliance; canonical Record; creator binding prohibition.

---

## REM-12-108 — Compatible replacement-Application continuity

**Source**  
Section 44 lists continuity capabilities another authorised compatible Application must have.

**Requirement**  
Another authorised compatible Application **MUST** be able to:

1. read supported Records;
2. update supported Records;
3. preserve unsupported Records;
4. continue Relationships; and
5. use stable Record URIs.

**Classification**  
Application replacement compliance; compatible Application; continuity.

---

## REM-12-109 — Durable Event or incremental synchronisation support

**Source**  
Section 45 states that a compliant Provider must support at least one durable Event or incremental synchronisation method.

**Requirement**  
A compliant Provider **MUST** support at least one durable Event or incremental synchronisation method.

**Classification**  
Event compliance; durable Event; incremental synchronisation.

---

## REM-12-110 — Provisional Relay v0.1 Event capabilities

**Source**  
Section 45 provisionally lists Event or Commit-retrieval capabilities required by Relay v0.1.

**Requirement**  
**Provisional — Relay v0.1:** A compliant Provider **MUST** support:

1. cursor-based pull Events or Commit retrieval;
2. gap detection;
3. resumption; and
4. canonical backfill.

**Classification**  
Event compliance; Relay v0.1; provisional requirement; recovery capability.

---

## REM-12-111 — Profile-qualified optional signed webhooks

**Source**  
Section 45 states that signed webhook support may be optional for some profiles.

**Requirement**  
Signed webhook support **MAY** be optional for profiles that permit it.

**Classification**  
Event compliance; signed webhook; profile qualification; optional capability.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 41–45; Section 46 and later Event-correctness requirements are excluded.
- No scope vocabulary, revocation transport, activity-log retention period, Application-compatibility test, Event format, cursor encoding or webhook protocol is selected.
- Partial approval remains conditional on Application and protocol-profile support.
- Relay v0.1 Event capabilities retain their explicit provisional status, while webhook optionality remains profile-qualified.

## Numbering verification

- Previous endpoint: `REM-12-101`.
- Current range: `REM-12-102` through `REM-12-111`.
- Ten identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All partial-approval, revocation, activity-visibility, replacement-Application and Event-availability controls remain represented.
- General durable Event support remains separate from provisional Relay v0.1 capabilities and profile-qualified webhook optionality.

## Normative-language verification

- Unrelated optional capabilities cannot be forced into all-or-nothing approval.
- Revocation stops future access without deleting previously created Records.
- Activity visibility retains source-level **SHOULD** strength.
- Canonical Records remain usable by authorised compatible replacement Applications.
- Provisional Event recovery capabilities remain mandatory only within their marked Relay v0.1 context.

## Non-normative verification

- No illustrative Application, revocation or Event workflow has been introduced.
- Source-listed activity categories, replacement capabilities and provisional Event capabilities remain source-derived lists rather than editorial examples.

## Editorial verification

- Application, Controller, Permission Grant, Event, Record, Relationship, Record URI, Commit and Relay v0.1 terminology follows established capitalisation.
- “Where supported,” “authorised compatible,” “at least one,” “provisionally” and profile qualifications remain intact.
- No unsupported webhook mandate, Event transport or partial-approval capability has been added.
