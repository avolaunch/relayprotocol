# REM-08 Part 12 — Discovery and Resolution Requirement Extraction Matrix (Sections 56–60)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 56–60 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-339`.

---

## Extraction scope

This part covers Sections 56–60: Discovery results, impersonation resistance, display-name similarity, Relay Identifier fingerprints, and QR or direct-link resolution.

Requirement identifiers continue at `REM-08-340`.

---

## REM-08-340 — Discovery result permitted

**Source**  
Section 56: “A discovery result may contain” an example result object.

**Requirement**  
A Discovery Service MAY return a discovery result describing a Relay Identity.

**Classification**  
Discovery result; Discovery Service; permission.

---

## REM-08-341 — Discovery-result object is non-normative

**Source**  
Section 56 provides JSON containing `relayIdentifier`, `displayName`, `preferredHandle`, `profileRecord` and `resolutionStatus`.

**Requirement**  
**Non-normative Example:** a discovery result may contain a Relay Identifier, display name, preferred Handle, profile-record URI and resolution status.

**Classification**  
Non-normative; illustrative JSON; discovery-result fields.

---

## REM-08-342 — Profile information may be stale or indexed

**Source**  
Section 56: “Profile information may be stale or indexed.”

**Requirement**  
Profile information in a discovery result MAY be stale or indexed rather than freshly resolved.

**Classification**  
Discovery result; profile information; freshness qualification.

---

## REM-08-343 — Relay Identifier is the durable resolution reference

**Source**  
Section 56: “The Relay Identifier is the durable reference used for resolution.”

**Requirement**  
A discovery result MUST use the Relay Identifier as the durable reference for subsequent resolution.

**Classification**  
Durable reference; Relay Identifier; resolution.

---

## REM-08-344 — Discovery interfaces reduce impersonation

**Source**  
Section 57 states that Relay discovery interfaces should reduce impersonation through visible identifier details, verified Handle evidence, credential indicators, relationship context, profile provenance, and warnings.

**Requirement**  
Relay discovery interfaces SHOULD reduce impersonation by presenting appropriate identity evidence and risk indicators.

**Classification**  
Impersonation resistance; discovery interface; recommendation.

---

## REM-08-345 — Impersonation-resistance controls are non-normative options

**Source**  
Section 57 lists visible Relay Identifier details, verified Handle evidence, credential indicators, relationship context, profile provenance, newly reassigned-Handle warnings and unresolved-claim warnings.

**Requirement**  
**Non-normative Design Options:** a discovery interface may reduce impersonation with visible Relay Identifier details, verified Handle evidence, credential indicators, relationship context, profile provenance, warnings for newly reassigned Handles or warnings for unresolved identity claims.

**Classification**  
Non-normative; interface controls; impersonation resistance.

---

## REM-08-346 — Familiar display name is insufficient evidence

**Source**  
Section 57: “A familiar display name alone is not sufficient evidence.”

**Requirement**  
A discovery interface or user MUST NOT treat a familiar display name alone as sufficient evidence of identity.

**Classification**  
Evidence boundary; display name; impersonation resistance.

---

## REM-08-347 — Display-name uniqueness not required

**Source**  
Section 58 states that many people may share a display name and “Relay does not require display-name uniqueness.”

**Requirement**  
Relay MUST NOT require display names to be unique.

**Classification**  
Display name; uniqueness; protocol constraint.

---

## REM-08-348 — Applications help distinguish similar names

**Source**  
Section 58: “Applications should help users distinguish identities through” additional signals.

**Requirement**  
Applications SHOULD help users distinguish Relay Identities that have the same or similar display names.

**Classification**  
Application UX; name similarity; recommendation.

---

## REM-08-349 — Name-disambiguation signals are non-normative options

**Source**  
Section 58 lists Handles, avatars, verified domains, credentials, mutual relationships, Relay Identifier fingerprints and profile context.

