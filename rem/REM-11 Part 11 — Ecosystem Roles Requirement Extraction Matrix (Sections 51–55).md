# REM-11 Part 11 — Ecosystem Roles Requirement Extraction Matrix (Sections 51–55)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 51–55 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-207`.

---

## Extraction scope

This part covers Provider and Backup Provider, Resolver and Provider, Application and AI Service, Indexer and Feed Generator, and Schema Publisher and Application interactions.

Requirement identifiers continue at `REM-11-208`.

---

## REM-11-208 — Provider-to-Backup transfer

**Source**  
Section 51 lists material a Provider may send to a Backup Provider under Controller authority.

**Requirement**  
A Provider **MAY**, under Controller authority, send the following to a Backup Provider:

1. Commits;
2. encrypted Blobs;
3. Schemas; and
4. Identity Document history.

**Classification**  
Provider; Backup Provider; Controller authority.

---

## REM-11-209 — Backup replication is not canonical authority

**Source**  
Section 51 states that the Backup Provider does not become canonical through replication.

**Requirement**  
A Backup Provider **MUST NOT** become canonical merely through replication.

**Classification**  
Backup Provider; replication; canonical-authority boundary.

---

## REM-11-210 — Resolver locates designated Provider

**Source**  
Section 52 states that the Resolver locates the Provider designated by the current Identity Document.

**Requirement**  
A Resolver **MUST** locate the Provider designated by the current Identity Document.

**Classification**  
Resolver; Provider; current Identity Document.

---

## REM-11-211 — Provider does not own Resolver

**Source**  
Section 52 states that the Provider does not own the Resolver.

**Requirement**  
A Provider **MUST NOT** own the Resolver merely because the Resolver locates that Provider.

**Classification**  
Provider; Resolver; ownership boundary.

---

## REM-11-212 — Resolver does not assign Provider

**Source**  
Section 52 states that the Resolver does not assign the Provider.

**Requirement**  
A Resolver **MUST NOT** assign the Provider.

**Classification**  
Resolver; Provider designation; prohibition.

---

## REM-11-213 — Resolver and Provider identity-authority basis

**Source**  
Section 52 states that both Resolver and Provider rely on valid identity authority.

**Requirement**  
A Resolver and Provider **MUST** rely on valid identity authority.

**Classification**  
Resolver; Provider; valid identity authority.

---

## REM-11-214 — Application delegation to AI Service

**Source**  
Section 53 states that an Application may delegate processing to an AI Service.

**Requirement**  
An Application **MAY** delegate processing to an AI Service.

**Classification**  
Application; AI Service; delegation.

---

## REM-11-215 — AI delegation permission disclosure

**Source**  
Section 53 lists information the user-facing permission model should identify.

**Requirement**  
The user-facing Permission model **SHOULD** identify:

1. the AI Service where relevant;
2. Records shared;
3. activity performed;
4. retention;
5. training use; and
6. human review.

**Classification**  
AI Service; Permission model; recommended disclosure.

---

## REM-11-216 — Application responsibility for AI scope

**Source**  
Section 53 states that the Application remains responsible for ensuring the AI Service operates within granted scope.

**Requirement**  
An Application **MUST** remain responsible for ensuring that a delegated AI Service operates within the granted scope.

**Classification**  
Application; AI Service; delegated-scope responsibility.

---

## REM-11-217 — Indexer data provision to Feed Generator

**Source**  
Section 54 states that an Indexer may provide searchable data to a Feed Generator.

**Requirement**  
An Indexer **MAY** provide searchable data to a Feed Generator.

**Classification**  
Indexer; Feed Generator; data provision.

---

## REM-11-218 — Feed Generator ranking permission

**Source**  
Section 54 states that the Feed Generator may rank indexed Records.

**Requirement**  
A Feed Generator **MAY** rank indexed Records.

**Classification**  
Feed Generator; indexed Records; ranking.

---

## REM-11-219 — Indexer and Feed Generator canonicality boundary

**Source**  
Section 54 states that neither the Indexer nor Feed Generator becomes canonical.

**Requirement**  
An Indexer or Feed Generator **MUST NOT** become canonical merely through indexing or ranking.

**Classification**  
Indexer; Feed Generator; canonicality boundary.

---

## REM-11-220 — Indexer and Feed Generator provenance

**Source**  
Section 54 states that both actors must retain source provenance.

**Requirement**  
An Indexer and Feed Generator **MUST** retain source provenance.

**Classification**  
Indexer; Feed Generator; provenance.

---

## REM-11-221 — Schema Publisher format role

**Source**  
Section 55 states that a Schema Publisher defines a Record format.

**Requirement**  
A Schema Publisher **MUST** be treated as defining a Record format rather than owning Records using that format.

**Classification**  
Schema Publisher; Record format; ownership boundary.

---

## REM-11-222 — Application Schema implementation role

**Source**  
Section 55 states that an Application implements the Schema Publisher's format.

**Requirement**  
An Application **MAY** implement a Record format defined by a Schema Publisher.

**Classification**  
Application; Schema implementation; permission.

---

## REM-11-223 — No Publisher exclusion of compatible Applications

**Source**  
Section 55 states that the Publisher cannot prevent compatible Applications from reading user-owned Records merely because it designed the Schema.

**Requirement**  
A Schema Publisher **MUST NOT** prevent compatible Applications from reading user-owned Records merely because it originally designed the Schema.

**Classification**  
Schema Publisher; compatible Applications; anti-lock-in.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 51–55; Section 56 and later Credential Issuer and Holder interaction requirements are excluded.
- No backup format, AI service, feed algorithm, Resolver implementation or Schema implementation is selected.
- Interaction permissions do not expand the authority of either participating role.

## Numbering verification

- Previous endpoint: `REM-11-207`.
- Current range: `REM-11-208` through `REM-11-223`.
- Sixteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All transferred material, AI disclosure fields and role-pair boundaries remain represented.
- Canonicality and provenance remain independently traceable.

## Normative-language verification

- Backup transfer remains under Controller authority.
- Replication, indexing and ranking do not create canonical authority.
- Resolver and Provider remain dependent on the current valid identity authority.
- AI delegation retains Application responsibility and granted-scope limits.
- Schema authorship does not allow exclusion of compatible Applications.

## Non-normative verification

- No illustrative actor, identifier, payload or deployment arrangement is standardised.

## Editorial verification

- The source SHOULD for user-facing AI disclosure retains recommended strength.
- “Where relevant” remains attached to AI Service identification.
- User-owned Record and compatible-Application qualifications remain intact.
