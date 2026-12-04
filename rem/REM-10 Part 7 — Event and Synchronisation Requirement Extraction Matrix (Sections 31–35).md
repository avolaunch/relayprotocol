# REM-10 Part 7 — Event and Synchronisation Requirement Extraction Matrix (Sections 31–35)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 31–35 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-094`.

---

## Extraction scope

This part covers Event Source verification, replay protection, at-least-once delivery, idempotent processing and Acknowledgement.

Requirement identifiers continue at `REM-10-095`.

---

## REM-10-095 — Event Source verification controls

**Source**  
Section 31 states that a receiver must verify five properties of a delivered Event.

**Requirement**  
An Event receiver MUST verify that:

1. the Event Source is authorised to emit the Event Type;
2. the Delivery Signature matches a valid source key;
3. the source key was valid at publication time;
4. the Event belongs to the expected Subscription; and
5. the Event has not been altered.

**Classification**  
Event Source verification; receiver controls; delivery authenticity.

---

## REM-10-096 — Provider signature does not prove canonical Record existence

**Source**  
Section 31 states that a valid Provider signature does not automatically prove that the referenced canonical Record exists.

**Requirement**  
A valid Provider signature MUST NOT be treated as automatically proving that the referenced canonical Record exists.

**Classification**  
Provider signature; canonical Record existence; evidence boundary.

---

## REM-10-097 — Canonical-state confirmation remains permitted

**Source**  
Section 31: “The receiver may still confirm canonical state.”

**Requirement**  
An Event receiver MAY confirm the Event against canonical state after verifying delivery.

**Classification**  
Receiver; canonical confirmation; permission.

---

## REM-10-098 — Old-Event replay is non-normative threat context

**Source**  
Section 32 states that a malicious party may resend a valid old Event.

**Requirement**  
**Non-normative Threat Context:** a malicious party may replay a valid old Event.

**Classification**  
Non-normative; replay threat; old Event.

---

## REM-10-099 — Replay-protection inputs

**Source**  
Section 32 states that receivers should use six named replay-protection inputs.

**Requirement**  
Event receivers SHOULD use:

1. Event Identifier deduplication;
2. delivery timestamp;
3. a nonce where appropriate;
4. Event Cursor position;
5. Subscription identifier; and
6. an accepted replay window.

**Classification**  
Replay protection; receiver inputs; recommendation.

---

## REM-10-100 — Duplicate Event canonical-action protection

**Source**  
Section 32 states that a duplicate Event should not cause duplicate canonical actions.

**Requirement**  
A duplicate Event SHOULD NOT cause duplicate canonical actions.

**Classification**  
Replay protection; duplicate Event; canonical action.

---

## REM-10-101 — Provisional at-least-once delivery assumption

**Source**  
Section 33: “Relay v0.1 should assume at-least-once delivery.”

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 SHOULD assume at-least-once Event delivery.

**Classification**  
Provisional v0.1 decision; delivery semantics; at least once.

---

## REM-10-102 — Valid Event may be delivered repeatedly

**Source**  
Section 33 states that, under at-least-once delivery, a valid Event may be delivered more than once.

**Requirement**  
A valid Event MAY be delivered more than once.

**Classification**  
At-least-once delivery; duplicate delivery; permission.

---

## REM-10-103 — Idempotent Event processing

**Source**  
Section 33 states that the receiver must process Events idempotently.

**Requirement**  
An Event receiver MUST process Events idempotently.

**Classification**  
Event receiver; idempotent processing; delivery semantics.

---

## REM-10-104 — Retry until acknowledgement or policy limit

**Source**  
Section 33 states that the sender retries until acknowledged or policy limits are reached.

**Requirement**  
An Event sender MUST retry delivery until the Event is acknowledged or applicable policy limits are reached.

**Classification**  
Event sender; delivery retry; acknowledgement and policy limit.

---

## REM-10-105 — Exactly-once difficulty is non-normative rationale

**Source**  
Section 33 states that exactly-once delivery is difficult to guarantee across independent systems.

