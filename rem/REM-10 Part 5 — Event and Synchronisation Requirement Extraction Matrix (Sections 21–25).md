# REM-10 Part 5 — Event and Synchronisation Requirement Extraction Matrix (Sections 21–25)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 21–25 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-066`.

---

## Extraction scope

This part covers Subscription definition, Subscription authority, filters, duration and state.

Requirement identifiers continue at `REM-10-067`.

---

## REM-10-067 — Subscription definition

**Source**  
Section 21 defines a Subscription as authorising or configuring delivery of selected Events to a receiver.

**Requirement**  
A Subscription MUST authorise or configure delivery of selected Events to an Event receiver.

**Classification**  
Subscription; Event delivery; core definition.

---

## REM-10-068 — Subscription information

**Source**  
Section 21 states that a Subscription should identify ten named information categories.

**Requirement**  
A Subscription SHOULD identify:

1. the subscriber;
2. the Event Source;
3. the Event Types;
4. the resources or collections;
5. the delivery method;
6. the starting Event Cursor;
7. the expiration;
8. the visibility authority;
9. the Filtering Rules; and
10. the acknowledgement requirements.

**Classification**  
Subscription metadata; delivery configuration; recommendation.

---

## REM-10-069 — Subscription JSON is non-normative

**Source**  
Section 21 provides an illustrative JSON Subscription with subscriber, source, Event Types, collections, webhook delivery, starting cursor and expiration.

**Requirement**  
**Non-normative Example:** a Subscription may serialise subscriber, source, Event Types, collections, delivery configuration, starting Event Cursor and expiration.

**Classification**  
Non-normative; illustrative Subscription; serialisation.

---

## REM-10-070 — Subscription cannot exceed existing authority

**Source**  
Section 22: “A subscription must not provide access beyond the subscriber’s existing authority.”

**Requirement**  
A Subscription MUST NOT provide access beyond the subscriber's existing authority.

**Classification**  
Subscription authority; least privilege; access boundary.

---

## REM-10-071 — Public-post Subscription example is non-normative

**Source**  
Section 22 illustrates an Application with public-post read permission subscribing to public-post Events.

**Requirement**  
**Non-normative Example:** an Application authorised to read public posts may subscribe to public-post Events.

**Classification**  
Non-normative; illustrative Subscription authority; public Record.

---

## REM-10-072 — Restricted Event Subscription requires separate authority

**Source**  
Section 22 states that an Application must not subscribe to private drafts, restricted Relationships, permission-audit Events or security Events unless separately authorised.

**Requirement**  
A subscriber MUST NOT subscribe to Events concerning private drafts, restricted Relationships, permission audits or security matters unless separately authorised.

**Classification**  
Subscription authority; restricted Event classes; separate authorisation.

---

## REM-10-073 — Event access governed by Permission Model

**Source**  
Section 22: “Event access is part of the Permission Model.”

**Requirement**  
Access to Relay Events MUST be governed as part of the Relay Permission Model.

**Classification**  
Event access; Permission Model; authority integration.

---

## REM-10-074 — Subscription Filtering Rules

**Source**  
Section 23 lists ten properties by which a subscriber may filter Events.

**Requirement**  
A subscriber MAY filter Events by:

1. Event Type;
2. collection;
3. specific Record URI;
4. Relationship type;
5. visibility;
6. subject Relay Identity;
7. Application;
8. minimum severity;
9. Schema; or
10. Commit range.

**Classification**  
Subscription filter; permitted criteria; Event delivery.

---

## REM-10-075 — Filtering reduces unnecessary delivery

**Source**  
Section 23: “Filtering should reduce unnecessary delivery.”

**Requirement**  
Subscription filtering SHOULD reduce unnecessary Event delivery.

**Classification**  
Filtering Rule; delivery minimisation; recommendation.

---

## REM-10-076 — Filter cannot broaden access

**Source**  
Section 23: “A filter must not broaden access.”

**Requirement**  
A Subscription filter MUST NOT broaden the subscriber's access.

**Classification**  
Filtering Rule; access boundary; prohibition.

---

## REM-10-077 — Subscription duration modes

**Source**  
Section 24 states that a Subscription may be one session, time-limited, linked to a Permission Grant, active until revoked or active while an Application installation remains valid.

**Requirement**  
A Subscription MAY be:

1. limited to one session;
2. time-limited;
3. linked to a Permission Grant;
4. active until revoked; or
5. active while an Application installation remains valid.

**Classification**  
Subscription duration; lifecycle mode; permission.

---

## REM-10-078 — Subscription stops with Grant expiry or revocation

**Source**  
Section 24: “When the underlying grant expires or is revoked, the subscription must stop.”

**Requirement**  
A Subscription linked to a Permission Grant MUST stop when that underlying Grant expires or is revoked.

**Classification**  
Subscription lifecycle; Permission Grant; expiry and revocation.

---

## REM-10-079 — Subscription states are non-normative examples

**Source**  
Section 25 lists pending, active, paused, expired, revoked, delivery-failing and terminated as possible Subscription states.

**Requirement**  
**Non-normative Examples:** a Subscription may have a state such as pending, active, paused, expired, revoked, delivery-failing or terminated.

**Classification**  
Non-normative; illustrative Subscription state; lifecycle.

---

## REM-10-080 — Subscription-state inspection

**Source**  
Section 25 states that the subscriber and Controller should be able to inspect current Subscription state.

**Requirement**  
The subscriber and Controller SHOULD be able to inspect the current Subscription state.

**Classification**  
Subscription state; subscriber and Controller; inspection capability.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 21–25; Section 26 and later delivery-model requirements are excluded.
- JSON fields, public-post behaviour and lifecycle labels remain non-normative examples.
- No Subscription encoding, webhook protocol or state vocabulary is selected.

## Numbering verification

- Previous endpoint: `REM-10-066`.
- Current range: `REM-10-067` through `REM-10-080`.
- Fourteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All ten Subscription information categories, ten filter criteria and five duration modes remain represented.
- Grant-linked expiry and revocation remain independently traceable.

## Normative-language verification

- Subscription access cannot exceed existing authority.
- Restricted Event classes require separate authorisation.
- Event access remains governed by the Permission Model.
- Filtering remains permitted, recommended to reduce delivery and prohibited from broadening access.
- Grant expiry or revocation stops the linked Subscription.
- State inspection retains recommendation strength for both subscriber and Controller.

## Non-normative verification

- No literal Subscription identifier, Application identifier, source, Event Type, collection, endpoint, cursor, expiration or state string is standardised.

## Editorial verification

- Subscription configuration cannot create new authority.
- Filtering narrows delivery but never expands access.
- Subscription lifecycle remains coupled to its underlying Permission Grant where linked.
