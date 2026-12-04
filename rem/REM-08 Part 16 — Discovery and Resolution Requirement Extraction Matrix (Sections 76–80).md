# REM-08 Part 16 — Discovery and Resolution Requirement Extraction Matrix (Sections 76–80)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 76–80 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-419`.

---

## Extraction scope

This part covers Sections 76–80: migration status and resolution, Service failover, resolution without global consensus, and resolver bootstrap.

Requirement identifiers continue at `REM-08-420`.

---

## REM-08-420 — Migration status exposure permitted

**Source**  
Section 76 states that the Identity Document or resolution result may expose migration status.

**Requirement**  
During migration, the Identity Document or resolution result MAY expose migration status.

**Classification**  
Migration; status exposure; permission.

---

## REM-08-421 — Migration-status labels are non-normative examples

**Source**  
Section 76 lists `migrating`, `destination-ready`, `cutover-pending` and `moved`.

**Requirement**  
**Non-normative Examples:** migration status may be represented as migrating, destination ready, cutover pending or moved.

**Classification**  
Non-normative; illustrative labels; migration status.

---

## REM-08-422 — Avoid high-risk long-running operations during uncertain cutover

**Source**  
Section 76: “Applications should avoid initiating high-risk long-running operations during uncertain cutover states.”

**Requirement**  
Applications SHOULD avoid initiating high-risk, long-running operations during uncertain migration-cutover states.

**Classification**  
Application behaviour; migration cutover; risk control.

---

## REM-08-423 — Reads may continue according to migration policy

**Source**  
Section 76: “Read operations may continue according to migration policy.”

**Requirement**  
During migration, read operations MAY continue according to the applicable migration policy.

**Classification**  
Migration; read operation; policy-qualified permission.

---

## REM-08-424 — Source remains authoritative until activation

**Source**  
Section 77: “the source remains authoritative until activation.”

**Requirement**  
During migration, the source Provider MUST remain authoritative until destination activation.

**Classification**  
Migration authority; source Provider; activation boundary.

---

## REM-08-425 — Destination test mode permitted

**Source**  
Section 77: “the destination may be available in test mode.”

**Requirement**  
During migration, the destination Provider MAY be available in test mode before activation.

**Classification**  
Migration; destination Provider; test mode.

---

## REM-08-426 — Identity Document migration metadata permitted

**Source**  
Section 77: “the Identity Document may include migration metadata.”

**Requirement**  
During migration, the Identity Document MAY include migration metadata.

**Classification**  
Identity Document; migration metadata; permission.

---

## REM-08-427 — Canonical writes continue to source before activation

**Source**  
Section 77: “applications continue using the source for canonical writes.”

**Requirement**  
Before destination activation, applications MUST continue using the source Provider for canonical writes.

**Classification**  
Migration; canonical write; application obligation.

---

## REM-08-428 — Post-activation document points to destination

**Source**  
Section 77: “after activation, the new document points to the destination.”

**Requirement**  
After destination activation, the new Identity Document MUST point to the destination Provider.

**Classification**  
Migration; post-activation routing; Identity Document.

---

## REM-08-429 — Resolver cannot prematurely direct destination writes

**Source**  
Section 77: “The resolver must not prematurely direct writes to the destination.”

**Requirement**  
A resolver MUST NOT direct writes to the destination Provider before destination activation.

**Classification**  
Migration safety; resolver routing; prohibition.

---

## REM-08-430 — Failover Service permitted

**Source**  
Section 78: “A Relay Identity may define a read-only or emergency failover service.”

**Requirement**  
A Relay Identity MAY define a read-only or emergency failover Service.

**Classification**  
Service failover; Relay Identity; permission.

---

## REM-08-431 — Failover Service role specified

**Source**  
Section 78 states that the Identity Document must specify the Service role.

**Requirement**  
For a failover Service, the Identity Document MUST specify the Service role.

**Classification**  
Failover metadata; Service role; mandatory field.

---

## REM-08-432 — Failover activation condition specified

**Source**  
Section 78 states that the Identity Document must specify the activation condition.

**Requirement**  
For a failover Service, the Identity Document MUST specify the activation condition.

**Classification**  
Failover metadata; activation condition; mandatory field.

---

## REM-08-433 — Failover write capability specified

**Source**  
Section 78 states that the Identity Document must specify whether the failover may accept writes.

**Requirement**  
For a failover Service, the Identity Document MUST specify whether the failover Service may accept writes.

**Classification**  
Failover metadata; write capability; mandatory field.

---

## REM-08-434 — Failover activation authority specified

**Source**  
Section 78 states that the Identity Document must specify how activation is authorised.

**Requirement**  
For a failover Service, the Identity Document MUST specify how activation is authorised.

**Classification**  
Failover metadata; activation authority; mandatory field.

---

## REM-08-435 — Replicated-state freshness specified

**Source**  
Section 78 states that the Identity Document must specify the freshness of replicated state.

