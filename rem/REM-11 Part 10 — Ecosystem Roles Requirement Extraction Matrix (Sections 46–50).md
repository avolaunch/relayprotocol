# REM-11 Part 10 — Ecosystem Roles Requirement Extraction Matrix (Sections 46–50)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 46–50 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-192`.

---

## Extraction scope

This part covers role identity, role manifests, role verification, role reputation and Application-Provider interaction.

Requirement identifiers continue at `REM-11-193`.

---

## REM-11-193 — Stable actor protocol identity

**Source**  
Section 46 states that each infrastructure or Application actor should have a stable protocol identity where appropriate.

**Requirement**  
Each infrastructure or Application actor **SHOULD** have a stable protocol identity where appropriate.

**Classification**  
Role identity; stability; appropriateness qualification.

---

## REM-11-194 — Role-Identifier examples are non-normative

**Source**  
Section 46 gives illustrative Provider, Application, Resolver and Backup Service identifiers.

**Requirement**  
**Non-normative Examples:** role identities may use identifiers resembling `rid:provider:alpha`, `rid:app:writing-client`, `rid:service:resolver-one` or `rid:service:backup-one`.

**Classification**  
Non-normative; role identity; illustrative identifiers.

---

## REM-11-195 — Exact role-Identifier scheme remains provisional

**Source**  
Section 46 states that the exact identifier scheme remains provisional.

**Requirement**  
**Provisional Design Boundary:** the exact role-Identifier scheme remains unresolved and provisional.

**Classification**  
Provisional; role identity; exact identifier scheme.

---

## REM-11-196 — Stable role-identity benefits are non-normative rationale

**Source**  
Section 46 lists effects supported by a stable role identity.

**Requirement**  
**Non-normative Rationale:** a stable role identity can support signed Manifests, audit trails, delegation, revocation, reputation, migration and accountability.

**Classification**  
Non-normative; stable role identity; operational rationale.

---

## REM-11-197 — Signed role manifest

**Source**  
Section 47 lists information a service actor should publish in a signed manifest.

**Requirement**  
A service actor **SHOULD** publish a signed role manifest describing:

1. identity;
2. operator;
3. roles performed;
4. service endpoints;
5. protocol versions;
6. public keys;
7. jurisdiction;
8. capabilities;
9. policies;
10. contact details;
11. incident endpoint; and
12. manifest version.

**Classification**  
Role manifest; signed disclosure; recommendation.

---

## REM-11-198 — Application Manifest specialisation

**Source**  
Section 47 states that an Application Manifest is a specialised form of role manifest.

**Requirement**  
An Application Manifest **MUST** be treated as a specialised form of role manifest.

**Classification**  
Application Manifest; role manifest; specialisation.

---

## REM-11-199 — Role-verification states are non-normative options

**Source**  
Section 48 lists possible role-verification states.

**Requirement**  
**Non-normative Design Options:** role-verification states may include self-declared, domain-verified, Controller-verified, security-reviewed, conformance-tested, certified, suspended or revoked.

**Classification**  
Non-normative; role verification; illustrative states.

---

## REM-11-200 — Role-verification scope declaration

**Source**  
Section 48 states that verification must specify what was verified.

**Requirement**  
Role verification **MUST** specify what was verified.

**Classification**  
Role verification; scope declaration; mandatory precision.

---

## REM-11-201 — Verification-label example is non-normative

**Source**  
Section 48 contrasts a specific conformance statement with a vague trust label.

**Requirement**  
**Non-normative Example:** “Relay v0.1 migration conformance tested” conveys a more specific verification scope than “Trusted Provider”.

**Classification**  
Non-normative; verification label; illustrative precision.

---

## REM-11-202 — No universal service-reputation score

**Source**  
Section 49 states that Relay v0.1 should not define a universal service-reputation score.

**Requirement**  
Relay v0.1 **SHOULD NOT** define a universal service-reputation score.

**Classification**  
Role reputation; universal score; recommendation against.

---

## REM-11-203 — Permitted reputation evidence

**Source**  
Section 49 lists evidence from which reputation may be derived.

**Requirement**  
Role reputation **MAY** be derived from:

1. conformance history;
2. uptime;
3. security incidents;
4. migration success;
5. audit results;
6. user reports; and
7. governance actions.

**Classification**  
Role reputation; evidence sources; permission.

---

## REM-11-204 — Reputation issuer and methodology

**Source**  
Section 49 states that derived reputation must identify its issuer and methodology.

**Requirement**  
Any derived role reputation **MUST** identify its issuer and methodology.

**Classification**  
Role reputation; provenance; required disclosure.

---

## REM-11-205 — Application-Provider interaction surfaces

**Source**  
Section 50 lists surfaces through which an Application interacts with a Provider.

**Requirement**  
An Application **MAY** interact with a Provider through:

1. identity resolution;
2. authorisation;
3. Repository APIs;
4. Event Subscriptions; and
5. Blob APIs.

**Classification**  
Application; Provider; interaction surfaces.

---

## REM-11-206 — Application role-authority limit

**Source**  
Section 50 states that the Application receives only authority granted to its role.

**Requirement**  
An Application **MUST** receive only the authority granted to its role.

**Classification**  
Application; role authority; limitation.

---

## REM-11-207 — No Provider-owned user identity requirement

**Source**  
Section 50 states that the Provider must not require an Application to adopt Provider-owned user identities.

**Requirement**  
A Provider **MUST NOT** require an Application to adopt Provider-owned user identities.

**Classification**  
Provider; Application; user identity portability.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 46–50; Section 51 and later Provider and Backup Provider interaction requirements are excluded.
- Identifier, verification-state and trust-label examples remain non-normative.
- The exact role-Identifier scheme remains explicitly provisional.
- No reputation algorithm, certification body, Manifest encoding or endpoint format is selected.

## Numbering verification

- Previous endpoint: `REM-11-192`.
- Current range: `REM-11-193` through `REM-11-207`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All twelve role-manifest fields, verification scope, reputation provenance and Application-Provider authority limits remain represented.
- The provisional role-Identifier boundary remains independently traceable.

## Normative-language verification

- Stable actor identity retains SHOULD strength and its appropriateness qualification.
- Manifest publication retains SHOULD strength.
- Verification identifies exactly what was verified.
- Relay v0.1 does not define a universal reputation score.
- Derived reputation discloses issuer and methodology.
- Provider interaction grants only role-authorised access and no Provider-owned user identity dependency.

## Non-normative verification

- Identifier strings, verification states, trust labels and stable-identity effects generate no selected format or scoring system.

## Editorial verification

- Provisional status is not promoted into settled normative design.
- Application Manifest specialisation remains explicit.
- Interaction surfaces are permitted without being declared exhaustive.
