# REM-10 Part 16 — Event and Synchronisation Requirement Extraction Matrix (Sections 76–80)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 76–80 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-226`.

---

## Extraction scope

This part covers backup, Index, feed and notification Synchronisation and Event aggregation.

Requirement identifiers continue at `REM-10-227`.

---

## REM-10-227 — Backup Provider contents

**Source**  
Section 76 states that a backup Provider may maintain four named categories.

**Requirement**  
A backup Provider MAY maintain:

1. complete Commits;
2. encrypted Blobs;
3. Identity Document history; and
4. verification metadata.

**Classification**  
Backup Synchronisation; retained content; permission.

---

## REM-10-228 — Durable gap-detecting backup Synchronisation

**Source**  
Section 76 states that backup Synchronisation should be durable and capable of detecting missing changes.

**Requirement**  
Backup Synchronisation SHOULD be durable and capable of detecting missing changes.

**Classification**  
Backup Synchronisation; durability; Gap Detection.

---

## REM-10-229 — Best-effort notification backup insufficiency

**Source**  
Section 76 states that a backup receiving only best-effort notifications without verifying Commit continuity is insufficient for emergency restoration.

**Requirement**  
A backup based only on best-effort notifications without verified Commit continuity MUST NOT be treated as sufficient for emergency restoration.

**Classification**  
Backup; emergency restoration; Commit-continuity requirement.

---

## REM-10-230 — Indexer authorised scope

**Source**  
Section 77 states that an Indexer may synchronise only public or authorised Records.

**Requirement**  
An Indexer MAY synchronise only public Records or Records within its authorised scope.

**Classification**  
Indexer; Record scope; public or authorised access.

---

## REM-10-231 — Index provenance metadata

**Source**  
Section 77 states that an Indexer should maintain six named properties.

**Requirement**  
An Indexer SHOULD maintain:

1. the source Record URI;
2. observed Record version;
3. observed Repository Head;
4. indexing time;
5. deletion state; and
6. source visibility.

**Classification**  
Indexer; provenance metadata; recommendation.

---

## REM-10-232 — Index deletion and visibility updates

**Source**  
Section 77 states that the Index must remove or update Records after deletion or visibility-change Events, subject to disclosed policy.

**Requirement**  
An Index MUST remove or update affected Records after receiving deletion or visibility-change Events, subject to the Indexer's disclosed policy.

**Classification**  
Index; deletion and visibility; disclosed-policy qualification.

---

## REM-10-233 — Feed-service Event Subscription

**Source**  
Section 78 states that a feed Service may subscribe to public Record and Relationship Events.

**Requirement**  
A feed Service MAY subscribe to public Record and Relationship Events.

**Classification**  
Feed Service; public Event Subscription; permission.

---

## REM-10-234 — Derived feed types

**Source**  
Section 78 states that a feed Service may derive four named feed types.

**Requirement**  
A feed Service MAY derive:

1. chronological feeds;
2. topic feeds;
3. Relationship feeds; and
4. recommended feeds.

**Classification**  
Feed Service; derived feed; permission.

---

## REM-10-235 — Feed-entry projection status

**Source**  
Section 78: “Feed entries are projections.”

**Requirement**  
Feed entries MUST be treated as projections.

**Classification**  
Feed entry; projection; canonical-state boundary.

---

## REM-10-236 — Canonical feed Records remain in source Repositories

**Source**  
Section 78 states that canonical Records remain in their source Repositories.

**Requirement**  
Canonical Records represented by feed entries MUST remain in their source Repositories.

**Classification**  
Feed Service; canonical Record; source Repository.

---

## REM-10-237 — Notification Event examples are non-normative

**Source**  
Section 79 lists replies, Relationship requests, issued credentials, expiring Grants and completed migrations as Events a notification Application may subscribe to.

**Requirement**  
**Non-normative Examples:** a notification Application may subscribe to Events concerning replies, Relationship requests, issued credentials, expiring Grants or completed migrations.

**Classification**  
Non-normative; notification Application; illustrative Event categories.

---

## REM-10-238 — Local or derived notification

**Source**  
Section 79 states that a notification itself may be local or derived.

**Requirement**  
A notification MAY be local or derived.

**Classification**  
Notification; local or derived representation; permission.

---

## REM-10-239 — Notification canonical reference

**Source**  
Section 79 states that a notification should retain a reference to the canonical subject Event or Record.

**Requirement**  
A notification SHOULD retain a reference to its canonical subject Event or Record.

**Classification**  
Notification; canonical reference; recommendation.

---

## REM-10-240 — Multi-Repository Event aggregation

**Source**  
Section 80 states that an aggregation Service may combine Events from many Repositories.

**Requirement**  
An aggregation Service MAY combine Events from multiple Repositories.

**Classification**  
Event aggregation; multiple Repositories; permission.

---

## REM-10-241 — Aggregation-stream examples are non-normative

**Source**  
Section 80 lists public firehose, community, organisation-activity and search-indexing streams as aggregation examples.

**Requirement**  
**Non-normative Examples:** aggregation Services may produce public-firehose, community, organisation-activity or search-indexing streams.

**Classification**  
Non-normative; aggregation stream; illustrative service.

---

## REM-10-242 — Aggregator provenance preservation

**Source**  
Section 80 states that the aggregator must preserve six named properties.

**Requirement**  
An aggregation Service MUST preserve:

1. the original Event Source;
2. the Event Identifier;
3. the Event Subject;
4. canonical references;
5. the original Event Cursor where meaningful; and
6. aggregation receipt time.

**Classification**  
Event aggregation; provenance; mandatory preservation.

---

## REM-10-243 — Aggregator source-attribution preservation

**Source**  
Section 80: “It must not replace source attribution.”

**Requirement**  
An aggregation Service MUST NOT replace original Event Source attribution.

**Classification**  
Event aggregation; source attribution; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 76–80; Section 81 and later federation requirements are excluded.
- Notification and aggregation stream categories remain non-normative examples.
- No backup format, Index schema, feed algorithm or aggregation transport is selected.

## Numbering verification

- Previous endpoint: `REM-10-226`.
- Current range: `REM-10-227` through `REM-10-243`.
- Seventeen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All four backup categories, six Index fields, four feed types and six aggregator fields remain represented.
- Projection, canonical-source and attribution boundaries remain independently traceable.

## Normative-language verification

- Backup contents, Index scope, feed Subscription and derivation, notification form and aggregation remain permissions.
- Backup durability retains recommendation strength.
- Best-effort notifications without Commit continuity remain insufficient for emergency restoration.
- Index updates retain the disclosed-policy qualification.
- Feed entries remain projections and canonical Records remain at their sources.
- Aggregator Cursor preservation retains “where meaningful”.
- Source attribution cannot be replaced.

## Non-normative verification

- No literal notification category, aggregation stream, feed algorithm or Index-retention policy is standardised.

## Editorial verification

- Derived feeds and notifications do not become canonical Records.
- Backup restoration depends on verified continuity.
- Aggregation preserves original provenance and source attribution.
