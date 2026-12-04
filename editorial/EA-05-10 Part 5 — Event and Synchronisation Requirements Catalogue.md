# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 5 — Subscription Authority, Filtering, Duration and State

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Subscription configuration, Permission authority, filtering, duration, Grant-linked termination and state inspection.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-10-067–080`. Section 26 and later delivery-method requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-048

### Title

Subscription Definition

**Level:** Permission

**Normative Keyword:** **MUST**

### Statement

A Subscription **MUST** authorise or configure delivery of selected Events to an Event receiver.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-067
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-049

### Title

Subscription Information

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A Subscription **SHOULD** identify subscriber, Event Source, Event Types, resources or collections, delivery method, starting Event Cursor, expiration, visibility authority, Filtering Rules and Acknowledgement requirements.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-068
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-050

### Title

Subscription Cannot Exceed Authority

**Level:** Permission

**Normative Keyword:** **MUST NOT**

### Statement

A Subscription **MUST NOT** provide access beyond the subscriber's existing authority.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-070
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-051

### Title

Restricted Event Subscription Authority

**Level:** Permission

**Normative Keyword:** **MUST NOT**

### Statement

A subscriber **MUST NOT** subscribe to Events concerning private drafts, restricted Relationships, Permission audits or security matters unless separately authorised.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-072
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-052

### Title

Event Access Uses Permission Model

**Level:** Permission

**Normative Keyword:** **MUST**

### Statement

Access to Relay Events **MUST** be governed as part of the Relay Permission Model.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-073
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-053

### Title

Subscription Filtering Rules

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

A subscriber **MAY** filter Events by Event Type, collection, Record URI, Relationship type, visibility, subject Relay Identity, Application, minimum severity, Schema or Commit range.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-074
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-054

### Title

Filtering Reduces Delivery

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Subscription filtering **SHOULD** reduce unnecessary Event delivery.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-075
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-055

### Title

Filter Cannot Broaden Access

**Level:** Permission

**Normative Keyword:** **MUST NOT**

### Statement

A Subscription filter **MUST NOT** broaden the subscriber's access.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-076
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-056

### Title

Subscription Duration Modes

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

A Subscription **MAY** be session-limited, time-limited, linked to a Permission Grant, active until revoked or active while an Application installation remains valid.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-077
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-057

### Title

Grant Expiry or Revocation Stops Subscription

**Level:** Permission

**Normative Keyword:** **MUST**

### Statement

A Subscription linked to a Permission Grant **MUST** stop when that Grant expires or is revoked.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-078
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-058

### Title

Subscription-State Inspection

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

The subscriber and Controller **SHOULD** be able to inspect the current Subscription state.

### Rationale

The requirement keeps Event delivery within independently granted authority and a visible, revocable Subscription lifecycle.

### Source

- REM-10-080
- `design-notes/10-event-and-synchronisation-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-10-069`, `071` and `079` remain a non-normative JSON example, public-post authority illustration and possible Subscription-state vocabulary.

No Subscription encoding, webhook protocol, capability string or state enumeration is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-067–080` appears in a Source field. All three non-normative entries remain accounted for. All ten Subscription fields, ten filter criteria and five duration modes remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-10-067–080`.
- Numbering: `REL-EVT-048–058`, continuous after `REL-EVT-047`.
- Subscription configuration cannot create authority.
- Restricted Event categories retain separate-authorisation qualification.
- Event access remains governed by the Permission Model.
- Filters may narrow delivery but cannot broaden access.
- Grant expiry or revocation terminates the linked Subscription.
- State inspection remains available to subscriber and Controller at SHOULD strength.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 5 treats Event delivery as a revocable Permission capability rather than an implied consequence of application access.

This part is ready for founder review and later canonical assembly.
