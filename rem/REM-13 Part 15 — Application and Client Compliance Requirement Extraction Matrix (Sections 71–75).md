# REM-13 Part 15 — Application and Client Compliance Requirement Extraction Matrix (Sections 71–75)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 71–75 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-181`.

---

## Extraction scope

This part covers user-absent background authority, Event-triggered write authority, Automation attribution, loop prevention and Import Client provenance.

Requirement identifiers continue at `REM-13-182`.

---

## REM-13-182 — Explicit background authority for user-absent action

**Source**  
Section 71 requires explicit background authority when an Application acts while the user is absent.

**Requirement**  
An Application acting while the user is absent **MUST** have explicit background authority.

**Classification**  
Background operation; user absence; explicit authority.

---

## REM-13-183 — No silent conversion of interactive Grant to permanent automation

**Source**  
Section 71 prohibits silently converting a normal interactive Grant into permanent automation authority.

**Requirement**  
A normal interactive Permission Grant **MUST NOT** be silently converted into permanent automation authority.

**Classification**  
Permission Grant; interactive authority; automation authority; permanence; prohibition.

---

## REM-13-184 — Event receipt does not grant write authority

**Source**  
Section 72 states that receiving an Event does not itself grant Permission to perform a write.

**Requirement**  
Receiving an Event **MUST NOT** itself grant Permission to perform a write.

**Classification**  
Triggered authority; Event; write Permission; prohibition.

---

## REM-13-185 — Separate authority for triggered operation

**Source**  
Section 72 requires the Automation Client to possess authority separately for the resulting operation.

**Requirement**  
An Automation Client **MUST** separately possess authority for an operation resulting from an Event trigger.

**Classification**  
Triggered authority; Automation Client; resulting operation; separate authority.

---

## REM-13-186 — Canonical Automation attribution

**Source**  
Section 73 lists attribution canonical Records created through Automation should identify.

**Requirement**  
Canonical Records created through Automation **SHOULD** identify:

1. controlling Relay Identity;
2. Automation Application;
3. triggering Event or schedule;
4. Permission Grant; and
5. correlation or workflow identifier.

**Classification**  
Automation attribution; canonical Record; Relay Identity; Application; Event; Permission Grant; workflow.

---

## REM-13-187 — Automation loop-prevention controls

**Source**  
Section 74 lists loop-prevention controls Automation Clients should support.

**Requirement**  
Automation Clients **SHOULD** support:

1. causation references;
2. correlation identifiers;
3. workflow depth limits;
4. duplicate-Event detection;
5. rate limits; and
6. user-visible pause controls.

**Classification**  
Automation Client; loop prevention; causation; correlation; depth limit; duplicate detection; rate limit; pause control.

---

## REM-13-188 — Import Client definition

**Source**  
Section 75 defines an Import Client.

**Requirement**  
An Import Client **MUST** be treated as a Client that converts external data into Relay Records.

**Classification**  
Import Client; definition; external data; Relay Record.

---

## REM-13-189 — Import provenance preservation

**Source**  
Section 75 lists provenance an Import Client must preserve.

**Requirement**  
An Import Client **MUST** preserve provenance including:

1. source service;
2. source identifier;
3. import time;
4. conversion tool;
5. information loss;
6. matching confidence; and
7. user confirmation.

**Classification**  
Import Client; provenance; source; time; conversion; information loss; confidence; confirmation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 71–75; Section 76 and later false-verification requirements are excluded.
- No background-authority mechanism, workflow identifier format, loop-prevention threshold, import format or confidence scale is selected.

## Numbering verification

- Previous endpoint: `REM-13-181`.
- Current range: `REM-13-182` through `REM-13-189`.
- Eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five Automation attribution fields, six loop-prevention controls and seven Import provenance fields remain represented.
- Event receipt and resulting-operation authority remain separate.

## Normative-language verification

- User-absent action requires explicit background authority.
- Interactive Grants cannot silently become permanent automation authority.
- Event receipt grants no write Permission.
- Attribution and loop prevention retain SHOULD strength.
- Import provenance remains mandatory.

## Non-normative verification

- No example trigger, schedule, workflow, external source or conversion method becomes mandatory.

## Editorial verification

- “Separately” remains attached to authority for triggered operations.
- Canonical attribution remains scoped to Records created through Automation.
- Information loss, matching confidence and user confirmation remain explicit provenance elements.
