# REM-11 Part 12 — Ecosystem Roles Requirement Extraction Matrix (Sections 56–60)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 56–60 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-223`.

---

## Extraction scope

This part covers Credential Issuer and Holder, Witness and Provider, and the first three prohibited-role-confusion cases.

Requirement identifiers continue at `REM-11-224`.

---

## REM-11-224 — Issuer control of signed claim

**Source**  
Section 56 states that the Credential Issuer controls its signed claim.

**Requirement**  
A Credential Issuer **MUST** retain control of its signed claim.

**Classification**  
Credential Issuer; signed claim; control.

---

## REM-11-225 — Holder control of Credential presentation

**Source**  
Section 56 states that the Credential Holder controls whether and how a Credential is presented.

**Requirement**  
A Credential Holder **MUST** control whether and how a Credential is presented.

**Classification**  
Credential Holder; presentation; control.

---

## REM-11-226 — Issuer-Holder broader-authority boundary

**Source**  
Section 56 states that neither Issuer nor Holder controls the other's broader identity or Repository.

**Requirement**  
A Credential Issuer and Holder **MUST NOT** control the other's broader identity or Repository merely through the Credential relationship.

**Classification**  
Credential Issuer; Credential Holder; broader-authority boundary.

---

## REM-11-227 — Witness observation of Provider-served state

**Source**  
Section 57 states that a Witness may observe states served by a Provider.

**Requirement**  
A Witness **MAY** observe states served by a Provider.

**Classification**  
Witness; Provider; observation permission.

---

## REM-11-228 — Witness inconsistency exposure

**Source**  
Section 57 states that the Witness may expose inconsistency.

**Requirement**  
A Witness **MAY** expose inconsistency in observed Provider-served states.

**Classification**  
Witness; inconsistency; permission.

---

## REM-11-229 — Witness cannot replace Controller authority

**Source**  
Section 57 states that observation of one state cannot make a Witness a replacement for Controller identity authority.

**Requirement**  
A Witness **MUST NOT** replace the Controller's identity authority merely because it observed one state.

**Classification**  
Witness; Controller; identity-authority boundary.

---

## REM-11-230 — No Provider hosting-ownership claim

**Source**  
Section 58 states that a Provider must not claim ownership of identity and Records from hosting.

**Requirement**  
A Provider **MUST NOT** claim that hosting a Repository makes the Provider the owner of the identity or Records.

**Classification**  
Provider; hosting; ownership prohibition.

---

## REM-11-231 — Hosting-ownership statement is non-normative example

**Source**  
Section 58 gives an illustrative prohibited hosting-ownership statement.

**Requirement**  
**Non-normative Example:** “We host the Repository, therefore the identity and Records belong to us” illustrates prohibited role confusion.

**Classification**  
Non-normative; hosting; ownership confusion.

---

## REM-11-232 — Hosting authority is operational and replaceable

**Source**  
Section 58 states that hosting authority is operational and replaceable.

**Requirement**  
Hosting authority **MUST** remain operational and replaceable.

**Classification**  
Hosting authority; operational role; replaceability.

---

## REM-11-233 — No Application-local durable identity dependency

**Source**  
Section 59 states that an Application must not require durable identity to exist only as an Application-local identifier.

**Requirement**  
An Application **MUST NOT** require a user's durable identity to exist only as an Application-local identifier.

**Classification**  
Application; durable identity; portability prohibition.

---

## REM-11-234 — Application-local identifier is non-normative example

**Source**  
Section 59 provides an illustrative Application-local identifier.

**Requirement**  
**Non-normative Example:** `user_id_8821 in Application A` illustrates an Application-local identifier that cannot replace durable Relay identity.

**Classification**  
Non-normative; Application-local identifier; identity confusion.

---

## REM-11-235 — Application-local identifiers permitted

**Source**  
Section 59 states that Application-local identifiers may exist.

**Requirement**  
Application-local identifiers **MAY** exist.

**Classification**  
Application; local identifier; permission.

---

## REM-11-236 — Relay Identifier portable anchor

**Source**  
Section 59 states that the Relay Identifier remains the portable identity anchor.

**Requirement**  
The Relay Identifier **MUST** remain the portable identity anchor when Application-local identifiers exist.

**Classification**  
Relay Identifier; portable identity; Application boundary.

---

## REM-11-237 — Indexer cache is not authoritative over newer or deleted state

**Source**  
Section 60 states that an Indexer must not present cached state as authoritative when the source reports a newer state or deletion.

**Requirement**  
An Indexer **MUST NOT** present its cached Record as authoritative when the source Repository reports a newer state or deletion.

**Classification**  
Indexer; cached Record; canonical-state boundary.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 56–60; Section 61 and later Resolver role-confusion requirements are excluded.
- Literal hosting-ownership and Application-local identifier examples remain non-normative.
- No Credential presentation format, Witness protocol, Application identifier format or index-refresh mechanism is selected.

## Numbering verification

- Previous endpoint: `REM-11-223`.
- Current range: `REM-11-224` through `REM-11-237`.
- Fourteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Issuer, Holder, Witness, Provider, Application and Indexer boundaries remain independently traceable.
- Local-Identifier permission remains separate from the portable-anchor requirement.

## Normative-language verification

- Credential control does not transfer broader identity or Repository authority.
- Witness observation does not replace Controller authority.
- Hosting remains operational and replaceable rather than ownership.
- Application-local identifiers cannot replace durable Relay identity.
- Cached index state cannot override newer or deleted canonical state.

## Non-normative verification

- Literal ownership and local-Identifier examples generate no protocol string or identifier syntax.

## Editorial verification

- Provider-served-state and single-observation qualifications remain intact.
- Application-local identifiers remain permitted without weakening Relay Identifier portability.
- Source Repository deletion remains authoritative over cached index state.
