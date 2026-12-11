# REM-13 Part 11 — Application and Client Compliance Requirement Extraction Matrix (Sections 51–55)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 51–55 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-140`.

---

## Extraction scope

This part covers grant-limited Event subscriptions, duplicate-safe processing, authoritative Event confirmation, Event-gap recovery and synchronisation-status tracking.

Requirement identifiers continue at `REM-13-141`.

---

## REM-13-141 — Grant-limited Event subscription

**Source**  
Section 51 requires an Application to subscribe only to Events permitted by its Grant.

**Requirement**  
An Application **MUST** subscribe only to Events permitted by its Permission Grant.

**Classification**  
Event subscription; Permission Grant; authority limit.

---

## REM-13-142 — Narrowest practical Event scope

**Source**  
Section 51 recommends requesting the narrowest practical Event scope.

**Requirement**  
An Application **SHOULD** request the narrowest practical Event scope.

**Classification**  
Event subscription; scope minimisation; practicality; recommendation.

---

## REM-13-143 — Protected Event cessation after revocation

**Source**  
Section 51 requires protected Event delivery to stop after revocation.

**Requirement**  
An Application **MUST** stop protected Event delivery after revocation.

**Classification**  
Event subscription; protected Event; revocation; mandatory cessation.

---

## REM-13-144 — Safe at-least-once Event processing

**Source**  
Section 52 requires safe processing of at-least-once Event delivery.

**Requirement**  
Applications **MUST** process at-least-once Event delivery safely.

**Classification**  
Event processing; at-least-once delivery; duplicate safety.

---

## REM-13-145 — Recommended duplicate-side-effect controls

**Source**  
Section 52 lists information an Application should use to avoid duplicate side effects.

**Requirement**  
To avoid duplicate side effects, an Application **SHOULD** use:

1. Event Identifier;
2. cursor;
3. canonical Record URI; and
4. Commit reference.

**Classification**  
Event processing; duplicate side effect; Event Identifier; cursor; Record URI; Commit.

---

## REM-13-146 — Authoritative confirmation of sensitive and canonical Events

**Source**  
Section 53 recommends confirming security-sensitive and canonical Events against the authoritative service.

**Requirement**  
Security-sensitive and canonical Events **SHOULD** be confirmed against the authoritative service.

**Classification**  
Event confirmation; security-sensitive Event; canonical Event; authoritative service.

---

## REM-13-147 — Event-confirmation actions are non-normative examples

**Source**  
Section 53 illustrates confirmation responses for migration, Record update, revocation and key rotation Events.

**Requirement**  
**Non-normative Examples:** Event confirmation may trigger identity re-resolution after migration, canonical Record retrieval after a Record update, token invalidation after revocation or Identity Document refresh after key rotation.

**Classification**  
Non-normative; Event confirmation; migration; Record update; revocation; key rotation.

---

## REM-13-148 — No blind trust in unauthenticated notification

**Source**  
Section 53 prohibits blindly trusting an unauthenticated notification.

**Requirement**  
An Application **MUST NOT** blindly trust an unauthenticated notification.

**Classification**  
Event confirmation; unauthenticated notification; trust; prohibition.

---

## REM-13-149 — No current-cache assumption after Event gap

**Source**  
Section 54 prohibits assuming a local cache is current after an Event gap is detected or reported.

**Requirement**  
If an Application detects or is informed of an Event gap, it **MUST NOT** assume that its local cache is current.

**Classification**  
Event gap; local cache; current-state assumption; prohibition.

---

## REM-13-150 — Recommended Event-gap recovery

**Source**  
Section 54 lists recovery actions an Application should perform after an Event gap.

**Requirement**  
After detecting or being informed of an Event gap, an Application **SHOULD** perform:

1. Event replay;
2. Commit synchronisation;
3. collection refresh;
4. snapshot synchronisation; or
5. another authorised recovery process.

**Classification**  
Event gap; replay; Commit synchronisation; collection refresh; snapshot; authorised recovery.

---

## REM-13-151 — Synchronisation-status tracking

**Source**  
Section 55 lists state a synchronising Application should track.

**Requirement**  
A synchronising Application **SHOULD** track:

1. source Repository;
2. authorised scope;
3. last verified Repository Head;
4. last Event cursor;
5. known gaps;
6. pending operations;
7. unresolved conflicts; and
8. last synchronisation time.

**Classification**  
Synchronisation status; Repository; scope; Repository Head; Event cursor; gap; pending operation; conflict; time.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 51–55; Section 56 and later offline-support requirements are excluded.
- Event-confirmation actions remain non-normative examples.
- No Event transport, cursor format, replay mechanism, cache implementation or synchronisation-status interface is selected.

## Numbering verification

- Previous endpoint: `REM-13-140`.
- Current range: `REM-13-141` through `REM-13-151`.
- Eleven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All four recommended duplicate controls, four confirmation examples, five gap-recovery options and eight synchronisation fields remain represented.
- Grant scope, duplicate safety, Event authenticity and cache currency remain separate controls.

## Normative-language verification

- Event subscriptions remain bounded by the Permission Grant.
- Scope minimisation retains SHOULD strength and the “practical” qualification.
- Protected Event delivery stops after revocation.
- At-least-once delivery requires safe processing.
- Authoritative confirmation and gap recovery retain SHOULD strength.
- Unauthenticated notifications cannot be blindly trusted.

## Non-normative verification

- Confirmation examples generate no mandatory handler, protocol sequence or recovery implementation.

## Editorial verification

- Event-gap duties apply whether the gap is detected locally or reported.
- “Another authorised recovery process” remains available.
- Synchronisation status retains authorised-scope and verification qualifiers.
