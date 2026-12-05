# REM-11 Part 15 — Ecosystem Roles Requirement Extraction Matrix (Sections 71–74)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 71–74 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-255`.

---

## Extraction scope

This part covers required Controller capabilities, recommended service-role and audit capabilities, and the fifteen Ecosystem Roles invariants.

Requirement identifiers continue at `REM-11-256`.

---

## REM-11-256 — Controller inspection and replacement capabilities

**Source**  
Section 71 lists capabilities a compliant implementation must allow the Controller to exercise.

**Requirement**  
A compliant implementation **MUST** allow the Controller to:

1. inspect service roles;
2. inspect connected Applications;
3. inspect the current Provider;
4. inspect Recovery Authority;
5. inspect backups and Mirrors;
6. inspect active Subscriptions;
7. revoke delegated authority;
8. change Provider; and
9. replace Applications.

**Classification**  
Controller; required capabilities; compliant implementation.

---

## REM-11-257 — Service-role capabilities

**Source**  
Section 72 lists capabilities a service actor should support.

**Requirement**  
A service actor **SHOULD** support:

1. publishing a role Manifest;
2. publishing public keys;
3. declaring protocol versions;
4. declaring capabilities;
5. declaring data practices;
6. rotating keys;
7. reporting a security incident;
8. reporting service suspension;
9. updating its role Manifest; and
10. terminating service cleanly.

**Classification**  
Service actor; recommended capabilities; lifecycle.

---

## REM-11-258 — Role-audit capabilities

**Source**  
Section 73 lists facts the ecosystem should make determinable.

**Requirement**  
The Relay ecosystem **SHOULD** make it possible to determine:

1. which actor performed an action;
2. under which role;
3. under which authority;
4. against which resource;
5. at what time; and
6. with what result.

**Classification**  
Role audit; attribution; recommendation.

---

## REM-11-259 — Role-invariant permanence

**Source**  
Section 74 states that the listed role invariants must always remain true.

**Requirement**  
The Ecosystem Roles Model invariants **MUST** always remain true.

**Classification**  
Role invariants; permanence; overarching requirement.

---

## REM-11-260 — No automatic cross-role authority invariant

**Source**  
Section 74 Invariant 1 states that performing one role does not automatically grant another role's authority.

**Requirement**  
Performing one Relay role **MUST NOT** automatically grant the authority of another role.

**Classification**  
Role invariant; cross-role authority; prohibition.

---

## REM-11-261 — Provider identity-ownership invariant

**Source**  
Section 74 Invariant 2 states that a Provider does not own hosted Relay Identities.

**Requirement**  
A Provider **MUST NOT** own the Relay Identities it hosts.

**Classification**  
Role invariant; Provider; identity ownership.

---

## REM-11-262 — Application Record-ownership invariant

**Source**  
Section 74 Invariant 3 states that an Application does not own Records it creates under user authority.

**Requirement**  
An Application **MUST NOT** own Records it creates under user authority.

**Classification**  
Role invariant; Application; Record ownership.

---

## REM-11-263 — Resolver authority-assignment invariant

**Source**  
Section 74 Invariant 4 states that a Resolver does not assign identity authority.

**Requirement**  
A Resolver **MUST NOT** assign identity authority.

**Classification**  
Role invariant; Resolver; identity authority.

---

## REM-11-264 — Indexer canonical-source invariant

**Source**  
Section 74 Invariant 5 states that an Indexer does not become the canonical source of indexed Records.

**Requirement**  
An Indexer **MUST NOT** become the canonical source of indexed Records.

**Classification**  
Role invariant; Indexer; canonical source.

---

## REM-11-265 — Backup activation invariant

**Source**  
Section 74 Invariant 6 states that a Backup Provider does not become active merely because it holds a copy.

**Requirement**  
A Backup Provider **MUST NOT** become active merely because it holds a copy.

**Classification**  
Role invariant; Backup Provider; activation.

---

