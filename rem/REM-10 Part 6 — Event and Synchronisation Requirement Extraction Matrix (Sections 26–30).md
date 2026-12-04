# REM-10 Part 6 — Event and Synchronisation Requirement Extraction Matrix (Sections 26–30)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 26–30 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-080`.

---

## Extraction scope

This part covers delivery methods, webhook delivery, pull synchronisation, persistent streams and Delivery Signatures.

Requirement identifiers continue at `REM-10-081`.

---

## REM-10-081 — Event delivery methods

**Source**  
Section 26 states that Relay may support webhook delivery, pull streams, persistent streams, queue delivery and local-device synchronisation.

**Requirement**  
Relay MAY support Event delivery through:

1. webhook delivery to a registered HTTPS endpoint;
2. subscriber pull after a known Event Cursor;
3. a persistent connection;
4. an authorised message broker; or
5. local-device synchronisation during activation or background refresh.

**Classification**  
Event delivery; transport methods; permission.

---

## REM-10-082 — Common cross-transport semantics

**Source**  
Section 26 states that the protocol should define common semantics across delivery transports.

**Requirement**  
The Relay Protocol SHOULD define common Event-delivery semantics across supported transports.

**Classification**  
Delivery transport; common semantics; interoperability recommendation.

---

## REM-10-083 — Webhook suitability is non-normative context

**Source**  
Section 27 describes webhook delivery as suitable for server-side Applications.

**Requirement**  
**Non-normative Context:** webhook delivery may be suitable for server-side Applications.

**Classification**  
Non-normative; webhook delivery; Application context.

---

## REM-10-084 — Webhook source controls

**Source**  
Section 27 states that a webhook Event Source should apply eight named delivery controls.

**Requirement**  
A webhook Event Source SHOULD:

1. use secure transport;
2. sign the delivery;
3. include the Event Identifier;
4. include the delivery timestamp;
5. support retries;
6. protect against replay;
7. validate registered Delivery Endpoints; and
8. avoid following arbitrary redirects.

**Classification**  
Webhook delivery; source security controls; recommendation.

---

## REM-10-085 — Webhook processing acknowledgement

**Source**  
Section 27 states that the receiver should acknowledge successful processing.

**Requirement**  
A webhook receiver SHOULD acknowledge successful Event processing.

**Classification**  
Webhook receiver; Acknowledgement; recommendation.

---

## REM-10-086 — Pull-after-cursor request is non-normative

**Source**  
Section 28 illustrates a consumer requesting Events after cursor 204.

**Requirement**  
**Non-normative Example:** pull synchronisation may request Events after a specified Event Cursor.

**Classification**  
Non-normative; pull synchronisation; cursor continuation.

---

## REM-10-087 — Pull-synchronisation contexts are non-normative

**Source**  
Section 28 lists webhook unavailability, offline clients, failed retries, limited mobile background access and controlled subscriber processing as contexts in which pull synchronisation is important.

**Requirement**  
**Non-normative Context:** pull synchronisation may be useful when webhooks are unavailable, a client was offline, retries failed, mobile background access is limited or a subscriber wants controlled processing.

**Classification**  
Non-normative; pull synchronisation; operational contexts.

---

## REM-10-088 — Pull pagination and gap detection

**Source**  
Section 28: “A pull API must support pagination and gap detection.”

**Requirement**  
A pull synchronisation interface MUST support pagination and Gap Detection.

**Classification**  
Pull synchronisation; pagination; Gap Detection.

---

## REM-10-089 — Persistent-stream applications are non-normative examples

**Source**  
Section 29 lists live feeds, collaborative tools, notification clients and administration dashboards as near-real-time persistent-stream applications.

**Requirement**  
**Non-normative Examples:** persistent Event Streams may support live feeds, collaborative tools, notification clients or administration dashboards.

**Classification**  
Non-normative; persistent stream; near-real-time Application.

---

## REM-10-090 — Persistent-stream cursor resumption

**Source**  
Section 29 states that a persistent stream must support resumption from a cursor after disconnection.

**Requirement**  
A persistent Event Stream MUST support resumption from an Event Cursor after disconnection.

**Classification**  
Persistent stream; resumption; Event Cursor.

---

## REM-10-091 — No full resynchronisation after dropped connection

**Source**  
Section 29: “A dropped connection must not require full repository resynchronisation.”

**Requirement**  
A dropped persistent-stream connection MUST NOT require full Repository resynchronisation.

**Classification**  
Persistent stream; disconnection; full-resynchronisation prohibition.

---

## REM-10-092 — Delivery authentication

**Source**  
Section 30 states that each delivered Event or batch should be cryptographically signed or authenticated.

**Requirement**  
Each delivered Event or Event batch SHOULD be cryptographically signed or authenticated.

**Classification**  
Delivery Signature; authentication; recommendation.

---

## REM-10-093 — Delivery-signature binding

**Source**  
Section 30 states that the signature should bind seven named properties.

**Requirement**  
A Delivery Signature SHOULD bind:

1. Event content;
2. Event Identifier;
3. Event Source;
4. delivery time;
5. the intended receiver where appropriate;
6. batch identifier; and
7. protocol version.

**Classification**  
Delivery Signature; bound properties; recommendation.

---

## REM-10-094 — Signature protection is non-normative rationale

**Source**  
Section 30 states that delivery signing protects against tampering and impersonation.

**Requirement**  
**Non-normative Rationale:** signing or authenticating Event delivery can protect against tampering and impersonation.

**Classification**  
Non-normative; delivery security; rationale.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 26–30; Section 31 and later replay-protection requirements are excluded.
- Transport suitability, cursor request text, operational contexts, Application examples and security effects remain non-normative.
- No persistent-connection technology, broker, pull path or signature algorithm is selected.

## Numbering verification

- Previous endpoint: `REM-10-080`.
- Current range: `REM-10-081` through `REM-10-094`.
- Fourteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five delivery methods, eight webhook controls and seven signature bindings remain represented.
- Pull pagination, Gap Detection and persistent-stream resumption remain independently traceable.

## Normative-language verification

- Delivery methods remain permissions rather than universal requirements.
- Cross-transport semantics retain recommendation strength.
- Webhook controls and processing Acknowledgement retain recommendation strength.
- Pull pagination and Gap Detection remain mandatory.
- Persistent-stream resumption remains mandatory and dropped connections cannot require full Repository synchronisation.
- Delivery signing and binding retain recommendation strength, including “where appropriate” for the intended receiver.

## Non-normative verification

- No literal cursor, transport implementation, persistent-stream protocol, queue technology or signature scheme is standardised.

## Editorial verification

- Transport diversity does not fragment delivery semantics.
- Cursor-based resumption applies to pull and persistent delivery.
- Delivery authentication remains distinct from the canonical Event and canonical state.
