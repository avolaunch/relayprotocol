# REM-10 Part 1 — Event and Synchronisation Requirement Extraction Matrix (Sections 1–5)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 1–5 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. Explanatory wording is added only to make each requirement independently readable, testable and traceable.

---

## Extraction scope

This part covers:

1. Definition
2. Purpose
3. Core components
4. Event
5. Event purpose

Requirement identifiers begin with `REM-10-001`.

---

## REM-10-001 — Relay Event definition

**Source**  
Section 1 defines a Relay Event as a structured notification that a meaningful change has occurred within a Relay Identity, Repository, Permission system, Relationship graph or associated Service.

**Requirement**  
A Relay Event MUST be treated as a structured notification that a meaningful change has occurred within a Relay Identity, Repository, Permission system, Relationship graph or associated Service.

**Classification**  
Core definition; Relay Event; meaningful change notification.

---

## REM-10-002 — Event and Synchronisation Model scope

**Source**  
Section 1 states that the Event and Synchronisation Model defines how authorised systems learn about changes without repeatedly downloading and comparing entire Repositories.

**Requirement**  
The Event and Synchronisation Model MUST define how authorised systems learn about relevant changes without repeatedly downloading and comparing entire Repositories.

**Classification**  
Model scope; authorised system; efficient change awareness.

---

## REM-10-003 — Event change examples are non-normative

**Source**  
Section 1 lists Record creation, update and deletion; Relationship establishment and ending; Permission Grant issuance and revocation; Identity Document update; Repository migration; signing-key rotation; moderation-label issuance; Repository-fork detection; and Provider unavailability as changes Events may communicate.

**Requirement**  
**Non-normative Examples:** Events may communicate Record lifecycle changes, Relationship changes, Permission Grant changes, Identity Document updates, Repository migration, signing-key rotation, moderation-label issuance, Repository-fork detection or Provider unavailability.

**Classification**  
Non-normative; illustrative Event changes; Event Type.

---

## REM-10-004 — Event is not automatically canonical

**Source**  
Section 1: “An event is not automatically the canonical source of the change.”

**Requirement**  
A Relay Event MUST NOT be treated as automatically being the canonical source of the change it describes.

**Classification**  
Canonical-state boundary; Relay Event; source-of-truth prohibition.

---

## REM-10-005 — Underlying signed state remains canonical

**Source**  
Section 1 states that the underlying signed identity, Repository or authority Record remains canonical.

**Requirement**  
The underlying signed identity, Repository or authority Record MUST remain the canonical source for the change described by a Relay Event.

**Classification**  
Canonical state; signed Record; authority.

---

## REM-10-006 — Event prompts canonical inspection or synchronisation

**Source**  
Section 1 states that an Event tells another system that it should inspect or synchronise canonical state.

**Requirement**  
A receiving system SHOULD use a Relay Event as a signal to inspect or synchronise the applicable canonical state.

**Classification**  
Event consumption; canonical-state retrieval; recommendation.

---

## REM-10-007 — Operational participants are non-normative context

**Source**  
Section 2 lists Applications, Providers, user devices, Mirrors, Indexers, backup Services, moderation Services, discovery systems and authorised AI Services as participants across which the model operates.

**Requirement**  
**Non-normative Context:** the Event and Synchronisation Model may operate across Applications, Providers, user devices, Mirrors, Indexers, backup Services, moderation Services, discovery systems and authorised AI Services.

**Classification**  
Non-normative; illustrative participants; ecosystem scope.

---

## REM-10-008 — Authorised Event-service capabilities

**Source**  
Section 2 states that Events allow authorised Services to react promptly, maintain local indexes, refresh cached Records, stop access after revocation, follow migrations, deliver notifications, synchronise offline devices, detect missing updates and resume after interruption.

**Requirement**  
The Event and Synchronisation Model SHOULD enable authorised Services to:

1. react promptly;
2. maintain local indexes;
3. refresh cached Records;
4. stop access after revocation;
5. follow migrations;
6. deliver notifications;
7. synchronise offline devices;
8. detect missing updates; and
9. resume after interruption.

