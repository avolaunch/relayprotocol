# REM-08 Part 17 — Discovery and Resolution Requirement Extraction Matrix (Sections 81–85)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 81–85 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-447`.

---

## Extraction scope

This part covers Sections 81–85: the core resolution registry, self-resolution, interoperability, resolution API operations and resolution invariants.

Requirement identifiers continue at `REM-08-448`.

---

## REM-08-448 — Lightweight resolver registry permitted

**Source**  
Section 81: “Relay may define a lightweight registry of resolver services.”

**Requirement**  
Relay MAY define a lightweight registry of resolver Services.

**Classification**  
Resolver registry; Service directory; permission.

---

## REM-08-449 — Resolver-registry fields permitted

**Source**  
Section 81 states that the registry may list endpoint, operator, versions, keys, jurisdiction, status and policy.

**Requirement**  
A resolver registry MAY list a resolver endpoint, operator, supported protocol versions, public keys, jurisdiction, status and policy.

**Classification**  
Resolver registry; optional fields; permission.

---

## REM-08-450 — Registry does not assign identities

**Source**  
Section 81: “The registry should not assign identities.”

**Requirement**  
A resolver registry SHOULD NOT assign Relay Identities.

**Classification**  
Registry authority boundary; identity assignment; recommendation.

---

## REM-08-451 — Registry does not decide valid Identity Document

**Source**  
Section 81: “The registry should not ... decide which Identity Document is valid.”

**Requirement**  
A resolver registry SHOULD NOT decide which Identity Document is valid.

**Classification**  
Registry authority boundary; document validity; recommendation.

---

## REM-08-452 — Registry is not a central identity owner

**Source**  
Section 81: “It is a directory of resolver services, not a central identity owner.”

**Requirement**  
A resolver registry MUST operate as a directory of resolver Services and MUST NOT operate as a central identity owner.

**Classification**  
Registry semantics; decentralisation; ownership boundary.

---

## REM-08-453 — Self-resolution permitted

**Source**  
Section 82: “A technically capable identity may publish and resolve its own Identity Document.”

**Requirement**  
A technically capable Relay Identity MAY publish and resolve its own Identity Document.

**Classification**  
Self-resolution; self-hosting; permission.

---

## REM-08-454 — Self-hosting uses managed-hosting protocol rules

**Source**  
Section 82: “Self-hosting must use the same protocol rules as managed hosting.”

**Requirement**  
Self-hosting MUST use the same Relay protocol rules as managed hosting.

**Classification**  
Self-hosting; protocol equivalence; mandatory requirement.

---

## REM-08-455 — Self-hosted identity remains commercially independent

**Source**  
Section 82: “A self-hosted identity should remain resolvable through compatible resolvers without needing approval from a commercial provider.”

**Requirement**  
A self-hosted Relay Identity SHOULD remain resolvable through compatible resolvers without approval from a commercial Provider.

**Classification**  
Self-hosting; Provider independence; recommendation.

---

## REM-08-456 — Resolver supports compatible Providers

**Source**  
Section 83: “A compliant resolver should be able to resolve identities hosted by any compatible Relay Provider.”

**Requirement**  
A compliant resolver SHOULD be able to resolve Relay Identities hosted by any compatible Relay Provider.

**Classification**  
Interoperability; compliant resolver; Provider neutrality.

---

## REM-08-457 — Provider cannot restrict usable results to own applications

**Source**  
Section 83: “A provider must not return usable results only to its own applications.”

**Requirement**  
A Provider MUST NOT restrict usable resolution results to its own applications.

**Classification**  
Interoperability; Provider neutrality; prohibition.

---

## REM-08-458 — Resolution output uses open documented formats

**Source**  
Section 83: “The output should use open, documented formats.”

**Requirement**  
Resolution output SHOULD use open, documented formats.

**Classification**  
Interoperability; output format; recommendation.

---

## REM-08-459 — Equivalent resolution API operations supported

**Source**  
Section 84 states that a compliant implementation should support operations equivalent to the listed resolution, verification, status and retrieval operations.

**Requirement**  
A compliant implementation SHOULD support operations equivalent to resolving a Relay Identifier, resolving a Handle, verifying a Handle binding, reading the current Identity Document, reading an Identity Document version, verifying an Identity Document chain, reading Service Descriptors, reading protocol capabilities, reporting migration status, reporting identity status, refreshing cached resolution, detecting a stale document, detecting an Identity Document fork, reporting a resolution conflict, resolving a Record URI to the current Repository, and retrieving a signed migration notice.

**Classification**  
Compliance; API operation coverage; recommendation.

---

## REM-08-460 — Exact resolution endpoint design remains deferred

**Source**  
Section 84: “The exact endpoint design will be defined later.”

**Requirement**  
**Open Question / Deferred Design:** the exact endpoint design for the required-equivalent resolution operations remains to be defined.

**Classification**  
Unresolved; endpoint design; provisional interface boundary.

---

## REM-08-461 — Handle resolves to, but does not replace, Relay Identifier

