# REM-10 Part 22 — Event and Synchronisation Requirement Extraction Matrix (Sections 106–110)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 106–110 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-317`.

---

## Extraction scope

This part covers Blob Synchronisation, large Blob delivery, rate limiting, Backpressure and subscriber lag.

Requirement identifiers continue at `REM-10-318`.

---

## REM-10-318 — Blob-reference change indication

**Source**  
Section 106 states that Record Events may indicate that a Blob reference changed.

**Requirement**  
A Record Event MAY indicate that a Blob reference changed.

**Classification**  
Record Event; Blob reference; permission.

---

## REM-10-319 — Blob retrieval policy

**Source**  
Section 106 states that a consumer may retrieve Blobs using five named timing or policy conditions.

**Requirement**  
A consumer MAY retrieve Blobs:

1. immediately;
2. lazily on demand;
3. according to size policy;
4. according to media type; or
5. according to storage limits.

**Classification**  
Blob Synchronisation; retrieval policy; permission.

---

## REM-10-320 — Record and Blob Synchronisation state

**Source**  
Section 106 states that Synchronisation state should distinguish Record-synchronised, Blob-pending, Blob-verified and Blob-unavailable conditions.

**Requirement**  
Synchronisation state SHOULD distinguish:

1. a synchronised Record;
2. a pending Blob;
3. a verified Blob; and
4. an unavailable Blob.

**Classification**  
Blob Synchronisation; state distinction; recommendation.

---

## REM-10-321 — No normal large-Blob Event embedding

**Source**  
Section 107 states that large Blobs should not normally be embedded directly in Event payloads.

**Requirement**  
Large Blobs SHOULD NOT normally be embedded directly in Event payloads.

**Classification**  
Large Blob; Event payload; negative recommendation with normal-case qualification.

---

## REM-10-322 — Large-Blob Event reference metadata

**Source**  
Section 107 states that Events should provide five named Blob properties.

**Requirement**  
An Event referencing a large Blob SHOULD provide:

1. Blob Identifier;
2. size;
3. media type;
4. authorised retrieval method; and
5. integrity hash.

**Classification**  
Large Blob; Event metadata; recommendation.

---

## REM-10-323 — Resumable verifiable Blob transfer

**Source**  
Section 107 states that transfers should support resumption and verification.

**Requirement**  
A Blob transfer SHOULD support resumption and verification.

**Classification**  
Blob transfer; resumption; verification.

---

## REM-10-324 — Rate-limited Event operations

**Source**  
Section 108 lists five Event operations that an Event Source may rate-limit.

**Requirement**  
An Event Source MAY rate-limit:

1. Subscription creation;
2. pull requests;
3. Replay;
4. webhook retries; and
5. high-volume public Event Streams.

**Classification**  
Rate limiting; Event Source; permitted operations.

---

## REM-10-325 — Rate-limit disclosure and revocation boundary

**Source**  
Section 108 states that rate limits should be disclosed and must not prevent security-critical revocation enforcement.

**Requirement**  
Event rate limits SHOULD be disclosed and MUST NOT prevent security-critical revocation enforcement.

**Classification**  
Rate limiting; disclosure; revocation-enforcement boundary.

---

## REM-10-326 — Responsible Application delivery use

**Source**  
Section 108 states that Applications should use batching and incremental Synchronisation responsibly.

**Requirement**  
Applications SHOULD use Event batching and incremental Synchronisation responsibly.

**Classification**  
Application behaviour; batching and incremental Synchronisation; recommendation.

---

## REM-10-327 — Subscriber-processing limitation is non-normative context

**Source**  
Section 109 states that a subscriber may be unable to process Events as quickly as they are produced.

**Requirement**  
**Non-normative Context:** a subscriber may process Events more slowly than an Event Source produces them.

**Classification**  
Non-normative; Backpressure; subscriber capacity.

---

## REM-10-328 — Backpressure controls

**Source**  
Section 109 lists six controls the system may support.

**Requirement**  
The Event-delivery system MAY support:

1. Acknowledgement windows;
2. maximum in-flight Events;
3. pause and resume;
4. batch-size controls;
5. pull mode; and
6. lag reporting.

**Classification**  
Backpressure; delivery controls; permission.

---

## REM-10-329 — No silent Event discard without Gap

**Source**  
Section 109 states that the source should not silently discard Events without exposing a Gap condition.

**Requirement**  
An Event Source SHOULD NOT silently discard Events without exposing a Gap condition.

**Classification**  
Backpressure; Event discard; Gap visibility.

---

## REM-10-330 — Subscriber-lag report is non-normative

**Source**  
Section 110 provides an illustrative source cursor, acknowledged cursor and Event-count lag report.

**Requirement**  
**Non-normative Example:** a Subscription may report its current source Event Cursor, acknowledged Event Cursor and resulting Event-count lag.

**Classification**  
Non-normative; subscriber lag; illustrative report.

---

## REM-10-331 — Subscriber-lag causes are non-normative examples

**Source**  
Section 110 lists temporary backlog, subscriber failure, inadequate capacity and network problems as possible lag meanings.

**Requirement**  
**Non-normative Examples:** subscriber lag may indicate a temporary backlog, failing subscriber, inadequate processing capacity or network problems.

**Classification**  
Non-normative; subscriber lag; illustrative causes.

---

## REM-10-332 — Persistent-lag inspection

**Source**  
Section 110 states that the user or operator should be able to inspect persistent lag.

**Requirement**  
The user or operator SHOULD be able to inspect persistent subscriber lag.

**Classification**  
Subscriber lag; user or operator; inspection capability.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 106–110; Section 111 and later multi-Provider requirements are excluded.
- Processing limitations, lag values and lag causes remain non-normative.
- No Blob state vocabulary, retrieval endpoint, rate value or Backpressure algorithm is selected.

## Numbering verification

- Previous endpoint: `REM-10-317`.
- Current range: `REM-10-318` through `REM-10-332`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five Blob retrieval conditions, four Blob states, five Blob reference fields, five rate-limited operations and six Backpressure controls remain represented.
- Rate limiting and revocation enforcement remain independently traceable.

## Normative-language verification

- Blob indication and retrieval policies remain permissions.
- Large-Blob embedding retains “normally” and recommendation strength.
- Rate limits remain permitted and disclosure remains recommended.
- Rate limiting cannot prevent security-critical revocation enforcement.
- Backpressure controls remain optional.
- Silent Event discard retains the Gap-visibility qualification.
- Persistent-lag inspection retains recommendation strength.

## Non-normative verification

- No state string, Blob transfer, rate-limit value, cursor number or lag threshold is standardised.

## Editorial verification

- Record and Blob Synchronisation state remain distinguishable.
- Delivery load controls cannot weaken revocation enforcement.
- Backpressure exposes uncertainty rather than silently losing continuity.
