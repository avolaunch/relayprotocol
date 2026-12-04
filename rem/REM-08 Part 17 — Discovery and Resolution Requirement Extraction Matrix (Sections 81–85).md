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

## REM-08-459 — Resolve Relay Identifier

**Source**  
Section 84 lists resolving a Relay Identifier as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to resolving a Relay Identifier.

**Classification**  
Resolution API; Relay Identifier; recommendation.

---

## REM-08-460 — Resolve Handle

**Source**  
Section 84 lists resolving a Handle as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to resolving a Handle.

**Classification**  
Resolution API; Handle; recommendation.

---

## REM-08-461 — Verify Handle binding

**Source**  
Section 84 lists verifying a Handle binding as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to verifying a Handle binding.

**Classification**  
Resolution API; Handle binding; recommendation.

---

## REM-08-462 — Read current Identity Document

**Source**  
Section 84 lists reading the current Identity Document as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to reading the current Identity Document.

**Classification**  
Resolution API; current Identity Document; recommendation.

---

## REM-08-463 — Read Identity Document version

**Source**  
Section 84 lists reading an Identity Document version as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to reading a specified Identity Document version.

**Classification**  
Resolution API; document version; recommendation.

---

## REM-08-464 — Verify Identity Document chain

**Source**  
Section 84 lists verifying an Identity Document chain as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to verifying an Identity Document chain.

**Classification**  
Resolution API; document chain; recommendation.

---

## REM-08-465 — Read Service Descriptors

**Source**  
Section 84 lists reading Service Descriptors as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to reading Service Descriptors.

**Classification**  
Resolution API; Service Descriptor; recommendation.

---

## REM-08-466 — Read protocol capabilities

**Source**  
Section 84 lists reading protocol capabilities as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to reading protocol capabilities.

**Classification**  
Resolution API; protocol capability; recommendation.

---

## REM-08-467 — Report migration status

**Source**  
Section 84 lists reporting migration status as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to reporting migration status.

**Classification**  
Resolution API; migration status; recommendation.

---

## REM-08-468 — Report identity status

**Source**  
Section 84 lists reporting identity status as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to reporting identity status.

**Classification**  
Resolution API; identity status; recommendation.

---

## REM-08-469 — Refresh cached resolution

**Source**  
Section 84 lists refreshing cached resolution as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to refreshing cached resolution.

**Classification**  
Resolution API; cache refresh; recommendation.

---

## REM-08-470 — Detect stale document

**Source**  
Section 84 lists detecting a stale document as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to detecting a stale Identity Document.

**Classification**  
Resolution API; stale document; recommendation.

---

## REM-08-471 — Detect Identity Document fork

**Source**  
Section 84 lists detecting an Identity Document fork as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to detecting an Identity Document fork.

**Classification**  
Resolution API; document fork; recommendation.

---

## REM-08-472 — Report resolution conflict

**Source**  
Section 84 lists reporting a resolution conflict as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to reporting a resolution conflict.

**Classification**  
Resolution API; resolution conflict; recommendation.

---

## REM-08-473 — Resolve Record URI to current Repository

**Source**  
Section 84 lists resolving a Record URI to the current Repository as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to resolving a Record URI to the Relay Identity's current Repository.

**Classification**  
Resolution API; Record URI; current Repository.

---

## REM-08-474 — Retrieve signed migration notice

**Source**  
Section 84 lists retrieving a signed migration notice as an operation a compliant implementation should support or support equivalently.

**Requirement**  
A compliant implementation SHOULD support an operation equivalent to retrieving a signed migration notice.

**Classification**  
Resolution API; signed migration notice; recommendation.

---

## REM-08-475 — Exact resolution endpoint design remains deferred

**Source**  
Section 84: “The exact endpoint design will be defined later.”

**Requirement**  
**Open Question / Deferred Design:** the exact endpoint design for the required-equivalent resolution operations remains to be defined.

**Classification**  
Unresolved; endpoint design; provisional interface boundary.

