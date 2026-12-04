# REM-10 Part 10 — Event and Synchronisation Requirement Extraction Matrix (Sections 46–50)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 46–50 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-142`.

---

## Extraction scope

This part covers deletion propagation, Permission revocation propagation, migration Events, the final source Event and destination Event Stream start.

Requirement identifiers continue at `REM-10-143`.

---

## REM-10-143 — Record-deletion notification

**Source**  
Section 46 states that Relay can notify subscribers that a Record was deleted.

**Requirement**  
Relay MUST support notifying authorised subscribers that a Record was deleted.

**Classification**  
Deletion propagation; authorised subscriber; Event capability.

---

## REM-10-144 — No universal external-copy destruction guarantee

**Source**  
Section 46 states that Relay cannot guarantee that every external party destroys all copies.

**Requirement**  
Relay MUST NOT claim to guarantee that every external party destroys every copy of a deleted Record.

**Classification**  
Deletion propagation; external copy; guarantee boundary.

---

## REM-10-145 — Subscriber deletion policy

**Source**  
Section 46 states that compliant subscribers should define four named deletion-handling properties.

**Requirement**  
A compliant subscriber SHOULD define:

1. deletion response time;
2. cache-retention policy;
3. legal-retention exceptions; and
4. Index-removal behaviour.

**Classification**  
Deletion propagation; subscriber policy; recommendation.

---

## REM-10-146 — Deletion propagation scope

**Source**  
Section 46 states that deletion propagation is an operational and contractual requirement as well as a technical Event.

**Requirement**  
Deletion propagation MUST be treated as an operational and contractual requirement as well as a technical Event.

**Classification**  
Deletion propagation; operational and contractual scope; technical Event.

---

## REM-10-147 — Permission-revocation effects

**Source**  
Section 47 states that five effects must follow when a Permission Grant is revoked.

**Requirement**  
When a Permission Grant is revoked:

1. access-token issuance MUST stop;
2. existing refresh authority MUST fail;
3. delegated keys MUST be rejected;
4. Event Subscriptions under the Grant MUST terminate; and
5. private Event delivery under the Grant MUST cease.

**Classification**  
Permission revocation; access termination; mandatory effects.

---

## REM-10-148 — Canonical revocation enforcement despite Event delay

**Source**  
Section 47 states that the canonical authorisation Service must enforce revocation even if a revocation Event is delayed.

**Requirement**  
The canonical authorisation Service MUST enforce Permission revocation even if the corresponding revocation Event is delayed.

**Classification**  
Authorisation Service; revocation enforcement; Event-delay independence.

---

## REM-10-149 — Revocation Event does not replace enforcement

**Source**  
Section 47 states that an Event helps connected systems react quickly but does not replace enforcement.

**Requirement**  
A Permission-revocation Event MUST NOT be treated as replacing canonical revocation enforcement.

**Classification**  
Revocation Event; canonical enforcement; authority boundary.

---

## REM-10-150 — Migration Event Types are non-normative examples

**Source**  
Section 48 lists possible Event Type strings for migration start, destination readiness, write freeze, completion and source retirement.

**Requirement**  
**Non-normative Examples:** migration Events may describe migration start, destination readiness, write-freeze start, completed migration or source retirement.

**Classification**  
Non-normative; migration Event Type; illustrative vocabulary.

---

## REM-10-151 — Application migration-Event handling

**Source**  
Section 48 states that Applications use migration Events for five named purposes.

**Requirement**  
Applications SHOULD use migration Events to:

1. avoid stale writes;
2. refresh Identity resolution;
3. obtain new Provider-issued credentials;
4. resume Event Subscriptions; and
5. update caches.

**Classification**  
Migration Event; Application handling; continuity recommendation.

---

## REM-10-152 — Final source Event

**Source**  
Section 49 states that, after successful migration, the source Provider should publish a final Event containing five named properties.

**Requirement**  
After successful migration, the source Provider SHOULD publish a final Event containing:

1. the final source Event Cursor;
2. the final Repository Head;
3. the destination Identity Document reference;
4. the migration effective time; and
5. the source write status.

**Classification**  
Migration completion; source Provider; final Event.

---

## REM-10-153 — Destination stream from migrated canonical head

**Source**  
Section 50 states that the destination should establish its Event Stream from the migrated final Repository Head.

**Requirement**  
The destination Provider SHOULD establish its Event Stream from the migrated final Repository Head.

**Classification**  
Destination Provider; Event Stream start; migrated Repository Head.

---

## REM-10-154 — No unsolicited historical replay

**Source**  
Section 50 states that the destination must not replay the entire Repository history as new activity unless the subscriber explicitly requests historical Backfill.

**Requirement**  
The destination Provider MUST NOT replay the entire Repository history as new activity unless the subscriber explicitly requests historical Backfill.

**Classification**  
Destination Event Stream; historical replay; explicit Backfill qualification.

---

## REM-10-155 — Migration-start cursor

**Source**  
Section 50 states that a destination may start with a cursor representing migration start at the canonical head.

**Requirement**  
A destination Event Stream MAY begin with an Event Cursor representing migration start at the canonical Repository Head.

**Classification**  
Destination Event Stream; migration-start cursor; permission.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 46–50; Section 51 and later Snapshot requirements are excluded.
- Migration Event Type strings remain non-normative examples.
- No deletion deadline, retention period, migration Event vocabulary or cursor encoding is selected.

## Numbering verification

- Previous endpoint: `REM-10-142`.
- Current range: `REM-10-143` through `REM-10-155`.
- Thirteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All four subscriber deletion properties, five revocation effects, five migration-handling purposes and five final-source fields remain represented.
- Canonical enforcement and Event notification remain independently traceable.

## Normative-language verification

- Relay deletion notification capability does not become a universal destruction guarantee.
- Subscriber deletion policy retains recommendation strength.
- All five Permission-revocation effects retain mandatory force.
- Canonical revocation enforcement remains effective despite Event delay.
- Migration handling and final-source publication retain recommendation strength.
- Historical replay retains the explicit subscriber-requested Backfill exception.

## Non-normative verification

- No Event Type string, deletion-policy value, migration cursor syntax or source-retirement procedure is standardised.

## Editorial verification

- Events accelerate deletion and revocation propagation without replacing canonical enforcement.
- Migration creates a clean source/destination stream boundary.
- Destination history is not misrepresented as new activity.