**Requirement**  
For a failover Service, the Identity Document MUST specify the freshness of replicated state.

**Classification**  
Failover metadata; replica freshness; mandatory field.

---

## REM-08-436 — Backup cannot become canonical without authority

**Source**  
Section 78: “A backup endpoint must not become canonical automatically without valid authority.”

**Requirement**  
A backup endpoint MUST NOT become canonical automatically without valid authority.

**Classification**  
Failover authority; canonical endpoint; prohibition.

---

## REM-08-437 — Instant worldwide resolver consensus not required

**Source**  
Section 79: “Relay does not require every resolver worldwide to agree instantly.”

**Requirement**  
Relay MUST NOT require every resolver worldwide to agree instantly.

**Classification**  
Distributed resolution; global consensus; protocol constraint.

---

## REM-08-438 — Signed Identity Documents required without global consensus

**Source**  
Section 79 states that Relay requires signed Identity Documents.

**Requirement**  
Resolution without global consensus MUST use signed Identity Documents.

**Classification**  
Distributed resolution; signed document; requirement.

---

## REM-08-439 — Verifiable update chains required without global consensus

**Source**  
Section 79 states that Relay requires verifiable update chains.

**Requirement**  
Resolution without global consensus MUST use verifiable Identity Document update chains.

**Classification**  
Distributed resolution; update chain; requirement.

---

## REM-08-440 — Detectable conflicts required without global consensus

**Source**  
Section 79 states that Relay requires detectable conflicts.

**Requirement**  
Resolution without global consensus MUST make conflicting resolution state detectable.

**Classification**  
Distributed resolution; conflict detection; requirement.

---

## REM-08-441 — Authority-based resolution required

**Source**  
Section 79 states that Relay requires authority-based resolution.

**Requirement**  
Resolution without global consensus MUST be authority based.

**Classification**  
Distributed resolution; authority; requirement.

---

## REM-08-442 — Eventual propagation of valid updates required

**Source**  
Section 79 states that Relay requires eventual propagation of valid updates.

**Requirement**  
Resolution without global consensus MUST provide eventual propagation of valid updates.

**Classification**  
Distributed resolution; eventual propagation; requirement.

---

## REM-08-443 — Temporary stale results possible

**Source**  
Section 79: “Temporary stale results are possible.”

**Requirement**  
Resolution MAY temporarily return stale results.

**Classification**  
Distributed resolution; temporary staleness; permission.

---

## REM-08-444 — Undetectable arbitrary reassignment prevented

**Source**  
Section 79: “Undetectable arbitrary reassignment should not be.”

**Requirement**  
Relay resolution SHOULD NOT permit undetectable arbitrary identity reassignment.

**Classification**  
Reassignment resistance; conflict detection; recommendation.

---

## REM-08-445 — Resolver-bootstrap methods are non-normative options

**Source**  
Section 80 lists bundled trusted resolvers, DNS discovery, user selection, Provider resolver, protocol registry and direct document-location hint.

**Requirement**  
**Non-normative Design Options:** resolver bootstrap may use a bundled trusted-resolver list, DNS discovery, user-selected resolver, Provider resolver, protocol registry or direct document-location hint.

**Classification**  
Non-normative; bootstrap methods; resolver discovery.

---

## REM-08-446 — Resolver replacement allowed where practical

**Source**  
Section 80: “The application should allow resolver replacement where practical.”

**Requirement**  
An application SHOULD allow resolver replacement where practical.

**Classification**  
Application configuration; resolver replacement; qualified recommendation.

---

## REM-08-447 — No permanently mandatory single resolver

**Source**  
Section 80: “No single resolver should be permanently mandatory.”

**Requirement**  
No single resolver SHOULD be permanently mandatory for Relay resolution.

**Classification**  
Resolver diversity; decentralisation; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 76–80; Section 81 and later registry requirements are excluded.
- Migration labels and resolver-bootstrap methods remain non-normative examples or options.

## Numbering verification

- Previous endpoint: `REM-08-419`.
- Current range: `REM-08-420` through `REM-08-447`.
- Twenty-eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five migration behaviours, five failover metadata items and five no-global-consensus guarantees remain independently traceable.
- “According to migration policy,” “before activation” and “where practical” remain explicit qualifications.

## Normative-language verification

- Migration-status exposure, policy-governed reads, destination test mode, migration metadata and failover Services remain permissions.
- Source authority and canonical-write routing remain fixed across the activation boundary.
- Backup endpoints cannot become canonical without valid authority.
- Instant consensus is not required, but signed documents, verifiable chains, detectable conflicts, authority and eventual propagation are required.

## Non-normative verification

- No migration-state vocabulary, failover implementation, global consensus mechanism or bootstrap method is selected.
- Status labels and bootstrap methods remain illustrative.

## Editorial verification

- Migration cutover does not transfer write authority prematurely.
- Failover activation remains explicitly authorised.
- Resolver bootstrap preserves replacement and resolver diversity.
