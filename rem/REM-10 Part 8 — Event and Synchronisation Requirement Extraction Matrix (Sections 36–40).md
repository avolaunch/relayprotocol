# REM-10 Part 8 — Event and Synchronisation Requirement Extraction Matrix (Sections 36–40)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 36–40 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-111`.

---

## Extraction scope

This part covers delivery retry, dead-letter state, Event batching, Event coalescing and security-critical Events.

Requirement identifiers continue at `REM-10-112`.

---

## REM-10-112 — Temporary-failure retry methods

**Source**  
Section 36 states that, when delivery fails temporarily, the Event Source may retry using five named methods.

**Requirement**  
When Event delivery fails temporarily, the Event Source MAY retry using:

1. increasing delay;
2. capped exponential backoff;
3. retry limits;
4. dead-letter handling; or
5. pull-based recovery.

**Classification**  
Delivery retry; temporary failure; permitted recovery methods.

---

## REM-10-113 — Retry retains Event Identifier

**Source**  
Section 36: “The same Event Identifier must be retained.”

**Requirement**  
A delivery retry MUST retain the same Event Identifier.

**Classification**  
Delivery retry; Event identity; identifier continuity.

---

## REM-10-114 — No invisible indefinite retry

**Source**  
Section 36 states that the source should not retry indefinitely without exposing failure status.

**Requirement**  
An Event Source SHOULD NOT retry delivery indefinitely without exposing the delivery-failure status.

**Classification**  
Delivery retry; failure visibility; recommendation.

---

## REM-10-115 — Dead-letter state

**Source**  
Section 37 states that an Event may enter a dead-letter state when repeated delivery fails.

**Requirement**  
An Event MAY enter a dead-letter state when repeated delivery attempts fail.

**Classification**  
Dead-letter state; repeated failure; permission.

---

## REM-10-116 — Dead-letter record

**Source**  
Section 37 states that the system should record seven named dead-letter properties.

**Requirement**  
For a dead-letter Event, the system SHOULD record:

1. the Subscription;
2. the Event;
3. the delivery attempts;
4. the last error;
5. the first failure time;
6. the last failure time; and
7. the recommended action.

**Classification**  
Dead-letter state; failure record; recommendation.

---

## REM-10-117 — Dead-letter recovery actions

**Source**  
Section 37 states that the subscriber or user may take four named recovery actions.

**Requirement**  
For a dead-letter Event, the subscriber or user MAY:

1. repair the Delivery Endpoint;
2. request Replay;
3. switch delivery method; or
4. terminate the Subscription.

**Classification**  
Dead-letter recovery; subscriber or user; permission.

---

## REM-10-118 — Event batching

**Source**  
Section 38 states that several Events may be delivered in one batch.

**Requirement**  
Multiple Events MAY be delivered in one Event batch.

**Classification**  
Event batch; multiple Events; permission.

---

## REM-10-119 — Event batch metadata

**Source**  
Section 38 states that an Event batch should identify seven named properties.

**Requirement**  
An Event batch SHOULD identify:

1. the batch identifier;
2. the Event Source;
3. the Subscription;
4. the first Event Cursor;
5. the last Event Cursor;
6. the Event count; and
7. the Delivery Signature.

**Classification**  
Event batch; metadata; recommendation.

---

## REM-10-120 — Per-Event batch processing result

**Source**  
Section 38 states that the receiver should be able to determine which Events were processed successfully.

**Requirement**  
An Event-batch receiver SHOULD be able to determine which Events in the batch were processed successfully.

**Classification**  
Event batch; receiver; processing result.

---

## REM-10-121 — Batching preserves Event identity and order

**Source**  
Section 38: “Batching must not obscure event identity or order.”

**Requirement**  
Event batching MUST NOT obscure individual Event identity or order.

**Classification**  
Event batching; identity and order; prohibition.

---

## REM-10-122 — Event coalescing

**Source**  
Section 39 states that some high-volume Event Types may be coalesced.

**Requirement**  
High-volume Event Types MAY be coalesced.

**Classification**  
Event coalescing; high volume; permission.

---

## REM-10-123 — Profile-update coalescing is non-normative

**Source**  
Section 39 illustrates three rapid public-profile updates producing one current-version notification.

**Requirement**  
**Non-normative Example:** multiple rapid updates to the same public profile may be coalesced into one notification identifying the current version.

**Classification**  
Non-normative; illustrative coalescing; profile update.

---

## REM-10-124 — Coalescing where latest state matters

**Source**  
Section 39 states that coalescing is appropriate where only the latest state matters.

**Requirement**  
Event coalescing SHOULD be limited to cases where only the latest state matters.

**Classification**  
Event coalescing; latest-state criterion; recommendation.

---

## REM-10-125 — Events unsuitable for coalescing

**Source**  
Section 39 states that coalescing is not appropriate for five named Event categories.

**Requirement**  
Events concerning security, Permission revocation, financial or legal matters, Repository Commit replication or auditable authority changes SHOULD NOT be coalesced.

**Classification**  
Event coalescing; protected Event categories; negative recommendation.

---

## REM-10-126 — Security-critical Event Type names are non-normative

**Source**  
Section 40 lists possible Event Type strings for Permission revocation, key rotation, Identity recovery, Application suspension, Repository-fork detection and Repository migration.

**Requirement**  
**Non-normative Examples:** security-critical Event Types may describe Permission revocation, key rotation, Identity recovery, Application suspension, Repository-fork detection or Repository migration.

**Classification**  
Non-normative; illustrative security-critical Event Types; Event vocabulary.

---

## REM-10-127 — Security-critical Event treatment

**Source**  
Section 40 states that security-critical Events should receive six named treatments.

**Requirement**  
Security-critical Events SHOULD receive:

1. high delivery priority;
2. durable retention;
3. limited coalescing;
4. explicit Acknowledgement;
5. rapid pull availability; and
6. canonical confirmation.

**Classification**  
Security-critical Event; delivery and retention treatment; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 36–40; Section 41 and later Permission-revocation requirements are excluded.
- Profile and security-critical Event Type strings remain non-normative examples.
- No retry schedule, dead-letter store, batch encoding or severity vocabulary is selected.

## Numbering verification

- Previous endpoint: `REM-10-111`.
- Current range: `REM-10-112` through `REM-10-127`.
- Sixteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five retry methods, seven dead-letter fields, four recovery actions, seven batch fields and six security-critical treatments remain represented.
- Batch identity/order and coalescing exclusions remain independently traceable.

## Normative-language verification

- Retry methods, dead-letter state, recovery actions, batching and high-volume coalescing remain permissions.
- Retry identifier continuity remains mandatory.
- Indefinite retry retains the failure-visibility qualification.
- Coalescing retains the latest-state criterion and protected-category exclusions.
- Security-critical treatment retains recommendation strength.

## Non-normative verification

- No literal profile notification, Event Type string, retry delay, retry count or batch format is standardised.

## Editorial verification

- Retry does not create new Event identity.
- Batching does not hide Event identity or order.
- Coalescing remains constrained for auditable and security-sensitive change.
