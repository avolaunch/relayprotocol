# REM-10 Part 27 — Event and Synchronisation Requirement Extraction Matrix (Section 124)

## Document status

**Canonical editorial extraction**

This document extracts the complete compliance scenario from Section 124 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-419`.

---

## Extraction scope

This part covers the initial state, Subscription creation, Record update, duplicate delivery, offline continuation, retention Gap, Permission revocation, Provider migration, fork detection and final objective.

Requirement identifiers continue at `REM-10-420`.

---

## REM-10-420 — Basic Event and Synchronisation compliance scenario

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
A basic Event and Synchronisation implementation SHOULD pass the Section 124 compliance scenario.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-421 — Scenario actors and values are non-normative

**Source**  
Section 124 uses named actors and illustrative identifiers throughout the compliance scenario.

**Requirement**  
**Non-normative Test Fixture:** Alice, Applications A and B, Providers A and B, the example Repository Heads, Event Cursors, Commit numbers, Record URI and Event Type strings illustrate roles and values only.

**Classification**  
Non-normative; compliance fixture; illustrative actors and values.

---

## REM-10-422 — Initial verified Repository state

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD begin from a declared Repository Head that participating consumers can treat as the initial verified state.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-423 — Distinct Application authority scopes

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate distinct Application authority scopes for public read and Event Subscription, and for Record update plus post and Permission Event Subscription.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-424 — Scoped separate Subscription creation

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate each Application creating a separate Subscription from a known Event Cursor, limited to its approved Event scope.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-425 — Accepted Record update and Commit

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate an authorised Application update being accepted as a new canonical Commit.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-426 — Commit-referenced update Event

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate the Repository publishing a Record-update Event referencing the accepted Commit and new Repository Head.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-427 — Retry retains Event identity

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate a lost webhook Acknowledgement causing retry of the same Event with the same Event Identifier.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-428 — Duplicate-safe Application processing

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate the Application recognising the retried Event and avoiding duplicate side effects.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-429 — Offline cursor continuation

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate an offline Application returning and requesting Events after its last acknowledged Event Cursor.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-430 — Canonical refresh after offline period

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate the returning Application receiving intervening Events and refreshing the relevant canonical Records.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-431 — Retention Gap reporting

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate an unavailable expired Event Cursor producing a reported Gap.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-432 — Canonical recovery after retention Gap

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate recovery through a scoped Snapshot plus subsequent canonical Commits and verification of the resulting Repository Head.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-433 — Immediate canonical Permission revocation

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate the authorisation Service immediately enforcing Permission Grant revocation and emitting a revocation Event.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-434 — Revoked Application capability termination

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate that a revoked Application cannot obtain new tokens, submit Repository updates or receive protected Events.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-435 — Revocation Event enforcement boundary

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate that a revocation Event assists session cleanup but is not the only enforcement mechanism.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-436 — Final source migration Event

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate the source Provider publishing a final Event containing the final Event Cursor, final Repository Head and destination Identity Document reference.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-437 — Destination stream resubscription

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate an Application refreshing Identity resolution and subscribing to the destination Provider's Event Stream from the migration boundary.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-438 — No migration-history replay as new activity

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate that historical Events are not replayed as new activity after migration.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-439 — Fork-safe Synchronisation pause

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
The compliance scenario SHOULD demonstrate that a non-descendant Repository Head causes Synchronisation to pause and a possible fork to be reported rather than silently applied.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

## REM-10-440 — Basic Event and Synchronisation objective

**Source**  
Section 124 defines this behaviour as part of the basic compliance scenario.

**Requirement**  
A basic implementation SHOULD complete the compliance scenario without duplicate side effects, silent Gaps, unauthorised delivery or confusion between Events and canonical state.

**Classification**  
Compliance scenario; independently traceable behaviour; SHOULD-level test.

---

# Editorial QA record

## Scope verification

- Source content is limited to Section 124; Section 125 and later design material are excluded.
- Named actors, Providers, identifiers, cursors, Commits, Record URI and Event Type strings remain a non-normative fixture.
- Every scenario phase and the final objective remain independently traceable.

## Numbering verification

- Previous endpoint: `REM-10-419`.
- Current range: `REM-10-420` through `REM-10-440`.
- Twenty-one identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Initial authority, Subscription scope, Commit publication, retry, duplicate safety, offline continuation, Gap recovery, revocation, migration and fork handling remain represented.
- The final four prohibited failure outcomes remain explicit.

## Normative-language verification

- The compliance scenario and its behaviours retain source SHOULD-level test strength.
- Canonical enforcement remains immediate despite Event assistance.
- Retry retains Event identity and duplicate processing avoids side effects.
- Migration establishes a source/destination boundary without replaying history as new.
- Forks pause rather than silently advance Synchronisation.

## Non-normative verification

- No literal actor, Provider, identifier, cursor, Commit number, Event Type or Record URI is standardised.

## Editorial verification

- Events remain distinct from canonical state throughout the scenario.
- Permission revocation terminates authority independently of delivery timing.
- Gap and fork conditions remain visible and recoverable.
