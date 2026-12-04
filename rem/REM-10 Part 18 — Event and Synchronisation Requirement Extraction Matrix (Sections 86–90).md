# REM-10 Part 18 — Event and Synchronisation Requirement Extraction Matrix (Sections 86–90)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 86–90 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-261`.

---

## Extraction scope

This part covers Event Schemas, unknown Event Types, Event versioning, Application Event permissions and Event minimisation.

Requirement identifiers continue at `REM-10-262`.

---

## REM-10-262 — Events require Schemas

**Source**  
Section 86: “Events themselves require schemas.”

**Requirement**  
Relay Events MUST be defined by Event Schemas.

**Classification**  
Event Schema; Event definition; mandatory structure.

---

## REM-10-263 — Event Schema contents

**Source**  
Section 86 states that an Event Schema should define eight named properties.

**Requirement**  
An Event Schema SHOULD define:

1. Event Type;
2. required fields;
3. data payload;
4. visibility;
5. security priority;
6. Acknowledgement requirements;
7. canonical confirmation path; and
8. retention guidance.

**Classification**  
Event Schema; semantic and operational metadata; recommendation.

---

## REM-10-264 — Third-party Event Type namespace

**Source**  
Section 86 states that third-party Events should use namespaced types.

**Requirement**  
Third-party Events SHOULD use namespaced Event Types.

**Classification**  
Third-party Event; namespace; recommendation.

---

## REM-10-265 — Unknown Event Type is non-normative context

**Source**  
Section 87 states that a receiver may encounter an Event Type it does not understand.

**Requirement**  
**Non-normative Context:** a receiver may encounter an unknown Event Type.

**Classification**  
Non-normative; unknown Event Type; receiver context.

---

## REM-10-266 — Unknown Event Type handling

**Source**  
Section 87 states that a receiver should apply five named behaviours to an unknown Event Type.

**Requirement**  
For an unknown Event Type, a receiver SHOULD:

1. preserve basic Event-envelope information;
2. avoid performing unknown side effects;
3. acknowledge according to policy;
4. safely ignore or store the Event; and
5. refresh canonical state if the Event indicates a changed Repository Head.

**Classification**  
Unknown Event Type; safe receiver handling; recommendation.

---

## REM-10-267 — Cautious unknown security handling

**Source**  
Section 87 states that unknown security-critical categories must default to cautious handling where identifiable.

**Requirement**  
An unknown security-critical Event category MUST default to cautious handling where it is identifiable as security-critical.

**Classification**  
Unknown Event Type; security-critical category; qualified cautious default.

---

## REM-10-268 — Material Event-change versioning

**Source**  
Section 88 states that Event Types should be versioned where payload or semantics change materially.

**Requirement**  
An Event Type SHOULD be versioned when its payload or semantics change materially.

**Classification**  
Event versioning; material change; recommendation.

---

## REM-10-269 — Optional-field version boundary

**Source**  
Section 88 states that a new optional field may not require a new major Event Type.

**Requirement**  
Adding a new optional Event field MAY occur without defining a new major Event Type.

**Classification**  
Event versioning; optional field; permission.

---

## REM-10-270 — Security and semantic changes require versioning

**Source**  
Section 88 states that changes to four named properties should require a new version or Event Type.

**Requirement**  
A change to an Event's security meaning, Acknowledgement requirement, ordering semantics or Event Subject interpretation SHOULD require a new Event version or Event Type.

**Classification**  
Event versioning; security and semantic change; recommendation.

---

## REM-10-271 — Event Subscription permission and scope

**Source**  
Section 89 states that a Permission Grant may specify `subscribe-events` and limit it by six named dimensions.

**Requirement**  
A Permission Grant MAY authorise Event Subscription and limit that authority by:

1. collection;
2. Event Type;
3. duration;
4. background access;
5. visibility; and
6. Application installation.

**Classification**  
Permission Grant; Event Subscription; scoped authority.

---

## REM-10-272 — Subscription capability string is non-normative

**Source**  
Section 89 illustrates `subscribe-events` as a Permission Grant capability string.

**Requirement**  
**Non-normative Example:** an Event Subscription capability may be represented by a string such as `subscribe-events`.

**Classification**  
Non-normative; Permission capability; illustrative string.

---

## REM-10-273 — Read permission does not always imply background delivery

**Source**  
Section 89 states that read permission alone should not always imply continuous background Event delivery.

**Requirement**  
Read permission alone SHOULD NOT always imply authority for continuous background Event delivery.

**Classification**  
Read permission; background Event delivery; authority separation.

---

## REM-10-274 — Function-limited Event Subscription

**Source**  
Section 90 states that Applications should subscribe only to Events needed for their function.

**Requirement**  
Applications SHOULD subscribe only to Events needed for their function.

**Classification**  
Event minimisation; Application Subscription; recommendation.

---

## REM-10-275 — Publishing-client Event needs are non-normative examples

**Source**  
Section 90 illustrates that a publishing client may need post, Permission and migration changes but not private Relationships, credential Events, moderation activity or unrelated Blob updates.

**Requirement**  
**Non-normative Example:** a publishing client may subscribe to post, Permission and migration changes while excluding private Relationships, credential Events, moderation activity and unrelated Blob updates.

**Classification**  
Non-normative; Event minimisation; publishing client.

---

## REM-10-276 — Event minimisation is permission minimisation

**Source**  
Section 90: “Event minimisation is part of permission minimisation.”

**Requirement**  
Event minimisation MUST be treated as part of Permission minimisation.

**Classification**  
Event minimisation; Permission minimisation; core boundary.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 86–90; Section 91 and later user-control requirements are excluded.
- Unknown-type context, capability string and publishing-client needs remain non-normative.
- No Event Schema language, version syntax, Acknowledgement policy or Permission capability vocabulary is selected.

## Numbering verification

- Previous endpoint: `REM-10-261`.
- Current range: `REM-10-262` through `REM-10-276`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All eight Event Schema fields, five unknown-type behaviours, four material-change categories and six Grant scopes remain represented.
- Read and continuous-background authority remain independently traceable.

## Normative-language verification

- Events require Schemas while Schema contents retain recommendation strength.
- Unknown security-critical handling retains the “where identifiable” qualification.
- Material versioning retains recommendation strength and optional fields retain permission.
- Subscription authority and scope remain Permission Grant permissions.
- Read permission does not automatically create continuous background authority.
- Event minimisation remains part of Permission minimisation.

## Non-normative verification

- No literal capability string, Event Type version syntax, client Subscription set or Event Schema encoding is standardised.

## Editorial verification

- Unknown Events remain safely preservable without unknown side effects.
- Event versioning tracks material security and semantic change.
- Application Subscription scope remains purpose-limited.