**Classification**  
Model purpose; authorised Service; operational synchronisation capabilities.

---

## REM-10-009 — Awareness without competing truth

**Source**  
Section 2 states the primary design requirement: “Events accelerate awareness of canonical changes without becoming a second competing source of truth.”

**Requirement**  
Relay Events MUST accelerate awareness of canonical changes and MUST NOT become a second competing source of truth.

**Classification**  
Core design requirement; canonical awareness; source-of-truth boundary.

---

## REM-10-010 — Event-model core components

**Source**  
Section 3 states that the Event and Synchronisation Model contains eighteen named components.

**Requirement**  
The Event and Synchronisation Model MUST contain:

1. Event;
2. Event Type;
3. Event Source;
4. Event Subject;
5. Event Cursor;
6. Event Stream;
7. Subscription;
8. Delivery Endpoint;
9. Delivery Attempt;
10. Acknowledgement;
11. Replay;
12. Synchronisation Session;
13. Change Set;
14. Snapshot;
15. Gap Detection;
16. Backfill;
17. Delivery Signature; and
18. Filtering Rule.

**Classification**  
Model composition; required components; Event architecture.

---

## REM-10-011 — Event describes change or condition

**Source**  
Section 4 defines a Relay Event as a structured notification describing a change or condition.

**Requirement**  
A Relay Event MUST be a structured notification that describes a change or condition.

**Classification**  
Event structure; change or condition; core definition.

---

## REM-10-012 — Event serialisation example is non-normative

**Source**  
Section 4 provides an illustrative JSON Event containing an identifier, type, source, subject, Repository head, Commit, timestamps, cursor and data.

**Requirement**  
**Non-normative Example:** a serialised Event may include an Event identifier, Event Type, Event Source, Event Subject, Repository head, Commit, occurrence and publication times, Event Cursor and Event-specific data.

**Classification**  
Non-normative; illustrative Event fields; serialisation example.

---

## REM-10-013 — Exact Event serialisation remains provisional

**Source**  
Section 4: “The exact serialisation remains provisional.”

**Requirement**  
**Provisional Design Boundary:** the exact Relay Event serialisation remains unresolved.

**Classification**  
Provisional; Event serialisation; unresolved design.

**Notes**  
No JSON shape, field name, timestamp representation, cursor encoding or identifier syntax is selected by this extraction.

---

## REM-10-014 — Event purposes

**Source**  
Section 5 states that an Event may serve one or more purposes: notification, synchronisation, security signalling, operational signalling, index maintenance and user experience.

**Requirement**  
A Relay Event MAY serve one or more of these purposes:

1. notification;
2. synchronisation;
3. security signalling;
4. operational signalling;
5. index maintenance; and
6. user experience.

**Classification**  
Event purpose; permitted roles; multi-purpose Event.

---

## REM-10-015 — No universal end-user-display assumption

**Source**  
Section 5: “Applications must not assume every event is intended for end-user display.”

**Requirement**  
Applications MUST NOT assume that every Relay Event is intended for end-user display.

**Classification**  
Application behaviour; Event presentation; display-purpose prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 1–5; Section 6 and later Event Type requirements are excluded.
- Change types, ecosystem participants and the JSON Event remain non-normative examples or context.
- The exact Event serialisation remains explicitly provisional and unresolved.

## Numbering verification

- Current range: `REM-10-001` through `REM-10-015`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All eighteen core components remain represented.
- Event notification, canonical-state and inspection/synchronisation effects remain independently traceable.

## Normative-language verification

- An Event remains a notification rather than an automatically canonical source.
- The underlying signed state retains canonical status.
- The primary design rule preserves both awareness and non-competing-truth effects.
- The Event-purpose list retains permissive strength.
- The end-user-display assumption remains prohibited.

## Non-normative and provisional verification

- No literal Event Type, actor set, JSON field, identifier syntax, cursor encoding or serialisation is standardised.
- The exact Event serialisation remains provisional and unresolved.

## Editorial verification

- Event delivery remains distinct from canonical state.
- Only authorised Services receive the stated operational capability recommendation.
- Event consumption directs systems back to applicable canonical state.
