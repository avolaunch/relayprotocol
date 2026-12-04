# REM-10 Part 4 — Event and Synchronisation Requirement Extraction Matrix (Sections 16–20)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 16–20 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-048`.

---

## Extraction scope

This part covers canonical confirmation, Events and Commits, Event generation, publication timing and transactional Event publication.

Requirement identifiers continue at `REM-10-049`.

---

## REM-10-049 — Canonical Event confirmation capability

**Source**  
Section 16: “An event receiver must be able to confirm the event against canonical state.”

**Requirement**  
An Event receiver MUST be able to confirm a Relay Event against the applicable canonical state.

**Classification**  
Event verification; canonical state; receiver capability.

---

## REM-10-050 — Record-update confirmation steps

**Source**  
Section 16 states that, for a Record update, a receiver may verify the Event signature, resolve the current Repository, retrieve the referenced Commit or Record, and verify the Record version and Repository Head.

**Requirement**  
For a Record-update Event, a receiver MAY:

1. verify the Event signature;
2. resolve the current Repository;
3. retrieve the referenced Commit or Record; and
4. verify the Record version and Repository Head.

**Classification**  
Record-update Event; canonical confirmation; permitted verification steps.

---

## REM-10-051 — Event signal boundary

**Source**  
Section 16: “The event is a signal.”

**Requirement**  
A Relay Event MUST be treated as a signal about a change or condition.

**Classification**  
Event semantics; signal; canonical-state boundary.

---

## REM-10-052 — Repository remains Record source of truth

**Source**  
Section 16: “The repository remains the source of record truth.”

**Requirement**  
The Relay Repository MUST remain the source of truth for its Records.

**Classification**  
Repository authority; Record truth; canonical state.

---

## REM-10-053 — Repository Event references causing Commit

**Source**  
Section 17 states that a Repository Event should normally reference the Commit that caused it.

**Requirement**  
A Repository Event SHOULD normally reference the Commit that caused the Event.

**Classification**  
Repository Event; causal Commit; normal recommendation.

---

## REM-10-054 — Commit-reference Event example is non-normative

**Source**  
Section 17 provides an illustrative Record-update Event whose Commit and Repository Head contain the same Commit identifier.

**Requirement**  
**Non-normative Example:** a Record-update Event may identify its causing Commit and the corresponding Repository Head.

**Classification**  
Non-normative; illustrative Event fields; Commit reference.

---

## REM-10-055 — Multiple Events per batch Commit

**Source**  
Section 17: “Several record events may refer to one batch commit.”

**Requirement**  
Multiple Record Events MAY refer to one batch Commit.

**Classification**  
Batch Commit; multiple Events; permission.

---

## REM-10-056 — Commit retrieval for full synchronisation

**Source**  
Section 17 states that a consumer needing full synchronisation may retrieve the Commit rather than process each Event independently.

**Requirement**  
A consumer requiring full synchronisation MAY retrieve the referenced Commit instead of processing each related Event independently.

**Classification**  
Full synchronisation; Commit retrieval; consumer permission.

---

## REM-10-057 — Event-generation triggers

**Source**  
Section 18 lists Commit acceptance, Identity Document publication, Permission Grant state change, Relationship state change, Provider operational change, migration transition and security action as conditions after which Events may be generated.

**Requirement**  
Events MAY be generated after:

1. Commit acceptance;
2. Identity Document publication;
3. Permission Grant state change;
4. Relationship state change;
5. Provider operational change;
6. migration state transition; or
7. security action.

**Classification**  
Event generation; canonical or operational trigger; permission.

---

## REM-10-058 — No premature success publication

**Source**  
Section 18 states that an Event must not be published as successful before the underlying canonical operation has been accepted.

**Requirement**  
An Event MUST NOT be published as successful before the underlying canonical operation has been accepted.

**Classification**  
Event publication; canonical acceptance; premature-success prohibition.

---

## REM-10-059 — Requested Record-creation example is non-normative

**Source**  
Section 18 illustrates that a `record.created` Event must not be emitted merely because an Application requested Record creation.

