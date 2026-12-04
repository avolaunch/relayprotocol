# REM-10 Part 14 — Event and Synchronisation Requirement Extraction Matrix (Sections 66–70)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 66–70 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-196`.

---

## Extraction scope

This part covers Backfill, Event retention, Replay, Replay after revocation and Synchronisation conflict.

Requirement identifiers continue at `REM-10-197`.

---

## REM-10-197 — Backfill definition

**Source**  
Section 66 defines Backfill as retrieving missed historical Events or canonical changes.

**Requirement**  
Backfill MUST be treated as the retrieval of missed historical Events or canonical changes.

**Classification**  
Backfill; missed history; core definition.

---

## REM-10-198 — Backfill methods

**Source**  
Section 66 lists five methods Backfill may use.

**Requirement**  
Backfill MAY use:

1. Event Replay;
2. Commit history;
3. Snapshot plus delta;
4. Record-collection comparison; or
5. a migration receipt.

**Classification**  
Backfill; retrieval method; permission.

---

## REM-10-199 — Canonical Commit-based Backfill preference

**Source**  
Section 66 states that the consumer should prefer canonical Commit-based Backfill where Event history is incomplete.

**Requirement**  
A consumer SHOULD prefer canonical Commit-based Backfill when Event history is incomplete.

**Classification**  
Backfill; canonical Commit history; recommendation.

---

## REM-10-200 — Limited Event retention

**Source**  
Section 67 states that Providers may retain Events for a limited period.

**Requirement**  
A Provider MAY retain Events for a limited period.

**Classification**  
Event retention; Provider policy; permission.

---

## REM-10-201 — Event-retention durations are non-normative examples

**Source**  
Section 67 provides illustrative retention periods for public, private-Application and security Events.

**Requirement**  
**Non-normative Examples:** public, private-Application and security Events may have different retention periods.

**Classification**  
Non-normative; Event retention; illustrative durations.

---

## REM-10-202 — Retention-policy disclosure

**Source**  
Section 67: “Retention policy must be disclosed.”

**Requirement**  
A Provider MUST disclose its Event-retention policy.

**Classification**  
Event retention; Provider disclosure; mandatory policy.

---

## REM-10-203 — Canonical-history recovery after Event expiry

**Source**  
Section 67 states that canonical Repository history should remain the recovery source after ordinary Event retention expires.

**Requirement**  
Canonical Repository history SHOULD remain the recovery source after ordinary Event retention expires.

**Classification**  
Repository history; Event expiry; recovery source.

---

## REM-10-204 — Replay starting references

**Source**  
Section 68 states that a subscriber may request Replay from five named references.

**Requirement**  
A subscriber MAY request Replay from:

1. an Event Identifier;
2. an Event Cursor;
3. a timestamp;
4. a Repository Head; or
5. Subscription start.

**Classification**  
Replay; starting reference; subscriber permission.

---

## REM-10-205 — Replay respects current authority

**Source**  
Section 68: “Replay must respect current authority.”

**Requirement**  
Event Replay MUST respect the subscriber's current authority.

**Classification**  
Replay; current authority; mandatory boundary.

---

## REM-10-206 — No revoked-Grant private Replay

**Source**  
Section 68 states that an Application must not use a historical Grant to replay private Events after the Grant has been revoked.

**Requirement**  
An Application MUST NOT use a historical Permission Grant to replay private Events after that Grant has been revoked.

**Classification**  
Replay; revoked Permission Grant; private Event prohibition.

---

## REM-10-207 — Post-revocation retained Event access

**Source**  
Section 69 states that, after revocation, a subscriber may retain access only to Event data already lawfully received and retained under the approved policy.

**Requirement**  
After revocation, a subscriber MAY retain access only to Event data already lawfully received and retained under the approved policy.

**Classification**  
Revocation; retained Event data; lawful-policy qualification.

---

## REM-10-208 — No new private Replay after revocation

**Source**  
Section 69: “It must not replay new private events.”

**Requirement**  
A revoked subscriber MUST NOT replay new private Events.

**Classification**  
Revocation; private Event Replay; prohibition.

---

## REM-10-209 — Subscriber audit history after revocation

**Source**  
Section 69 states that the Provider may still expose the subscriber's own audit history where appropriate without revealing protected Repository content.

**Requirement**  
After revocation, a Provider MAY expose the subscriber's own audit history where appropriate but MUST NOT reveal protected Repository content through that history.

**Classification**  
Audit history; Provider permission; protected-content boundary.

---

## REM-10-210 — Unsynchronised-change conflict is non-normative context

**Source**  
Section 70 states that a client may hold local unsynchronised changes while canonical state has advanced and gives a version-conflict example.

**Requirement**  
**Non-normative Context:** a client may hold local changes against an older Record version while canonical state has advanced.

**Classification**  
Non-normative; Synchronisation conflict; local change.

---

## REM-10-211 — No automatic overwrite of newer canonical version

**Source**  
Section 70: “The client must not overwrite version 4 automatically.”

**Requirement**  
A client MUST NOT automatically overwrite a newer canonical Record version with an older local version.

**Classification**  
Synchronisation conflict; canonical version; overwrite prohibition.

---

## REM-10-212 — Synchronisation-conflict handling

**Source**  
Section 70 states that the client should take five named conflict-handling actions.

**Requirement**  
When local changes conflict with newer canonical state, the client SHOULD:

1. retrieve the current Record;
2. compare changes;
3. offer merge where safe;
4. create a new authorised operation; or
5. preserve a conflict copy.

**Classification**  
Synchronisation conflict; client handling; qualified merge.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 66–70; Section 71 and later merge requirements are excluded.
- Retention durations and version-conflict values remain non-normative.
- No Backfill endpoint, retention duration, Replay request syntax or merge algorithm is selected.

## Numbering verification

- Previous endpoint: `REM-10-196`.
- Current range: `REM-10-197` through `REM-10-212`.
- Sixteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five Backfill methods, five Replay references and five conflict-handling actions remain represented.
- Replay authority and retained-data boundaries remain independently traceable.

## Normative-language verification

- Backfill methods and limited retention remain permissions.
- Canonical Commit Backfill and canonical-history recovery retain recommendation strength.
- Replay always respects current authority.
- Historical Grants cannot authorise private Replay after revocation.
- Retained Event access remains limited to data lawfully received and retained under approved policy.
- Audit-history exposure retains “where appropriate” and protected-content qualifications.
- Automatic overwrite remains prohibited and merge remains qualified to safety.

## Non-normative verification

- No literal retention duration, Record version, Replay token or conflict-resolution algorithm is standardised.

## Editorial verification

- Event expiry does not displace canonical Repository history.
- Revocation affects future Replay authority without retroactively redefining lawful prior receipt.
- Local conflicts produce authorised new operations or preserved conflict state rather than silent overwrite.