## REM-11-266 — Schema Publisher Record-ownership invariant

**Source**  
Section 74 Invariant 7 states that a Schema Publisher does not own Records encoded with its Schema.

**Requirement**  
A Schema Publisher **MUST NOT** own Records encoded with its Schema.

**Classification**  
Role invariant; Schema Publisher; Record ownership.

---

## REM-11-267 — Witness authority invariant

**Source**  
Section 74 Invariant 8 states that a Witness observes authority but does not become authority.

**Requirement**  
A Witness **MAY** observe authority but **MUST NOT** become authority merely through observation.

**Classification**  
Role invariant; Witness; authority boundary.

---

## REM-11-268 — Credential Verifier integrity invariant

**Source**  
Section 74 Invariant 9 states that a Credential Verifier does not own or rewrite the Credential.

**Requirement**  
A Credential Verifier **MUST NOT** own or rewrite the Credential it verifies.

**Classification**  
Role invariant; Credential Verifier; integrity.

---

## REM-11-269 — Moderation target-integrity invariant

**Source**  
Section 74 Invariant 10 states that a Moderation Label Provider does not alter the target Record.

**Requirement**  
A Moderation Label Provider **MUST NOT** alter the target Record.

**Classification**  
Role invariant; Moderation Label Provider; Record integrity.

---

## REM-11-270 — AI activity-separation invariant

**Source**  
Section 74 Invariant 11 states that an AI Service must distinguish inference from training and other AI activities.

**Requirement**  
An AI Service **MUST** distinguish inference from training and other AI activities.

**Classification**  
Role invariant; AI Service; activity separation.

---

## REM-11-271 — Combined-role declaration and authorisation invariant

**Source**  
Section 74 Invariant 12 states that combined roles must remain separately declared and authorised.

**Requirement**  
Combined roles **MUST** remain separately declared and separately authorised.

**Classification**  
Role invariant; combined roles; declaration and authority.

---

## REM-11-272 — Technical-possession purpose invariant

**Source**  
Section 74 Invariant 13 states that technical possession does not imply permission for another purpose.

**Requirement**  
Technical possession of data **MUST NOT** imply permission to use it for another purpose.

**Classification**  
Role invariant; technical possession; purpose limitation.

---

## REM-11-273 — Delegated-authority invariant

**Source**  
Section 74 Invariant 14 states that delegated authority must remain limited, attributable and revocable.

**Requirement**  
Delegated authority **MUST** remain limited, attributable and revocable.

**Classification**  
Role invariant; delegation; bounded authority.

---

## REM-11-274 — Governance ownership invariant

**Source**  
Section 74 Invariant 15 states that the Governance Body governs the protocol but does not own identities or Repositories.

**Requirement**  
The Relay Governance Body **MAY** govern the protocol but **MUST NOT** own Relay Identities or Repositories.

**Classification**  
Role invariant; Governance Body; ownership boundary.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 71–74; Section 75 and the compliance scenario are excluded.
- No role-Manifest format, audit-log format, inspection API or conformance-test implementation is selected.
- Every invariant remains independently traceable.

## Numbering verification

- Previous endpoint: `REM-11-255`.
- Current range: `REM-11-256` through `REM-11-274`.
- Nineteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All nine Controller capabilities, ten service-role capabilities and six audit facts remain represented.
- All fifteen invariants retain distinct identifiers.

## Normative-language verification

- Controller capabilities retain MUST strength.
- Service-role and audit capabilities retain SHOULD strength.
- All fifteen invariants remain mandatory.
- Permitted observation and governance functions remain qualified by explicit MUST NOT authority and ownership boundaries.

## Non-normative verification

- No illustrative actor, identifier, payload or deployment architecture is standardised.

## Editorial verification

- Application Record ownership remains qualified by user authority.
- Witness authority remains qualified by observation.
- Technical possession remains distinct from purpose-specific permission.
- Delegation remains limited, attributable and revocable.
