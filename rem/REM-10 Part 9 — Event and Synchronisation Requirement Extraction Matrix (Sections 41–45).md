# REM-10 Part 9 — Event and Synchronisation Requirement Extraction Matrix (Sections 41–45)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 41–45 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-127`.

---

## Extraction scope

This part covers Event privacy, encrypted Events, public Events, public indexing Events and deletion Events.

Requirement identifiers continue at `REM-10-128`.

---

## REM-10-128 — Event metadata sensitivity is non-normative threat context

**Source**  
Section 41 states that an Event may reveal sensitive information even without including Record content.

**Requirement**  
**Non-normative Threat Context:** Event metadata may reveal sensitive information even when the Event does not contain Record content.

**Classification**  
Non-normative; Event privacy; metadata sensitivity.

---

## REM-10-129 — Health-related Event example is non-normative

**Source**  
Section 41 illustrates that revealing an update to a health-related private Record may itself be sensitive.

**Requirement**  
**Non-normative Example:** disclosure that a health-related private Record changed may itself reveal sensitive information.

**Classification**  
Non-normative; illustrative metadata disclosure; private Record.

---

## REM-10-130 — Private Event metadata minimisation and authorised streams

**Source**  
Section 41 states that private Events should minimise metadata and use authorised streams.

**Requirement**  
Private Events SHOULD minimise metadata and SHOULD use authorised Event Streams.

**Classification**  
Private Event; metadata minimisation; authorised stream.

---

## REM-10-131 — Event-privacy protections are non-normative options

**Source**  
Section 41 lists opaque subjects, encrypted payloads, Event Type generalisation, batched delivery and private source endpoints as possible protections.

**Requirement**  
**Non-normative Design Options:** Event privacy may be protected through opaque subjects, encrypted payloads, Event Type generalisation, batched delivery or private source endpoints.

**Classification**  
Non-normative; Event privacy; protection options.

---

## REM-10-132 — Intended-subscriber Event encryption

**Source**  
Section 42 states that restricted or private Events may be encrypted for the intended subscriber.

**Requirement**  
Restricted or private Events MAY be encrypted for the intended subscriber.

**Classification**  
Event encryption; restricted or private Event; permission.

---

## REM-10-133 — Minimal encrypted Event envelope

**Source**  
Section 42 states that an encrypted Event envelope may expose only five named information categories.

**Requirement**  
An encrypted Event envelope MAY expose only:

1. the Event Source;
2. the Subscription;
3. the Event Cursor;
4. the encrypted payload; and
5. delivery metadata.

**Classification**  
Encrypted Event; minimal envelope; permission.

---

## REM-10-134 — Decryption authority

**Source**  
Section 42 states that the receiver must possess appropriate decryption authority.

**Requirement**  
A receiver of an encrypted Event MUST possess appropriate decryption authority.

**Classification**  
Encrypted Event; receiver authority; decryption.

---

## REM-10-135 — Encryption preserves duplicate and order detection

**Source**  
Section 42: “Encryption must not prevent the receiver from detecting duplicates and stream order.”

**Requirement**  
Event encryption MUST NOT prevent the authorised receiver from detecting duplicate Events or Event Stream order.

**Classification**  
Event encryption; duplicate detection; stream order.

---

## REM-10-136 — Public Event Streams

**Source**  
Section 43 states that public Repositories may publish public Event Streams.

**Requirement**  
A public Repository MAY publish a public Event Stream.

**Classification**  
Public Repository; public Event Stream; permission.

---

## REM-10-137 — Public-stream consumers are non-normative examples

**Source**  
Section 43 lists search Indexes, feeds, archival Services, Mirrors and public analytics as possible users of public Event Streams.

**Requirement**  
**Non-normative Examples:** public Event Streams may be used by search Indexes, feeds, archival Services, Mirrors or public analytics.

**Classification**  
Non-normative; public Event Stream; illustrative consumers.

---

## REM-10-138 — Public-stream disclosure exclusions

**Source**  
Section 43 states that a public Event Stream should not expose five named categories.

**Requirement**  
A public Event Stream SHOULD NOT expose:

1. the existence of private Records;
2. private Relationship changes;
3. Application Grants;
4. recovery secrets; or
5. internal Provider data.

**Classification**  
Public Event Stream; sensitive disclosure; negative recommendation.

---

## REM-10-139 — Public indexing Event is non-normative

**Source**  
Section 44 provides an illustrative public Record-update indexing Event with subject, collection, visibility, version and Commit fields.

**Requirement**  
**Non-normative Example:** a public indexing Event may identify a public Record, its collection, visibility, version and Commit.

**Classification**  
Non-normative; public indexing Event; illustrative payload.

---

## REM-10-140 — Indexer retrieves canonical Record separately

**Source**  
Section 44 states that the Indexer retrieves the current canonical Record separately.

**Requirement**  
An Indexer receiving a public indexing Event MUST retrieve the current canonical Record separately when it requires the Record content.

**Classification**  
Indexer; canonical Record retrieval; Event/content separation.

---

## REM-10-141 — Deletion Event receiver capabilities

**Source**  
Section 45 states that a deletion Event should allow authorised systems to perform five named actions.

**Requirement**  
A deletion Event SHOULD allow authorised systems to:

1. remove the Record from active Indexes;
2. stop serving cached content;
3. update feeds;
4. retain only permitted Tombstone data; and
5. stop future notification.

**Classification**  
Deletion Event; authorised system; deletion propagation.

---

## REM-10-142 — Deletion Event information

**Source**  
Section 45 states that a deletion Event should identify five named properties.

**Requirement**  
A deletion Event SHOULD identify:

1. the Record URI;
2. the deleted version;
3. the deletion Commit;
4. the visibility; and
5. the cache-handling instruction where applicable.

**Classification**  
Deletion Event; metadata; qualified cache handling.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 41–45; Section 46 and later restoration requirements are excluded.
- Threat contexts, privacy protections, public-stream consumers and public indexing JSON remain non-normative.
- No encryption scheme, opaque-subject format or cache-instruction vocabulary is selected.

## Numbering verification

- Previous endpoint: `REM-10-127`.
- Current range: `REM-10-128` through `REM-10-142`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five minimal encrypted-envelope categories, five public-stream exclusions, five deletion actions and five deletion fields remain represented.
- Metadata privacy and canonical Record retrieval remain independently traceable.

## Normative-language verification

- Private metadata minimisation and authorised-stream use retain recommendation strength.
- Encryption remains permitted and receiver decryption authority remains mandatory.
- Encryption cannot defeat duplicate or order detection.
- Public stream publication remains permitted while sensitive disclosures remain discouraged.
- Canonical Record retrieval remains separate and qualified to when content is required.
- Deletion capabilities and fields retain recommendation strength, including “where applicable” for cache handling.

## Non-normative verification

- No health-data Event Type, public Indexer format, encryption method, stream consumer class or privacy mechanism is standardised.

## Editorial verification

- Event visibility does not disclose private Record existence by default.
- Encryption preserves synchronisation properties.
- Deletion Events propagate permitted effects without replacing canonical deletion state.