---

## REM-08-476 — Handle resolves to, but does not replace, Relay Identifier

**Source**  
Section 85, Invariant 1.

**Requirement**  
A Handle MUST resolve to a Relay Identifier and MUST NOT replace the Relay Identifier.

**Classification**  
Invariant; Handle; Relay Identifier.

---

## REM-08-477 — Handle change preserves Relay Identifier

**Source**  
Section 85, Invariant 2.

**Requirement**  
Changing a Handle MUST NOT change the Relay Identifier.

**Classification**  
Invariant; Handle change; identifier continuity.

---

## REM-08-478 — Provider change preserves Relay Identifier

**Source**  
Section 85, Invariant 3.

**Requirement**  
Changing a Provider MUST NOT change the Relay Identifier.

**Classification**  
Invariant; Provider change; identifier continuity.

---

## REM-08-479 — Service URL is not permanent identity

**Source**  
Section 85, Invariant 4.

**Requirement**  
A Service URL MUST NOT be treated as the permanent Relay Identity.

**Classification**  
Invariant; Service URL; identity semantics.

---

## REM-08-480 — Released Handle does not transfer historical continuity

**Source**  
Section 85, Invariant 5.

**Requirement**  
A released Handle MUST NOT transfer historical identity continuity to its next holder.

**Classification**  
Invariant; Handle reassignment; historical continuity.

---

## REM-08-481 — Current Provider cannot be sole replacement-document authority

**Source**  
Section 85, Invariant 6.

**Requirement**  
The current Provider MUST NOT be the only authority capable of publishing a replacement Identity Document.

**Classification**  
Invariant; Provider independence; replacement authority.

---

## REM-08-482 — Resolver response independently verifiable

**Source**  
Section 85, Invariant 7.

**Requirement**  
A resolver response MUST be independently verifiable.

**Classification**  
Invariant; resolver response; independent verification.

---

## REM-08-483 — Search ranking does not determine authority

**Source**  
Section 85, Invariant 8.

**Requirement**  
Search ranking MUST NOT determine identity authority.

**Classification**  
Invariant; search ranking; authority boundary.

---

## REM-08-484 — Read-only mirror not presented as canonical writer

**Source**  
Section 85, Invariant 9.

**Requirement**  
A read-only mirror MUST NOT be presented as the canonical write Provider.

**Classification**  
Invariant; read-only mirror; canonical write authority.

---

## REM-08-485 — Migration redirect verified before following

**Source**  
Section 85, Invariant 10.

**Requirement**  
A migration redirect MUST NOT be followed without verifying identity authority.

**Classification**  
Invariant; migration redirect; authority verification.

---

## REM-08-486 — Conflicting current documents produce detectable conflict

**Source**  
Section 85, Invariant 11.

**Requirement**  
Conflicting current Identity Documents MUST produce a detectable resolution conflict.

**Classification**  
Invariant; document conflict; detectability.

---

## REM-08-487 — Repository unavailability does not negate identity existence

**Source**  
Section 85, Invariant 12.

**Requirement**  
Temporary Repository unavailability MUST NOT be treated as implying that the Relay Identity does not exist.

**Classification**  
Invariant; Repository availability; identity existence.

---

## REM-08-488 — Pseudonymous Relay Identity valid

**Source**  
Section 85, Invariant 13.

**Requirement**  
A valid Relay Identity MAY be pseudonymous.

**Classification**  
Invariant; pseudonymity; permission.

---

## REM-08-489 — Moderation or blocking not represented as resolution failure

**Source**  
Section 85, Invariant 14.

**Requirement**  
Moderation or blocking decisions MUST NOT be represented as cryptographic resolution failure.

**Classification**  
Invariant; moderation; blocking; resolution status.

---

## REM-08-490 — Terminated Relay Identifier never reassigned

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
- Current range: `REM-08-448` through `REM-08-490`.
- Forty-three identifiers are continuous, unique and source ordered.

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
