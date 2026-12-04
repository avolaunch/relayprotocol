# REM-10 Part 24 — Event and Synchronisation Requirement Extraction Matrix (Sections 116–120)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 116–120 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-349`.

---

## Extraction scope

This part covers protocol Events versus user notifications, push-notification privacy, Event deletion, Event correction and Event cancellation.

Requirement identifiers continue at `REM-10-350`.

---

## REM-10-350 — Protocol Event definition

**Source**  
Section 116 states that a protocol Event is structured system information.

**Requirement**  
A protocol Event MUST be treated as structured system information.

**Classification**  
Protocol Event; structured information; definition.

---

## REM-10-351 — User notification definition

**Source**  
Section 116 states that a user notification is an Application-specific presentation.

**Requirement**  
A user notification MUST be treated as an Application-specific presentation.

**Classification**  
User notification; Application presentation; definition.

---

## REM-10-352 — Notification outcomes are non-normative examples

**Source**  
Section 116 lists no visible notification, one notification, digest entry, badge, email and mobile push as possible outcomes from one Event.

**Requirement**  
**Non-normative Examples:** one protocol Event may produce no visible notification, one notification, a digest entry, a badge, an email or a mobile push.

**Classification**  
Non-normative; user notification; illustrative presentation.

---

## REM-10-353 — No prescribed notification experience

**Source**  
Section 116 states that the protocol should not prescribe one notification experience.

**Requirement**  
The Relay Protocol SHOULD NOT prescribe one user-notification experience.

**Classification**  
User experience; notification presentation; negative recommendation.

---

## REM-10-354 — Push-provider metadata exposure is non-normative context

**Source**  
Section 117 states that mobile push Providers may learn metadata.

**Requirement**  
**Non-normative Privacy Context:** a mobile push Provider may learn notification metadata.

**Classification**  
Non-normative; push notification; metadata exposure.

---

## REM-10-355 — Sensitive content exclusion from generic push

**Source**  
Section 117 states that Applications should avoid including sensitive Record content in generic push payloads.

**Requirement**  
Applications SHOULD NOT include sensitive Record content in generic push-notification payloads.

**Classification**  
Push notification; sensitive Record content; negative recommendation.

---

## REM-10-356 — Generic push message is non-normative

**Source**  
Section 117 illustrates a generic “Relay update available” push followed by protected-detail retrieval after authenticated activation.

**Requirement**  
**Non-normative Example:** a generic push may announce that an update is available while protected details are retrieved after authenticated Application activation.

**Classification**  
Non-normative; push notification; privacy-preserving pattern.

---

## REM-10-357 — Event retention after Record deletion

**Source**  
Section 118 states that Events may be retained for operational history after the underlying Record is deleted.

**Requirement**  
An Event MAY be retained for operational history after its underlying Record is deleted.

**Classification**  
Event retention; deleted Record; permission.

---

## REM-10-358 — Deleted-content minimisation

**Source**  
Section 118 states that a retained Event should minimise deleted content.

**Requirement**  
A retained Event SHOULD minimise content from the deleted Record.

**Classification**  
Event retention; deleted content; minimisation recommendation.

---

## REM-10-359 — Retained deletion-Event fields

**Source**  
Section 118 lists six fields a retained Event may preserve.

**Requirement**  
A retained Event MAY preserve:

1. Event Identifier;
2. Event Type;
3. Record URI;
4. Commit;
5. occurrence time; and
6. deletion state.

**Classification**  
Retained Event; permitted metadata; deletion history.

---

## REM-10-360 — Event-retention privacy and legal policy

**Source**  
Section 118 states that Event retention must respect privacy and legal policy.

**Requirement**  
Event retention MUST respect applicable privacy and legal policy.

**Classification**  
Event retention; privacy and law; mandatory policy boundary.

---

## REM-10-361 — Correction Event

**Source**  
Section 119 states that if an Event contained incorrect non-canonical metadata, the source may issue a correction Event.

**Requirement**  
If an Event contains incorrect non-canonical metadata, the Event Source MAY issue a correction Event.

**Classification**  
Event correction; non-canonical metadata; permission.

---

## REM-10-362 — No silent replacement where auditable

**Source**  
Section 119 states that the original Event should not be silently replaced where auditability matters.

**Requirement**  
An original Event SHOULD NOT be silently replaced where auditability matters.

**Classification**  
Event correction; auditability; negative recommendation.

---

## REM-10-363 — Correction Event references

**Source**  
Section 119 states that a correction should reference four named properties.

**Requirement**  
A correction Event SHOULD reference:

1. the original Event Identifier;
2. corrected fields;
3. the correction reason; and
4. canonical confirmation.

**Classification**  
Correction Event; traceability; recommendation.

---

## REM-10-364 — Pre-canonical Event cancellation

**Source**  
Section 120 states that proposed or scheduled Events may be cancelled before canonical action occurs.

**Requirement**  
A proposed or scheduled Event MAY be cancelled before the corresponding canonical action occurs.

**Classification**  
Event cancellation; pre-canonical action; permission.

---

## REM-10-365 — No cancellation of accepted canonical history

**Source**  
Section 120 states that canonical Events describing accepted Repository changes should not be cancelled as though they never occurred.

**Requirement**  
A canonical Event describing an accepted Repository change SHOULD NOT be cancelled or represented as though it never occurred.

**Classification**  
Canonical Event; accepted Repository history; negative recommendation.

---

## REM-10-366 — Reversal as new canonical Event

**Source**  
Section 120 states that a later reversal should be represented through a new canonical Event.

**Requirement**  
A reversal of an accepted Repository change SHOULD be represented through a new canonical Event.

**Classification**  
Canonical reversal; new Event; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 116–120; Section 121 and later conformance requirements are excluded.
- Notification outcomes, push metadata context and generic push text remain non-normative.
- No notification UX, push payload, retained-Event schema or correction format is selected.

## Numbering verification

- Previous endpoint: `REM-10-349`.
- Current range: `REM-10-350` through `REM-10-366`.
- Seventeen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All six notification outcomes, six retained fields and four correction references remain represented.
- Protocol Event, user notification and canonical history remain independently traceable.

## Normative-language verification

- Protocol Event and notification roles remain distinct.
- Notification UX remains unprescribed.
- Sensitive content exclusion retains recommendation strength.
- Post-deletion retention remains permitted but content minimisation and privacy/legal policy remain applicable.
- Correction remains limited to incorrect non-canonical metadata.
- Silent replacement retains the auditability qualification.
- Only pre-canonical proposed or scheduled Events may be cancelled; accepted history is reversed through a new Event.

## Non-normative verification

- No notification form, push message, retention period, correction payload or cancellation mechanism is standardised.

## Editorial verification

- Application presentation does not redefine protocol Event semantics.
- Privacy obligations survive underlying Record deletion.
- Corrections and reversals preserve auditable history.
