# REM-10 Part 23 — Event and Synchronisation Requirement Extraction Matrix (Sections 111–115)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 111–115 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-332`.

---

## Extraction scope

This part covers retention-exceeded Backpressure, multi-Provider Event Sources, cross-source coordination, eventual consistency and strong-consistency boundaries.

Requirement identifiers continue at `REM-10-333`.

---

## REM-10-333 — Retention-exceeded resynchronisation status

**Source**  
Section 111 states that if a subscriber falls behind beyond Event-retention limits, the source should report that the cursor is unavailable and canonical resynchronisation is required.

**Requirement**  
When subscriber lag exceeds Event-retention limits, the Event Source SHOULD report that the requested Event Cursor is unavailable and canonical resynchronisation is required.

**Classification**  
Event retention; subscriber lag; resynchronisation status.

---

## REM-10-334 — Retention-exceeded recovery sources

**Source**  
Section 111 states that the subscriber then uses four named recovery sources.

**Requirement**  
After Event-retention limits prevent cursor continuation, the subscriber SHOULD use:

1. the latest Snapshot;
2. Commit history;
3. collection Synchronisation; or
4. migration mapping.

**Classification**  
Retention expiry; subscriber recovery; recommendation.

---

## REM-10-335 — Resynchronisation message is non-normative

**Source**  
Section 111 provides the illustrative text “cursor no longer available; canonical resynchronisation required”.

**Requirement**  
**Non-normative Example:** a retention-exceeded response may state that the Event Cursor is unavailable and canonical resynchronisation is required.

**Classification**  
Non-normative; resynchronisation status; illustrative message.

---

## REM-10-336 — Unbundled architecture is non-normative context

**Source**  
Section 112 describes a future unbundled architecture.

**Requirement**  
**Non-normative Context:** Relay may in future use an unbundled architecture with separate Event Sources.

**Classification**  
Non-normative; future architecture; unbundled Services.

---

## REM-10-337 — Multi-Provider Event domains

**Source**  
Section 112 states that separate Providers may emit Events for five named domains.

**Requirement**  
Separate Providers MAY emit Events for:

1. Relay Identity;
2. Repository;
3. Vault;
4. Blobs; and
5. Permissions.

**Classification**  
Multi-Provider Event Source; authority domain; permission.

---

## REM-10-338 — Multi-source authority metadata

**Source**  
Section 112 states that each Event Source must have five named properties.

**Requirement**  
Each Event Source MUST have:

1. a clear authority domain;
2. a separate Event Cursor;
3. separate signing keys;
4. a discoverable Delivery Endpoint; and
5. defined Event Types.

**Classification**  
Event Source; authority and discovery; mandatory properties.

---

## REM-10-339 — No universal Provider-stream assumption

**Source**  
Section 112 states that Applications must not assume one universal Provider stream.

**Requirement**  
Applications MUST NOT assume that Relay uses one universal Provider Event Stream.

**Classification**  
Application; multi-Provider Event Streams; assumption prohibition.

---

## REM-10-340 — Cross-source workflow is non-normative context

**Source**  
Section 113 illustrates one workflow spanning authorisation, Repository, Blob and Index sources.

**Requirement**  
**Non-normative Context:** one workflow may involve attributable changes across multiple Event Sources.

**Classification**  
Non-normative; cross-source workflow; illustrative sequence.

---

## REM-10-341 — No required global distributed transaction

**Source**  
Section 113 states that Relay v0.1 should not require a global distributed transaction across all Services.

**Requirement**  
Relay v0.1 SHOULD NOT require one global distributed transaction across all Services.

**Classification**  
Cross-source coordination; distributed transaction; v0.1 recommendation.

---

## REM-10-342 — Attributable cross-source reconciliation

**Source**  
Section 113 states that each source emits attributable Events and systems reconcile through canonical state and workflow identifiers.

**Requirement**  
Each Event Source MUST emit attributable Events, and participating systems MUST reconcile cross-source workflows through canonical state and workflow identifiers.

**Classification**  
Cross-source coordination; attribution; canonical reconciliation.

---

## REM-10-343 — Derived-system eventual consistency

**Source**  
Section 114 states that some derived systems will be eventually consistent.

**Requirement**  
Derived systems MAY be eventually consistent.

**Classification**  
Derived system; eventual consistency; permission.

---

## REM-10-344 — Eventually consistent systems are non-normative examples

**Source**  
Section 114 lists follower counts, search results, public feeds, moderation Indexes and analytics as examples.

**Requirement**  
**Non-normative Examples:** follower counts, search results, public feeds, moderation Indexes and analytics may be eventually consistent.

**Classification**  
Non-normative; eventual consistency; illustrative systems.

---

## REM-10-345 — Canonical-before-derived update

**Source**  
Section 114 states that canonical Repository state may update before derived systems reflect the change.

**Requirement**  
Canonical Repository state MAY update before derived systems reflect the change.

**Classification**  
Canonical state; derived system; update timing.

---

## REM-10-346 — Material stale-state disclosure

**Source**  
Section 114 states that Applications should disclose stale or delayed derived state where materially relevant.

**Requirement**  
Applications SHOULD disclose stale or delayed derived state where materially relevant.

**Classification**  
Application disclosure; derived state; material-relevance qualification.

---

## REM-10-347 — Strong-consistency operations

**Source**  
Section 115 lists five operations requiring stronger consistency.

**Requirement**  
Stronger consistency MUST apply to:

1. Repository Commit acceptance;
2. Permission Grant revocation;
3. migration activation;
4. key rotation; and
5. fork resolution.

**Classification**  
Strong consistency; security-critical operations; mandatory boundary.

---

## REM-10-348 — Direct authoritative enforcement

**Source**  
Section 115 states that the authoritative Service must enforce the stronger-consistency operations directly.

**Requirement**  
The authoritative Service MUST directly enforce each strong-consistency operation.

**Classification**  
Authoritative Service; strong consistency; direct enforcement.

---

## REM-10-349 — Eventual delivery cannot weaken security decision

**Source**  
Section 115: “Eventual event delivery must not weaken the canonical security decision.”

**Requirement**  
Eventual Event delivery MUST NOT weaken a canonical security decision.

**Classification**  
Eventual delivery; canonical security decision; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 111–115; Section 116 and later user-notification requirements are excluded.
- Response text, future architecture, workflow sequence and eventual-consistency examples remain non-normative.
- No global transaction protocol, cross-source workflow format or consistency algorithm is selected.

## Numbering verification

- Previous endpoint: `REM-10-332`.
- Current range: `REM-10-333` through `REM-10-349`.
- Seventeen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All four recovery sources, five Event domains, five source properties and five strong-consistency operations remain represented.
- Eventual delivery and direct canonical enforcement remain independently traceable.

## Normative-language verification

- Retention-exceeded reporting and recovery retain recommendation strength.
- Multi-Provider domains and eventual consistency remain permissions.
- Each source retains independent authority, cursor, keys, endpoint and Event Types.
- A universal Provider stream cannot be assumed.
- Global distributed transactions remain unnecessary at SHOULD NOT strength.
- Cross-source Events remain attributable and reconcile through canonical state.
- Stale-state disclosure retains material-relevance qualification.
- Eventual delivery cannot weaken canonical security decisions.

## Non-normative verification

- No message text, future architecture, Event Source topology, global transaction or derived-system class is standardised.

## Editorial verification

- Cursor-retention failure redirects consumers to canonical recovery.
- Multi-source architecture preserves authority separation and attribution.
- Eventual consistency remains outside direct strong-consistency enforcement boundaries.