**Requirement**  
**Non-normative Rationale:** exactly-once delivery can be difficult to guarantee across independent systems.

**Classification**  
Non-normative; delivery semantics; distributed-system rationale.

---

## REM-10-106 — Canonical-state duplicate protection is non-normative rationale

**Source**  
Section 33 states that canonical Repository state prevents duplicate deliveries from becoming duplicate truth.

**Requirement**  
**Non-normative Rationale:** canonical Repository state can prevent duplicate Event delivery from becoming duplicate truth.

**Classification**  
Non-normative; canonical state; duplicate delivery rationale.

---

## REM-10-107 — Processed-state storage

**Source**  
Section 34 states that a receiver should store processed Event Identifiers or Event Cursor state.

**Requirement**  
An Event receiver SHOULD store processed Event Identifiers or Event Cursor state.

**Classification**  
Idempotent processing; receiver state; recommendation.

---

## REM-10-108 — Repeated-Event receiver behaviour

**Source**  
Section 34 states that when the same Event arrives again, the receiver should apply four named behaviours.

**Requirement**  
When the same Event arrives again, the receiver SHOULD:

1. acknowledge it;
2. avoid repeating side effects;
3. avoid creating duplicate index entries; and
4. avoid notifying the user repeatedly unless appropriate.

**Classification**  
Duplicate Event; idempotent receiver; qualified notification behaviour.

---

## REM-10-109 — Acknowledgement values are non-normative examples

**Source**  
Section 35 lists processed, accepted-for-processing, duplicate, rejected, temporarily-unavailable, invalid-signature and unauthorised as possible Acknowledgement values.

**Requirement**  
**Non-normative Examples:** an Acknowledgement may indicate processed, accepted for processing, duplicate, rejected, temporarily unavailable, invalid signature or unauthorised.

**Classification**  
Non-normative; Acknowledgement vocabulary; delivery result.

---

## REM-10-110 — Permanent and temporary failure distinction

**Source**  
Section 35 states that Acknowledgement should distinguish permanent and temporary failure.

**Requirement**  
An Acknowledgement SHOULD distinguish permanent failure from temporary failure.

**Classification**  
Acknowledgement; failure class; recommendation.

---

## REM-10-111 — Transport acknowledgement completion boundary

**Source**  
Section 35 states that a positive transport Acknowledgement does not necessarily mean the Application has completed every downstream action.

**Requirement**  
A positive transport Acknowledgement MUST NOT be treated as necessarily proving that the Application completed every downstream action.

**Classification**  
Transport Acknowledgement; downstream completion; evidence boundary.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 31–35; Section 36 and later retry-policy requirements are excluded.
- Replay threats, exactly-once difficulty, duplicate-truth rationale and Acknowledgement values remain non-normative.
- No replay-window duration, nonce format, retry count or Acknowledgement vocabulary is selected.

## Numbering verification

- Previous endpoint: `REM-10-094`.
- Current range: `REM-10-095` through `REM-10-111`.
- Seventeen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five Event Source verification controls, six replay-protection inputs and four repeated-Event behaviours remain represented.
- Signature verification and canonical confirmation remain independently traceable.

## Normative-language verification

- Provider signatures do not automatically prove canonical Record existence.
- The at-least-once assumption retains both its provisional marker and SHOULD strength.
- Duplicate delivery remains permitted while receiver processing remains idempotent.
- Sender retries retain the acknowledgement-or-policy-limit qualification.
- Repeated user notification retains the “unless appropriate” qualification.
- Positive transport Acknowledgement does not prove downstream completion.

## Non-normative and provisional verification

- No replay attack establishes protocol permission.
- No exactly-once guarantee, fixed replay window, fixed retry policy or Acknowledgement enumeration is standardised.
- At-least-once delivery remains explicitly provisional for v0.1.

## Editorial verification

- Delivery authenticity remains distinct from canonical Record existence.
- Duplicate Events cannot create duplicate canonical truth.
- Acknowledgement semantics remain distinct from complete Application workflow execution.
