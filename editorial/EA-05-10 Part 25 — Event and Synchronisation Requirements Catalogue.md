# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 25 — Conformance Controls and Required Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the Event and Synchronisation conformance controls and the operations required to exercise them.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 121–122 and `REM-10-367–404`. Section 123 Event invariants is deferred.

---

# 3. Requirements

---

## REL-EVT-285

### Title

Stable Event Identifiers

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** assign stable Event Identifiers.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-367
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-286

### Title

Source attribution preservation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** preserve Event Source attribution.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-368
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-287

### Title

Ordered stream cursors

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** support ordered Event Cursors within an Event Stream.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-369
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-288

### Title

Stream resumption

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** permit Event Stream resumption.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-370
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-289

### Title

Authenticated delivery

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** sign or authenticate Event delivery.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-371
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-290

### Title

Duplicate-safe processing

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** support duplicate-safe Event processing.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-372
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-291

### Title

Replay or canonical resynchronisation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** expose Event Replay or canonical resynchronisation.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-373
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-292

### Title

Revocation stops protected delivery

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** stop protected Event delivery after revocation.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-374
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-293

### Title

Canonical and derived Event distinction

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** distinguish canonical Events from derived Events.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-375
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-294

### Title

Gap-condition exposure

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** expose Gap conditions.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-376
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-295

### Title

Event-to-Commit references

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay Event implementation **MUST** preserve Event-to-Commit references where applicable.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-377
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-296

### Title

Required operation: Publish Repository Event

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing a Repository Event.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-378
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-297

### Title

Required operation: Publish Identity Event

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing a Relay Identity Event.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-379
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-298

### Title

Required operation: Publish Permission Grant Event

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing a Permission Grant Event.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-380
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-299

### Title

Required operation: Create Event Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to creating an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-381
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-300

### Title

Required operation: Authorise Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to authorising an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-382
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-301

### Title

Required operation: Filter Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to filtering an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-383
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-302

### Title

Required operation: Read Event Stream

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to reading an Event Stream.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-384
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-303

### Title

Required operation: Read Events after Cursor

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to reading Events after an Event Cursor.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-385
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-304

### Title

Required operation: Deliver Signed Webhook

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to delivering a signed webhook.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-386
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-305

### Title

Required operation: Acknowledge Delivery

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to acknowledging Event delivery.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-387
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-306

### Title

Required operation: Retry Failed Delivery

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to retrying failed Event delivery.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-388
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-307

### Title

Required operation: Detect Duplicate Event

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to detecting a duplicate Event.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-389
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-308

### Title

Required operation: Pause Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to pausing an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-390
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-309

### Title

Required operation: Resume Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to resuming an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-391
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-310

### Title

Required operation: Revoke Subscription

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to revoking an Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-392
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-311

### Title

Required operation: Report Delivery Failure

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to reporting Event-delivery failure.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-393
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-312

### Title

Required operation: Request Event Replay

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to requesting Event Replay.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-394
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-313

### Title

Required operation: Report Cursor Gap

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to reporting an Event Cursor Gap.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-395
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-314

### Title

Required operation: Initiate Canonical Resynchronisation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to initiating canonical resynchronisation.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-396
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-315

### Title

Required operation: Retrieve Commits after Known Head

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to retrieving Commits after a known Repository Head.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-397
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-316

### Title

Required operation: Create Repository Snapshot

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to creating a Repository Snapshot.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-398
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-317

### Title

Required operation: Apply Incremental Change Set

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to applying an incremental Change Set.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-399
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-318

### Title

Required operation: Verify Synchronised Repository Head

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to verifying a synchronised Repository Head.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-400
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-319

### Title

Required operation: Detect Synchronisation Conflict

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to detecting a Synchronisation conflict.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-401
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-320

### Title

Required operation: Detect Repository Fork

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to detecting a Repository fork.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-402
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-321

### Title

Required operation: Produce Synchronisation Receipt

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to producing a Synchronisation receipt.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-403
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-322

### Title

Optional first-reference Firehose and Event encryption

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Public Firehose aggregation and encrypted Event payloads **MAY** remain optional in the first reference implementation.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-404
- `design-notes/10-event-and-synchronisation-model.md`, Sections 121–122

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- No non-normative, unresolved or non-modal provisional REM entries occur in this extraction range.

Open design questions remain unresolved. Non-modal provisional decisions remain recorded as provisional editorial evidence and are not converted into settled normative catalogue entries. No illustrative value, payload, endpoint, transport binding or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every settled normative or explicitly modal provisional identifier in `REM-10-367–404` appears in a Source field. Every non-normative, unresolved or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions, qualifications and provisional markers remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 121–122; `REM-10-367–404`.
- Numbering: `REL-EVT-285–322`, continuous after `REL-EVT-284`.
- Normative or explicitly modal provisional entries: 38; accounted non-normative, unresolved or non-modal provisional entries: 0.
- Statements preserve source modals, lists, conditions and qualifications.
- Explicitly modal provisional decisions remain visibly marked as provisional.
- Open questions and non-modal provisional decisions are not promoted to settled requirements.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 25 preserves verification and traceability while keeping unresolved and provisional material at its source-defined editorial strength.

This part is ready for founder review and later canonical assembly.
