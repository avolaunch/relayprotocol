# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 22 — Blob Synchronisation, Rate Limits and Backpressure

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Blob Synchronisation, availability boundaries, rate limits, throttling, backpressure and bounded delivery behaviour.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 106–110 and `REM-10-318–332`. Section 111 and later retention-recovery requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-246

### Title

Blob-reference change indication

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Record Event **MAY** indicate that a Blob reference changed.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-318
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-247

### Title

Blob retrieval policy

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A consumer **MAY** retrieve Blobs:

1. immediately;
2. lazily on demand;
3. according to size policy;
4. according to media type; or
5. according to storage limits.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-319
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-248

### Title

Record and Blob Synchronisation state

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Synchronisation state **SHOULD** distinguish:

1. a synchronised Record;
2. a pending Blob;
3. a verified Blob; and
4. an unavailable Blob.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-320
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-249

### Title

No normal large-Blob Event embedding

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Large Blobs **SHOULD NOT** normally be embedded directly in Event payloads.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-321
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-250

### Title

Large-Blob Event reference metadata

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Event referencing a large Blob **SHOULD** provide:

1. Blob Identifier;
2. size;
3. media type;
4. authorised retrieval method; and
5. integrity hash.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-322
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-251

### Title

Resumable verifiable Blob transfer

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Blob transfer **SHOULD** support resumption and verification.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-323
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-252

### Title

Rate-limited Event operations

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An Event Source **MAY** rate-limit:

1. Subscription creation;
2. pull requests;
3. Replay;
4. webhook retries; and
5. high-volume public Event Streams.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-324
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-253

### Title

Rate-limit disclosure and revocation boundary

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Event rate limits **SHOULD** be disclosed and **MUST NOT** prevent security-critical revocation enforcement.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-325
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-254

### Title

Responsible Application delivery use

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** use Event batching and incremental Synchronisation responsibly.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-326
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-255

### Title

Backpressure controls

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

The Event-delivery system **MAY** support:

1. Acknowledgement windows;
2. maximum in-flight Events;
3. pause and resume;
4. batch-size controls;
5. pull mode; and
6. lag reporting.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-328
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-256

### Title

No silent Event discard without Gap

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

An Event Source **SHOULD NOT** silently discard Events without exposing a Gap condition.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-329
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-257

### Title

Persistent-lag inspection

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The user or operator **SHOULD** be able to inspect persistent subscriber lag.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-332
- `design-notes/10-event-and-synchronisation-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-327`: Subscriber-processing limitation is non-normative context remains non-normative.
- `REM-10-330`: Subscriber-lag report is non-normative remains non-normative.
- `REM-10-331`: Subscriber-lag causes are non-normative examples remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-318–332` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions and qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 106–110; `REM-10-318–332`.
- Numbering: `REL-EVT-246–257`, continuous after `REL-EVT-245`.
- Normative entries: 12; accounted non-normative or deferred entries: 3.
- Statements preserve source modals, lists, conditions and qualifications.
- Provisional classifications, if present, remain visibly marked.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 22 keeps operational signals subordinate to canonical Repository truth and explicit authority.

This part is ready for founder review and later canonical assembly.