**Requirement**  
**Non-normative Design Options:** an application may distinguish similar display names using Handles, avatars, verified domains, credentials, mutual relationships, Relay Identifier fingerprints or profile context.

**Classification**  
Non-normative; disambiguation signals; application interface.

---

## REM-08-350 — Relay Identifier fingerprint display permitted

**Source**  
Section 59: “Applications may show a short fingerprint derived from the Relay Identifier.”

**Requirement**  
Applications MAY display a short fingerprint derived from the Relay Identifier.

**Classification**  
Identifier fingerprint; application display; permission.

---

## REM-08-351 — Fingerprint presentation is non-normative

**Source**  
Section 59 provides the example `Miles · Relay 7FS8-2K9M` and explains that a fingerprint can help distinguish similar Handles or names.

**Requirement**  
**Non-normative Example:** an application may present a short Relay Identifier fingerprint beside a display name to help distinguish similar identities.

**Classification**  
Non-normative; illustrative display; identifier fingerprint.

---

## REM-08-352 — Fingerprint is not a separate identifier

**Source**  
Section 59: “The fingerprint is a display aid, not a separate identifier.”

**Requirement**  
A Relay Identifier fingerprint MUST be treated only as a display aid and MUST NOT be treated as a separate identifier.

**Classification**  
Identifier semantics; fingerprint; display-only constraint.

---

## REM-08-353 — Identity-sharing mechanisms permitted

**Source**  
Section 60 states that a Relay Identity may be shared through QR code, NFC, deep link, contact card or signed invitation.

**Requirement**  
A Relay Identity MAY be shared through a QR code, NFC, deep link, contact card or signed invitation.

**Classification**  
Identity sharing; direct resolution; permission.

---

## REM-08-354 — Shared identity artefacts contain Relay Identifier

**Source**  
Section 60: “These should contain the Relay Identifier.”

**Requirement**  
A QR code, NFC payload, deep link, contact card or signed invitation used to share a Relay Identity SHOULD contain the Relay Identifier.

**Classification**  
Shared artefact; Relay Identifier; recommendation.

---

## REM-08-355 — Optional shared-artefact fields permitted

**Source**  
Section 60 states that shared identity artefacts may also include current Handle, resolver hint, verification proof and intended action.

**Requirement**  
A shared Relay Identity artefact MAY include a current Handle, resolver hint, verification proof or intended action.

**Classification**  
Shared artefact; optional metadata; permission.

---

## REM-08-356 — Resolver hint cannot replace independent verification

**Source**  
Section 60: “A resolver hint may improve performance but must not replace independent verification.”

**Requirement**  
A resolver hint MAY be used to improve resolution performance but MUST NOT replace independent verification.

**Classification**  
Resolver hint; performance; verification boundary.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 56–60; Section 61 and later Resolver-hint requirements are excluded.
- The Discovery-result object, interface mechanisms, name-disambiguation signals and fingerprint presentation remain non-normative examples or options.

## Numbering verification

- Previous endpoint: `REM-08-339`.
- Current range: `REM-08-340` through `REM-08-356`.
- Seventeen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Discovery-result freshness, impersonation evidence, display-name semantics, fingerprint semantics and shared-artefact fields remain independently traceable.
- The “alone” qualification remains explicit for familiar-display-name evidence.

## Normative-language verification

- Discovery results, fingerprint display, identity-sharing mechanisms and optional shared metadata remain permissions.
- Relay Identifier use as the durable resolution reference is retained as an unqualified behaviour.
- Applications help disambiguate similar names; shared artefacts are recommended to contain the Relay Identifier.
- A resolver hint can improve performance but cannot replace independent verification.

## Non-normative verification

- No Discovery-result schema, impersonation-control set, disambiguation UI, fingerprint format or shared-artefact encoding is standardised.
- Example fields and presentation strings remain illustrative.

## Editorial verification

- Display names remain non-unique and insufficient as sole identity evidence.
- Fingerprints remain display aids rather than new identifiers.
- Discovery and sharing lead back to independently verified Relay Identifier resolution.
