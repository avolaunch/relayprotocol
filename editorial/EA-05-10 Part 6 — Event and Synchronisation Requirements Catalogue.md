# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 6 — Delivery Methods, Webhooks, Pull, Persistent Streams and Signatures

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines supported Event-delivery methods, cross-transport semantics, webhook controls, pull and persistent-stream continuity, and delivery authentication.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-10-081–094`. Section 31 and later verification requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-059

### Title

Event delivery methods

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support Event delivery through:

1. webhook delivery to a registered HTTPS endpoint;
2. subscriber pull after a known Event Cursor;
3. a persistent connection;
4. an authorised message broker; or
5. local-device synchronisation during activation or background refresh.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-081
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-060

### Title

Common cross-transport semantics

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

The Relay Protocol **SHOULD** define common Event-delivery semantics across supported transports.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-082
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-061

### Title

Webhook source controls

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A webhook Event Source **SHOULD**:

1. use secure transport;
2. sign the delivery;
3. include the Event Identifier;
4. include the delivery timestamp;
5. support retries;
6. protect against replay;
7. validate registered Delivery Endpoints; and
8. avoid following arbitrary redirects.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-084
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-062

### Title

Webhook processing acknowledgement

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A webhook receiver **SHOULD** acknowledge successful Event processing.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-085
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-063

### Title

Pull pagination and gap detection

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A pull synchronisation interface **MUST** support pagination and Gap Detection.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-088
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-064

### Title

Persistent-stream cursor resumption

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A persistent Event Stream **MUST** support resumption from an Event Cursor after disconnection.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-090
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-065

### Title

No full resynchronisation after dropped connection

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A dropped persistent-stream connection ****MUST** NOT** require full Repository resynchronisation.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-091
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-066

### Title

Delivery authentication

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Each delivered Event or Event batch **SHOULD** be cryptographically signed or authenticated.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-092
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-067

### Title

Delivery-signature binding

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A Delivery Signature **SHOULD** bind:

1. Event content;
2. Event Identifier;
3. Event Source;
4. delivery time;
5. the intended receiver where appropriate;
6. batch identifier; and
7. protocol version.

### Rationale

The requirement preserves interoperable, resumable and authenticated Event delivery without selecting one mandatory transport implementation.

### Source

- REM-10-093
- `design-notes/10-event-and-synchronisation-model.md`, Sections 26–30

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-10-083`: Webhook suitability is non-normative context.
- `REM-10-086`: Pull-after-cursor request is non-normative.
- `REM-10-087`: Pull-synchronisation contexts are non-normative.
- `REM-10-089`: Persistent-stream applications are non-normative examples.
- `REM-10-094`: Signature protection is non-normative rationale.

No persistent-connection technology, broker, pull path, cursor literal or signature algorithm is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-081–094` appears in a Source field. All non-normative entries remain individually accounted for. All five delivery methods, eight webhook controls and seven signature bindings remain represented.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-10-081–094`.
- Numbering: `REL-EVT-059–067`, continuous after `REL-EVT-058`.
- Delivery methods remain permissions rather than universal transport mandates.
- Pull pagination, Gap Detection and persistent-stream resumption retain mandatory force.
- Dropped connections cannot require full Repository resynchronisation.
- Delivery signing and binding retain recommendation strength and the intended-receiver qualification.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 6 keeps transport choice open while fixing common delivery, continuity and authentication semantics.

This part is ready for founder review and later canonical assembly.
