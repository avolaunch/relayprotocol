# REM-10 Part 26 — Event and Synchronisation Requirement Extraction Matrix (Section 123)

## Document status

**Canonical editorial extraction**

This document extracts all Event invariants from Section 123 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-404`.

---

## Extraction scope

This part covers all fifteen Section 123 Event invariants. Section 124 and later compliance and design material are excluded.

Requirement identifiers continue at `REM-10-405`.

---

## REM-10-405 — Event notification and canonical-state boundary

**Source**  
Section 123, Invariant 1.

**Requirement**  
A Relay Event MUST be treated as a notification of canonical or derived state and MUST NOT automatically be treated as the canonical state itself.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-406 — Retry Event Identifier continuity

**Source**  
Section 123, Invariant 2.

**Requirement**  
A retry of the same Event MUST retain the same Event Identifier.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-407 — Duplicate-safe receiver invariant

**Source**  
Section 123, Invariant 3.

**Requirement**  
Event receivers MUST be able to process duplicate deliveries safely.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-408 — Delivery authority invariant

**Source**  
Section 123, Invariant 4.

**Requirement**  
Event delivery MUST NOT grant access beyond the subscriber's Permission Grant.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-409 — Revocation delivery termination invariant

**Source**  
Section 123, Invariant 5.

**Requirement**  
Revoking a Permission Grant MUST terminate protected Event delivery under that Grant.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-410 — Commit-caused Event reference invariant

**Source**  
Section 123, Invariant 6.

**Requirement**  
A Repository Event caused by a Commit MUST reference that Commit or the corresponding Repository Head.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-411 — Stream-scoped cursor ordering invariant

**Source**  
Section 123, Invariant 7.

**Requirement**  
An Event Cursor MUST order Events within its Event Stream and MUST NOT be assumed to order Events across all Relay Identities.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-412 — Detectable missed-Event Gap invariant

**Source**  
Section 123, Invariant 8.

**Requirement**  
A missed-Event Gap MUST be detectable.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-413 — Authorised canonical recovery invariant

**Source**  
Section 123, Invariant 9.

**Requirement**  
Expired Event history MUST be recoverable through canonical Repository Synchronisation where authorised.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-414 — Migration stream-boundary invariant

**Source**  
Section 123, Invariant 10.

**Requirement**  
Provider migration MUST establish a clear boundary between source and destination Event Streams.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-415 — No pre-acceptance success invariant

**Source**  
Section 123, Invariant 11.

**Requirement**  
An Event MUST NOT announce successful canonical action before that action is accepted.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-416 — Derived Event attribution invariant

**Source**  
Section 123, Invariant 12.

**Requirement**  
A derived Event MUST identify its producer and MUST NOT impersonate a Repository Event.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-417 — Private metadata public-stream invariant

**Source**  
Section 123, Invariant 13.

**Requirement**  
Private Event metadata MUST NOT be exposed through public Event Streams.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-418 — Verified-state advancement invariant

**Source**  
Section 123, Invariant 14.

**Requirement**  
A synchronising client MUST NOT advance beyond its last verified canonical state.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

## REM-10-419 — Fork interruption invariant

**Source**  
Section 123, Invariant 15.

**Requirement**  
A Repository fork MUST interrupt ordinary linear Synchronisation until resolved.

**Classification**  
Event invariant; independently traceable constitutional rule.

---

# Editorial QA record

## Scope verification

- Source content is limited to Section 123.
- All fifteen source invariants are represented individually.
- Section 124 compliance material is excluded.

## Numbering verification

- Previous endpoint: `REM-10-404`.
- Current range: `REM-10-405` through `REM-10-419`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Every invariant remains independently traceable to its Section 123 number.
- Compound positive and negative effects remain together where the source states one boundary.

## Normative-language verification

- All invariants retain mandatory or prohibitive force.
- Event notification remains distinct from canonical state.
- Retry identity, duplicate safety, Permission scope and revocation termination remain explicit.
- Cursor ordering remains stream-scoped.
- Recovery retains the “where authorised” qualification.
- Forks interrupt ordinary linear Synchronisation until resolved.

## Editorial verification

- No invariant is consolidated away or weakened.
- Derived Event attribution remains distinct from Repository Event authority.
- Private metadata remains excluded from public Event Streams.
- Synchronising clients cannot advance beyond verified canonical state.