**Requirement**  
**Non-normative Example:** a Record-creation request alone does not establish that a successful Record-created Event may be emitted.

**Classification**  
Non-normative; illustrative premature Event; Record creation.

---

## REM-10-060 — Prompt post-success publication

**Source**  
Section 19 states that a Provider should publish an Event promptly after the canonical operation succeeds.

**Requirement**  
A Provider SHOULD publish an Event promptly after the applicable canonical operation succeeds.

**Classification**  
Provider publication; promptness; canonical success.

---

## REM-10-061 — Delivery-delay causes are non-normative context

**Source**  
Section 19 lists network failure, queue backlog, receiver unavailability, rate limiting and security review as possible delivery-delay causes.

**Requirement**  
**Non-normative Context:** Event delivery may be delayed by network failure, queue backlog, receiver unavailability, rate limiting or security review.

**Classification**  
Non-normative; delivery delay; operational context.

---

## REM-10-062 — Delivery time is not occurrence time

**Source**  
Section 19: “Receivers must not assume that event delivery time equals event occurrence time.”

**Requirement**  
Event receivers MUST NOT assume that Event delivery time equals Event occurrence time.

**Classification**  
Event timing; receiver assumption; prohibition.

---

## REM-10-063 — Distinct Event timestamps

**Source**  
Section 19 states that an Event should distinguish `occurredAt`, `publishedAt` and `receivedAt`.

**Requirement**  
An Event SHOULD distinguish its occurrence time, publication time and receipt time.

**Classification**  
Event timing; timestamp roles; recommendation.

---

## REM-10-064 — Transactional publication guarantees

**Source**  
Section 20 states that a Provider should use a transactional mechanism ensuring two named guarantees.

**Requirement**  
A Provider SHOULD use a transactional Event-publication mechanism ensuring that:

1. a canonical change is not committed without its Event becoming publishable; and
2. an Event is not permanently published for a change that failed.

**Classification**  
Transactional publication; canonical/Event consistency; Provider recommendation.

---

## REM-10-065 — Transactional mechanisms are non-normative options

**Source**  
Section 20 lists a transactional outbox, Commit Event log, append-only Event table and durable message queue integrated with Repository state as practical implementation options.

**Requirement**  
**Non-normative Design Options:** transactional Event publication may use a transactional outbox, Commit Event log, append-only Event table or durable message queue integrated with Repository state.

**Classification**  
Non-normative; publication mechanism; implementation options.

---

## REM-10-066 — History-drift prevention is non-normative rationale

**Source**  
Section 20 states that transactional publication prevents Repository and Event histories from drifting apart.

**Requirement**  
**Non-normative Rationale:** transactional Event publication can prevent Repository and Event histories from drifting apart.

**Classification**  
Non-normative; consistency rationale; history drift.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 16–20; Section 21 and later delivery-model requirements are excluded.
- JSON fields, requested-creation behaviour, delay causes and transactional mechanisms remain non-normative examples, context or options.
- No transaction technology or queue architecture is selected.

## Numbering verification

- Previous endpoint: `REM-10-048`.
- Current range: `REM-10-049` through `REM-10-066`.
- Eighteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All four permitted Record-update confirmation steps, seven Event triggers and two transactional guarantees remain represented.
- Event signal and Repository source-of-truth effects remain independently traceable.

## Normative-language verification

- Receivers retain the capability to confirm Events against canonical state.
- Repository Events retain the qualified “normally” Commit-reference recommendation.
- Batch-Commit and full-synchronisation behaviours remain permissions.
- Successful publication remains gated on canonical acceptance.
- Promptness retains recommendation strength despite possible delivery delay.
- Delivery and occurrence times remain distinct.
- Both transactional consistency guarantees retain recommendation strength.

## Non-normative verification

- No JSON field shape, delay policy, outbox design, Event table or message-queue design is standardised.
- Source-authored rationale does not become an independent obligation.

## Editorial verification

- Events remain signals rather than Record truth.
- Publication timing remains separate from delivery timing.
- Failed canonical operations cannot produce permanently successful Event history.
