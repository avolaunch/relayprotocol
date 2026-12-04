# REM-10 Part 19 — Event and Synchronisation Requirement Extraction Matrix (Sections 91–95)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 91–95 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-276`.

---

## Extraction scope

This part covers Subscription inspection and revocation, Provider Event authority, Service-status Events and Event spoofing.

Requirement identifiers continue at `REM-10-277`.

---

## REM-10-277 — User Subscription inspection

**Source**  
Section 91 states that the user should be able to see eight named Subscription properties.

**Requirement**  
The user SHOULD be able to inspect:

1. which Applications receive Events;
2. which Event Types they receive;
3. which collections are included;
4. whether delivery is continuous;
5. last successful delivery;
6. recent failures;
7. expiration; and
8. the associated Permission Grant.

**Classification**  
Subscription inspection; user visibility; recommendation.

---

## REM-10-278 — Independent Subscription revocation

**Source**  
Section 92 states that the Controller may revoke a Subscription without revoking the entire Application.

**Requirement**  
The Controller MAY revoke an Event Subscription without revoking the entire Application.

**Classification**  
Subscription revocation; Controller; independent lifecycle.

---

## REM-10-279 — Subscription-revocation effects

**Source**  
Section 92 states that after revocation, new delivery and Replay authority stop and delivery credentials become invalid.

**Requirement**  
After Subscription revocation:

1. new Event delivery MUST stop;
2. Replay authority MUST stop; and
3. delivery credentials MUST become invalid.

**Classification**  
Subscription revocation; delivery and Replay termination; credential invalidation.

---

## REM-10-280 — Separate interactive access survives where granted

**Source**  
Section 92 states that after Subscription revocation, the Application may still use separately granted interactive access.

**Requirement**  
After Subscription revocation, an Application MAY continue using separately granted interactive access.

**Classification**  
Subscription revocation; separate interactive access; permission.

---

## REM-10-281 — Provider operational Events

**Source**  
Section 93 states that a Provider may emit operational Events about its own Services.

**Requirement**  
A Provider MAY emit operational Events about its own Services.

**Classification**  
Provider; operational Event; permission.

---

## REM-10-282 — Provider Event Type strings are non-normative examples

**Source**  
Section 93 illustrates Service degradation, maintenance start, Repository read-only state and approaching storage limits.

**Requirement**  
**Non-normative Examples:** Provider operational Events may describe Service degradation, maintenance start, read-only Repository status or an approaching storage limit.

**Classification**  
Non-normative; Provider Event; illustrative Event Types.

---

## REM-10-283 — Provider operational assertion status

**Source**  
Section 93: “These are provider assertions.”

**Requirement**  
A Provider operational Event MUST be treated as an assertion by that Provider.

**Classification**  
Provider Event; assertion; semantic boundary.

---

## REM-10-284 — Provider Events distinct from Repository Commits

**Source**  
Section 93 states that Provider assertions should not be confused with user-authorised Repository Commits.

**Requirement**  
A Provider operational Event SHOULD NOT be treated as a user-authorised Repository Commit.

**Classification**  
Provider Event; Repository Commit; authority separation.

---

## REM-10-285 — Service-status Event responses

**Source**  
Section 94 lists five responses that Service-status Events may help Applications choose.

**Requirement**  
A Service-status Event MAY help an Application choose between:

1. retrying;
2. using a Mirror;
3. entering read-only mode;
4. refreshing resolution; or
5. warning the user.

**Classification**  
Service-status Event; Application response; permission.

---

## REM-10-286 — Service-status signing and lifetime

**Source**  
Section 94 states that status Events should be signed and time-limited.

**Requirement**  
A Service-status Event SHOULD be signed and time-limited.

**Classification**  
Service-status Event; signature and lifetime; recommendation.

---

## REM-10-287 — Event-spoofing threats are non-normative

**Source**  
Section 95 lists fake deletion, false migration, credential theft, cache poisoning and unauthorised background processing as spoofing outcomes.

**Requirement**  
**Non-normative Threat Context:** Event spoofing may attempt fake deletion, false migration, credential theft, cache poisoning or unauthorised background processing.

**Classification**  
Non-normative; Event spoofing; threat outcomes.

---

## REM-10-288 — Spoofing verification controls

**Source**  
Section 95 states that receivers must verify seven named properties.

**Requirement**  
Event receivers MUST verify:

1. Event Source identity;
2. Delivery Signature;
3. Subscription;
4. Event Type;
5. authority;
6. freshness; and
7. canonical state where necessary.

**Classification**  
Event spoofing; receiver verification; mandatory controls.

---

## REM-10-289 — No unverified authority override

**Source**  
Section 95: “An event must never directly override identity or repository authority without verification.”

**Requirement**  
An Event MUST NEVER directly override Relay Identity or Repository authority without verification.

**Classification**  
Event authority; Identity and Repository; absolute verification boundary.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 91–95; Section 96 and later denial-of-service requirements are excluded.
- Provider Event Type strings and spoofing outcomes remain non-normative examples or threat context.
- No inspection interface, revocation endpoint, Service-status vocabulary or freshness interval is selected.

## Numbering verification

- Previous endpoint: `REM-10-276`.
- Current range: `REM-10-277` through `REM-10-289`.
- Thirteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All eight inspection properties, three mandatory revocation effects, five status responses and seven spoofing controls remain represented.
- Provider assertion and Repository authority remain independently traceable.

## Normative-language verification

- User inspection retains recommendation strength.
- Controller revocation remains independent from Application revocation.
- New delivery and Replay stop and credentials become invalid.
- Separately granted interactive access remains independently usable.
- Provider operational Events remain assertions, not user-authorised Commits.
- Status signing and lifetime retain recommendation strength.
- Authority override retains absolute MUST NEVER force and verification qualification.

## Non-normative verification

- No literal Event Type, status response, attack outcome, inspection UI or revocation API is standardised.

## Editorial verification

- Subscription authority remains separable from other Application permissions.
- Provider operational authority remains limited to Provider Service assertions.
- Events cannot bypass Identity or Repository authority.