**Source**  
Section 85, Invariant 1.

**Requirement**  
A Handle MUST resolve to a Relay Identifier and MUST NOT replace the Relay Identifier.

**Classification**  
Invariant; Handle; Relay Identifier.

---

## REM-08-462 — Handle change preserves Relay Identifier

**Source**  
Section 85, Invariant 2.

**Requirement**  
Changing a Handle MUST NOT change the Relay Identifier.

**Classification**  
Invariant; Handle change; identifier continuity.

---

## REM-08-463 — Provider change preserves Relay Identifier

**Source**  
Section 85, Invariant 3.

**Requirement**  
Changing a Provider MUST NOT change the Relay Identifier.

**Classification**  
Invariant; Provider change; identifier continuity.

---

## REM-08-464 — Service URL is not permanent identity

**Source**  
Section 85, Invariant 4.

**Requirement**  
A Service URL MUST NOT be treated as the permanent Relay Identity.

**Classification**  
Invariant; Service URL; identity semantics.

---

## REM-08-465 — Released Handle does not transfer historical continuity

**Source**  
Section 85, Invariant 5.

**Requirement**  
A released Handle MUST NOT transfer historical identity continuity to its next holder.

**Classification**  
Invariant; Handle reassignment; historical continuity.

---

## REM-08-466 — Current Provider cannot be sole replacement-document authority

**Source**  
Section 85, Invariant 6.

**Requirement**  
The current Provider MUST NOT be the only authority capable of publishing a replacement Identity Document.

**Classification**  
Invariant; Provider independence; replacement authority.

---

## REM-08-467 — Resolver response independently verifiable

**Source**  
Section 85, Invariant 7.

**Requirement**  
A resolver response MUST be independently verifiable.

**Classification**  
Invariant; resolver response; independent verification.

---

## REM-08-468 — Search ranking does not determine authority

**Source**  
Section 85, Invariant 8.

**Requirement**  
Search ranking MUST NOT determine identity authority.

**Classification**  
Invariant; search ranking; authority boundary.

---

## REM-08-469 — Read-only mirror not presented as canonical writer

**Source**  
Section 85, Invariant 9.

**Requirement**  
A read-only mirror MUST NOT be presented as the canonical write Provider.

**Classification**  
Invariant; read-only mirror; canonical write authority.

---

## REM-08-470 — Migration redirect verified before following

**Source**  
Section 85, Invariant 10.

**Requirement**  
A migration redirect MUST NOT be followed without verifying identity authority.

**Classification**  
Invariant; migration redirect; authority verification.

---

## REM-08-471 — Conflicting current documents produce detectable conflict

**Source**  
Section 85, Invariant 11.

**Requirement**  
Conflicting current Identity Documents MUST produce a detectable resolution conflict.

**Classification**  
Invariant; document conflict; detectability.

---

## REM-08-472 — Repository unavailability does not negate identity existence

**Source**  
Section 85, Invariant 12.

**Requirement**  
Temporary Repository unavailability MUST NOT be treated as implying that the Relay Identity does not exist.

**Classification**  
Invariant; Repository availability; identity existence.

---

## REM-08-473 — Pseudonymous Relay Identity valid

**Source**  
Section 85, Invariant 13.

**Requirement**  
A valid Relay Identity MAY be pseudonymous.

**Classification**  
Invariant; pseudonymity; permission.

---

## REM-08-474 — Moderation or blocking not represented as resolution failure

**Source**  
Section 85, Invariant 14.

**Requirement**  
Moderation or blocking decisions MUST NOT be represented as cryptographic resolution failure.

**Classification**  
Invariant; moderation; blocking; resolution status.

---

## REM-08-475 — Terminated Relay Identifier never reassigned

**Source**  
Section 85, Invariant 15.

**Requirement**  
A terminated Relay Identifier MUST NEVER be reassigned.

**Classification**  
Invariant; termination; identifier permanence.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 81–85; Section 86 and later compliance-scenario material is excluded.
- The unresolved exact endpoint design remains explicit and is not filled editorially.

## Numbering verification

- Previous endpoint: `REM-08-447`.
- Current range: `REM-08-448` through `REM-08-475`.
- Twenty-eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Registry authority, self-hosting, interoperability, all sixteen equivalent API operations and all fifteen invariants remain traceable.
- Commercial-Provider independence remains explicitly qualified to compatible resolvers.

## Normative-language verification

- The registry and self-resolution remain permissions.
- A registry cannot become a central identity owner, and self-hosting follows the same rules as managed hosting.
- Provider-neutral resolution and open documented output remain interoperability controls.
- Every source invariant retains its mandatory, prohibitive or permissive force.

## Unresolved-design verification

- The exact endpoint design remains marked **Open Question / Deferred Design**.
- No endpoint path, transport binding, request schema or response schema is invented.

## Editorial verification

- Registry directory functions remain separate from identity authority.
- API behavioural coverage remains separate from deferred endpoint design.
- Identifier continuity, authority verification, conflict detection and status separation remain explicit.
