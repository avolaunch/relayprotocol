# REM-10 Part 15 — Event and Synchronisation Requirement Extraction Matrix (Sections 71–75)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 71–75 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-212`.

---

## Extraction scope

This part covers offline operation, Pending Operations, multi-device Synchronisation, device Event Subscriptions and Mirror Synchronisation.

Requirement identifiers continue at `REM-10-213`.

---

## REM-10-213 — Offline client state

**Source**  
Section 71 states that a client may operate offline by storing five named categories.

**Requirement**  
A client MAY operate offline by storing:

1. its last verified Repository Head;
2. local drafts;
3. Pending Operations;
4. local device signatures; and
5. Synchronisation metadata.

**Classification**  
Offline operation; client state; permission.

---

## REM-10-214 — Offline operations are not canonical before acceptance

**Source**  
Section 71 states that offline operations are not canonical until accepted by the Repository.

**Requirement**  
An offline operation MUST NOT be treated as canonical until accepted by the Repository.

**Classification**  
Offline operation; canonical acceptance; prohibition.

---

## REM-10-215 — Offline/canonical distinction visibility

**Source**  
Section 71 states that the interface should make the distinction visible.

**Requirement**  
A client interface SHOULD make the distinction between offline operations and canonically accepted operations visible.

**Classification**  
Client interface; canonical-state distinction; recommendation.

---

## REM-10-216 — Pending Operation definition

**Source**  
Section 72 defines a Pending Operation as a locally created change awaiting canonical acceptance.

**Requirement**  
A Pending Operation MUST be treated as a locally created change awaiting canonical acceptance.

**Classification**  
Pending Operation; local change; core definition.

---

## REM-10-217 — Pending Operation metadata

**Source**  
Section 72 states that a Pending Operation should identify six named properties.

**Requirement**  
A Pending Operation SHOULD identify:

1. the target Record;
2. the expected version;
3. local creation time;
4. the authorising device or user;
5. the intended Application Grant; and
6. Synchronisation status.

**Classification**  
Pending Operation; metadata; recommendation.

---

## REM-10-218 — Pending Operation states are non-normative examples

**Source**  
Section 72 lists queued, submitted, accepted, rejected, conflicted and cancelled as possible Pending Operation states.

**Requirement**  
**Non-normative Examples:** a Pending Operation may be queued, submitted, accepted, rejected, conflicted or cancelled.

**Classification**  
Non-normative; Pending Operation; illustrative state vocabulary.

---

## REM-10-219 — Multiple devices per Repository

**Source**  
Section 73 states that several devices may interact with one Repository.

**Requirement**  
Multiple devices MAY interact with one Repository.

**Classification**  
Multi-device operation; Repository; permission.

---

## REM-10-220 — Device Synchronisation responsibilities

**Source**  
Section 73 states that each device should perform six named behaviours.

**Requirement**  
Each device SHOULD:

1. maintain its last verified Repository Head;
2. receive or poll for changes;
3. submit operations against expected state;
4. handle stale-head rejection;
5. preserve unsynchronised drafts; and
6. support device revocation.

**Classification**  
Multi-device Synchronisation; device responsibilities; recommendation.

---

## REM-10-221 — No stale local-current assumption

**Source**  
Section 73 states that one device must not assume its local state is current merely because it was current when last opened.

**Requirement**  
A device MUST NOT assume that its local state remains current merely because it was current when the device was last opened.

**Classification**  
Device state; staleness; assumption prohibition.

---

## REM-10-222 — Device Event Subscriptions

**Source**  
Section 74 states that a device may subscribe to five named Event categories.

**Requirement**  
A device MAY subscribe to:

1. Repository updates;
2. security Events;
3. Application Grant changes;
4. device revocation; and
5. migration state.

**Classification**  
Device Subscription; Event categories; permission.

---

## REM-10-223 — Revoked device loses protected Events

**Source**  
Section 74: “A revoked device must stop receiving protected events.”

**Requirement**  
A revoked device MUST stop receiving protected Events.

**Classification**  
Device revocation; protected Event delivery; mandatory termination.

---

## REM-10-224 — Mirror Synchronisation sources

**Source**  
Section 75 states that a read-only Mirror should synchronise using canonical Commits or verified Snapshots.

**Requirement**  
A read-only Mirror SHOULD synchronise using canonical Commits or verified Snapshots.

**Classification**  
Read-only Mirror; Synchronisation source; recommendation.

---

## REM-10-225 — Mirror state publication

**Source**  
Section 75 states that a Mirror must publish six named properties.

**Requirement**  
A read-only Mirror MUST publish:

1. its source Repository;
2. the mirrored Repository Head;
3. last Synchronisation time;
4. lag;
5. read-only status; and
6. verification result.

**Classification**  
Read-only Mirror; state publication; mandatory metadata.

---

## REM-10-226 — Mirror canonical-write prohibition

**Source**  
Section 75: “The mirror must not accept canonical writes.”

**Requirement**  
A read-only Mirror MUST NOT accept canonical writes.

**Classification**  
Read-only Mirror; canonical write; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 71–75; Section 76 and later Indexer requirements are excluded.
- Pending Operation states remain non-normative examples.
- No local-storage format, Pending Operation state machine or device transport is selected.

## Numbering verification

- Previous endpoint: `REM-10-212`.
- Current range: `REM-10-213` through `REM-10-226`.
- Fourteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five offline-state categories, six Pending Operation fields, six device responsibilities, five Subscription categories and six Mirror fields remain represented.
- Canonical acceptance, device revocation and Mirror write prohibition remain independently traceable.

## Normative-language verification

- Offline operation and multi-device interaction remain permissions.
- Offline and Pending Operations remain non-canonical before Repository acceptance.
- Interface visibility and metadata retain recommendation strength.
- Stale local-current assumptions remain prohibited.
- Revoked devices stop protected Event delivery.
- Mirror Synchronisation retains recommendation strength while state publication and write prohibition remain mandatory.

## Non-normative verification

- No literal Pending Operation state, device identifier, Event transport or local signature format is standardised.

## Editorial verification

- Local drafts and Pending Operations remain distinct from canonical Repository state.
- Device revocation affects protected Event delivery.
- Mirrors expose verification and lag while remaining non-authoritative writers.
