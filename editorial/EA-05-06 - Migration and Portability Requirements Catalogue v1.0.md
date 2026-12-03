# EA-05-06 — Migration and Portability Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Migration and Portability

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

---

## Abstract

This document is the canonical Migration and Portability Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-06 Parts 1–43 and preserves bidirectional traceability to REM-06 and the authoritative Migration and Portability Model.

The twelve Section 87 open design questions remain explicitly unresolved and generate no normative identifiers. The thirteen non-modal Section 88 provisional assumptions remain unnumbered, and the five explicit modal Section 88 decisions remain visibly marked **PROVISIONAL v0.1**. Earlier provisional requirements and the first-reference-implementation deferral also retain their source-defined status.

## Catalogue statistics

| Measure | Value |
|---|---:|
| Source sections | 89 |
| REM entries accounted for | 604 |
| Catalogue parts | 43 |
| Normative requirements | 529 |
| Requirement range | REL-MIG-001 through REL-MIG-529 |
| Non-normative examples and scenarios excluded | 37 |
| Non-normative open questions carried forward | 12 |
| Non-modal provisional assumptions carried forward | 13 |
| Visibly provisional catalogue requirements | 12 |

## Table of contents

1. Migration Foundations, Portability and Continuity
2. Migration Actors, Controller Authority and Provider Roles
3. Migration Authority Objects, Scope and Lifecycle States
4. Migration Initiation, Capability Declaration and Compatibility Assessment
5. Migration Authorisation and Authority-Attack Resistance
6. Provider-Independent Export, Manifest and Completeness
7. Active Repository Export and Migration Snapshots
8. Incremental Transfer and Deferred Blob Migration
9. Blob Identity and Destination Verification
10. Verification Reports, Failure Handling and Final Synchronisation
11. Write Freeze and Zero-Downtime Cutover
12. Activation and Resolution Cutover
13. Source Redirect and Application Continuity
14. Grant and Credential Continuity
15. Event Subscription Continuity
16. Relationship and Record-reference Continuity
17. Handle Continuity and Portability
18. Migration Without Source Cooperation
19. Recovery Export and Backup Provider
20. Emergency Migration and Data-loss Disclosure
21. Provider Disappearance and Identity-document Recovery
22. Split-brain and Canonical-branch Resolution
23. Rollback and Cutover Rollback Window
24. Cancellation and Destination Failure
25. Residual Source Data and Deletion
26. Migration Receipt
27. Migration Audit Trail
28. Private Encryption and Re-encryption
29. Schema Preservation and Conversion
30. Hosting Policy, Legal Restrictions and Jurisdiction
31. Service Unbundling and Partial Migration
32. Collection Migration, Replication and Mirrors
33. Transfer Performance and Checkpoints
34. User Experience and Migration Disclosures
35. Destination Provider Comparison
36. Non-authoritative Test Import
37. Provider Exit Plan
38. Provider Shutdown
39. Provider Removal and Portability Certification
40. Required Relay v0.1 Migration Operations
41. Migration Invariants
42. Basic Compliance Scenario
43. Emergency Scenario, Open Questions and Provisional v0.1 Decisions

---

<!-- Part 1 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 1 — Migration Foundations, Portability and Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the constitutional and architectural foundations of Relay Migration and Portability.

It establishes migration as a controlled transfer of operational responsibility, identifies the continuity properties that must survive Provider replacement, and defines the portability layers required for identities, repositories, records, relationships, applications and data.

This catalogue part is generated from the completed and verified REM-06 extraction series. The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 1–3 and verified REM-06 requirements `REM-06-001` through `REM-06-030`.

It defines normative requirements governing:

- controlled operational transfer;
- authorised migration scope;
- identity, repository and Record URI continuity;
- repository-history integrity;
- relationship and reference continuity;
- application and discovery continuity;
- Controller continuity;
- the distinction between export and completed migration;
- operational Provider independence;
- Provider replacement without Identity replacement;
- canonical-record continuity;
- migration integrity evidence;
- Provider-failure recovery;
- repeat portability; and
- usable data portability.

Sections 4 and later are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-MIG-001

### Title

Controlled Migration Transfer

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Migration **MUST** be performed as a controlled transfer of operational responsibility from one compatible Provider to another.

### Rationale

Migration is an operational authority transition, not merely movement of files. Requiring a controlled transfer keeps authority, service responsibility and continuity explicit.

### Source

- REM-06-001
- `design-notes/06-migration-and-portability-model.md`, Section 1

### Related Invariants

- CI-03
- AI-04

---

## REL-MIG-002

### Title

Migration Scope Support

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Migration and Portability Model **MUST** support authorised transfer of operational responsibility for a Relay Identity, a Relay Repository and any related Relay service included in the migration scope.

### Rationale

The model must cover the principal identity and repository layers while remaining extensible to related services that are explicitly authorised for transfer.

### Source

- REM-06-002
- REM-06-003
- REM-06-004
- `design-notes/06-migration-and-portability-model.md`, Section 1

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-003

### Title

Continuity Across Migration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Migration **MUST** preserve continuity across the transfer of operational responsibility.

### Rationale

Continuity is the defining constraint that separates migration from abandonment followed by creation of a replacement digital presence.

### Source

- REM-06-005
- `design-notes/06-migration-and-portability-model.md`, Section 1

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-004

### Title

Stable Identifier Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A successful migration **MUST** preserve the Relay Identifier, the identity of each migrated Relay Repository and all migrated Record URIs.

### Rationale

Stable canonical identifiers allow identities, repositories and records to remain recognisable and addressable after Provider replacement.

### Source

- REM-06-006
- REM-06-007
- REM-06-008
- REM-06-027
- `design-notes/06-migration-and-portability-model.md`, Sections 1 and 3.2

### Related Invariants

- CI-01
- CI-05
- AI-04

---

## REL-MIG-005

### Title

Repository History Continuity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A successful migration **MUST** preserve valid repository history within the authorised migration scope.

### Rationale

Migration must retain verifiable continuity with the pre-migration repository rather than creating an unrelated state snapshot without history.

### Source

- REM-06-009
- `design-notes/06-migration-and-portability-model.md`, Section 1

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-006

### Title

Relationship and Reference Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A successful migration **MUST** preserve active Relay Relationships and valid references to migrated identities, repositories and records within the authorised migration scope.

### Rationale

Relationships and external references form part of a person's persistent digital graph. Provider replacement must not silently sever or retarget them.

### Source

- REM-06-010
- REM-06-020
- REM-06-029
- `design-notes/06-migration-and-portability-model.md`, Sections 1, 2 and 3.4

### Related Invariants

- CI-01
- CI-03
- CI-05
- AI-04

---

## REL-MIG-007

### Title

Compatible Application Continuity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A successful migration **MUST** preserve supported application access, or provide a protocol-valid continuity mechanism that allows compatible applications to discover and interact with the Destination Provider without requiring the user to rebuild their digital presence.

### Rationale

Applications may need refreshed credentials or re-authorisation, but Provider migration must preserve protocol-level application continuity where compatibility permits.

### Source

- REM-06-011
- REM-06-021
- REM-06-030
- `design-notes/06-migration-and-portability-model.md`, Sections 1, 2 and 3.5

### Related Invariants

- CI-03
- CI-04
- CI-06
- AI-04

---

## REL-MIG-008

### Title

Public Discoverability Continuity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A successful migration **MUST** preserve public discoverability of the migrated Relay Identity and its publicly discoverable services.

### Rationale

Stable identity is insufficient if resolvers and compatible applications cannot discover the authoritative service after cutover.

### Source

- REM-06-012
- `design-notes/06-migration-and-portability-model.md`, Section 1

### Related Invariants

- CI-01
- CI-03
- CI-05
- AI-04

---

## REL-MIG-009

### Title

Controller Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A successful migration **MUST** preserve control by the same authorised Relay Identity.

### Rationale

Provider replacement cannot substitute a new Controller or silently transfer personal authority to the Source or Destination Provider.

### Source

- REM-06-013
- `design-notes/06-migration-and-portability-model.md`, Section 1

### Related Invariants

- CI-01
- CI-02
- CI-06
- AI-04

---

## REL-MIG-010

### Title

Data Export Is Not Completed Migration

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** claim completion of Relay Migration solely because it permits data download or export.

### Rationale

A portable copy is necessary but does not establish operational authority, destination readiness, identifier continuity or successful cutover.

### Source

- REM-06-014
- `design-notes/06-migration-and-portability-model.md`, Section 1

### Related Invariants

- CI-03
- AI-04
- AI-10

---

## REL-MIG-011

### Title

Destination Operational Capability

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A completed migration **MUST** result in the Destination Provider being capable of serving the persistent Relay Identity, accepting authorised commits and serving the migrated repository within the authorised scope after valid activation.

### Rationale

Operational portability requires the Destination Provider to assume real service responsibility rather than merely store an exported copy.

### Source

- REM-06-015
- REM-06-028
- `design-notes/06-migration-and-portability-model.md`, Sections 1 and 3.3

### Related Invariants

- CI-03
- CI-07
- AI-01
- AI-04

---

## REL-MIG-012

### Title

Operational Provider Independence

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Migration and Portability Model **MUST** provide operationally effective Provider independence rather than portability limited to nominal data ownership.

### Rationale

A claim that users own their data does not remove lock-in when the incumbent Provider remains indispensable to identity or repository operation.

### Source

- REM-06-016
- REM-06-017
- `design-notes/06-migration-and-portability-model.md`, Section 2

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-013

### Title

Provider Replacement Without Identity Replacement

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay portability **MUST** allow a person to replace the current Provider while remaining recognisably and technically the same Relay Identity, without creating a new Relay Identity.

### Rationale

The primary portability test is whether Provider replacement preserves the person's persistent protocol identity rather than forcing a new identity.

### Source

- REM-06-018
- REM-06-025
- REM-06-027
- `design-notes/06-migration-and-portability-model.md`, Sections 2 and 3.2

### Related Invariants

- CI-01
- CI-03
- CI-05

---

## REL-MIG-014

### Title

Canonical Record Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay portability **MUST** allow a person to retain the same canonical Relay Records across compatible Provider migration.

### Rationale

Migration must preserve canonical record identity and continuity rather than recreate equivalent-looking but distinct records.

### Source

- REM-06-019
- `design-notes/06-migration-and-portability-model.md`, Section 2

### Related Invariants

- CI-05
- CI-07
- CI-10
- AI-04

---

## REL-MIG-015

### Title

Transfer Integrity Evidence

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Relay portability **MUST** provide verifiable evidence that transferred records were not altered during migration.

### Rationale

Independent evidence of transfer integrity allows Controllers, applications and verifiers to distinguish faithful migration from corrupted or substituted state.

### Source

- REM-06-022
- `design-notes/06-migration-and-portability-model.md`, Section 2

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-016

### Title

Provider-Failure Recovery

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Migration and Portability Model **MUST** support recovery from Provider failure without requiring abandonment of the persistent Relay Identity.

### Rationale

Provider independence must remain meaningful when the incumbent Provider is unavailable, not only during orderly cooperative migration.

### Source

- REM-06-023
- `design-notes/06-migration-and-portability-model.md`, Section 2

### Related Invariants

- CI-01
- CI-03
- CI-12
- AI-04

---

## REL-MIG-017

### Title

Repeat Portability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A successful migration **MUST** preserve the ability to migrate again to another compatible Provider.

### Rationale

A migration that merely replaces one permanent lock-in with another does not satisfy Relay's Provider-replaceability objective.

### Source

- REM-06-024
- `design-notes/06-migration-and-portability-model.md`, Section 2

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-018

### Title

Usable Data Portability

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay portability **MUST** allow the user to obtain a usable copy of their records and blobs.

### Rationale

A usable provider-independent copy supports verification, recovery and movement even though data export alone is not completed operational migration.

### Source

- REM-06-026
- `design-notes/06-migration-and-portability-model.md`, Section 3.1

### Related Invariants

- CI-03
- CI-08
- CI-09
- AI-04

---

# 4. Consolidation and Traceability Record

The catalogue consolidates only requirements that express the same continuity or portability obligation at different levels of detail.

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-MIG-002 | REM-06-002–004 | Identity, Repository and related-service scope combined without removing any authorised-scope qualification |
| REL-MIG-004 | REM-06-006–008, REM-06-027 | Stable Identity, Repository and Record identifiers expressed as one continuity requirement |
| REL-MIG-006 | REM-06-010, REM-06-020, REM-06-029 | Active relationships and incoming-reference continuity combined |
| REL-MIG-007 | REM-06-011, REM-06-021, REM-06-030 | Supported access and compatible-application discovery combined with credential qualifications retained |
| REL-MIG-011 | REM-06-015, REM-06-028 | Destination service capability and operational portability combined |
| REL-MIG-012 | REM-06-016–017 | Operational independence and the insufficiency of nominal ownership combined |
| REL-MIG-013 | REM-06-018, REM-06-025, REM-06-027 | Provider-replacement test and stable Identity portability combined |

All other requirements map one-to-one from the covered REM range. Every identifier from `REM-06-001` through `REM-06-030` appears in at least one Source field.

---

# 5. Editorial QA

### Coverage verification

- Source Sections 1–3 are covered.
- REM coverage begins at `REM-06-001` and ends at `REM-06-030`.
- No Section 4 requirement is included.
- All 30 REM identifiers are accounted for.

### Numbering verification

- First catalogue identifier: `REL-MIG-001`.
- Final catalogue identifier in this part: `REL-MIG-018`.
- The sequence is continuous and unique.

### Normative-strength verification

- Mandatory continuity, integrity and operational-portability obligations remain `MUST`.
- The export-only compliance boundary remains `MUST NOT`.
- Consolidation does not strengthen a weaker source statement.
- Compatibility, authorised-scope and credential-renewal qualifications remain visible.

### Status verification

- The covered range contains no open design question or provisional v0.1 decision.
- Non-normative material has not been promoted into a catalogue requirement.

### Traceability verification

Every catalogue requirement cites one or more verified REM-06 identifiers and the authoritative design-note section. Consolidated requirements retain all contributing REM identifiers.

---

# Editorial Review Notes

Part 1 establishes the Migration and Portability subsystem's controlling foundation: a Relay user can replace an operational Provider without changing identity, canonical records, stable references or the ability to move again.

The Sections 1–3 boundary forms a coherent foundational unit and ends before Section 4 begins the detailed migration-actor model.

This part is ready for founder review and later assembly into the eventual `EA-05-06 — Migration and Portability Requirements Catalogue v1.0`.

<!-- Part 2 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 2 — Migration Actors, Controller Authority and Provider Roles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the actors that participate in migration, the Controller authority required to approve migration, and the responsibilities of Source and Destination Providers.

It preserves conceptual role separation even where one organisation performs multiple roles, distinguishes migration authority from ordinary application access, and establishes the operational boundaries on each Provider during transfer and activation.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 3–7 and verified REM-06 requirements `REM-06-031` through `REM-06-061`.

Section 3 is included only for its final data-portability boundary. Sections 4–7 cover migration actors, Controller approval, Source Provider responsibilities and Destination Provider responsibilities.

Sections 8 and later are deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-MIG-019

### Title

Data Portability Alone Is Insufficient

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A system **MUST NOT** claim Relay portability solely because it supports data portability.

### Rationale

Data portability is necessary but does not prove authority transfer, continuity or Destination Provider operation.

### Source

- REM-06-031
- `design-notes/06-migration-and-portability-model.md`, Section 3

### Related Invariants

- CI-03
- AI-04
- AI-10

---

## REL-MIG-020

### Title

Migration Actor Roles

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Migration and Portability Model **MUST** be capable of representing the Controller, Source Provider, Destination Provider, Identity Resolution Service, Authorised Applications, Repository Verifier, Blob Storage Provider and Recovery Authority roles where those roles participate in a migration.

### Rationale

Explicit actor representation allows migration authority, custody, verification and service responsibilities to remain traceable across different deployment topologies.

### Source

- REM-06-032
- `design-notes/06-migration-and-portability-model.md`, Section 4

### Related Invariants

- CI-11
- AI-04

---

## REL-MIG-021

### Title

Conceptual Separation Of Actor Roles

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** preserve the conceptual distinction between migration actor roles even where one organisation performs more than one role.

### Rationale

Conceptual role separation preserves accountability and prevents one organisation's multiple functions from collapsing distinct authority boundaries.

### Source

- REM-06-033
- `design-notes/06-migration-and-portability-model.md`, Section 4

### Related Invariants

- CI-11
- AI-04

---

## REL-MIG-022

### Title

Controller Approval Is A High-Authority Operation

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** be the authority that approves Relay Migration, and an implementation MUST treat that approval as a high-authority operation.

### Rationale

Migration can transfer operational control of persistent identity and repository services, so its approval cannot be delegated to ordinary application authority.

### Source

- REM-06-034
- REM-06-035
- `design-notes/06-migration-and-portability-model.md`, Section 5

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-023

### Title

Ordinary Application Access Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** infer migration approval solely from an application’s ordinary repository access.

### Rationale

Ordinary application access is lower authority than migration approval and cannot justify transfer of operational control.

### Source

- REM-06-036
- `design-notes/06-migration-and-portability-model.md`, Section 5

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-024

### Title

Explicit Destination-provider Authorisation

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** explicitly authorise the destination provider for a migration.

### Rationale

Explicit destination authorisation prevents migration to an unapproved Provider.

### Source

- REM-06-037
- `design-notes/06-migration-and-portability-model.md`, Section 5

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-025

### Title

Explicit Authorisation Of Moved Repositories Or Services

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** explicitly authorise each repository or service being moved.

### Rationale

Repository and service authorisation limits the objects whose operational responsibility may move.

### Source

- REM-06-038
- `design-notes/06-migration-and-portability-model.md`, Section 5

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-026

### Title

Explicit Migration-scope Authorisation

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** explicitly authorise the migration scope.

### Rationale

An explicit scope bounds the records, blobs, services and authority covered by the migration.

### Source

- REM-06-039
- `design-notes/06-migration-and-portability-model.md`, Section 5

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-027

### Title

Explicit Destination-activation Authorisation

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** explicitly authorise activation of the destination provider.

### Rationale

Destination activation changes operational authority and therefore requires distinct Controller approval.

### Source

- REM-06-040
- `design-notes/06-migration-and-portability-model.md`, Section 5

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-028

### Title

Explicit Source-retirement Authorisation

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** explicitly authorise retirement of the source provider from the migrated operational role.

### Rationale

Source retirement affects service continuity and canonical-write authority and therefore requires explicit approval.

### Source

- REM-06-041
- `design-notes/06-migration-and-portability-model.md`, Section 5

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-029

### Title

Source Provider Role

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Source Provider **MUST** identify the provider currently responsible for the Relay service being migrated.

### Rationale

Identifying the current responsible Provider establishes the authoritative source from which migration proceeds.

### Source

- REM-06-042
- `design-notes/06-migration-and-portability-model.md`, Section 6

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-030

### Title

Source Provider May Produce A Complete Export

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Source Provider **MAY** be responsible for producing a complete export as part of the authorised migration process.

### Rationale

Complete export capability supports provider-independent transfer and verification.

### Source

- REM-06-043
- `design-notes/06-migration-and-portability-model.md`, Section 6

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-031

### Title

Source Provider May Serve Repository History

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Source Provider **MAY** be responsible for serving repository history during migration.

### Rationale

Serving repository history allows the Destination Provider and verifiers to validate continuity.

### Source

- REM-06-044
- `design-notes/06-migration-and-portability-model.md`, Section 6

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-032

### Title

Source Provider May Transfer Blobs

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Source Provider **MAY** be responsible for transferring blobs during migration.

### Rationale

Blob transfer preserves content availability alongside repository state.

### Source

- REM-06-045
- `design-notes/06-migration-and-portability-model.md`, Section 6

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-033

### Title

Source Provider May Provide Final Synchronisation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Source Provider **MAY** be responsible for providing final synchronisation to the Destination Provider.

### Rationale

Final synchronisation closes the gap between the initial snapshot and the authoritative cutover state.

### Source

- REM-06-046
- `design-notes/06-migration-and-portability-model.md`, Section 6

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-034

### Title

Source Provider May Temporarily Redirect Requests

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Source Provider **MAY** temporarily redirect requests as a migration-transition mechanism.

### Rationale

Temporary redirection helps applications and resolvers transition without leaving permanent authority with the Source Provider.

### Source

- REM-06-047
- `design-notes/06-migration-and-portability-model.md`, Section 6

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-035

### Title

Source Provider May Stop New Canonical Writes After Cutover

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Source Provider **MAY** be responsible for stopping new canonical writes after cutover.

### Rationale

Stopping Source Provider canonical writes after cutover prevents competing authoritative histories.

### Source

- REM-06-048
- `design-notes/06-migration-and-portability-model.md`, Section 6

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-036

### Title

Residual-data Handling Follows Policy

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Where the Source Provider retains or deletes residual data after migration, it **MUST** do so according to the applicable policy.

### Rationale

Residual-data handling remains governed by applicable policy rather than being an unrestricted consequence of migration.

### Source

- REM-06-049
- `design-notes/06-migration-and-portability-model.md`, Section 6

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-037

### Title

Lawful Migration Must Not Be Blocked For Retention

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Source Provider **MUST NOT** be able to prevent a lawful migration solely for the purpose of retaining the user.

### Rationale

A Source Provider cannot convert operational control into an anti-competitive veto over lawful portability.

### Source

- REM-06-050
- `design-notes/06-migration-and-portability-model.md`, Section 6

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-038

### Title

Destination Provider Role

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** identify the provider preparing to assume operational responsibility for the authorised migration scope.

### Rationale

Identifying the preparing Provider makes destination responsibility and readiness unambiguous.

### Source

- REM-06-051
- `design-notes/06-migration-and-portability-model.md`, Section 7

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-039

### Title

Destination Validates The Relay Identity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** validate the Relay Identity before assuming operational responsibility.

### Rationale

Identity validation prevents imported repository state from being attached to the wrong Relay Identity.

### Source

- REM-06-052
- `design-notes/06-migration-and-portability-model.md`, Section 7

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-040

### Title

Destination Verifies Migration Authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify migration authority before assuming operational responsibility.

### Rationale

Authority verification prevents an unauthorised actor from using migration to seize operational control.

### Source

- REM-06-053
- `design-notes/06-migration-and-portability-model.md`, Section 7

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-041

### Title

Destination Imports Repository Data

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** import the repository data included in the authorised migration scope.

### Rationale

Importing the authorised repository data is necessary for the Destination Provider to serve the migrated state.

### Source

- REM-06-054
- `design-notes/06-migration-and-portability-model.md`, Section 7

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-042

### Title

Destination Verifies Commits And Signatures

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify migrated commits and their applicable signatures.

### Rationale

Commit and signature verification preserves independently verifiable repository history.

### Source

- REM-06-055
- `design-notes/06-migration-and-portability-model.md`, Section 7

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-043

### Title

Destination Imports Or Locates Blobs

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** import or locate each blob included in the authorised migration scope.

### Rationale

Migrated records remain incomplete if their authorised blobs cannot be imported or located.

### Source

- REM-06-056
- `design-notes/06-migration-and-portability-model.md`, Section 7

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-044

### Title

Destination Preserves Record URIs

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** preserve Record URIs during migration.

### Rationale

Preserving Record URIs prevents migration from breaking stable references.

### Source

- REM-06-057
- `design-notes/06-migration-and-portability-model.md`, Section 7

### Related Invariants

- CI-05
- AI-04

---

## REL-MIG-045

### Title

Destination Supports Required Schemas

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** support the schemas required for the authorised migration and destination service scope.

### Rationale

Required-schema support ensures the Destination Provider can operate the authorised destination scope without silently discarding valid semantics.

### Source

- REM-06-058
- `design-notes/06-migration-and-portability-model.md`, Section 7

### Related Invariants

- CI-09
- AI-04

---

## REL-MIG-046

### Title

Destination Accepts Final Synchronisation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** be capable of accepting the final synchronisation required for cutover.

### Rationale

Final-synchronisation acceptance is required to reach the agreed cutover state.

### Source

- REM-06-059
- `design-notes/06-migration-and-portability-model.md`, Section 7

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-047

### Title

Destination Publishes Readiness

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** publish its readiness before valid activation.

### Rationale

Published readiness gives the Controller and migration participants evidence that activation prerequisites are satisfied.

### Source

- REM-06-060
- `design-notes/06-migration-and-portability-model.md`, Section 7

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-048

### Title

Destination Begins Service Only After Valid Activation

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** begin serving as the operationally authoritative provider before valid activation.

### Rationale

Service must not begin authoritatively until the valid activation boundary has been crossed.

### Source

- REM-06-061
- `design-notes/06-migration-and-portability-model.md`, Section 7

### Related Invariants

- CI-03
- CI-07
- AI-04

---

# 4. Consolidation and Traceability Record

- `REL-MIG-022` consolidates `REM-06-034` and `REM-06-035` because both define the same Controller approval boundary and its high-authority status.
- Every other covered REM entry maps one-to-one to a catalogue identifier.
- Every identifier from `REM-06-031` through `REM-06-061` appears in a Source field.
- Source Provider responsibilities expressed as `MAY` remain permissions rather than universal obligations.
- Conditional residual-data handling retains its applicable-policy qualification.

---

# 5. Editorial QA

### Coverage verification

- Covered range: `REM-06-031`–`REM-06-061`.
- All 31 REM identifiers are accounted for.
- No Section 8 requirement is included.

### Numbering verification

- Previous final catalogue identifier: `REL-MIG-018`.
- First identifier in this part: `REL-MIG-019`.
- Final identifier in this part: `REL-MIG-048`.
- Catalogue numbering is continuous and unique.

### Normative-strength verification

- Controller and Destination Provider obligations retain `MUST` or `MUST NOT` strength.
- Optional Source Provider responsibilities retain `MAY`.
- Lawful-migration and pre-activation prohibitions retain `MUST NOT`.
- No permission has been promoted into a universal obligation.

### Status verification

- The covered range contains no open question or provisional decision.
- No illustrative actor list has been converted into an exhaustive deployment topology; the model must represent roles only where they participate.

### Traceability verification

Every catalogue requirement cites verified REM-06 identifiers and the authoritative source section. The single consolidation retains both contributing identifiers.

---

# Editorial Review Notes

Part 2 makes migration authority and responsibility explicit: the Controller approves the transfer, ordinary application access is insufficient, the Source Provider supports an orderly exit without gaining a retention veto, and the Destination Provider cannot act authoritatively before validation, verification and activation.

This part is ready for founder review and later canonical assembly.

<!-- Part 3 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 3 — Migration Authority Objects, Scope and Lifecycle States

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines how migration authority is represented, how its authorised scope is bounded, and how a migration progresses through attributable lifecycle states before valid activation.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 8–10 and verified REM-06 entries `REM-06-062` through `REM-06-072`.

It accounts explicitly for two non-normative examples and one provisional Relay v0.1 baseline. Section 11 and later initiation requirements are deferred.

---

# 3. Requirements

---

## REL-MIG-049

### Title

Signed Migration Authority Object

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A migration **SHOULD** be represented by a signed Migration Record or an equivalent authority object.

### Rationale

A signed authority object makes the migration, its approving authority and its permitted scope independently inspectable rather than relying only on Provider-local workflow state.

### Source

- REM-06-062
- `design-notes/06-migration-and-portability-model.md`, Section 8

### Related Invariants

- CI-02
- CI-06
- CI-08
- AI-04

---

## REL-MIG-050

### Title

Migration Authority Scope Specificity

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

The migration authority object **SHOULD** identify its authorised scope specifically enough to prevent the Destination Provider from claiming authority over services not approved for transfer.

### Rationale

Scope specificity limits delegated migration authority and prevents an approved transfer from becoming a broader claim over unrelated identity or repository services.

### Source

- REM-06-064
- `design-notes/06-migration-and-portability-model.md`, Section 8

### Related Invariants

- CI-02
- CI-06
- CI-11
- AI-04

---

## REL-MIG-051

### Title

Full or Partial Authorised Scope

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration **MAY** cover all or only part of the Relay environment, as explicitly authorised by the Controller.

### Rationale

The architecture permits different migration breadths while retaining Controller authority as the boundary on every included service.

### Source

- REM-06-065
- `design-notes/06-migration-and-portability-model.md`, Section 9

### Related Invariants

- CI-02
- CI-06
- CI-12
- AI-04

---

## REL-MIG-052

### Title

Provisional Relay v0.1 Full-Migration Baseline

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** the initial Relay v0.1 implementation **MAY** limit its supported migration baseline to a full migration of Identity resolution and one primary repository.

### Rationale

The provisional baseline permits a bounded first implementation while leaving broader service unbundling and partial migration open for later protocol evolution.

### Source

- REM-06-067
- `design-notes/06-migration-and-portability-model.md`, Section 9

### Related Invariants

- CI-03
- CI-12
- AI-01
- AI-04

---

## REL-MIG-053

### Title

Architectural Support for Partial-Service Migration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Relay architecture **SHOULD** preserve the ability to support partial-service migration.

### Rationale

Preserving architectural separation avoids making the provisional bundled baseline a permanent constraint on future independent service portability.

### Source

- REM-06-068
- `design-notes/06-migration-and-portability-model.md`, Section 9

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-054

### Title

Migration Lifecycle States

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration **MAY** progress through `requested`, `authorised`, `preparing`, `exporting`, `transferring`, `verifying`, `synchronising`, `ready`, `activating`, `completed`, `failed`, `cancelled`, `rolled-back` and `disputed` states.

### Rationale

A common lifecycle vocabulary permits interoperable progress reporting without requiring every implementation to traverse every optional state.

### Source

- REM-06-069
- `design-notes/06-migration-and-portability-model.md`, Section 10

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-055

### Title

Migration-State Attribution

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Each recorded migration state **SHOULD** be attributable to the actor or authority responsible for that state.

### Rationale

Attribution allows migration actions and failures to be audited across Controller, Source Provider, Destination Provider and verifier boundaries.

### Source

- REM-06-070
- `design-notes/06-migration-and-portability-model.md`, Section 10

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-MIG-056

### Title

Migration-State Timestamps

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Each recorded migration state **SHOULD** be time-stamped.

### Rationale

Timestamps make lifecycle ordering, delays, cutover timing and dispute evidence independently assessable.

### Source

- REM-06-071
- `design-notes/06-migration-and-portability-model.md`, Section 10

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-057

### Title

No Destination Authority Before Activation

**Level:** Authority

**Normative Keyword:** **SHOULD NOT**

### Statement

Applications and Providers **SHOULD NOT** treat the Destination Provider as operationally authoritative before valid activation.

### Rationale

Preparation and data possession do not confer authority. Respecting the activation boundary prevents premature writes, routing and split-brain behaviour.

### Source

- REM-06-072
- `design-notes/06-migration-and-portability-model.md`, Section 10

### Related Invariants

- CI-02
- CI-07
- AI-01
- AI-04

---

# 4. Non-Normative and Special-Status Accounting

## REM-06-063 — Migration-object example

The Section 8 JSON object is a **non-normative example**. It generates no `REL-MIG` identifier. Its illustrative fields do not become mandatory merely because a signed authority object is recommended.

## REM-06-066 — Possible migration scopes

The Section 9 service list is a **non-normative example**. It generates no `REL-MIG` identifier and does not create a requirement to migrate every listed service.

## REM-06-067 — Provisional baseline

The current Relay v0.1 baseline is represented by `REL-MIG-052` and remains visibly **PROVISIONAL v0.1**.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-062`–`REM-06-072`.
- All eleven REM entries are represented or explicitly accounted for.
- Section 11 is excluded.

### Numbering verification

- Previous final catalogue identifier: `REL-MIG-048`.
- Current range: `REL-MIG-049`–`REL-MIG-057`.
- The sequence is continuous and unique.

### Normative-strength verification

- Signed authority and scope-specificity recommendations remain `SHOULD`.
- Full or partial scope and lifecycle-state vocabulary remain `MAY`.
- Pre-activation authority remains `SHOULD NOT`.
- Non-normative examples generate no catalogue requirements.
- The Relay v0.1 baseline remains explicitly provisional.

### Traceability verification

Every normative catalogue requirement cites the verified REM identifier and authoritative source section. Special-status entries remain visible in coverage accounting.

---

# Editorial Review Notes

Part 3 establishes an auditable authority object, bounds the migration to Controller-approved scope, preserves future partial-service architecture and prevents lifecycle progress from being mistaken for activation.

This part is ready for founder review and later canonical assembly.

<!-- Part 4 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 4 — Migration Initiation, Capability Declaration and Compatibility Assessment

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the checks and disclosures required before repository transfer begins.

It covers Controller-led initiation, Destination Provider capability declaration, compatibility assessment, warnings, preservation of unsupported information and the prohibition on broad pre-approval destination access.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 11–13 and verified REM-06 entries `REM-06-073` through `REM-06-100`.

Two explicitly non-normative examples are accounted for without generating catalogue identifiers. Section 14 and later authorisation-strength requirements are deferred.

---

# 3. Requirements

---

## REL-MIG-058

### Title

Controller Initiates Migration By Destination Selection Or Authorisation

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** begin through the Controller’s selection or authorisation of a Destination Provider.

### Rationale

Controller selection or authorisation establishes the approved Destination Provider before migration activity begins.

### Source

- REM-06-073
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-059

### Title

Destination Identity Verification During Initiation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include verification of the Destination Provider’s identity.

### Rationale

Including destination identity verification during initiation during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-074
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-060

### Title

Destination Capability Check During Initiation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include a check of the Destination Provider’s capabilities.

### Rationale

Including destination capability check during initiation during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-075
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-061

### Title

Migration Scope Review During Initiation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include review of the proposed migration scope.

### Rationale

Including migration scope review during initiation during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-076
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-062

### Title

Storage And Feature Compatibility Check

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include a storage and feature compatibility check.

### Rationale

Including storage and feature compatibility check during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-077
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-063

### Title

Transfer-size Estimate

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include an estimate of the migration transfer size.

### Rationale

Including transfer-size estimate during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-078
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-064

### Title

Unsupported-schema Warning

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** warn the Controller about schemas unsupported by the Destination Provider.

### Rationale

Including unsupported-schema warning during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-079
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-065

### Title

Private-data Handling Review

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include review of how private data will be handled.

### Rationale

Including private-data handling review during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-080
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-066

### Title

Residual-data Policy Review

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** identify and review the applicable residual-data policy.

### Rationale

Including residual-data policy review during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-081
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-067

### Title

Application-continuity Options

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** identify available application-continuity options.

### Rationale

Including application-continuity options during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-082
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-068

### Title

No Broad Destination Access Before Approval

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** receive broad access to the Relay environment before the Controller approves the migration request.

### Rationale

Broad pre-approval access would allow the Destination Provider to inspect or act beyond Controller-authorised authority.

### Source

- REM-06-083
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-069

### Title

Pre-migration Capability Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before migration, the Destination Provider **SHOULD** declare its relevant capabilities.

### Rationale

A capability declaration gives the Controller and Source Provider a basis for evaluating whether the proposed destination can preserve required behaviour.

### Source

- REM-06-084
- `design-notes/06-migration-and-portability-model.md`, Section 12

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-070

### Title

Warning Where Operational Behaviour Cannot Be Fully Preserved

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** be warned wherever the Destination Provider cannot fully preserve operational behaviour within the proposed migration scope.

### Rationale

A warning makes unavoidable behaviour loss visible before the Controller commits to migration.

### Source

- REM-06-086
- `design-notes/06-migration-and-portability-model.md`, Section 12

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-071

### Title

Preservation Without Display Or Interpretation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Destination Provider **MAY** preserve unsupported records without displaying or interpreting them.

### Rationale

Preservation without interpretation allows valid but unsupported records to survive migration without falsely claiming full destination support.

### Source

- REM-06-087
- `design-notes/06-migration-and-portability-model.md`, Section 12

### Related Invariants

- CI-09
- AI-04

---

## REL-MIG-072

### Title

Protocol-version Compatibility Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate protocol-version compatibility.

### Rationale

Evaluating protocol-version compatibility before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-088
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-073

### Title

Repository-size Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate repository size.

### Rationale

Evaluating repository-size before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-089
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-074

### Title

Commit-history Support Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate its support for the repository’s commit history.

### Rationale

Evaluating commit-history support before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-090
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-075

### Title

Blob Media-type Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate the blob media types within the migration scope.

### Rationale

Evaluating blob media-type before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-091
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-076

### Title

Encryption-requirement Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate applicable encryption requirements.

### Rationale

Evaluating encryption-requirement before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-092
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-077

### Title

Schema-preservation Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate whether it can preserve the schemas and schema-governed data within scope.

### Rationale

Evaluating schema-preservation before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-093
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-09
- AI-04

---

## REL-MIG-078

### Title

Private-record Support Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate its support for private records within scope.

### Rationale

Evaluating private-record support before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-094
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-079

### Title

Application-grant Compatibility Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate application-grant compatibility.

### Rationale

Evaluating application-grant compatibility before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-095
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-080

### Title

Event-subscription Support Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate its support for event subscriptions within scope.

### Rationale

Evaluating event-subscription support before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-096
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-081

### Title

Recovery-configuration Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate the applicable recovery configuration.

### Rationale

Evaluating recovery-configuration before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-097
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-082

### Title

Unsupported Information Must Not Be Silently Discarded

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A migration **MUST NOT** silently discard unsupported information.

### Rationale

Silent discard would conceal data loss and defeat both portability and trustworthy verification.

### Source

- REM-06-098
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-09
- AI-04

---

## REL-MIG-083

### Title

Clear Compatibility Result

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** receive a clear compatibility result before transfer proceeds.

### Rationale

A clear result allows the user to decide whether limitations, conversion or separate services are acceptable before transfer.

### Source

- REM-06-099
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-08
- AI-04
- AI-10

---

# 4. Non-Normative Accounting

## REM-06-085 — Capability-declaration example

The Section 12 JSON object remains a **non-normative example**. It generates no `REL-MIG` identifier and does not make its illustrative field set exhaustive.

## REM-06-100 — Compatibility-result categories

The Section 13 category list remains a **non-normative example**. It generates no `REL-MIG` identifier and does not prevent compatible implementations from using other clear result vocabularies.

---

# 5. Consolidation and Traceability Record

No normative consolidation is performed in this part. Each normative REM entry maps one-to-one to a catalogue requirement.

All identifiers from `REM-06-073` through `REM-06-100` are represented either by a `REL-MIG` Source field or explicit non-normative accounting.

---

# 6. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-073`–`REM-06-100`.
- All 28 REM entries are accounted for.
- Section 14 is excluded.

### Numbering verification

- Previous final catalogue identifier: `REL-MIG-057`.
- Current range: `REL-MIG-058`–`REL-MIG-083`.
- The 26 catalogue identifiers are continuous and unique.

### Normative-strength verification

- Controller initiation and access prohibitions retain `MUST` or `MUST NOT`.
- Initiation checks, capability declaration and compatibility evaluations retain `SHOULD`.
- Preservation without display or interpretation remains `MAY`.
- Unsupported information remains protected by `MUST NOT`.
- Both source examples remain non-normative.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section. No later-section requirement is imported.

---

# Editorial Review Notes

Part 4 ensures that the Controller receives capability, compatibility and data-loss information before transfer, while the Destination Provider receives no broad authority merely because it is being evaluated.

This part is ready for founder review and later canonical assembly.

<!-- Part 5 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 5 — Migration Authorisation and Authority-Attack Resistance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the strength and source of migration authorisation and prevents application, session, account or hosting control from being escalated into migration authority.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 14–15 and verified REM-06 entries `REM-06-101` through `REM-06-112`.

The enhanced-authorisation mechanism list is accounted for as non-normative. Section 16 and later export requirements are deferred.

---

# 3. Requirements

---

## REL-MIG-084

### Title

Stronger Authorisation Than Ordinary Content Actions

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Migration authorisation **MUST** be stronger than the authorisation required for ordinary content actions.

### Rationale

Migration can transfer control of a persistent identity and therefore requires a stronger authority boundary than routine content operations.

### Source

- REM-06-101
- `design-notes/06-migration-and-portability-model.md`, Section 14

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-085

### Title

Combination Of Enhanced Authorisation Controls

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** require an appropriate combination of enhanced authorisation controls for migration.

### Rationale

Combining appropriate controls reduces dependence on any single compromised credential while allowing implementations to adapt to their security model.

### Source

- REM-06-102
- `design-notes/06-migration-and-portability-model.md`, Section 14

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-086

### Title

Risk- And Sensitivity-dependent Authorisation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The exact migration-authorisation requirement **MAY** vary according to risk and repository sensitivity.

### Rationale

Risk- and sensitivity-dependent controls allow proportionate protection without weakening the high-authority migration boundary.

### Source

- REM-06-104
- `design-notes/06-migration-and-portability-model.md`, Section 14

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-087

### Title

Normal Application Token Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A normal application access token **MUST NOT**, by itself, be sufficient to authorise migration.

### Rationale

An ordinary application token represents delegated application access, not authority to transfer the Identity or repository to another Provider.

### Source

- REM-06-105
- `design-notes/06-migration-and-portability-model.md`, Section 14

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-088

### Title

Active-session Control Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling an active session.

### Rationale

An active session may be stolen or delegated and therefore cannot establish migration authority by itself.

### Source

- REM-06-106
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-089

### Title

Email-account Control Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling an email account.

### Rationale

Email control is external and potentially recoverable by a third party; it cannot independently authorize transfer of Relay authority.

### Source

- REM-06-107
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-090

### Title

Handle Control Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling a handle.

### Rationale

A handle is a discovery label rather than a sufficient proof of Controller authority.

### Source

- REM-06-108
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-091

### Title

Domain Control Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling a domain.

### Rationale

Domain control may support verification but is not equivalent to authority under the Relay Identity control model.

### Source

- REM-06-109
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-092

### Title

Content-creation Grant Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling a content-creation grant.

### Rationale

A content-creation grant is purpose-limited and cannot be expanded into authority to migrate the Identity.

### Source

- REM-06-110
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-093

### Title

Hosting-account Control Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling the current hosting account.

### Rationale

Current hosting-account control belongs to the service relationship and cannot independently override the Relay Identity control model.

### Source

- REM-06-111
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-094

### Title

Migration Authority Derives From The Identity Control Model

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Migration authority **MUST** derive from the Relay Identity’s defined control model.

### Rationale

Deriving migration authority from the defined Identity control model preserves Controller authority across Provider and application boundaries.

### Source

- REM-06-112
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- CI-11

---

# 4. Non-Normative Accounting

## REM-06-103 — Enhanced-authorisation mechanisms

The listed passkey, signing-key, Recovery Authority, secondary-device, time-delay and recovery-code mechanisms remain a **non-normative example**. They generate no `REL-MIG` identifier and do not prescribe a single mandatory authentication stack.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-101`–`REM-06-112`.
- All twelve entries are represented or explicitly accounted for.
- Section 16 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-083`.
- Current range: `REL-MIG-084`–`REL-MIG-094`.
- Numbering is continuous and unique.

### Normative-strength verification

- Stronger-than-ordinary authorisation remains mandatory.
- Combined enhanced controls retain `SHOULD`.
- Risk-dependent variation retains `MAY`.
- All insufficient-authority cases retain `MUST NOT`.
- The Identity control model remains the mandatory source of migration authority.
- Example mechanisms remain non-normative.

### Traceability verification

Every normative requirement cites its verified REM entry and authoritative source section. No example mechanism has been promoted into a mandatory implementation choice.

---

# Editorial Review Notes

Part 5 protects migration from authority escalation: application tokens, sessions, email, handles, domains, content grants and hosting accounts cannot independently move a Relay Identity.

This part is ready for founder review and later canonical assembly.

<!-- Part 6 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 6 — Provider-Independent Export, Manifest and Completeness

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the provider-independent export package, its recommended content, export-manifest declarations and the completeness controls that prevent limited exports from being represented as full migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 16–18 and verified REM-06 entries `REM-06-113` through `REM-06-141`.

The Section 17 JSON object is accounted for as non-normative. Sections 19–20 live-export and Migration Snapshot requirements are deferred to Part 7.

---

# 3. Requirements

---

## REL-MIG-095

### Title

Provider-independent Export Package

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Source Provider **MUST** produce a provider-independent export package.

### Rationale

A provider-independent package prevents export format dependence from becoming another form of Source Provider lock-in.

### Source

- REM-06-113
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-03
- CI-09
- AI-04

---

## REL-MIG-096

### Title

Identity Content In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain the current Identity Document and applicable Identity Document history.

### Rationale

Including identity content allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-114
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-097

### Title

Repository Content In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain repository metadata, the Repository Head, commits, records and tombstones.

### Rationale

Including repository content allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-115
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-098

### Title

Blob Content In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain a blob manifest and the blob objects included in the migration scope.

### Rationale

Including blob content allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-116
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-099

### Title

Schemas In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain the schemas required to preserve and interpret the exported content.

### Rationale

Including schemas allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-117
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-100

### Title

Permission State In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain permission state included in the authorised migration scope.

### Rationale

Including permission state allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-118
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-101

### Title

Relationship State In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain relationship state included in the authorised migration scope.

### Rationale

Including relationship state allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-119
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-102

### Title

Verification Material In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain the verification material required to validate the exported content.

### Rationale

Including verification material allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-120
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-103

### Title

Migration Material In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain the applicable migration authority and migration-state material.

### Rationale

Including migration material allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-121
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-104

### Title

References May Replace Embedded Data Where Permitted

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An export section **MAY** contain references rather than embedded data where the migration model permits remote transfer.

### Rationale

Permitting references supports remote and staged transfer where embedding all data is unnecessary or impractical.

### Source

- REM-06-122
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-105

### Title

Export Format Version Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the export format version.

### Rationale

Declaring export format version makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-123
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-106

### Title

Relay Identifier Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the Relay Identifier.

### Rationale

Declaring relay identifier makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-124
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-107

### Title

Repository Identifier Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the Repository Identifier.

### Rationale

Declaring repository identifier makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-125
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-108

### Title

Source Provider Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the Source Provider.

### Rationale

Declaring source provider makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-126
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-109

### Title

Export Creation-time Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the export creation time.

### Rationale

Declaring export creation-time makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-127
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-110

### Title

Included-services Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the services included in the export.

### Rationale

Declaring included-services makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-128
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-111

### Title

Excluded-services Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the services excluded from the export.

### Rationale

Declaring excluded-services makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-129
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-112

### Title

Current Repository Head Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the current Repository Head represented by the export.

### Rationale

Declaring current repository head makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-130
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-113

### Title

Record-count Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the number of records included in the export.

### Rationale

Declaring record-count makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-131
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-114

### Title

Blob-count Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the number of blobs included in the export.

### Rationale

Declaring blob-count makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-132
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-115

### Title

Total Blob-size Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the total size of blobs included in the export.

### Rationale

Declaring total blob-size makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-133
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-116

### Title

Encryption-state Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the encryption state of exported material.

### Rationale

Declaring encryption-state makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-134
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-117

### Title

Included Grant-state Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the Permission Grant state included in the export.

### Rationale

Declaring included grant-state makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-135
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-118

### Title

Integrity-root Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare an integrity root for the exported content.

### Rationale

Declaring integrity-root makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-136
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-119

### Title

Completeness Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the completeness classification of the export.

### Rationale

Declaring completeness makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-137
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-120

### Title

Export Completeness Classification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

An export **MUST** identify its completeness classification as `complete`, `partial`, `public-only`, `collection-limited`, `date-limited`, `metadata-only`, `recovery export` or another protocol-defined classification that communicates equivalent scope precisely.

### Rationale

An explicit completeness classification prevents consumers from confusing limited exports with full repository coverage.

### Source

- REM-06-139
- `design-notes/06-migration-and-portability-model.md`, Section 18

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-121

### Title

Partial Export Cannot Substantiate Full Migration

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A partial export **MUST NOT** be used to claim that full migration has occurred.

### Rationale

A limited export cannot substantiate the continuity and completeness claims required for full migration.

### Source

- REM-06-140
- `design-notes/06-migration-and-portability-model.md`, Section 18

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-122

### Title

Reject Falsely Complete Migration

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Destination Provider **SHOULD** reject a migration marked `complete` when required repository components are missing.

### Rationale

Rejecting a falsely complete package prevents activation on an export whose declared scope is contradicted by missing required components.

### Source

- REM-06-141
- `design-notes/06-migration-and-portability-model.md`, Section 18

### Related Invariants

- CI-08
- AI-04
- AI-10

---

# 4. Non-Normative Accounting

## REM-06-138 — Export-manifest JSON example

The Section 17 JSON object remains a **non-normative example**. It generates no `REL-MIG` identifier. Its illustrative field names and sample values do not replace the normative manifest declarations.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-113`–`REM-06-141`.
- All 29 REM entries are represented or explicitly accounted for.
- Sections 19–20 are excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-094`.
- Current range: `REL-MIG-095`–`REL-MIG-122`.
- The 28 identifiers are continuous and unique.

### Normative-strength verification

- Provider-independent export remains mandatory.
- Export contents and manifest fields retain `SHOULD`.
- Permitted remote references retain `MAY`.
- Completeness identification retains `MUST`.
- False full-migration claims retain `MUST NOT`.
- The manifest example remains non-normative.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section. No later snapshot requirement is imported.

---

# Editorial Review Notes

Part 6 ensures an export can be transferred and interpreted independently of the Source Provider, while making its scope, integrity and completeness visible before import.

This part is ready for founder review and later canonical assembly.

<!-- Part 7 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 7 — Active Repository Export and Migration Snapshots

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration from an actively changing repository and the integrity properties of the Migration Snapshot used as the destination baseline.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 19–20 and verified REM-06 entries `REM-06-142` through `REM-06-153`.

The example export-head notation is accounted for as non-normative. Section 21 and later blob-transfer requirements are deferred.

---

# 3. Requirements

---

## REL-MIG-123

### Title

Repository May Remain Writable During Initial Export

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A repository **MAY** continue receiving writes while the initial export is produced.

### Rationale

Allowing writes during initial export reduces disruption while later requirements preserve a precise snapshot boundary.

### Source

- REM-06-142
- `design-notes/06-migration-and-portability-model.md`, Section 19

### Related Invariants

- CI-03
- AI-04

---

## REL-MIG-124

### Title

Active-repository Export Represents A Specific Head

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Where a repository continues receiving writes during export, the export **MUST** represent a specific Repository Head.

### Rationale

A specific Repository Head gives the export an unambiguous historical boundary even while new writes continue.

### Source

- REM-06-143
- `design-notes/06-migration-and-portability-model.md`, Section 19

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-125

### Title

Post-export-head Commits Transfer During Final Synchronisation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every valid commit created after the initial export’s Repository Head **MUST** be transferred during final synchronisation.

### Rationale

Transferring every post-snapshot commit brings the Destination Provider from the initial export state to the final authoritative state.

### Source

- REM-06-145
- `design-notes/06-migration-and-portability-model.md`, Section 19

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-126

### Title

Ordered Migration Delta

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Source Provider **MUST** retain an ordered migration delta for commits created after the initial export head.

### Rationale

An ordered delta preserves commit order and prevents concurrent activity from being lost or applied ambiguously.

### Source

- REM-06-146
- `design-notes/06-migration-and-portability-model.md`, Section 19

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-127

### Title

Initial Export Creates A Migration Snapshot

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The initial export **MUST** create a Migration Snapshot.

### Rationale

A named Migration Snapshot creates a stable object for import, verification and later final synchronisation.

### Source

- REM-06-147
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-128

### Title

Snapshot State At A Defined Commit

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Migration Snapshot **MUST** contain the complete repository state represented by a defined commit.

### Rationale

Binding the snapshot to a defined commit makes its complete state and historical position explicit.

### Source

- REM-06-148
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-129

### Title

Snapshot Internal Consistency

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Migration Snapshot **MUST** be internally consistent.

### Rationale

Internal consistency prevents a snapshot from combining mutually incompatible repository components.

### Source

- REM-06-149
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-130

### Title

Snapshot Verifiability

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Migration Snapshot **MUST** be verifiable.

### Rationale

Verifiability allows the Destination Provider and independent verifiers to establish snapshot integrity.

### Source

- REM-06-150
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-131

### Title

Snapshot Linkage To Repository Head

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Migration Snapshot **MUST** be linked to a Repository Head.

### Rationale

Repository Head linkage connects snapshot state to the canonical commit chain.

### Source

- REM-06-151
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-132

### Title

Snapshot Reproducibility Where Required

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Where commit-history reproducibility is required, the Migration Snapshot **MUST** be reproducible from the included commit history.

### Rationale

Conditional reproducibility permits the included history to regenerate the snapshot wherever the migration profile requires that stronger property.

### Source

- REM-06-152
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-133

### Title

Snapshot Import Precedes Final Synchronisation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** import the Migration Snapshot before final synchronisation.

### Rationale

Importing the snapshot first establishes the baseline to which the final migration delta is applied.

### Source

- REM-06-153
- `design-notes/06-migration-and-portability-model.md`, Section 20

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-144 — Initial export-head notation

The example content-hash notation remains **non-normative**. It generates no `REL-MIG` identifier and does not prescribe a final hash encoding.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-142`–`REM-06-153`.
- All twelve REM entries are represented or explicitly accounted for.
- Section 21 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-122`.
- Current range: `REL-MIG-123`–`REL-MIG-133`.
- The eleven identifiers are continuous and unique.

### Normative-strength verification

- Continued writes during initial export remain `MAY`.
- Repository Head, ordered delta, snapshot integrity and import ordering remain mandatory.
- The conditional reproducibility qualification remains intact.
- Example hash notation remains non-normative.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section.

---

# Editorial Review Notes

Part 7 permits low-disruption initial export without sacrificing a precise Repository Head, ordered migration delta or verifiable snapshot baseline.

This part is ready for founder review and later canonical assembly.

<!-- Part 8 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 8 — Incremental Transfer and Deferred Blob Migration

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines incremental migration for large repositories, permitted blob-transfer mechanisms, content-hash verification and the safeguards required when activation precedes local copying of non-essential blobs.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 21–23 and verified REM-06 requirements `REM-06-154` through `REM-06-176`.

Sections 24–25 blob identity and destination verification are deferred to Part 9.

---

# 3. Requirements

---

## REL-MIG-134

### Title

Incremental Migration For Large Repositories

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Large repositories **SHOULD** support incremental migration.

### Rationale

Incremental transfer makes large migrations practical without weakening final integrity or ordering requirements.

### Source

- REM-06-154
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-135

### Title

Incremental Receipt Of Repository Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive repository metadata as a distinct transfer stage.

### Rationale

Permitting incremental receipt of repository metadata as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-155
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-136

### Title

Incremental Receipt Of Commit History

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive commit history as a distinct transfer stage.

### Rationale

Permitting incremental receipt of commit history as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-156
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-137

### Title

Incremental Receipt Of Current Records

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive current records as a distinct transfer stage.

### Rationale

Permitting incremental receipt of current records as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-157
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-138

### Title

Incremental Receipt Of Smaller Blobs

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive smaller blobs before larger blobs.

### Rationale

Permitting incremental receipt of smaller blobs as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-158
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-139

### Title

Incremental Receipt Of Large Blobs

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive large blobs as a distinct transfer stage.

### Rationale

Permitting incremental receipt of large blobs as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-159
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-140

### Title

Incremental Receipt Of Later Commits

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive commits created after earlier transfer stages as a later transfer stage.

### Rationale

Permitting incremental receipt of later commits as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-160
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-141

### Title

Incremental Receipt Of Final Cutover Delta

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive a final cutover delta as the final transfer stage.

### Rationale

Permitting incremental receipt of final cutover delta as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-161
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-142

### Title

Incremental-transfer Integrity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Incremental transfer **MUST** preserve the integrity of transferred migration content.

### Rationale

Integrity across stages prevents incremental transfer from producing a corrupted aggregate migration state.

### Source

- REM-06-162
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-143

### Title

Incremental-transfer Ordering

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Incremental transfer **MUST** preserve required ordering across transfer stages and commits.

### Rationale

Required ordering preserves commit history and deterministic reconstruction across independently transferred stages.

### Source

- REM-06-163
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-144

### Title

Incomplete Data Must Not Be Served As Completed Migration

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** serve incomplete migration data as though migration were finished.

### Rationale

Incomplete staged data cannot be represented as a completed migration because doing so would misstate availability and authority.

### Source

- REM-06-164
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-145

### Title

Permitted Blob-transfer Methods

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Blobs **MAY** be migrated through direct provider-to-provider transfer, Controller download and upload, temporary signed transfer URLs, shared content-addressed storage, deferred background transfer, verified remote references or another protocol-compatible method preserving equivalent integrity.

### Rationale

Multiple interoperable transfer mechanisms allow deployment flexibility while retaining equivalent integrity.

### Source

- REM-06-165
- `design-notes/06-migration-and-portability-model.md`, Section 22

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-146

### Title

Transferred Blobs Require Content-hash Verification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every transferred blob **MUST** be checked against its content hash.

### Rationale

Content-hash verification establishes blob identity independently of filenames, URLs or transport.

### Source

- REM-06-166
- `design-notes/06-migration-and-portability-model.md`, Section 22

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-147

### Title

Matching Filename Is Insufficient Verification

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A matching filename **MUST NOT** be treated as sufficient verification of a transferred blob.

### Rationale

A filename is mutable metadata and cannot prove content identity.

### Source

- REM-06-167
- `design-notes/06-migration-and-portability-model.md`, Section 22

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-148

### Title

Matching File Size Is Insufficient Verification

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A matching file size **MUST NOT** be treated as sufficient verification of a transferred blob.

### Rationale

File size alone cannot detect substitution or same-length corruption.

### Source

- REM-06-168
- `design-notes/06-migration-and-portability-model.md`, Section 22

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-149

### Title

Conditional Activation Before All Non-essential Blobs Are Local

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

For a very large repository, the Destination Provider **MAY** activate before every non-essential blob is locally copied only when all safeguards in `REL-MIG-150` through `REL-MIG-155` are satisfied.

### Rationale

Early activation can reduce delay for very large repositories only when every deferred-content safeguard remains enforceable.

### Source

- REM-06-169
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-150

### Title

Records Remain Valid During Deferred Transfer

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If activation precedes local copying of non-essential blobs, repository records **MUST** remain valid.

### Rationale

Valid repository records preserve reference and structural continuity while non-essential blob copying continues.

### Source

- REM-06-170
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-151

### Title

Unavailable Blobs Are Clearly Identified

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If activation precedes local copying of non-essential blobs, every unavailable blob **MUST** be clearly identified.

### Rationale

Clear identification prevents unavailable content from being mistaken for available migrated content.

### Source

- REM-06-171
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-152

### Title

Temporary Source Service For Deferred Blobs

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If activation precedes local copying of non-essential blobs, the Source Provider **MUST** continue serving the unavailable blobs temporarily.

### Rationale

Temporary Source Provider service preserves access while the authorised background transfer completes.

### Source

- REM-06-172
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-153

### Title

Verified Transfer Plan For Each Deferred Blob

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If activation precedes local copying of non-essential blobs, each deferred blob **MUST** have a verified transfer plan.

### Rationale

A verified plan prevents deferred blobs from becoming untracked or permanently stranded.

### Source

- REM-06-173
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-154

### Title

User Informed Of Deferred Transfer

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If activation precedes local copying of non-essential blobs, the user **MUST** be informed of the deferred transfer state.

### Rationale

The user must know that activation occurred before all non-essential content became local.

### Source

- REM-06-174
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-155

### Title

Deferred Migration Cannot Remain Silently Incomplete Indefinitely

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A migration using deferred blob transfer **MUST NOT** silently remain incomplete indefinitely.

### Rationale

A migration cannot use background transfer as a silent permanent incomplete state.

### Source

- REM-06-175
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-156

### Title

Protocol Definition Of Pre-activation Assets

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** define which assets must be available before activation.

### Rationale

A protocol-defined activation threshold makes early activation predictable and testable across implementations.

### Source

- REM-06-176
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

# 4. Consolidation and Traceability Record

No normative consolidation is performed. Each REM entry maps one-to-one to a catalogue identifier.

The conditional permission in `REL-MIG-149` is inseparable from the six safeguards in `REL-MIG-150` through `REL-MIG-155`. Implementations cannot claim the early-activation permission while omitting any applicable safeguard.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-154`–`REM-06-176`.
- All 23 requirements are represented.
- Section 24 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-133`.
- Current range: `REL-MIG-134`–`REL-MIG-156`.
- Numbering is continuous and unique.

### Normative-strength verification

- Incremental migration retains `SHOULD`.
- Staged receipt and transfer methods retain `MAY`.
- Integrity, ordering and deferred-transfer safeguards retain `MUST` or `MUST NOT`.
- Early activation remains conditional on every listed safeguard.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section.

---

# Editorial Review Notes

Part 8 permits scalable staged transfer without allowing partial data, deferred blobs or transport metadata to masquerade as a complete and verified migration.

This part is ready for founder review and later canonical assembly.

<!-- Part 9 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 9 — Blob Identity and Destination Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines storage-independent blob identity and the verification checks the Destination Provider must complete before activation.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 24–25 and verified REM-06 entries `REM-06-177` through `REM-06-193`.

The content-addressed blob identifier is retained as a non-normative example. Section 26 and later verification-report requirements are deferred.

---

# 3. Requirements

---

## REL-MIG-157

### Title

Permanent Blob Identity Is Storage-URL Independent

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A blob’s permanent identity **MUST NOT** depend on its current storage URL.

### Rationale

Storage-URL independence allows blob identity and record references to survive Provider and storage-location changes.

### Source

- REM-06-177
- `design-notes/06-migration-and-portability-model.md`, Section 24

### Related Invariants

- CI-03
- CI-05
- CI-10
- AI-04

---

## REL-MIG-158

### Title

Destination May Change Blob-serving URL Without Changing References

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** serve a permanently identified blob from a new URL without changing records that reference that blob.

### Rationale

A new serving URL can improve locality or Provider independence without rewriting stable record references.

### Source

- REM-06-179
- `design-notes/06-migration-and-portability-model.md`, Section 24

### Related Invariants

- CI-03
- CI-05
- CI-10
- AI-04

---

## REL-MIG-159

### Title

Temporary Source URLs Should Not Become Canonical Identifiers

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Temporary Source Provider URLs **SHOULD NOT** become permanent canonical blob identifiers.

### Rationale

Temporary transport locations must not become permanent identifiers that recreate Source Provider dependence.

### Source

- REM-06-180
- `design-notes/06-migration-and-portability-model.md`, Section 24

### Related Invariants

- CI-03
- CI-05
- CI-10
- AI-04

---

## REL-MIG-160

### Title

Verify Relay Identifier Consistency

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify Relay Identifier consistency.

### Rationale

Verifying relay identifier consistency establishes a required part of destination confidence before activation.

### Source

- REM-06-181
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-161

### Title

Verify Repository Identifier Consistency

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify Repository Identifier consistency.

### Rationale

Verifying repository identifier consistency establishes a required part of destination confidence before activation.

### Source

- REM-06-182
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-162

### Title

Verify Identity Document Chain

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify the Identity Document chain.

### Rationale

Verifying identity document chain establishes a required part of destination confidence before activation.

### Source

- REM-06-183
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-01
- CI-02
- CI-08
- AI-04

---

## REL-MIG-163

### Title

Verify Commit Signatures

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify commit signatures.

### Rationale

Verifying commit signatures establishes a required part of destination confidence before activation.

### Source

- REM-06-184
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-02

---

## REL-MIG-164

### Title

Verify Commit Ordering

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify commit ordering.

### Rationale

Verifying commit ordering establishes a required part of destination confidence before activation.

### Source

- REM-06-185
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-02

---

## REL-MIG-165

### Title

Verify Repository Head

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify the Repository Head.

### Rationale

Verifying repository head establishes a required part of destination confidence before activation.

### Source

- REM-06-186
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-02

---

## REL-MIG-166

### Title

Verify Record Hashes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify record hashes.

### Rationale

Verifying record hashes establishes a required part of destination confidence before activation.

### Source

- REM-06-187
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-167

### Title

Verify Record Schemas

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify record schemas.

### Rationale

Verifying record schemas establishes a required part of destination confidence before activation.

### Source

- REM-06-188
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-09
- CI-10
- AI-04

---

## REL-MIG-168

### Title

Verify Tombstones

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify tombstones.

### Rationale

Verifying tombstones establishes a required part of destination confidence before activation.

### Source

- REM-06-189
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-09
- CI-10
- AI-04

---

## REL-MIG-169

### Title

Verify Blob Hashes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify blob hashes.

### Rationale

Verifying blob hashes establishes a required part of destination confidence before activation.

### Source

- REM-06-190
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-170

### Title

Verify Export Integrity Root

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify the export integrity root.

### Rationale

Verifying export integrity root establishes a required part of destination confidence before activation.

### Source

- REM-06-191
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-171

### Title

Verify Migration Authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify migration authority.

### Rationale

Verifying migration authority establishes a required part of destination confidence before activation.

### Source

- REM-06-192
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-172

### Title

Unverifiable Repository Must Not Activate

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** activate a repository it cannot verify.

### Rationale

Activation without successful verification would convert untrusted imported state into operational authority.

### Source

- REM-06-193
- `design-notes/06-migration-and-portability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-10
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-178 — Content-addressed blob identifier

The example `blob:sha256:...` notation remains **non-normative**. It generates no `REL-MIG` identifier and does not prescribe a final blob-identifier syntax.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-177`–`REM-06-193`.
- All 17 REM entries are represented or explicitly accounted for.
- Section 26 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-156`.
- Current range: `REL-MIG-157`–`REL-MIG-172`.
- The 16 identifiers are continuous and unique.

### Normative-strength verification

- URL-independent blob identity retains `MUST NOT`.
- Destination URL change remains `MAY`.
- Temporary canonical identifiers retain `SHOULD NOT`.
- Every destination verification check remains `MUST`.
- Activation of an unverifiable repository remains `MUST NOT`.
- Example syntax remains non-normative.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section.

---

# Editorial Review Notes

Part 9 keeps blob references stable across storage changes and makes Destination Provider activation conditional on verification of identity, history, records, blobs, authority and the export integrity root.

This part is ready for founder review and later canonical assembly.

<!-- Part 10 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 10 — Verification Reports, Failure Handling and Final Synchronisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines destination verification reporting, mandatory responses to verification failures, explicit remediation controls and the final synchronisation required before activation.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 26–28 and verified REM-06 entries `REM-06-194` through `REM-06-213`.

The verification-report JSON and controlled-state labels remain non-normative. Sections 29–30 cutover-mode requirements are deferred to Part 11.

---

# 3. Requirements

---

## REL-MIG-173

### Title

Signed Verification Report

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Destination Provider **SHOULD** produce a signed verification report.

### Rationale

A signed report gives the Controller and later auditors attributable evidence of destination verification.

### Source

- REM-06-194
- `design-notes/06-migration-and-portability-model.md`, Section 26

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-174

### Title

Human-readable Verification Summary Before Activation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Controller **SHOULD** be able to inspect a human-readable verification summary before activation.

### Rationale

A human-readable summary makes technical verification results inspectable before the high-authority activation decision.

### Source

- REM-06-196
- `design-notes/06-migration-and-portability-model.md`, Section 26

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-175

### Title

Missing Commits Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects missing commits.

### Rationale

Detection of missing commits prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-197
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-176

### Title

Invalid Signatures Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects invalid signatures.

### Rationale

Detection of invalid signatures prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-198
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-177

### Title

Mismatched Repository Identifiers Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects mismatched Repository Identifiers.

### Rationale

Detection of mismatched repository identifiers prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-199
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-178

### Title

Altered Records Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects altered records.

### Rationale

Detection of altered records prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-200
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-179

### Title

Missing Tombstones Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects missing tombstones.

### Rationale

Detection of missing tombstones prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-201
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-180

### Title

Blob Hash Mismatches Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects blob hash mismatches.

### Rationale

Detection of blob hash mismatches prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-202
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-181

### Title

Falsely Complete Export Triggers Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects an incomplete export represented as complete.

### Rationale

Detection of falsely complete export triggers pause or failure prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-203
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-182

### Title

Unsupported Encryption Triggers Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects unsupported encryption that prevents required preservation, verification or operation.

### Rationale

Detection of unsupported encryption triggers pause or failure prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-204
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-183

### Title

Conflicting Repository Histories Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects conflicting repository histories.

### Rationale

Detection of conflicting repository histories prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-205
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-184

### Title

Invalid Data Must Not Be Silently Repaired

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** silently repair invalid data.

### Rationale

Silent repair would conceal deviation from the exported state and destroy traceability of any corrective transformation.

### Source

- REM-06-206
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-185

### Title

Invalid Data Must Not Be Silently Omitted

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** omit invalid data unless the omission has explicit approval and is documented through a recorded remediation process.

### Rationale

Omission requires explicit approval and a recorded process so that data loss cannot be hidden as successful migration.

### Source

- REM-06-207
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-186

### Title

Destination Receives All Valid Post-snapshot Commits

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Before cutover, the Destination Provider **MUST** receive every valid commit created after the Migration Snapshot.

### Rationale

All valid post-snapshot commits must reach the destination before cutover can represent the final repository state.

### Source

- REM-06-208
- `design-notes/06-migration-and-portability-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-187

### Title

Source Enters A Controlled State

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

After post-snapshot commits have been prepared for final synchronisation, the Source Provider **SHOULD** enter a controlled state that prevents conflicting canonical writes.

### Rationale

A controlled Source Provider state prevents new canonical writes from racing the agreed final synchronisation.

### Source

- REM-06-209
- `design-notes/06-migration-and-portability-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-188

### Title

Final Delta Transfer

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The final migration delta **MUST** be transferred to the Destination Provider.

### Rationale

Transferring the final delta closes the state gap after the initial Migration Snapshot.

### Source

- REM-06-211
- `design-notes/06-migration-and-portability-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-189

### Title

Final Delta Verification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The final migration delta **MUST** be verified before activation.

### Rationale

Verification of that delta prevents untrusted final changes from entering the activated repository.

### Source

- REM-06-212
- `design-notes/06-migration-and-portability-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-190

### Title

Final Repository Head Agreement

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Source Provider and Destination Provider **MUST** agree on the same final Repository Head before activation.

### Rationale

A common final Repository Head establishes that both Providers agree on the exact cutover state.

### Source

- REM-06-213
- `design-notes/06-migration-and-portability-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-195 — Verification-report JSON

The example report structure remains **non-normative** and generates no `REL-MIG` identifier.

## REM-06-210 — Controlled-state labels

The labels `migration-freeze` and `read-only` remain **non-normative examples**. Implementations may use other clear state labels while satisfying `REL-MIG-187`.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-194`–`REM-06-213`.
- All twenty REM entries are represented or explicitly accounted for.
- Section 29 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-172`.
- Current range: `REL-MIG-173`–`REL-MIG-190`.
- The 18 identifiers are continuous and unique.

### Normative-strength verification

- Report production and human-readable inspection retain `SHOULD`.
- Every listed verification failure retains mandatory pause-or-fail behaviour.
- Silent repair and unapproved omission retain `MUST NOT`.
- Final delta and Repository Head agreement remain mandatory.
- Examples generate no normative requirement.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section.

---

# Editorial Review Notes

Part 10 makes activation contingent on attributable verification, visible failure handling and agreement on one final Repository Head after the complete migration delta has been transferred.

This part is ready for founder review and later canonical assembly.

<!-- Part 11 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 11 — Write Freeze and Zero-Downtime Cutover

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines final-cutover write-freeze behaviour and the provisional Relay v0.1 treatment of zero-downtime migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 29–30 and verified REM-06 entries `REM-06-214` through `REM-06-224`.

The zero-downtime method list remains non-normative. Both v0.1 and first-reference-implementation decisions retain explicit provisional status.

---

# 3. Requirements

---

## REL-MIG-191

### Title

Short Write Freeze May Be Required

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A short write freeze **MAY** be required during final cutover.

### Rationale

A brief freeze can create a precise final cutover boundary when concurrent write coordination is unavailable.

### Source

- REM-06-214
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-192

### Title

Reads May Continue During Freeze

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** continue reading during a final-cutover write freeze.

### Rationale

Continued reads reduce service disruption without introducing competing canonical writes.

### Source

- REM-06-215
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-193

### Title

New Writes May Be Queued

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

New writes **MAY** be queued during a final-cutover write freeze.

### Rationale

Queuing writes preserves user intent for later authorised application after cutover.

### Source

- REM-06-216
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-194

### Title

New Writes May Be Temporarily Rejected

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

New writes **MAY** be temporarily rejected during a final-cutover write freeze.

### Rationale

Temporary rejection is safer than accepting writes whose canonical destination cannot be established.

### Source

- REM-06-217
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-195

### Title

Users Informed Of Write Freeze

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Users **MUST** be informed of a final-cutover write freeze.

### Rationale

Users must know when write behaviour is restricted during the authority transition.

### Source

- REM-06-218
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-196

### Title

Write-freeze Duration Minimised

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The duration of a final-cutover write freeze **SHOULD** be minimised.

### Rationale

Minimising the freeze limits disruption while retaining a controlled cutover boundary.

### Source

- REM-06-219
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-197

### Title

Queued Writes Cannot Be Accepted Independently By Both Providers

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A queued write **MUST NOT** be accepted independently as canonical by both the Source Provider and Destination Provider.

### Rationale

Independent acceptance by both Providers would create competing canonical histories.

### Source

- REM-06-220
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-198

### Title

Optional Zero-downtime Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An advanced implementation **MAY** support zero-downtime migration.

### Rationale

Advanced implementations may remove downtime where they can preserve every authority and integrity invariant.

### Source

- REM-06-221
- `design-notes/06-migration-and-portability-model.md`, Section 30

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-199

### Title

V0.1 Should Not Require Zero Downtime

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **SHOULD NOT**

### Statement

**PROVISIONAL v0.1:** Relay v0.1 **SHOULD NOT** require zero-downtime migration.

### Rationale

The provisional v0.1 baseline avoids making complex dual-provider coordination a conformance prerequisite.

### Source

- REM-06-223
- `design-notes/06-migration-and-portability-model.md`, Section 30

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-200

### Title

Brief Controlled Freeze Permitted In First Reference Implementation

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** the first reference implementation **MAY** use a brief, controlled write freeze during migration cutover.

### Rationale

A brief controlled freeze provides a bounded first-reference cutover mechanism while zero-downtime coordination remains optional.

### Source

- REM-06-224
- `design-notes/06-migration-and-portability-model.md`, Section 30

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Non-Normative and Provisional Accounting

## REM-06-222 — Zero-downtime methods

Dual delivery, forwarded writes, shadow replication, temporary routing authority and migration coordination remain **non-normative examples**. They generate no catalogue identifier.

## Provisional requirements

- `REL-MIG-199` preserves the provisional decision that Relay v0.1 **SHOULD NOT** require zero downtime.
- `REL-MIG-200` preserves the provisional permission for a brief controlled write freeze in the first reference implementation.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-214`–`REM-06-224`.
- All eleven entries are represented or explicitly accounted for.
- Section 31 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-190`.
- Current range: `REL-MIG-191`–`REL-MIG-200`.
- The ten identifiers are continuous and unique.

### Normative-strength verification

- Freeze, read, queue, rejection and zero-downtime capabilities retain `MAY`.
- User notification remains mandatory.
- Freeze minimisation retains `SHOULD`.
- Dual canonical acceptance retains `MUST NOT`.
- Provisional markers remain explicit.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example methods remain outside normative numbering.

---

# Editorial Review Notes

Part 11 allows a bounded write freeze while prohibiting competing canonical acceptance, and leaves zero-downtime migration as an optional advanced capability rather than a v0.1 requirement.

This part is ready for founder review and later canonical assembly.

<!-- Part 12 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 12 — Activation and Resolution Cutover

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines activation authority, activation preconditions, Identity Document cutover and post-activation resolution behaviour.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 31–33 and verified REM-06 entries `REM-06-225` through `REM-06-241`.

The illustrative updated Identity Document remains non-normative and does not establish final field names or a complete schema.

---

# 3. Requirements

---

## REL-MIG-201

### Title

Activation Establishes Destination Operational Authority

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** treat activation as the high-authority step that makes the Destination Provider operationally authoritative.

### Rationale

A distinct high-authority step establishes an auditable boundary between source and destination operational authority.

### Source

- REM-06-225
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-202

### Title

Verified Import Before Activation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require a verified import.

### Rationale

Verifying the imported state before cutover reduces the risk that operational authority moves to incomplete or corrupted state.

### Source

- REM-06-226
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-203

### Title

Final Repository Head Agreement Before Activation

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require agreement on the final Repository Head.

### Rationale

Agreement on the final head fixes the canonical history boundary transferred at activation.

### Source

- REM-06-227
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-204

### Title

Destination Readiness Before Activation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require confirmed Destination Provider readiness.

### Rationale

Confirmed readiness reduces the risk of making an unavailable destination operationally authoritative.

### Source

- REM-06-228
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-205

### Title

Controller Approval Before Activation

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require Controller approval.

### Rationale

Controller approval binds the operational authority change to the identity's governing authority.

### Source

- REM-06-229
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-01
- AI-01
- AI-04

---

## REL-MIG-206

### Title

Updated Identity Document Before Activation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require an updated Identity Document.

### Rationale

Preparing the authoritative discovery document before activation supports immediate resolution to destination services.

### Source

- REM-06-230
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-207

### Title

Updated Service Locations Before Activation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require updated service locations.

### Rationale

Current service locations allow relying parties to route operations to the newly authoritative destination.

### Source

- REM-06-231
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-208

### Title

Destination Acknowledgement Before Activation

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require Destination Provider acknowledgement.

### Rationale

Destination acknowledgement provides evidence that the destination accepts the authority and service obligations created by activation.

### Source

- REM-06-232
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-03
- AI-01
- AI-04

---

## REL-MIG-209

### Title

Signed Activation Event

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

The activation event **SHOULD** be signed.

### Rationale

A signature makes the high-authority cutover attributable and verifiable.

### Source

- REM-06-233
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-210

### Title

Historically Traceable Activation Event

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

The activation event **SHOULD** be historically traceable.

### Rationale

Historical traceability preserves evidence of when and how destination authority became effective.

### Source

- REM-06-234
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-211

### Title

Identity Document Points To Destination

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The Identity Document **MUST** be updated to point to the Destination Provider.

### Rationale

Authoritative identity resolution must route clients to the provider that holds operational authority after activation.

### Source

- REM-06-235
- `design-notes/06-migration-and-portability-model.md`, Section 32

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-212

### Title

Relay Identifier Remains Unchanged

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Identifier **MUST** remain unchanged during activation and Identity Document update.

### Rationale

Stable identity across provider movement is the foundation of provider-independent continuity.

### Source

- REM-06-237
- `design-notes/06-migration-and-portability-model.md`, Section 32

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-213

### Title

Resolution Returns Destination Service Locations

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

After activation, identity resolution **MUST** return the Destination Provider's current service locations.

### Rationale

Post-activation resolution must reflect the active provider so applications can reach the authoritative services.

### Source

- REM-06-238
- `design-notes/06-migration-and-portability-model.md`, Section 33

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-214

### Title

Applications Rediscover Providers Through Identity Resolution

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** discover the current provider through identity resolution rather than permanently storing the former repository URL.

### Rationale

Resolution-based discovery preserves provider portability and prevents a former location from becoming permanent application state.

### Source

- REM-06-239
- `design-notes/06-migration-and-portability-model.md`, Section 33

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-215

### Title

Temporary Caches May Retain Former Locations

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Temporary caches **MAY** continue to hold former service locations during migration transition.

### Rationale

The permission recognises bounded propagation delay without treating stale locations as authoritative.

### Source

- REM-06-240
- `design-notes/06-migration-and-portability-model.md`, Section 33

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-216

### Title

Transitional Redirection May Be Required

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Transitional redirection **MAY** be required while cached former service locations remain in use.

### Rationale

Temporary redirection can bridge cache propagation while authoritative discovery moves to destination locations.

### Source

- REM-06-241
- `design-notes/06-migration-and-portability-model.md`, Section 33

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-236 — Updated Identity Document JSON

The illustrated updated Identity Document is a **non-normative example**. It may show destination repository, authorisation and event services, the previous document hash, a migration reference and a signature, but it establishes neither final field names nor a complete Identity Document schema and generates no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-225`–`REM-06-241`.
- All seventeen entries are represented or explicitly accounted for.
- Section 34 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-200`.
- Current range: `REL-MIG-201`–`REL-MIG-216`.
- The sixteen identifiers are continuous and unique.

### Normative-strength verification

- Activation authority and mandatory Identity Document, identifier and resolution effects retain `MUST`.
- Activation prerequisites, evidence and application discovery retain `SHOULD`.
- Cache and redirection transition possibilities retain `MAY`.
- The Identity Document example remains explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The illustrative object remains outside normative numbering.

---

# Editorial Review Notes

Part 12 establishes activation as the destination-authority boundary, preserves the Relay Identifier while service locations move, and makes identity resolution the basis for application rediscovery.

This part is ready for founder review and later canonical assembly.

<!-- Part 13 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 13 — Source Redirect and Application Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the bounded role of a source-provider redirect and the application discovery, verification and authorisation steps that support safe continuity after migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 34–35 and verified REM-06 entries `REM-06-242` through `REM-06-253`.

The illustrative migration-response object remains non-normative and does not establish final response fields or serialisation.

---

# 3. Requirements

---

## REL-MIG-217

### Title

Signed Source Migration Response

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

After migration, the Source Provider **MAY** expose a signed migration response.

### Rationale

A signed response can help clients using a former location discover the migration without granting the source continuing identity authority.

### Source

- REM-06-242
- `design-notes/06-migration-and-portability-model.md`, Section 34

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-218

### Title

Source Redirect Is A Transition Aid

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A source migration redirect **MUST** be treated as a transition aid rather than as a transfer of permanent identity authority to the Source Provider.

### Rationale

The source may help bridge stale routing, but authoritative continuity must remain grounded in the Relay Identity and its current resolution state.

### Source

- REM-06-244
- `design-notes/06-migration-and-portability-model.md`, Section 34

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-219

### Title

Redirect Cannot Be Permanent Continuity Foundation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A source migration redirect **MUST NOT** become the permanent foundation of identity continuity.

### Rationale

Permanent reliance on the former provider would defeat provider independence and make identity continuity depend on source cooperation.

### Source

- REM-06-245
- `design-notes/06-migration-and-portability-model.md`, Section 34

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-220

### Title

Resolve Identity Before Beginning Or Renewing Access

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** resolve the Relay Identity before beginning or renewing access.

### Rationale

Fresh resolution lets applications discover provider movement before relying on stored service locations or credentials.

### Source

- REM-06-246
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-221

### Title

Detect Provider Change

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

After migration, an application **SHOULD** detect the provider change.

### Rationale

Detecting the change allows the application to re-establish trusted discovery and authorisation state for the destination.

### Source

- REM-06-247
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-222

### Title

Verify New Identity Document

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After migration, an application **SHOULD** verify the new Identity Document.

### Rationale

Verification prevents an application from trusting unauthenticated destination service information.

### Source

- REM-06-248
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-223

### Title

Locate New Authorisation Service

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

After migration, an application **SHOULD** locate the new authorisation service.

### Rationale

The destination authorisation service is the appropriate endpoint for validating continuing authority and issuing destination credentials.

### Source

- REM-06-249
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-224

### Title

Validate Continuing Permission Grant

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After migration, an application **SHOULD** validate whether its Permission Grant remains active.

### Rationale

Migration must not cause an application to assume that previously granted authority remains effective without validation.

### Source

- REM-06-250
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-225

### Title

Obtain Destination-issued Token

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After migration, an application **SHOULD** obtain a Destination Provider-issued token before resuming provider-authorised operations.

### Rationale

A destination-issued token binds resumed operations to credentials recognised by the newly authoritative provider.

### Source

- REM-06-251
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-226

### Title

Resume Access Through Destination Provider

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

After completing the required migration-discovery and authorisation steps, an application **SHOULD** resume authorised access through the Destination Provider.

### Rationale

Resumption after discovery and authorisation checks supports continuity without bypassing destination authority.

### Source

- REM-06-252
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-227

### Title

Avoid Manual Reconnection Where Safe Continuity Is Possible

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

The user **SHOULD NOT** be required to reconnect every compatible application manually where safe continuity is possible.

### Rationale

Automatic continuity reduces migration burden, while the safety qualification prevents convenience from overriding identity and authorisation verification.

### Source

- REM-06-253
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-243 — Migration-response JSON

The illustrated signed migration response is a **non-normative example**. It may report moved status, identity, destination, effective time, a new Identity Document reference and a signature, but it establishes neither final response fields nor serialisation and generates no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-242`–`REM-06-253`.
- All twelve entries are represented or explicitly accounted for.
- Section 36 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-216`.
- Current range: `REL-MIG-217`–`REL-MIG-227`.
- The eleven identifiers are continuous and unique.

### Normative-strength verification

- The optional signed response retains `MAY`.
- Redirect transition semantics retain `MUST` and the permanent-foundation prohibition retains `MUST NOT`.
- Application discovery, verification, authorisation and resumption steps retain `SHOULD`.
- Manual reconnection avoidance retains `SHOULD NOT` and the qualification “where safe continuity is possible”.
- The migration-response object remains explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The illustrative response remains outside normative numbering.

---

# Editorial Review Notes

Part 13 allows a signed source response only as a transition aid, prevents source redirection from becoming permanent continuity authority, and requires applications to rediscover and revalidate before safely resuming destination access.

This part is ready for founder review and later canonical assembly.

<!-- Part 14 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 14 — Grant and Credential Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines provider-independent Permission Grant continuity, qualified re-authorisation disclosure and post-activation credential transition.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 36–38 and verified REM-06 entries `REM-06-254` through `REM-06-268`.

The re-authorisation cases remain non-normative examples and do not form an exhaustive or automatically mandatory list.

---

# 3. Requirements

---

## REL-MIG-228

### Title

Provider-independent Permission Grants Where Possible

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Permission Grants **SHOULD** be conceptually provider-independent where possible.

### Rationale

Conceptual provider independence supports continuity of delegated authority without making a grant the property of one hosting provider.

### Source

- REM-06-254
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-229

### Title

Permission Grant Issued By Relay Identity

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

A Permission Grant **SHOULD** be issued by the Relay Identity.

### Rationale

Identity issuance grounds delegated authority in the continuing Relay Identity rather than in transient provider tenancy.

### Source

- REM-06-255
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-01
- CI-04
- AI-01

---

## REL-MIG-230

### Title

Permission Grant Not Owned Solely By Source Provider

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

A Permission Grant **SHOULD NOT** be owned solely by the Source Provider.

### Rationale

Sole provider ownership would make continuing delegated authority dependent on the provider being left.

### Source

- REM-06-256
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-01
- CI-04
- AI-04

---

## REL-MIG-231

### Title

Provider-specific Tokens Must Not Be Copied

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

Provider-specific access tokens **MUST NOT** simply be copied to the Destination Provider.

### Rationale

Tokens bound to source-provider validation and security context are not destination credentials.

### Source

- REM-06-257
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-232

### Title

Destination Verifies Continuing Permission Grant

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Destination Provider **SHOULD** verify a continuing Permission Grant before relying on it.

### Rationale

Destination verification prevents migrated access from being authorised solely on an unverified source assertion.

### Source

- REM-06-258
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-233

### Title

Destination Issues New Credentials

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After verifying a continuing Permission Grant, the Destination Provider **SHOULD** issue new destination-specific credentials.

### Rationale

New credentials bind continuing delegated authority to the destination's validation and enforcement context.

### Source

- REM-06-259
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-234

### Title

Permission Grant May Require Renewed Approval

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Permission Grant **MAY** require renewed approval after migration.

### Rationale

Some grants cannot safely continue when their protection, service support or security-policy context changes.

### Source

- REM-06-260
- `design-notes/06-migration-and-portability-model.md`, Section 37

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-235

### Title

Identify Re-authorisation Before Cutover Where Possible

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The migration interface **MUST** identify Permission Grants requiring renewed approval before cutover where possible.

### Rationale

Advance disclosure lets the Controller understand continuity gaps and complete required approvals without avoidable post-cutover surprise.

### Source

- REM-06-262
- `design-notes/06-migration-and-portability-model.md`, Section 37

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-236

### Title

Source Access Tokens Stop New Actions After Activation

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After activation, Source Provider access tokens **SHOULD** stop authorising new actions.

### Rationale

Source tokens should not continue exercising operational authority after that authority moves to the destination.

### Source

- REM-06-263
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-04
- CI-07
- AI-04

---

## REL-MIG-237

### Title

Source Refresh Tokens Invalidated After Activation

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After activation, Source Provider refresh tokens **SHOULD** be invalidated.

### Rationale

Invalidating refresh credentials prevents indefinite renewal of source-provider authority after cutover.

### Source

- REM-06-264
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-238

### Title

Delegated Keys Revalidated Or Replaced

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After activation, delegated keys **SHOULD** be revalidated or replaced.

### Rationale

Revalidation or replacement ensures delegated keys remain legitimate in the destination authority context.

### Source

- REM-06-265
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-239

### Title

New Tokens Issued Only By Destination Provider

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

After activation, new provider-specific access tokens **SHOULD** be issued only by the Destination Provider.

### Rationale

Exclusive destination issuance aligns new provider credentials with post-activation operational authority.

### Source

- REM-06-266
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-04
- CI-07
- AI-04

---

## REL-MIG-240

### Title

Temporary Read-only Transition Period

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A temporary transition period **MAY** permit read-only access through the Source Provider.

### Rationale

Bounded read-only access can support continuity without allowing the source to extend canonical write authority.

### Source

- REM-06-267
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-241

### Title

Transition Period Cannot Permit Competing Canonical Writes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A temporary transition period **MUST NOT** permit competing canonical writes through the Source Provider and Destination Provider.

### Rationale

Competing canonical writes would split repository history across providers after the authority boundary.

### Source

- REM-06-268
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-261 — Re-authorisation cases

Private encrypted records, provider-specific services, high-authority permissions, applications unsupported by the destination, grants tied to a Source Provider key and grants affected by changed security policy remain **non-normative examples**. They are neither exhaustive nor automatically mandatory re-authorisation cases and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-254`–`REM-06-268`.
- All fifteen entries are represented or explicitly accounted for.
- Section 39 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-227`.
- Current range: `REL-MIG-228`–`REL-MIG-241`.
- The fourteen identifiers are continuous and unique.

### Normative-strength verification

- Grant design, verification, credential issuance and post-activation transitions retain `SHOULD` or `SHOULD NOT`.
- Provider-specific token copying and competing canonical writes retain `MUST NOT`.
- Qualified renewed approval and read-only transition retain `MAY`.
- Re-authorisation disclosure retains `MUST` and “where possible”.
- Illustrative re-authorisation cases remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example cases remain outside normative numbering.

---

# Editorial Review Notes

Part 14 keeps grants conceptually identity-issued while replacing provider-specific credentials, discloses required re-authorisation where feasible, and prevents source credentials or transition access from creating post-activation competing writes.

This part is ready for founder review and later canonical assembly.

<!-- Part 15 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 15 — Event Subscription Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines subscriber notification, historical-event replay treatment and qualified event-cursor continuity across migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 39–40 and verified REM-06 entries `REM-06-269` through `REM-06-274`.

Possible event-transition mechanisms and the illustrated cursor object remain non-normative.

---

# 3. Requirements

---

## REL-MIG-242

### Title

Event Subscribers Informed Of Provider Change

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Applications subscribed to repository events **MUST** be informed of the provider change.

### Rationale

Notification enables subscribers to refresh resolution and re-establish event delivery against the destination.

### Source

- REM-06-269
- `design-notes/06-migration-and-portability-model.md`, Section 39

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-243

### Title

Avoid Replaying Historical Events As New

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Destination Provider **SHOULD** avoid replaying historical repository events as though they were new events.

### Rationale

Distinguishing history from new activity prevents duplicate subscriber effects and false event chronology.

### Source

- REM-06-271
- `design-notes/06-migration-and-portability-model.md`, Section 39

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-244

### Title

Preserve Event Cursor Or Final Marker Where Supported

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Where supported, migration **MAY** preserve an event cursor or final Source Provider event marker.

### Rationale

A preserved position can provide a precise handover boundary without requiring all historical events to appear new.

### Source

- REM-06-272
- `design-notes/06-migration-and-portability-model.md`, Section 40

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-245

### Title

Resume From Correct Repository State

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** use a preserved event cursor or final source marker to resume event processing from the correct repository state.

### Rationale

Cursor-based resumption lets a subscriber continue from the migration boundary while avoiding duplicate treatment of prior history.

### Source

- REM-06-274
- `design-notes/06-migration-and-portability-model.md`, Section 40

### Related Invariants

- CI-03
- CI-07
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-270 — Event-transition mechanisms

A signed migration event, final Source Provider event, identity-resolution refresh, destination subscription renewal and event-cursor handover remain **non-normative examples** of possible mechanisms. They do not establish the final event-transition mechanism and generate no catalogue identifier.

## REM-06-273 — Event-cursor JSON

The illustrated association between a final Source Provider cursor and a Destination Provider starting Repository Head remains a **non-normative example**. It establishes no final field names, cursor syntax or serialisation and generates no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-269`–`REM-06-274`.
- All six entries are represented or explicitly accounted for.
- Section 41 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-241`.
- Current range: `REL-MIG-242`–`REL-MIG-245`.
- The four identifiers are continuous and unique.

### Normative-strength verification

- Subscriber notification retains `MUST`.
- Historical replay treatment retains `SHOULD`.
- Cursor preservation and cursor-based resumption retain qualified `MAY` permissions.
- Mechanism and cursor-object examples remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Both example entries remain outside normative numbering.

---

# Editorial Review Notes

Part 15 requires provider-change notification, prevents historical events from being misrepresented as new, and permits supported cursor handover without standardising a mechanism or wire format prematurely.

This part is ready for founder review and later canonical assembly.

<!-- Part 16 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 16 — Relationship and Record-reference Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines relationship and Record URI continuity when an identity or record changes provider location.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 41–42 and verified REM-06 entries `REM-06-275` through `REM-06-282`.

The follow-target and external Record URI forms remain non-normative examples.

---

# 3. Requirements

---

## REL-MIG-246

### Title

Relationships Survive Migration Automatically

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relationships **SHOULD** survive migration automatically.

### Rationale

Provider movement should not require users or applications to reconstruct relationships that target stable protocol identities.

### Source

- REM-06-275
- `design-notes/06-migration-and-portability-model.md`, Section 41

### Related Invariants

- CI-01
- CI-10
- CI-12

---

## REL-MIG-247

### Title

Relationship Continuity Uses Stable References

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relationship continuity **SHOULD** be anchored to stable Relay Identifiers and Record URIs rather than provider locations.

### Rationale

Stable protocol references allow relationships to remain meaningful when physical hosting changes.

### Source

- REM-06-276
- `design-notes/06-migration-and-portability-model.md`, Section 41

### Related Invariants

- CI-01
- CI-10
- AI-04

---

## REL-MIG-248

### Title

Provider Change Does Not Change Relationship Target

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A provider change **MUST NOT**, by itself, change the Relay Identity targeted by an existing relationship.

### Rationale

The target is the stable Relay Identity, not the provider currently hosting it.

### Source

- REM-06-278
- `design-notes/06-migration-and-portability-model.md`, Section 41

### Related Invariants

- CI-01
- CI-10
- AI-04

---

## REL-MIG-249

### Title

Provider Change Does Not Require New Relationship Record

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A target identity's provider change **MUST NOT**, by itself, require creation of a new relationship record.

### Rationale

Recreating the relationship would incorrectly bind its existence to provider tenancy rather than stable identity.

### Source

- REM-06-279
- `design-notes/06-migration-and-portability-model.md`, Section 41

### Related Invariants

- CI-01
- CI-10
- CI-12

---

## REL-MIG-250

### Title

Record URI Continues Resolving After Provider Change

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An existing Record URI **MUST** continue resolving after the referenced identity changes providers.

### Rationale

Stable resolution preserves external references and record identity independently of physical hosting.

### Source

- REM-06-281
- `design-notes/06-migration-and-portability-model.md`, Section 42

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-251

### Title

Physical Relocation Does Not Require Referring-record Update

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A referring record **MUST NOT** require updating merely because the referenced record's physical hosting location changed.

### Rationale

Provider-independent references must survive relocation without rewriting otherwise unchanged records.

### Source

- REM-06-282
- `design-notes/06-migration-and-portability-model.md`, Section 42

### Related Invariants

- CI-01
- CI-03
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-277 — Follow relationship

The example follow target `rid:relay:bob` remains a **non-normative example** of a stable relationship target and generates no catalogue identifier.

## REM-06-280 — External Record URI

The illustrated `relay://` external Record URI remains a **non-normative example** and does not establish the final Record URI grammar or generate a catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-275`–`REM-06-282`.
- All eight entries are represented or explicitly accounted for.
- Section 43 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-245`.
- Current range: `REL-MIG-246`–`REL-MIG-251`.
- The six identifiers are continuous and unique.

### Normative-strength verification

- Automatic relationship survival and stable-reference anchoring retain `SHOULD`.
- Target-identity, relationship-record and reference-continuity rules retain `MUST` or `MUST NOT`.
- Both illustrative reference forms remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example entries remain outside normative numbering.

---

# Editorial Review Notes

Part 16 keeps relationships and Record URIs anchored to stable protocol identities, preventing provider relocation from changing targets or forcing record rewrites.

This part is ready for founder review and later canonical assembly.

<!-- Part 17 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 17 — Handle Continuity and Portability

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines handle continuity, provider-specific handle limitations and the identity properties preserved when a destination assigns a new display handle.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 43–44 and verified REM-06 entries `REM-06-283` through `REM-06-293`.

The source's provider-based handle string remains illustrative and establishes no handle format.

---

# 3. Requirements

---

## REL-MIG-252

### Title

Handle May Remain Unchanged

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A handle **MAY** remain unchanged during migration.

### Rationale

Migration need not alter a handle whose naming authority and resolution can continue independently.

### Source

- REM-06-283
- `design-notes/06-migration-and-portability-model.md`, Section 43

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-253

### Title

Independent Handle May Need Only Resolution Update

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Where a handle is controlled independently through a domain or separate naming service, migration **MAY** require only an update to the handle's resolution target.

### Rationale

Independent naming can preserve the visible handle while redirecting resolution to destination services.

### Source

- REM-06-284
- `design-notes/06-migration-and-portability-model.md`, Section 43

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-254

### Title

Provider-based Handle May Cease To Be Usable

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A provider-based handle **MAY** cease to be usable after migration unless the Source Provider supports continued redirection.

### Rationale

A handle within the source provider's naming authority cannot be assumed portable without continuing source support.

### Source

- REM-06-285
- `design-notes/06-migration-and-portability-model.md`, Section 43

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-255

### Title

Relay Identifier Is Authoritative Continuity Anchor

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Identifier **MUST** remain the authoritative continuity anchor when handle availability or resolution changes.

### Rationale

The stable Relay Identifier prevents naming changes from being mistaken for identity changes.

### Source

- REM-06-286
- `design-notes/06-migration-and-portability-model.md`, Section 43

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-256

### Title

Warn Users About Provider-specific Handle Portability

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Users **SHOULD** be warned that provider-specific handles are less portable than independently controlled handles.

### Rationale

The warning supports informed selection of naming arrangements with different portability characteristics.

### Source

- REM-06-287
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-257

### Title

Destination May Assign New Display Handle

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** assign a new display handle during migration.

### Rationale

A destination may need a locally valid display name while preserving the protocol identity and continuity properties.

### Source

- REM-06-288
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-258

### Title

New Handle Preserves Relay Identifier

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If the Destination Provider assigns a new display handle, it **MUST** preserve the Relay Identifier.

### Rationale

A display-name change cannot alter the stable identity that anchors migration continuity.

### Source

- REM-06-289
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-259

### Title

New Handle Preserves Verified External Handles

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If the Destination Provider assigns a new display handle, it **MUST** preserve verified external handles within the migration scope.

### Rationale

Preserving verified external handles retains established naming evidence that remains part of the migrated identity state.

### Source

- REM-06-290
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-260

### Title

New Handle Preserves Historical Handle Metadata

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If the Destination Provider assigns a new display handle, it **MUST** preserve applicable historical handle metadata.

### Rationale

Historical metadata preserves provenance and allows applications to interpret naming changes accurately.

### Source

- REM-06-291
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-261

### Title

New Handle Preserves Repository Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If the Destination Provider assigns a new display handle, it **MUST** preserve repository continuity.

### Rationale

Changing the display handle must not fork or replace the identity's canonical repository history.

### Source

- REM-06-292
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-262

### Title

Changed Visible Handle Is Not Changed Identity

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** treat a changed visible handle as evidence that the Relay Identity has changed.

### Rationale

Applications must use the Relay Identifier, not display-name equality, to determine identity continuity.

### Source

- REM-06-293
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-12
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-285 — Provider-based handle illustration

The source string `alice.provider-a.example` is illustrative only. It establishes no handle format and adds no requirement beyond `REL-MIG-254`.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-283`–`REM-06-293`.
- All eleven entries are represented.
- Section 45 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-251`.
- Current range: `REL-MIG-252`–`REL-MIG-262`.
- The eleven identifiers are continuous and unique.

### Normative-strength verification

- Handle-continuity possibilities retain `MAY`.
- Portability disclosure retains `SHOULD`.
- Relay Identifier and conditional preservation duties retain `MUST`.
- Applications retain `MUST NOT` treat a display-handle change as an identity change.
- The provider-handle string remains illustrative only.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section. The source-format illustration creates no additional identifier.

---

# Editorial Review Notes

Part 17 allows handle changes and provider-specific limitations without weakening Relay Identifier continuity or the identity, handle-history and repository properties preserved at the destination.

This part is ready for founder review and later canonical assembly.

<!-- Part 18 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 18 — Migration Without Source Cooperation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resilience expectations for migration when the Source Provider fails or refuses to cooperate.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 45 and verified REM-06 entries `REM-06-294` through `REM-06-296`.

The listed source-failure cases remain non-normative examples rather than an exhaustive trigger list.

---

# 3. Requirements

---

## REL-MIG-263

### Title

Portability Accounts For Source Failure Or Refusal

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A critical portability system **MUST** account for Source Provider failure or refusal.

### Rationale

Portability cannot depend exclusively on the continued availability and cooperation of the provider being left.

### Source

- REM-06-294
- `design-notes/06-migration-and-portability-model.md`, Section 45

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-264

### Title

Migration From Independent Export Or Replica Where Possible

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** support migration using the most recent independently held export or replica where possible.

### Rationale

An independently held copy provides a recovery path when current source state cannot be exported through provider cooperation.

### Source

- REM-06-296
- `design-notes/06-migration-and-portability-model.md`, Section 45

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-295 — Source-failure cases

Provider closure, insolvency, service outage, malicious lockout, lost infrastructure, refusal to export and legal restriction remain **non-normative examples**. They are not an exhaustive failure taxonomy and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-294`–`REM-06-296`.
- All three entries are represented or explicitly accounted for.
- Section 46 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-262`.
- Current range: `REL-MIG-263`–`REL-MIG-264`.
- The two identifiers are continuous and unique.

### Normative-strength verification

- Critical portability retains the mandatory duty to account for source failure or refusal.
- Independent-copy migration retains `SHOULD` and the qualification “where possible”.
- Failure cases remain explicitly non-normative and non-exhaustive.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The example cases remain outside normative numbering.

---

# Editorial Review Notes

Part 18 prevents source cooperation from becoming a single point of portability failure while retaining the feasibility qualification on recovery from independently held state.

This part is ready for founder review and later canonical assembly.

<!-- Part 19 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 19 — Recovery Export and Backup Provider

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines user-held recovery exports, protection of private recovery content and the authority boundary for independent backup providers.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 46–47 and verified REM-06 entries `REM-06-297` through `REM-06-303`.

Recovery-export storage options remain non-normative alternatives and establish no required provider or architecture.

---

# 3. Requirements

---

## REL-MIG-265

### Title

Periodically Updated User Recovery Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Users **SHOULD** be able to maintain a periodically updated recovery export.

### Rationale

A current user-controlled copy reduces dependence on source-provider availability and cooperation.

### Source

- REM-06-297
- `design-notes/06-migration-and-portability-model.md`, Section 46

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-266

### Title

Private Recovery Export Requires Encryption

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A recovery export **MUST** be encrypted where it contains restricted or private information.

### Rationale

Portability and recovery must not expose protected information in user-held or independently stored copies.

### Source

- REM-06-299
- `design-notes/06-migration-and-portability-model.md`, Section 46

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-267

### Title

Independent Backup-provider Authorisation

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

A user **MAY** authorise an independent backup provider to maintain a continuously updated replica.

### Rationale

User-authorised replication provides a current recovery source without automatically transferring active-provider authority.

### Source

- REM-06-300
- `design-notes/06-migration-and-portability-model.md`, Section 47

### Related Invariants

- CI-03
- CI-12
- AI-01

---

## REL-MIG-268

### Title

Backup Replica Content Within Approved Scope

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An authorised backup provider **MAY** receive repository commits, encrypted blobs, Identity Document history and migration metadata within its approved scope.

### Rationale

The permitted content supports restoration while the scope qualification limits replication to authorised state.

### Source

- REM-06-301
- `design-notes/06-migration-and-portability-model.md`, Section 47

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-MIG-269

### Title

Backup Provider Lacks Automatic Active Authority

**Level:** Authority

**Normative Keyword:** **SHOULD NOT**

### Statement

An independent backup provider **SHOULD NOT** automatically have authority to serve as the active provider.

### Rationale

Possession of a replica is distinct from authority to operate as the identity's active provider.

### Source

- REM-06-302
- `design-notes/06-migration-and-portability-model.md`, Section 47

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-270

### Title

Backup Activation Requires Controller Or Recovery Authority

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Activation of a backup provider **MUST** require Controller or Recovery Authority approval.

### Rationale

Explicit approval prevents replicated state from conferring operational authority by possession alone.

### Source

- REM-06-303
- `design-notes/06-migration-and-portability-model.md`, Section 47

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-298 — Recovery-export storage options

A user device, user-chosen cloud storage, backup provider, encrypted distributed storage and trusted custodians remain **non-normative alternative examples**. They establish no required storage provider or architecture and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-297`–`REM-06-303`.
- All seven entries are represented or explicitly accounted for.
- Section 48 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-264`.
- Current range: `REL-MIG-265`–`REL-MIG-270`.
- The six identifiers are continuous and unique.

### Normative-strength verification

- User recovery-export capability retains `SHOULD`.
- Encryption and backup activation retain `MUST`.
- Backup authorisation and scoped replica content retain `MAY`.
- Lack of automatic active authority retains `SHOULD NOT`.
- Storage alternatives remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Storage examples remain outside normative numbering.

---

# Editorial Review Notes

Part 19 supports independently held recovery state while protecting private content and separating replica possession from active-provider authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 20 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 20 — Emergency Migration and Data-loss Disclosure

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines emergency migration powers, restoration limits and mandatory disclosure where an older or incomplete repository state is restored.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 48–49 and verified REM-06 entries `REM-06-304` through `REM-06-318`.

Emergency powers remain permissions exercised by the Controller or Recovery Authority; they do not relax verification-boundary or data-loss disclosure duties.

---

# 3. Requirements

---

## REL-MIG-271

### Title

Emergency Migration Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** treat a migration as an emergency migration when the Source Provider cannot participate normally.

### Rationale

An explicit lifecycle classification distinguishes recovery without normal source participation from ordinary coordinated migration.

### Source

- REM-06-304
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-272

### Title

Present Recent Verified Repository Copy

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** present a recent verified repository copy.

### Rationale

A verified independent copy provides a candidate recovery state when the source cannot participate.

### Source

- REM-06-305
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- CI-07
- AI-01

---

## REL-MIG-273

### Title

Prove Authority Over Relay Identity

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** prove its authority over the Relay Identity through the defined control or recovery model.

### Rationale

Authority proof permits recovery without treating possession of repository state as sufficient identity authority.

### Source

- REM-06-306
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-01
- AI-01
- AI-04

---

## REL-MIG-274

### Title

Select Emergency Destination Provider

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** select a Destination Provider.

### Rationale

Authorised destination selection creates a recovery target when normal source-provider coordination is unavailable.

### Source

- REM-06-307
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- AI-01
- AI-04

---

## REL-MIG-275

### Title

Restore Repository During Emergency Migration

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** authorise restoration of the repository from a verified copy.

### Rationale

Authorised restoration preserves a verification boundary while enabling recovery from independently held state.

### Source

- REM-06-308
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- CI-07
- AI-01

---

## REL-MIG-276

### Title

Publish New Identity Document During Emergency Migration

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** publish a new Identity Document through an authorised publication path.

### Rationale

Authorised publication allows resolution to move to the emergency destination without relying on the unavailable source.

### Source

- REM-06-309
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-01
- CI-03
- AI-01

---

## REL-MIG-277

### Title

Mark Former Provider Location Unavailable Or Obsolete

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** mark the previous provider location as unavailable or obsolete.

### Rationale

The status marker prevents clients from continuing to treat an unavailable or superseded provider location as current.

### Source

- REM-06-310
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-278

### Title

Emergency Migration May Lose Unreplicated Commits

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Emergency migration **MAY** be unable to restore commits that were never replicated or exported.

### Rationale

The limitation accurately bounds recovery to state available in a verified copy rather than implying reconstruction of unavailable history.

### Source

- REM-06-311
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-279

### Title

State Last Verified Repository Head Restored

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The emergency-migration system **MUST** state the last verified Repository Head restored.

### Rationale

The stated head defines the precise integrity boundary of the recovered repository history.

### Source

- REM-06-312
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-280

### Title

Disclose Last Verified Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Where emergency migration restores an older repository state, the Destination Provider **MUST** disclose the last verified commit restored.

### Rationale

The commit disclosure identifies the exact verified state recovered at the destination.

### Source

- REM-06-313
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-281

### Title

Disclose Last Verified Timestamp

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Where emergency migration restores an older repository state, the Destination Provider **MUST** disclose the last verified timestamp.

### Rationale

The timestamp helps users and applications assess the temporal boundary of recovered state.

### Source

- REM-06-314
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-282

### Title

Disclose Known Missing Period

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Where emergency migration restores an older repository state, the Destination Provider **MUST** disclose the known missing period.

### Rationale

Identifying the continuity gap prevents recovered history from being presented as temporally complete.

### Source

- REM-06-315
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-283

### Title

Disclose Unavailable Blobs

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Where emergency migration restores an older repository state, the Destination Provider **MUST** disclose unavailable blobs.

### Rationale

Blob disclosure distinguishes restored record history from referenced content that could not be recovered.

### Source

- REM-06-316
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-284

### Title

Disclose Unresolved Event Gaps

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Where emergency migration restores an older repository state, the Destination Provider **MUST** disclose unresolved event gaps.

### Rationale

Event-gap disclosure prevents subscribers from assuming complete transition or replay coverage.

### Source

- REM-06-317
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-285

### Title

Do Not Imply Complete Continuity After Possible Loss

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** imply complete continuity where data may have been lost.

### Rationale

Truthful continuity claims are necessary for users and applications to interpret recovered state safely.

### Source

- REM-06-318
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-07
- CI-12

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-304`–`REM-06-318`.
- All fifteen entries are represented.
- Section 50 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-270`.
- Current range: `REL-MIG-271`–`REL-MIG-285`.
- The fifteen identifiers are continuous and unique.

### Normative-strength verification

- Emergency classification, verification-boundary statement and loss disclosures retain `MUST`.
- Emergency actions and the unreplicated-commit limitation retain `MAY`.
- False complete-continuity implication retains `MUST NOT`.
- Conditional disclosure scope remains limited to restoration of older repository state where stated.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section. Emergency permissions remain attributed to the Controller or Recovery Authority.

---

# Editorial Review Notes

Part 20 enables authorised emergency recovery while requiring an exact restored-state boundary and truthful disclosure of commit, time, blob and event gaps.

This part is ready for founder review and later canonical assembly.

<!-- Part 21 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 21 — Provider Disappearance and Identity-document Recovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines provider-independent resolution recovery when a provider disappears, while preserving the unresolved choice of replacement-publication mechanism.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 50 and verified REM-06 entries `REM-06-319` through `REM-06-322`.

Candidate publication mechanisms remain non-normative examples. The precise authority and resolution mechanism remains an explicit Open Design Issue.

---

# 3. Requirements

---

## REL-MIG-286

### Title

Resolution Cannot Depend Permanently On A Provider

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Identity resolution **MUST NOT** depend permanently on a provider that may disappear.

### Rationale

Permanent provider dependence would allow provider disappearance to terminate identity continuity and block authorised recovery.

### Source

- REM-06-319
- `design-notes/06-migration-and-portability-model.md`, Section 50

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-287

### Title

Authority Path For Replacement Identity Document

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** provide an authority path through which a valid Controller can publish a replacement Identity Document.

### Rationale

An independent authorised publication path allows identity resolution to recover when the former provider can no longer publish or serve current state.

### Source

- REM-06-320
- `design-notes/06-migration-and-portability-model.md`, Section 50

### Related Invariants

- CI-01
- CI-03
- AI-01

---

# 4. Non-Normative and Open-Issue Accounting

## REM-06-321 — Replacement-publication mechanisms

A Controller-owned domain, decentralised identifier resolution, independent identity registry, replicated signed document log and Recovery Authority publication remain **non-normative examples**. None is promoted into a settled protocol mechanism and no catalogue identifier is generated.

## REM-06-322 — Replacement-publication mechanism

**Open Design Issue:** determine the precise authority and resolution mechanism through which a valid Controller can publish a replacement Identity Document after provider disappearance.

This issue remains unresolved. `REL-MIG-287` standardises the required capability, not its mechanism.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-319`–`REM-06-322`.
- All four entries are represented or explicitly accounted for.
- Section 51 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-285`.
- Current range: `REL-MIG-286`–`REL-MIG-287`.
- The two identifiers are continuous and unique.

### Normative-strength verification

- Permanent provider dependence retains `MUST NOT`.
- Replacement-publication capability retains `MUST`.
- Candidate mechanisms remain non-normative.
- The precise mechanism remains an explicit unresolved Open Design Issue.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Examples and the unresolved mechanism remain outside normative numbering.

---

# Editorial Review Notes

Part 21 requires recoverable, provider-independent identity resolution without prematurely selecting among the design note's candidate replacement-publication mechanisms.

This part is ready for founder review and later canonical assembly, subject to the preserved Open Design Issue.

<!-- Part 22 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 22 — Split-brain and Canonical-branch Resolution

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration split-brain detection, evidence preservation, fork investigation and explicit canonical-branch resolution.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 51–53 and verified REM-06 entries `REM-06-323` through `REM-06-339`.

The migration-fork diagram remains a non-normative illustration.

---

# 3. Requirements

---

## REL-MIG-288

### Title

Split-brain Migration Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** identify a condition in which both the Source Provider and Destination Provider believe they are authoritative and accept writes as a split-brain migration condition.

### Rationale

A defined condition allows conflicting authority to trigger mandatory containment and resolution controls.

### Source

- REM-06-323
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-289

### Title

Split Brain May Produce Conflicting Histories

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A split-brain migration **MAY** produce conflicting repository histories.

### Rationale

The consequence recognises that dual write acceptance can create divergent branches requiring explicit resolution.

### Source

- REM-06-324
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-290

### Title

Detect Differing Repository Heads

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** detect differing Repository Heads during migration.

### Rationale

Head divergence is direct evidence that source and destination no longer share one canonical history.

### Source

- REM-06-325
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-291

### Title

Stop Automatic Write Acceptance Where Possible

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

When a split-brain condition is detected, the protocol **MUST** stop automatic write acceptance where possible.

### Rationale

Write suspension limits further divergence while retaining the source feasibility qualification.

### Source

- REM-06-326
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-292

### Title

Identify Last Common Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** identify the last common commit between conflicting repository histories.

### Rationale

The common commit establishes the verified divergence boundary for investigation and reconciliation.

### Source

- REM-06-327
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-293

### Title

Require Explicit Controller Resolution

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** require explicit Controller resolution of a split-brain migration condition.

### Rationale

Conflicting canonical claims require an attributable authority decision rather than an implicit provider choice.

### Source

- REM-06-328
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-294

### Title

Preserve Evidence Of Both Branches

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** preserve evidence of both conflicting branches.

### Rationale

Evidence preservation supports authority analysis, compromise investigation and accountable resolution.

### Source

- REM-06-329
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-295

### Title

Silent Last-write-wins Is Prohibited

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The protocol **MUST NOT** use silent last-write-wins resolution for a migration split brain.

### Rationale

Silent collapse could discard valid actions and conceal the authority conflict that produced divergence.

### Source

- REM-06-330
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-296

### Title

Fork Branches May Reference Common Commit

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Conflicting migration-fork branches **MAY** reference the same last common commit.

### Rationale

A shared parent identifies the point from which independently accepted writes diverged.

### Source

- REM-06-332
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-297

### Title

Provider Claim Alone Cannot Discard Branch

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A conflicting branch **MUST NOT** be discarded automatically merely because one provider claims authority.

### Rationale

Provider assertion alone cannot replace verification of actual write authority or justify destroying evidence.

### Source

- REM-06-333
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-298

### Title

Determine Valid Write Authority

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Migration-fork resolution **MUST** determine which provider had valid write authority for the conflicting commits.

### Rationale

Canonical resolution depends on the authority under which each conflicting write was accepted.

### Source

- REM-06-334
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-299

### Title

Determine Whether Branch Followed Activation

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration-fork resolution **MUST** determine whether either branch was created after activation.

### Rationale

Activation timing helps establish which provider held operational authority for later commits.

### Source

- REM-06-335
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-300

### Title

Determine Whether Compromise Occurred

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration-fork resolution **MUST** determine whether a security compromise occurred.

### Rationale

Compromise may affect the validity of commits, keys and authority evidence on either branch.

### Source

- REM-06-336
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-301

### Title

Determine Whether Records Can Be Reconciled

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration-fork resolution **MUST** determine whether records from the conflicting branches can be reconciled.

### Rationale

Reconciliation analysis preserves valid actions where possible without silently treating one whole branch as canonical.

### Source

- REM-06-337
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-302

### Title

Signed Controller Branch Resolution

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

The Controller **MAY** issue a signed resolution identifying the selected canonical branch, invalidated commits, reconciled records, effective Repository Head, reason and recovery or security actions taken.

### Rationale

A signed, detailed decision provides attributable evidence of the canonical resolution and its consequences.

### Source

- REM-06-338
- `design-notes/06-migration-and-portability-model.md`, Section 53

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-303

### Title

Reconciled Commit For Valid Actions On Both Branches

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Where both branches contain valid user actions, a new reconciled commit **MAY** be created.

### Rationale

A reconciled commit can preserve valid actions from both branches under the explicit resolution outcome.

### Source

- REM-06-339
- `design-notes/06-migration-and-portability-model.md`, Section 53

### Related Invariants

- CI-03
- CI-07
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-331 — Migration-fork diagram

The diagram showing distinct source and destination commits with a common parent remains a **non-normative example**. It illustrates a possible fork shape and generates no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-323`–`REM-06-339`.
- All seventeen entries are represented or explicitly accounted for.
- Section 54 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-287`.
- Current range: `REL-MIG-288`–`REL-MIG-303`.
- The sixteen identifiers are continuous and unique.

### Normative-strength verification

- Detection, containment, evidence and investigation duties retain `MUST`.
- Silent last-write-wins and branch discard based only on a provider claim retain `MUST NOT`.
- Conflict consequences, fork structure, signed resolution and reconciliation retain `MAY`.
- Write suspension retains “where possible”.
- The fork diagram remains explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The diagram remains outside normative numbering.

---

# Editorial Review Notes

Part 22 requires split-brain histories to be detected, contained, preserved and explicitly resolved through authority and reconciliation analysis rather than silently collapsed.

This part is ready for founder review and later canonical assembly.

<!-- Part 23 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 23 — Rollback and Cutover Rollback Window

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines pre-completion rollback, post-activation return semantics and the single-writer controls required during an optional cutover rollback window.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 54–55 and verified REM-06 entries `REM-06-340` through `REM-06-350`.

Illustrative rollback reasons remain non-normative and do not form an exhaustive trigger list.

---

# 3. Requirements

---

## REL-MIG-304

### Title

Rollback Before Final Completion

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration **MAY** be rolled back before final completion.

### Rationale

Rollback provides a bounded recovery path while migration has not yet reached final completion.

### Source

- REM-06-340
- `design-notes/06-migration-and-portability-model.md`, Section 54

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-305

### Title

Pre-activation Rollback Normally Restores Source Authority

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

Before activation, rollback **SHOULD** normally return full operational authority to the Source Provider.

### Rationale

Before destination activation, restoring source authority returns the system to its prior operational state while preserving the source qualification “normally”.

### Source

- REM-06-342
- `design-notes/06-migration-and-portability-model.md`, Section 54

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-306

### Title

Post-activation Return Is Another Migration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

After activation, a return to the Source Provider **MUST** be treated as another migration unless a defined cutover rollback window remains active.

### Rationale

Activation changes operational authority; reversing that change requires a new migration lifecycle except within an explicitly bounded rollback window.

### Source

- REM-06-343
- `design-notes/06-migration-and-portability-model.md`, Section 54

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-307

### Title

Optional Limited Rollback Window

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** support a limited rollback window.

### Rationale

A bounded window permits controlled reversal without redefining every post-activation return as ordinary rollback.

### Source

- REM-06-344
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-308

### Title

Source Retains Read-only Replica During Rollback Window

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

During a cutover rollback window, the Source Provider **MUST** retain only a read-only replica for rollback purposes.

### Rationale

Read-only source state preserves rollback capability without creating a second authoritative writer.

### Source

- REM-06-345
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-309

### Title

Destination Remains Authoritative During Rollback Window

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

During a cutover rollback window, the Destination Provider **MUST** remain operationally authoritative.

### Rationale

One authoritative provider prevents rollback preparation from creating a split-brain state.

### Source

- REM-06-346
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-310

### Title

Track New Commits During Rollback Window

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

During a cutover rollback window, new commits **MUST** be tracked for possible rollback transfer.

### Rationale

Tracking preserves destination-side changes that must accompany an authorised reverse transfer.

### Source

- REM-06-347
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-311

### Title

Transfer Destination Commits Back For Rollback

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Rollback during an active cutover rollback window **MUST** transfer applicable Destination Provider commits back to the Source Provider.

### Rationale

Reverse transfer prevents valid post-activation history from being lost when authority returns to the source.

### Source

- REM-06-348
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-312

### Title

Update Identity Document For Rollback

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Rollback to the Source Provider **MUST** update the Identity Document again to reflect the resulting service authority.

### Rationale

Resolution must identify the provider that becomes operationally authoritative after rollback.

### Source

- REM-06-349
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-313

### Title

Rollback Cannot Permit Concurrent Authoritative Writes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The rollback mechanism **MUST NOT** allow the Source Provider and Destination Provider to accept authoritative writes concurrently.

### Rationale

Concurrent authoritative writes would create the split-brain condition rollback controls are required to avoid.

### Source

- REM-06-350
- `design-notes/06-migration-and-portability-model.md`, Section 55

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-341 — Rollback reasons

Failed verification, Destination Provider outage, unsupported data, Controller cancellation, security concern and incomplete blob transfer remain **non-normative examples**. They are not an exhaustive rollback-trigger list and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-340`–`REM-06-350`.
- All eleven entries are represented or explicitly accounted for.
- Section 56 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-303`.
- Current range: `REL-MIG-304`–`REL-MIG-313`.
- The ten identifiers are continuous and unique.

### Normative-strength verification

- Rollback and rollback-window availability retain `MAY`.
- Pre-activation restoration retains `SHOULD normally`.
- Post-activation lifecycle, window controls, reverse transfer and resolution update retain `MUST`.
- Concurrent authoritative writes retain `MUST NOT`.
- Rollback reasons remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example reasons remain outside normative numbering.

---

# Editorial Review Notes

Part 23 permits bounded rollback while maintaining one authoritative writer, preserving post-activation commits and updating identity resolution when authority returns to the source.

This part is ready for founder review and later canonical assembly.

<!-- Part 24 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 24 — Cancellation and Destination Failure

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines pre-activation cancellation cleanup and authority controls following early Destination Provider failure.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 56–57 and verified REM-06 entries `REM-06-351` through `REM-06-359`.

Post-activation recovery alternatives remain subject to their existing authority and verification requirements.

---

# 3. Requirements

---

## REL-MIG-314

### Title

Controller May Cancel Before Activation

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

The Controller **MAY** cancel migration before activation.

### Rationale

Pre-activation cancellation preserves Controller authority before operational authority transfers to the destination.

### Source

- REM-06-351
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-315

### Title

Revoke Destination Transfer Authority On Cancellation

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

Migration cancellation **SHOULD** revoke the Destination Provider's transfer authority.

### Rationale

Revocation closes the authority granted for a migration that will no longer proceed.

### Source

- REM-06-352
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-316

### Title

Handle Imported Private Data According To Policy

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Migration cancellation **SHOULD** delete or quarantine imported private data according to the applicable policy.

### Rationale

Cancelled transfer data must remain governed by applicable privacy and retention policy rather than becoming unbounded destination state.

### Source

- REM-06-353
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-317

### Title

Preserve Migration Audit Records On Cancellation

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Migration cancellation **SHOULD** preserve migration audit records.

### Rationale

Audit preservation keeps an accountable record of attempted transfer and cancellation actions.

### Source

- REM-06-354
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-318

### Title

Return Source Repository To Normal Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Migration cancellation **SHOULD** return the Source Provider repository to normal operation.

### Rationale

Restoring normal source operation completes cancellation before destination activation.

### Source

- REM-06-355
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-319

### Title

Invalidate Temporary Migration Tokens

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Migration cancellation **SHOULD** invalidate temporary migration tokens.

### Rationale

Invalidation prevents cancelled migration credentials from retaining usable transfer authority.

### Source

- REM-06-356
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-320

### Title

Destination Cannot Retain Operational Access After Cancellation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** retain operational access after migration cancellation.

### Rationale

Cancellation terminates destination operational authority and access rather than merely pausing migration.

### Source

- REM-06-357
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-321

### Title

Post-activation Recovery Alternatives

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

If the Destination Provider fails shortly after activation, recovery **MAY** use rollback to the Source Provider, emergency migration to another provider, authorised backup-provider activation or restoration from a user-held export.

### Rationale

The alternatives provide multiple recovery paths while each remains governed by its applicable authority and verification controls.

### Source

- REM-06-358
- `design-notes/06-migration-and-portability-model.md`, Section 57

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-322

### Title

Source Cannot Reclaim Authority Automatically

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

The Source Provider **MUST NOT** reclaim operational authority automatically without Controller or Recovery Authority approval.

### Rationale

Destination failure does not itself reverse the prior authority transition or authorise the source to resume control.

### Source

- REM-06-359
- `design-notes/06-migration-and-portability-model.md`, Section 57

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Qualification Accounting

The recovery alternatives in `REL-MIG-321` are not automatic entitlements. Each retains the authority, verification and lifecycle requirements defined for that recovery mechanism.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-351`–`REM-06-359`.
- All nine entries are represented.
- Section 58 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-313`.
- Current range: `REL-MIG-314`–`REL-MIG-322`.
- The nine identifiers are continuous and unique.

### Normative-strength verification

- Controller cancellation and recovery alternatives retain `MAY`.
- Cancellation cleanup retains `SHOULD`.
- Destination access retention and automatic source reclamation retain `MUST NOT`.
- Recovery alternatives retain their authority and verification qualification.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 24 makes cancellation terminate destination access and restore source operation, while preventing destination failure from automatically returning authority to the source.

This part is ready for founder review and later canonical assembly.

<!-- Part 25 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 25 — Residual Source Data and Deletion

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines residual Source Provider data disclosure, qualified deletion and destination-repository protection.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 58–59 and verified REM-06 entries `REM-06-360` through `REM-06-369`.

Illustrative retention reasons establish neither an independent retention right nor an override of applicable policy or law.

---

# 3. Requirements

---

## REL-MIG-323

### Title

Disclose What Residual Data Remains

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed of what residual data remains with the Source Provider.

### Rationale

Scope disclosure lets the user understand which migrated data still exists at the former provider.

### Source

- REM-06-361
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-324

### Title

Disclose Why Residual Data Remains

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed why residual data remains with the Source Provider.

### Rationale

Purpose disclosure makes retention accountable to a stated policy, obligation or operational reason.

### Source

- REM-06-362
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-325

### Title

Disclose Residual Retention Duration

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed how long residual data is expected to remain with the Source Provider.

### Rationale

A retention period prevents residual copies from being treated as indefinitely retained without notice.

### Source

- REM-06-363
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-326

### Title

Disclose Residual-data Accessibility

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed whether residual Source Provider data remains accessible.

### Rationale

Accessibility status identifies whether retained data remains exposed to operational access.

### Source

- REM-06-364
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-327

### Title

Disclose Residual-data Encryption

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed whether residual Source Provider data is encrypted.

### Rationale

Encryption disclosure communicates a material protection applied to retained data.

### Source

- REM-06-365
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-328

### Title

Disclose Expected Deletion Time

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be informed when deletion of residual Source Provider data is expected.

### Rationale

The expected deletion time makes residual retention and eventual removal auditable to the user.

### Source

- REM-06-366
- `design-notes/06-migration-and-portability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-329

### Title

Delete Residual Operational Copies Where Permitted And Requested

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Where permitted and requested, the Source Provider **SHOULD** delete residual operational copies after migration completion, expiry of the rollback window, Controller verification and fulfilment of applicable legal obligations.

### Rationale

The deletion duty minimises former-provider copies while retaining every source condition and legal qualification.

### Source

- REM-06-367
- `design-notes/06-migration-and-portability-model.md`, Section 59

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-330

### Title

Source Deletion Cannot Delete Destination Repository

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Deletion of Source Provider copies **MUST NOT** delete or invalidate the Destination Provider repository.

### Rationale

Source cleanup must remain isolated from the canonical repository now operated by the destination.

### Source

- REM-06-368
- `design-notes/06-migration-and-portability-model.md`, Section 59

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-331

### Title

Minimal Migration And Audit Metadata May Be Retained

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

The Source Provider **MAY** retain minimal migration and audit metadata where necessary.

### Rationale

Necessary minimal metadata supports accountability without authorising broad continued retention of operational copies.

### Source

- REM-06-369
- `design-notes/06-migration-and-portability-model.md`, Section 59

### Related Invariants

- CI-04
- CI-05
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-360 — Residual-retention reasons

Rollback policy, user-selected backup, legal retention, billing dispute, security investigation and technical deletion delay remain **non-normative examples**. They create no independent retention right, do not override applicable policy or law and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-360`–`REM-06-369`.
- All ten entries are represented or explicitly accounted for.
- Section 60 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-322`.
- Current range: `REL-MIG-323`–`REL-MIG-331`.
- The nine identifiers are continuous and unique.

### Normative-strength verification

- Residual-data disclosures retain `MUST`.
- Source deletion retains `SHOULD` and all policy, request, lifecycle and legal conditions.
- Destination-repository protection retains `MUST NOT`.
- Minimal necessary metadata retention retains `MAY`.
- Retention reasons remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example reasons remain outside normative numbering.

---

# Editorial Review Notes

Part 25 makes residual source data transparent and conditionally deletable while preventing source cleanup from affecting the destination repository.

This part is ready for founder review and later canonical assembly.

<!-- Part 26 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 26 — Migration Receipt

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the Migration Receipt, its recommended contents and its mandatory evidentiary outcome.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 60 and verified REM-06 entries `REM-06-370` through `REM-06-384`.

Each receipt field remains separately catalogued because each is independently verifiable.

---

# 3. Requirements

---

## REL-MIG-332

### Title

Controller Receives Migration Receipt

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Controller **SHOULD** receive a Migration Receipt.

### Rationale

The receipt gives the Controller a durable record of migration scope, verification and authority transition.

### Source

- REM-06-370
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- CI-12
- AI-01

---

## REL-MIG-333

### Title

Receipt Includes Migration Identifier

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the migration identifier.

### Rationale

The identifier links the receipt to the migration lifecycle and its related evidence.

### Source

- REM-06-371
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-334

### Title

Receipt Identifies Source And Destination Providers

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** identify the Source Provider and Destination Provider.

### Rationale

Provider identification records the parties on each side of the authority transition.

### Source

- REM-06-372
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-335

### Title

Receipt Includes Authorised Migration Scope

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the authorised migration scope.

### Rationale

Scope records what the migration was authorised to move and constrains interpretation of the receipt.

### Source

- REM-06-373
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-04
- AI-01

---

## REL-MIG-336

### Title

Receipt Includes Initial Snapshot Head

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the initial Migration Snapshot Repository Head.

### Rationale

The initial head establishes the verified repository boundary from which transfer began.

### Source

- REM-06-374
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-337

### Title

Receipt Includes Final Migrated Head

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the final migrated Repository Head.

### Rationale

The final head identifies the repository state accepted at migration completion.

### Source

- REM-06-375
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-338

### Title

Receipt Includes Activation Time

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the activation time.

### Rationale

Activation time records when operational authority changed to the destination.

### Source

- REM-06-376
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-339

### Title

Receipt Includes Verification Result

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the verification result.

### Rationale

The result records whether the migrated state satisfied the applicable verification controls.

### Source

- REM-06-377
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-340

### Title

Receipt Identifies Unsupported Items

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** identify unsupported items.

### Rationale

Unsupported-item disclosure prevents the receipt from implying complete compatibility or transfer.

### Source

- REM-06-378
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-341

### Title

Receipt Identifies Continued Permission Grants

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** identify Permission Grants that continued after migration.

### Rationale

Continued-grant identification records which delegated authorities remained active across the transition.

### Source

- REM-06-379
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-342

### Title

Receipt Identifies Grants Requiring Re-authorisation

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** identify Permission Grants requiring re-authorisation.

### Rationale

Re-authorisation disclosure identifies delegated access that did not continue automatically.

### Source

- REM-06-380
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-343

### Title

Receipt Includes Residual Source-data Policy

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the applicable residual Source Provider data policy.

### Rationale

The policy records how source-held copies remain governed after migration.

### Source

- REM-06-381
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-344

### Title

Receipt Includes Destination Signature

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the Destination Provider's signature.

### Rationale

The signature makes the destination's receipt assertions attributable and verifiable.

### Source

- REM-06-382
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-345

### Title

Receipt Includes Controller Approval

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include evidence of Controller approval.

### Rationale

Approval evidence links the completed authority transition to the Controller's decision.

### Source

- REM-06-383
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-346

### Title

Receipt Evidences Moved Scope And Authority-change Time

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Migration Receipt **MUST** provide evidence of what was moved and when operational authority changed.

### Rationale

This mandatory outcome makes the receipt an evidentiary record rather than merely a recommended field container.

### Source

- REM-06-384
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-07
- AI-01

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-370`–`REM-06-384`.
- All fifteen entries are represented.
- Section 61 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-331`.
- Current range: `REL-MIG-332`–`REL-MIG-346`.
- The fifteen identifiers are continuous and unique.

### Normative-strength verification

- Receipt delivery and each listed field retain `SHOULD`.
- Evidence of moved scope and authority-change time retains `MUST`.
- No recommended field is promoted to mandatory status.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section. Each independently verifiable field remains separately catalogued.

---

# Editorial Review Notes

Part 26 defines a traceable Migration Receipt without strengthening recommended fields, while requiring the receipt to evidence moved scope and the time operational authority changed.

This part is ready for founder review and later canonical assembly.

<!-- Part 27 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 27 — Migration Audit Trail

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the recommended migration audit events and the boundary between private operational detail and verifiable migration outcome.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 61 and verified REM-06 entries `REM-06-385` through `REM-06-397`.

Audit-detail privacy does not weaken the recommended verifiability of migration existence and outcome.

---

# 3. Requirements

---

## REL-MIG-347

### Title

Preserve Migration-requested Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that migration was requested.

### Rationale

The event records the start of the migration audit lifecycle.

### Source

- REM-06-385
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-348

### Title

Preserve Migration-authorised Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that migration was authorised.

### Rationale

The event records the authority decision permitting transfer.

### Source

- REM-06-386
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-349

### Title

Preserve Export-produced Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the migration export was produced.

### Rationale

The event records creation of the transfer artefact used by the destination.

### Source

- REM-06-387
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-350

### Title

Preserve Destination-verified Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the Destination Provider was verified.

### Rationale

The event records completion of destination verification before authority transition.

### Source

- REM-06-388
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-351

### Title

Preserve Write-freeze-started Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the write freeze started.

### Rationale

The event identifies the point at which final-cutover write restrictions began.

### Source

- REM-06-389
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-352

### Title

Preserve Final-head-agreed Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the final Repository Head was agreed.

### Rationale

The event records the canonical history boundary accepted for activation.

### Source

- REM-06-390
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-353

### Title

Preserve Identity-document-updated Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the Identity Document was updated.

### Rationale

The event records publication of the resolution state used for destination discovery.

### Source

- REM-06-391
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-01
- CI-07
- AI-04

---

## REL-MIG-354

### Title

Preserve Destination-activated Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the Destination Provider was activated.

### Rationale

The event records when destination operational authority became effective.

### Source

- REM-06-392
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-355

### Title

Preserve Source-deactivated Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that the Source Provider was deactivated.

### Rationale

The event records termination of source operational authority.

### Source

- REM-06-393
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-356

### Title

Preserve Migration-completed Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that migration was completed.

### Rationale

The event closes the principal migration lifecycle in the audit trail.

### Source

- REM-06-394
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-357

### Title

Preserve Residual-deletion-confirmed Event

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** preserve an event recording that residual-data deletion was confirmed.

### Rationale

The event records completion of source-data cleanup where deletion occurs.

### Source

- REM-06-395
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-MIG-358

### Title

Sensitive Operational Details May Remain Private

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

Sensitive operational details of the migration audit trail **MAY** remain private.

### Rationale

The permission protects sensitive implementation detail without making the migration itself unverifiable.

### Source

- REM-06-396
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-359

### Title

Migration Existence And Outcome Remain Verifiable

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The existence and outcome of a migration **SHOULD** remain verifiable even where sensitive operational details remain private.

### Rationale

Privacy of operational detail must not prevent verification that migration occurred or what outcome it produced.

### Source

- REM-06-397
- `design-notes/06-migration-and-portability-model.md`, Section 61

### Related Invariants

- CI-07
- CI-12
- AI-04

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-385`–`REM-06-397`.
- All thirteen entries are represented.
- Section 62 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-346`.
- Current range: `REL-MIG-347`–`REL-MIG-359`.
- The thirteen identifiers are continuous and unique.

### Normative-strength verification

- Audit-event preservation and outcome verifiability retain `SHOULD`.
- Sensitive-detail privacy retains `MAY`.
- Privacy does not weaken the verification qualification.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section. Each independently verifiable audit event remains separately catalogued.

---

# Editorial Review Notes

Part 27 provides lifecycle traceability while allowing sensitive operational detail to remain private without obscuring migration existence or outcome.

This part is ready for founder review and later canonical assembly.

<!-- Part 28 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 28 — Private Encryption and Re-encryption

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines encrypted-record portability, key continuity and the representation changes permitted during re-encryption without changing logical Record identity.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 62–63 and verified REM-06 entries `REM-06-398` through `REM-06-411`.

Illustrative reasons for re-encryption remain non-normative. Representation changes do not weaken the logical Record URI invariant.

---

# 3. Requirements

---

## REL-MIG-360

### Title

Destination Serves Authorised Ciphertext

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that the Destination Provider can serve authorised ciphertext.

### Rationale

The destination must remain capable of serving protected records within their authorisation model.

### Source

- REM-06-398
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-03
- CI-04
- CI-05

---

## REL-MIG-361

### Title

User-controlled Keys Remain Available

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that user-controlled keys remain available.

### Rationale

Key availability preserves user control and continued access to migrated encrypted state.

### Source

- REM-06-399
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-362

### Title

Source-provider-only Keys Are Not Required

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that Source-Provider-only keys are not required to use the migrated repository.

### Rationale

Dependence on source-only keys would make encrypted state non-portable after migration.

### Source

- REM-06-400
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-03
- CI-04
- AI-04

---

## REL-MIG-363

### Title

Update Key Wrapping Where Necessary

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that key wrapping is updated where necessary.

### Rationale

Necessary wrapping updates allow authorised keys and destination key-management arrangements to protect migrated content.

### Source

- REM-06-401
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-364

### Title

Prevent Unintended Destination Plaintext Access

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that Destination Provider staff do not gain unintended plaintext access.

### Rationale

Migration must not expand plaintext access merely because ciphertext moves to a new provider.

### Source

- REM-06-402
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-365

### Title

Revoked Source Keys Cannot Decrypt Future Content

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration of private encrypted records **MUST** ensure that revoked Source Provider keys cannot decrypt future content.

### Rationale

Forward isolation prevents revoked source credentials from retaining access after authority moves.

### Source

- REM-06-403
- `design-notes/06-migration-and-portability-model.md`, Section 62

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-366

### Title

Migration Model May Require Re-encryption

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration model **MAY** require re-encryption.

### Rationale

Different provider, key-management or recipient arrangements may require a cryptographic representation transition.

### Source

- REM-06-404
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-367

### Title

Re-encryption Preserves Logical Record URI

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Re-encryption **MUST NOT** change the logical Record URI.

### Rationale

Cryptographic representation changes must not create a new logical record identity.

### Source

- REM-06-406
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-368

### Title

Re-encryption May Change Ciphertext

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Re-encryption **MAY** change ciphertext.

### Rationale

New encryption inputs or keys naturally produce a different encrypted representation.

### Source

- REM-06-407
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-03
- CI-04
- CI-05

---

## REL-MIG-369

### Title

Re-encryption May Change Storage Representation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Re-encryption **MAY** change the storage representation.

### Rationale

Destination storage and encryption arrangements may encode the protected content differently.

### Source

- REM-06-408
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-MIG-370

### Title

Re-encryption May Change Encryption Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Re-encryption **MAY** change encryption metadata.

### Rationale

Key, algorithm or recipient changes may require updated metadata while logical identity remains stable.

### Source

- REM-06-409
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-03
- CI-04
- CI-05

---

## REL-MIG-371

### Title

Re-encryption May Change Ciphertext-based Blob Hash

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Re-encryption **MAY** change a blob storage hash where that hash applies to ciphertext.

### Rationale

A hash of ciphertext can change with the encrypted representation even though the logical record remains unchanged.

### Source

- REM-06-410
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-372

### Title

Define Content-identifier Representation Basis

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** define whether content identifiers refer to plaintext or to the encrypted representation.

### Rationale

Explicit identifier semantics are required to interpret identity and integrity across re-encryption.

### Source

- REM-06-411
- `design-notes/06-migration-and-portability-model.md`, Section 63

### Related Invariants

- CI-03
- CI-11
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-405 — Re-encryption circumstances

Replacing a Source Provider storage key, changing Destination Provider key-management systems, removing a compromised provider and updating recipient key sets remain **non-normative examples**. They generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-398`–`REM-06-411`.
- All fourteen entries are represented or explicitly accounted for.
- Section 64 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-359`.
- Current range: `REL-MIG-360`–`REL-MIG-372`.
- The thirteen identifiers are continuous and unique.

### Normative-strength verification

- Encrypted-data portability and identifier-semantics duties retain `MUST`.
- Logical Record URI change retains `MUST NOT`.
- Re-encryption and qualified representation changes retain `MAY`.
- Necessary key wrapping and ciphertext-hash qualifications remain visible.
- Re-encryption circumstances remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example circumstances remain outside normative numbering.

---

# Editorial Review Notes

Part 28 preserves encrypted-record usability and logical identity while permitting the representation changes inherent in provider-independent re-encryption.

This part is ready for founder review and later canonical assembly.

<!-- Part 29 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 29 — Schema Preservation and Conversion

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines preservation of unknown or unsupported schemas and the controls applicable when a destination offers schema conversion.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 64–65 and verified REM-06 entries `REM-06-412` through `REM-06-422`.

Schema classification does not authorise discarding valid records, and conversion remains optional and separately approved when lossy.

---

# 3. Requirements

---

## REL-MIG-373

### Title

Preserve Unknown But Valid Schemas

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** preserve records using unknown but valid schemas.

### Rationale

Provider capability cannot determine whether valid protocol state survives migration.

### Source

- REM-06-412
- `design-notes/06-migration-and-portability-model.md`, Section 64

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-374

### Title

Destination May Classify Migrated Schemas

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** classify migrated schemas as supported, read-only, preserved, unsupported or invalid.

### Rationale

Classification communicates destination capability without changing the preservation duty for valid records.

### Source

- REM-06-413
- `design-notes/06-migration-and-portability-model.md`, Section 64

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-375

### Title

Unsupported Records Cannot Be Discarded For Interface Absence

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** discard unsupported records merely because it lacks an interface for them.

### Rationale

Interface absence is a presentation limitation, not authority to destroy portable state.

### Source

- REM-06-414
- `design-notes/06-migration-and-portability-model.md`, Section 64

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-376

### Title

Preserve Records For Subsequent Migration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be able to migrate again later with unsupported records intact.

### Rationale

Onward portability requires preservation beyond the destination's current application support.

### Source

- REM-06-415
- `design-notes/06-migration-and-portability-model.md`, Section 64

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-377

### Title

Destination May Offer Schema Conversion

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** offer schema conversion.

### Rationale

Conversion can improve destination usability while remaining an optional service rather than a migration prerequisite.

### Source

- REM-06-416
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-378

### Title

Schema Conversion Is Optional

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Schema conversion **MUST** be optional.

### Rationale

Optionality prevents a destination from requiring representation changes as the price of portability.

### Source

- REM-06-417
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-11
- AI-01

---

## REL-MIG-379

### Title

Schema Conversion Is Attributable

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Schema conversion **MUST** be attributable.

### Rationale

Attribution distinguishes destination conversion from the original Controller-authored record state.

### Source

- REM-06-418
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-07
- CI-11

---

## REL-MIG-380

### Title

Schema Conversion Is Reversible Where Possible

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Schema conversion **MUST** be reversible where possible.

### Rationale

Reversibility limits lock-in to a destination-specific converted representation while preserving the source feasibility qualification.

### Source

- REM-06-419
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-381

### Title

Schema Conversion Preserves Provenance

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Schema conversion **MUST** preserve provenance.

### Rationale

Preserved provenance allows converted state to remain traceable to its source record and transformation.

### Source

- REM-06-420
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-07
- CI-11

---

## REL-MIG-382

### Title

Lossy Conversion Requires Separate Approval

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Schema conversion **MUST** be separately approved when information may be lost.

### Rationale

Separate approval prevents a general migration authorisation from silently permitting lossy transformation.

### Source

- REM-06-421
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-11
- AI-01

---

## REL-MIG-383

### Title

Preserve Original Record Absent Explicit Replacement Approval

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The original record **SHOULD** normally remain preserved unless the Controller explicitly approves its replacement.

### Rationale

Default preservation protects the original representation while retaining both “normally” and the explicit-approval exception.

### Source

- REM-06-422
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-11
- AI-01

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-412`–`REM-06-422`.
- All eleven entries are represented.
- Section 66 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-372`.
- Current range: `REL-MIG-373`–`REL-MIG-383`.
- The eleven identifiers are continuous and unique.

### Normative-strength verification

- Schema preservation and conversion properties retain `MUST` or `MUST NOT`.
- Classification and conversion offerings retain `MAY`.
- Onward portability and original preservation retain `SHOULD`.
- Reversibility retains “where possible”; original preservation retains “normally” and the Controller-approval exception.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 29 preserves valid unsupported state for onward migration and permits conversion only under optional, attributable, provenance-preserving and loss-aware controls.

This part is ready for founder review and later canonical assembly.

<!-- Part 30 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 30 — Hosting Policy, Legal Restrictions and Jurisdiction

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines destination hosting-policy autonomy, mandatory policy disclosures, legal-boundary classification and known cross-border jurisdiction disclosure.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 66–68 and verified REM-06 entries `REM-06-423` through `REM-06-440`.

Illustrative legal restrictions and jurisdictional differences remain non-normative and determine neither applicable law nor authority in a particular case.

---

# 3. Requirements

---

## REL-MIG-384

### Title

Destination May Apply Different Hosting Policies

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Destination Provider **MAY** enforce hosting policies that differ from those of the Source Provider.

### Rationale

Portability does not eliminate provider autonomy over the services a destination operates.

### Source

- REM-06-423
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-385

### Title

Destination May Reject Or Restrict Policy-violating Records

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Before migration, the Destination Provider **MAY** reject or restrict records that violate its hosting policies.

### Rationale

Pre-migration assessment allows policy consequences to be disclosed before authority or data moves.

### Source

- REM-06-424
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-386

### Title

Disclose Records Affected By Destination Policy

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** disclose which records are affected by its hosting policies.

### Rationale

Affected-record disclosure lets the Controller evaluate the actual migration scope and consequences.

### Source

- REM-06-425
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-387

### Title

Disclose Preservation Without Service

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** disclose whether affected records will be preserved but not served.

### Rationale

The disclosure distinguishes retained portable state from content the destination will actively serve.

### Source

- REM-06-426
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-388

### Title

Disclose Required Record Removal

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** disclose whether affected records must be removed.

### Rationale

Removal disclosure makes destructive or excluding consequences visible before migration.

### Source

- REM-06-427
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-389

### Title

Disclose Whether Migration Can Proceed Partially

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** disclose whether migration can proceed partially despite affected records.

### Rationale

Partial-migration disclosure identifies whether unaffected state can move without hiding excluded records.

### Source

- REM-06-428
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-390

### Title

Disclose Possible Provider Suitability

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** disclose whether another provider may be more suitable for the migration.

### Rationale

Suitability disclosure supports informed provider choice where destination policy materially limits migration.

### Source

- REM-06-429
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-391

### Title

Portability Does Not Compel Universal Hosting

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay portability **MUST NOT** be interpreted as requiring every Provider to host every lawful or unlawful record.

### Rationale

Portability preserves user identity and state movement without imposing universal hosting obligations.

### Source

- REM-06-430
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-392

### Title

Provider Policy Cannot Become Identity Ownership

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Provider policy **MUST NOT** silently become ownership or control of the Relay Identity.

### Rationale

Hosting-policy autonomy cannot convert into authority over the user's stable protocol identity.

### Source

- REM-06-431
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-01
- CI-03
- AI-01

---

## REL-MIG-393

### Title

Migration May Be Limited By Applicable Restrictions

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

A migration **MAY** be limited by applicable legal, regulatory, contractual or evidence-preservation restrictions.

### Rationale

The permission recognises restrictions that apply independently of protocol capability.

### Source

- REM-06-432
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-394

### Title

Distinguish Record-specific Transfer Inability

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Provider **SHOULD** distinguish an inability to transfer certain records from other legal migration restrictions.

### Rationale

Record-specific classification prevents a limited restriction from being presented as repository-wide.

### Source

- REM-06-434
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-395

### Title

Distinguish Repository-wide Transfer Inability

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Provider **SHOULD** distinguish an inability to transfer the entire repository from record-specific restrictions.

### Rationale

Repository-wide classification accurately communicates the scope of the legal limitation.

### Source

- REM-06-435
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-396

### Title

Distinguish Temporary Legal Hold

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Provider **SHOULD** distinguish a temporary legal hold from a permanent prohibition.

### Rationale

Temporary status affects whether migration may resume after the hold ends.

### Source

- REM-06-436
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-397

### Title

Distinguish Permanent Prohibition

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Provider **SHOULD** distinguish a permanent prohibition from a temporary legal hold.

### Rationale

Permanent status communicates that waiting alone will not remove the stated restriction.

### Source

- REM-06-437
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-398

### Title

Protocol Cannot Override Applicable Law

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The protocol **MUST NOT** be interpreted or implemented as overriding applicable law.

### Rationale

Protocol rules operate within, rather than supersede, applicable legal authority.

### Source

- REM-06-438
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-399

### Title

Disclose Known Jurisdictional Changes

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The migration interface **SHOULD** disclose jurisdictional changes where known.

### Rationale

Known jurisdiction changes may materially affect protections and obligations, especially for private repositories and organisational identities.

### Source

- REM-06-440
- `design-notes/06-migration-and-portability-model.md`, Section 68

### Related Invariants

- CI-04
- CI-05
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-433 — Legal limitations

Court orders, sanctions, regulated-record requirements, data-localisation law, contractual obligations, evidence-preservation duties and child-safety requirements remain **non-normative examples**. They neither create legal authority nor determine whether a restriction applies.

## REM-06-439 — Cross-border differences

Changes to privacy protection, government-access risk, data-transfer obligations, retention requirements and consumer remedies remain **non-normative examples**. They generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-423`–`REM-06-440`.
- All eighteen entries are represented or explicitly accounted for.
- Section 69 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-383`.
- Current range: `REL-MIG-384`–`REL-MIG-399`.
- The sixteen identifiers are continuous and unique.

### Normative-strength verification

- Provider actions and applicable restrictions retain `MAY`.
- Policy disclosures retain `MUST`; ownership and legal-boundary prohibitions retain `MUST NOT`.
- Restriction classification and known-jurisdiction disclosure retain `SHOULD`.
- “Where known” remains explicit.
- Legal and jurisdictional examples remain non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example entries remain outside normative numbering.

---

# Editorial Review Notes

Part 30 preserves provider hosting autonomy without allowing policy to become identity ownership, and makes policy, legal-scope and known jurisdictional consequences visible.

This part is ready for founder review and later canonical assembly.

<!-- Part 31 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 31 — Service Unbundling and Partial Migration

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines service-specific migration, the provisional Relay v0.1 bundled-migration allowance and authority clarity for partial migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 69–70 and verified REM-06 entries `REM-06-441` through `REM-06-449`.

The v0.1 allowance remains explicitly provisional and conditional on preserving service separation in the data model. Partial-migration examples remain non-normative.

---

# 3. Requirements

---

## REL-MIG-400

### Title

Identity Services May Use Different Providers

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A future Relay Identity **MAY** use different Providers for Identity resolution, public-repository hosting, private-vault hosting, blob storage, authorisation and recovery.

### Rationale

Service separation allows provider choice and migration at a finer granularity than the whole identity arrangement.

### Source

- REM-06-441
- `design-notes/06-migration-and-portability-model.md`, Section 69

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-401

### Title

Migration Should Be Service-specific

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Migration **SHOULD** be service-specific.

### Rationale

Service-specific movement preserves the architectural separation of resolution, repositories, storage, authorisation and recovery.

### Source

- REM-06-442
- `design-notes/06-migration-and-portability-model.md`, Section 69

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-402

### Title

Blob Storage May Move Independently

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A user **MAY** move blob storage without moving Identity resolution.

### Rationale

Independent blob movement demonstrates that storage location need not determine identity-resolution authority.

### Source

- REM-06-443
- `design-notes/06-migration-and-portability-model.md`, Section 69

### Related Invariants

- CI-01
- CI-03
- CI-11

---

## REL-MIG-403

### Title

Public Repository May Move Independently Of Recovery

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A user **MAY** move the public repository while retaining a separate Recovery Provider.

### Rationale

Repository hosting and recovery authority remain separable services with independent provider choices.

### Source

- REM-06-444
- `design-notes/06-migration-and-portability-model.md`, Section 69

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-404

### Title

Relay V0.1 May Use Bundled Migration

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** Relay v0.1 **MAY** implement bundled migration, provided that the data model preserves separation among Identity resolution, repositories, private vaults, blob storage, authorisation and recovery services.

### Rationale

Bundling simplifies initial implementation without collapsing the model boundaries required for later service-specific portability.

### Source

- REM-06-445
- `design-notes/06-migration-and-portability-model.md`, Section 69

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-405

### Title

Partial Migration Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

For this model, an implementation **MUST** treat a migration that moves selected services or collections rather than the entire repository-service arrangement as a partial migration.

### Rationale

A stable definition distinguishes scoped service or collection movement from complete migration.

### Source

- REM-06-446
- `design-notes/06-migration-and-portability-model.md`, Section 70

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-406

### Title

Partial Migration Cannot Create Ambiguous Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Partial migration **MUST NOT** create ambiguous authority.

### Rationale

Scoped movement must not leave clients unable to determine which provider controls each service.

### Source

- REM-06-448
- `design-notes/06-migration-and-portability-model.md`, Section 70

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-407

### Title

Each Service Has One Discoverable Current Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Each service **MUST** have one clearly discoverable current authority unless the protocol explicitly supports replication for that service.

### Rationale

One discoverable authority prevents ambiguity while preserving the explicit exception for protocol-supported replication.

### Source

- REM-06-449
- `design-notes/06-migration-and-portability-model.md`, Section 70

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Non-Normative and Provisional Accounting

## REM-06-447 — Partial-migration scopes

Moving public posts while retaining a private vault, moving only blob storage, moving one application-specific collection and moving Identity resolution without repository hosting remain **non-normative examples**. They generate no catalogue identifier.

## Provisional requirement

`REL-MIG-404` preserves the explicit provisional Relay v0.1 bundled-migration allowance and its condition that service separation remain represented in the data model.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-441`–`REM-06-449`.
- All nine entries are represented or explicitly accounted for.
- Section 71 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-399`.
- Current range: `REL-MIG-400`–`REL-MIG-407`.
- The eight identifiers are continuous and unique.

### Normative-strength verification

- Service separation and independent moves retain `MAY`; service-specific migration retains `SHOULD`.
- Partial-migration classification and discoverable authority retain `MUST`; ambiguous authority retains `MUST NOT`.
- The explicit-replication exception remains visible.
- The Relay v0.1 allowance remains provisional, conditional and non-upgraded.
- Scope examples remain non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The example entry remains outside normative numbering.

---

# Editorial Review Notes

Part 31 preserves future service unbundling while allowing a conditional provisional v0.1 bundle and requiring unambiguous, discoverable authority for every partially migrated service.

This part is ready for founder review and later canonical assembly.

<!-- Part 32 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 32 — Collection Migration, Replication and Mirrors

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the distributed-repository dependency for collection migration, distinguishes replication from migration, and establishes authority and provenance controls for replicas and public mirrors.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 71–73 and verified REM-06 entries `REM-06-450` through `REM-06-467`.

The Relay v0.1 deferral remains provisional. Replica roles and mirror benefits remain non-normative examples.

---

# 3. Requirements

---

## REL-MIG-408

### Title

Collection Migration Requires Distributed-repository Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A collection **MAY** be moved operationally to another Provider only if the Identity and Repository Models support distributed repositories.

### Rationale

Collection-level authority movement depends on a model capable of representing repositories distributed across providers.

### Source

- REM-06-450
- `design-notes/06-migration-and-portability-model.md`, Section 71

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-409

### Title

Relay V0.1 May Defer Collection-level Operational Migration

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** Relay v0.1 **MAY** defer collection-level operational migration while it assumes one canonical primary repository.

### Rationale

The deferral avoids implying distributed write authority in a version whose model assumes one canonical primary repository.

### Source

- REM-06-451
- `design-notes/06-migration-and-portability-model.md`, Section 71

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-410

### Title

Collection Export And Backup May Remain Supported

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Collection-level export and backup **MAY** remain supported even where collection-level operational migration is deferred.

### Rationale

Copying or backing up collection state does not require moving its operational authority.

### Source

- REM-06-452
- `design-notes/06-migration-and-portability-model.md`, Section 71

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-411

### Title

Replication Creates Additional Copy Without Authority Change

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

For this model, an implementation **MUST** treat replication as creation of an additional copy without replication itself changing operational authority.

### Rationale

The definition prevents copying state from being mistaken for migration or activation.

### Source

- REM-06-453
- `design-notes/06-migration-and-portability-model.md`, Section 72

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-412

### Title

Migration Changes Operational Authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

For this model, an implementation **MUST** treat migration as changing operational authority.

### Rationale

Authority transition distinguishes migration from backup, caching and read-only replication.

### Source

- REM-06-454
- `design-notes/06-migration-and-portability-model.md`, Section 72

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-413

### Title

Complete Replica Does Not Become Canonical Automatically

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A replica **MUST NOT** be treated as canonical merely because it contains a complete copy.

### Rationale

Completeness of state is not evidence of authority to accept canonical writes.

### Source

- REM-06-456
- `design-notes/06-migration-and-portability-model.md`, Section 72

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-414

### Title

Identify Canonical Provider

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** clearly identify the canonical Provider.

### Rationale

Clients require an unambiguous provider for canonical operations.

### Source

- REM-06-457
- `design-notes/06-migration-and-portability-model.md`, Section 72

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-415

### Title

Identify Replica Providers

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** clearly identify each Replica Provider.

### Rationale

Replica identification preserves provenance and distinguishes copies from the canonical provider.

### Source

- REM-06-458
- `design-notes/06-migration-and-portability-model.md`, Section 72

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-416

### Title

Identify Replica Freshness

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** clearly identify the freshness of each replica.

### Rationale

Freshness communicates how closely replica state follows the canonical repository.

### Source

- REM-06-459
- `design-notes/06-migration-and-portability-model.md`, Section 72

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-417

### Title

Identify Replica Activation Capability

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** clearly identify whether each replica may be activated.

### Rationale

Activation capability is distinct from current replica status and must be discoverable for recovery decisions.

### Source

- REM-06-460
- `design-notes/06-migration-and-portability-model.md`, Section 72

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-418

### Title

User May Authorise Public Read-only Mirror

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

A user **MAY** authorise a public read-only mirror.

### Rationale

User authorisation permits additional public service copies without transferring canonical write authority.

### Source

- REM-06-461
- `design-notes/06-migration-and-portability-model.md`, Section 73

### Related Invariants

- CI-03
- CI-12
- AI-01

---

## REL-MIG-419

### Title

Mirror Preserves Canonical Record URIs

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A public read-only mirror **MUST** preserve canonical Record URIs.

### Rationale

Mirror access must not create competing logical identifiers for the same records.

### Source

- REM-06-463
- `design-notes/06-migration-and-portability-model.md`, Section 73

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-420

### Title

Mirror Preserves Source Repository Identifier

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A public read-only mirror **MUST** preserve the source Repository Identifier.

### Rationale

The source identifier preserves repository provenance across mirror service.

### Source

- REM-06-464
- `design-notes/06-migration-and-portability-model.md`, Section 73

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-421

### Title

Mirror Preserves Observed Repository Head

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A public read-only mirror **MUST** preserve the observed Repository Head.

### Rationale

The observed head identifies the canonical state represented by the mirror copy.

### Source

- REM-06-465
- `design-notes/06-migration-and-portability-model.md`, Section 73

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-422

### Title

Mirror Preserves Freshness Information

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A public read-only mirror **MUST** preserve freshness information.

### Rationale

Freshness lets users distinguish current canonical state from delayed mirror state.

### Source

- REM-06-466
- `design-notes/06-migration-and-portability-model.md`, Section 73

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-423

### Title

Mirror Cannot Accept Canonical Writes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A public read-only mirror **MUST NOT** accept canonical writes.

### Rationale

Write prohibition preserves the mirror's read-only role and prevents competing authority.

### Source

- REM-06-467
- `design-notes/06-migration-and-portability-model.md`, Section 73

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Non-Normative and Provisional Accounting

## REM-06-455 — Replica roles

Backup, cache, read-only mirror, disaster-recovery copy and search index remain **non-normative examples** of replica roles.

## REM-06-462 — Mirror benefits

Availability, geographic performance, resilience and censorship resistance remain **non-normative examples** of possible mirror benefits.

## Provisional requirement

`REL-MIG-409` preserves the explicit provisional Relay v0.1 deferral of collection-level operational migration while one canonical primary repository is assumed.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-450`–`REM-06-467`.
- All eighteen entries are represented or explicitly accounted for.
- Section 74 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-407`.
- Current range: `REL-MIG-408`–`REL-MIG-423`.
- The sixteen identifiers are continuous and unique.

### Normative-strength verification

- Collection movement, export, backup and mirror authorisation retain `MAY`.
- Model definitions and replica/mirror metadata retain `MUST`; automatic canonical status and mirror writes retain `MUST NOT`.
- The distributed-repository dependency remains explicit.
- The Relay v0.1 deferral remains provisional.
- Replica-role and mirror-benefit examples remain non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example entries remain outside normative numbering.

---

# Editorial Review Notes

Part 32 keeps replication distinct from authority-changing migration, makes replica state discoverable and preserves mirrors as attributable read-only copies rather than canonical writers.

This part is ready for founder review and later canonical assembly.

<!-- Part 33 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 33 — Transfer Performance and Checkpoints

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines recommended large-transfer capabilities and the distinction between verified checkpoint progress and completed migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 74–75 and verified REM-06 entries `REM-06-468` through `REM-06-478`.

Illustrative checkpoint fields remain non-normative and do not establish a final checkpoint schema.

---

# 3. Requirements

---

## REL-MIG-424

### Title

Support Resumable Transfers

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support resumable migration transfers.

### Rationale

Resumability prevents transient interruption from discarding verified transfer progress.

### Source

- REM-06-468
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-425

### Title

Support Chunked Blob Transfer

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support chunked blob transfer.

### Rationale

Chunking allows large blobs to transfer and resume in bounded units.

### Source

- REM-06-469
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-426

### Title

Support Deduplication

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support deduplication during migration.

### Rationale

Deduplication reduces redundant transfer without changing logical migrated state.

### Source

- REM-06-470
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-427

### Title

Support Parallel Verification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support parallel migration verification.

### Rationale

Parallel verification improves throughput while retaining item-level integrity checks.

### Source

- REM-06-471
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-428

### Title

Support Compression

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support compression during migration transfer.

### Rationale

Compression can reduce transfer volume without weakening verification of restored state.

### Source

- REM-06-472
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-429

### Title

Support Incremental Commits

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support incremental commits during migration.

### Rationale

Incremental commit transfer allows progress to follow repository changes without restarting the full migration.

### Source

- REM-06-473
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-430

### Title

Support Transfer Checkpoints

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support migration transfer checkpoints.

### Rationale

Checkpoints record verified progress from which interrupted transfer can resume.

### Source

- REM-06-474
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-431

### Title

Network Failure Should Not Restart Large Migration

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

A failed network connection **SHOULD NOT** require a multi-terabyte migration to restart from the beginning.

### Rationale

Large migrations must tolerate interruption without losing all prior verified progress.

### Source

- REM-06-475
- `design-notes/06-migration-and-portability-model.md`, Section 74

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-432

### Title

Destination May Record Verified Checkpoints

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** record verified migration checkpoints.

### Rationale

Verified checkpoints provide attributable intermediate state for resumable transfer.

### Source

- REM-06-476
- `design-notes/06-migration-and-portability-model.md`, Section 75

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-433

### Title

Checkpoint Cannot Be Mistaken For Completion

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A migration checkpoint **MUST NOT** be treated as evidence that migration is complete.

### Rationale

Intermediate verified progress does not establish completion, activation or full migrated scope.

### Source

- REM-06-478
- `design-notes/06-migration-and-portability-model.md`, Section 75

### Related Invariants

- CI-03
- CI-07
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-477 — Transfer checkpoint content

Migration identifier, last verified commit, verified-blob count, remaining-blob count and update time remain **non-normative example fields**. They establish no final checkpoint schema and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-468`–`REM-06-478`.
- All eleven entries are represented or explicitly accounted for.
- Section 76 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-423`.
- Current range: `REL-MIG-424`–`REL-MIG-433`.
- The ten identifiers are continuous and unique.

### Normative-strength verification

- Performance capabilities retain `SHOULD`; restart-from-beginning behaviour retains `SHOULD NOT`.
- Checkpoint recording retains `MAY`.
- Checkpoint-as-completion treatment retains `MUST NOT`.
- Example checkpoint content remains non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The example entry remains outside normative numbering.

---

# Editorial Review Notes

Part 33 supports resumable, efficient large transfers while preventing intermediate checkpoint evidence from being represented as completed migration.

This part is ready for founder review and later canonical assembly.

<!-- Part 34 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 34 — User Experience and Migration Disclosures

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines ordinary-user understandability and the migration consequences that should be shown without requiring protocol-internal knowledge.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 76 and verified REM-06 entries `REM-06-479` through `REM-06-488`.

---

# 3. Requirements

---

## REL-MIG-434

### Title

Migration Must Be Understandable

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration **MUST** be understandable to ordinary users.

### Rationale

Users must be able to make migration decisions without specialist protocol knowledge.

### Source

- REM-06-479
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-12
- AI-01

---

## REL-MIG-435

### Title

Show What Is Moving

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown what is moving during migration.

### Rationale

Included-scope disclosure makes the authorised transfer understandable.

### Source

- REM-06-480
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-12
- AI-01

---

## REL-MIG-436

### Title

Show What Is Not Moving

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown what is not moving during migration.

### Rationale

Exclusion disclosure prevents partial transfer from appearing complete.

### Source

- REM-06-481
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-437

### Title

Show Service-interruption Status

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown whether service will be interrupted.

### Rationale

Interruption status allows the user to plan for operational impact.

### Source

- REM-06-482
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-438

### Title

Show Application-connectivity Status

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown whether applications will remain connected.

### Rationale

Connectivity status identifies application continuity or reconnection consequences.

### Source

- REM-06-483
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-439

### Title

Show Private-data Support

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown whether private data is supported by the Destination Provider.

### Rationale

Private-data capability materially affects whether protected state can move and remain usable.

### Source

- REM-06-484
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-440

### Title

Show Incompatible Records

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown whether any records are incompatible.

### Rationale

Compatibility disclosure prevents unsupported state from being hidden within a general success claim.

### Source

- REM-06-485
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-441

### Title

Show Source-provider Retention

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown what the Source Provider will retain after migration.

### Rationale

Retention disclosure makes residual source state visible before completion.

### Source

- REM-06-486
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-442

### Title

Show Destination Activation Time

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be shown when the Destination Provider becomes active.

### Rationale

Activation timing communicates when operational authority changes.

### Source

- REM-06-487
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-443

### Title

Commit-hash Knowledge Is Not Required

**Level:** Compliance

**Normative Keyword:** **SHOULD NOT**

### Statement

The user **SHOULD NOT** need to understand commit hashes in order to migrate safely.

### Rationale

The interface must translate integrity state into understandable consequences rather than expose protocol internals as a usability prerequisite.

### Source

- REM-06-488
- `design-notes/06-migration-and-portability-model.md`, Section 76

### Related Invariants

- CI-03
- CI-07
- CI-12

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-479`–`REM-06-488`.
- All ten entries are represented.
- Section 77 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-433`.
- Current range: `REL-MIG-434`–`REL-MIG-443`.
- The ten identifiers are continuous and unique.

### Normative-strength verification

- Ordinary-user understandability retains `MUST`.
- User disclosures retain `SHOULD`.
- Commit-hash knowledge retains `SHOULD NOT` as a migration prerequisite.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 34 makes migration scope, compatibility, continuity, retention and activation understandable without requiring ordinary users to interpret commit hashes.

This part is ready for founder review and later canonical assembly.

<!-- Part 35 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 35 — Destination Provider Comparison

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part catalogues optional dimensions for comparing Destination Providers while preserving the source boundary that comparison remains outside the core protocol.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 77 and verified REM-06 entries `REM-06-489` through `REM-06-498`.

The comparison layer may improve practical Provider competition but remains outside the core protocol.

---

# 3. Requirements

---

## REL-MIG-444

### Title

Compare Supported Relay Version

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by supported Relay version.

### Rationale

Version comparison exposes protocol-capability compatibility.

### Source

- REM-06-489
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-445

### Title

Compare Storage Offering

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by storage offering.

### Rationale

Storage comparison helps evaluate destination capacity and service fit.

### Source

- REM-06-490
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-446

### Title

Compare Price

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by price.

### Rationale

Price comparison supports informed provider selection without becoming a protocol requirement.

### Source

- REM-06-491
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-447

### Title

Compare Jurisdiction

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by jurisdiction.

### Rationale

Jurisdiction comparison surfaces potential differences in protections and obligations.

### Source

- REM-06-492
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-448

### Title

Compare Recovery Options

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by recovery options.

### Rationale

Recovery comparison exposes resilience and authority-restoration capabilities.

### Source

- REM-06-493
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-449

### Title

Compare Private-vault Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by private-vault support.

### Rationale

Private-vault comparison identifies whether protected state can remain supported.

### Source

- REM-06-494
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-450

### Title

Compare Portability Guarantees

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by portability guarantees.

### Rationale

Portability guarantees help users evaluate future exit and migration readiness.

### Source

- REM-06-495
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-451

### Title

Compare Backup Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by backup support.

### Rationale

Backup comparison exposes independently recoverable-state capabilities.

### Source

- REM-06-496
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-452

### Title

Compare Content Policies

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by content policies.

### Rationale

Policy comparison helps identify records that may be restricted, preserved without service or excluded.

### Source

- REM-06-497
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-453

### Title

Compare Application Compatibility

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by application compatibility.

### Rationale

Compatibility comparison helps users anticipate application-continuity consequences.

### Source

- REM-06-498
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-04
- CI-05
- CI-12

---

# 4. Qualification Accounting

Provider comparison remains outside the core protocol. Every dimension is an optional `MAY` capability and is not promoted into a conformance requirement.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-489`–`REM-06-498`.
- All ten entries are represented.
- Section 78 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-443`.
- Current range: `REL-MIG-444`–`REL-MIG-453`.
- The ten identifiers are continuous and unique.

### Normative-strength verification

- Every comparison dimension retains `MAY`.
- The comparison layer remains outside the core protocol.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 35 allows practical provider comparison across capability, cost, jurisdiction, policy and continuity dimensions without making comparison part of core protocol conformance.

This part is ready for founder review and later canonical assembly.

<!-- Part 36 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 36 — Non-authoritative Test Import

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines an optional non-authoritative test import and the prohibitions that prevent test state from being mistaken for active or canonical service.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 78 and verified REM-06 entries `REM-06-499` through `REM-06-504`.

Illustrative inspection capabilities remain non-normative.

---

# 3. Requirements

---

## REL-MIG-454

### Title

Destination May Offer Non-authoritative Test Import

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** offer a non-authoritative test import.

### Rationale

Test import allows compatibility assessment without moving operational authority.

### Source

- REM-06-499
- `design-notes/06-migration-and-portability-model.md`, Section 78

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-455

### Title

Test Import Cannot Publish Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A non-authoritative test import **MUST NOT** publish records.

### Rationale

Publication would expose test state as live content and undermine its non-authoritative status.

### Source

- REM-06-501
- `design-notes/06-migration-and-portability-model.md`, Section 78

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-456

### Title

Test Import Cannot Accept Canonical Writes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A non-authoritative test import **MUST NOT** accept canonical writes.

### Rationale

Canonical write acceptance would create competing authority before activation.

### Source

- REM-06-502
- `design-notes/06-migration-and-portability-model.md`, Section 78

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-457

### Title

Test Import Cannot Change Identity Resolution

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A non-authoritative test import **MUST NOT** change Identity resolution.

### Rationale

Resolution must continue identifying the current authoritative provider during testing.

### Source

- REM-06-503
- `design-notes/06-migration-and-portability-model.md`, Section 78

### Related Invariants

- CI-01
- CI-07
- AI-04

---

## REL-MIG-458

### Title

Test Import Cannot Appear Active

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A non-authoritative test import **MUST NOT** appear as the active Provider.

### Rationale

Clear representation prevents users and applications from mistaking test state for operational authority.

### Source

- REM-06-504
- `design-notes/06-migration-and-portability-model.md`, Section 78

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-500 — Test-import inspection

Record rendering, unsupported schemas, media availability, application compatibility and storage usage remain **non-normative examples** of possible inspection capabilities. They generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-499`–`REM-06-504`.
- All six entries are represented or explicitly accounted for.
- Section 79 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-453`.
- Current range: `REL-MIG-454`–`REL-MIG-458`.
- The five identifiers are continuous and unique.

### Normative-strength verification

- Test-import offering retains `MAY`.
- Publication, canonical writes, resolution change and active-provider appearance retain `MUST NOT`.
- Inspection capabilities remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The example entry remains outside normative numbering.

---

# Editorial Review Notes

Part 36 permits useful pre-migration testing while preventing test state from publishing, writing canonically, changing resolution or appearing operationally active.

This part is ready for founder review and later canonical assembly.

<!-- Part 37 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 37 — Provider Exit Plan

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the portability and recovery information that compliant Providers should publish before closure or insolvency creates an urgent exit.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 79 and verified REM-06 entries `REM-06-505` through `REM-06-512`.

---

# 3. Requirements

---

## REL-MIG-459

### Title

Publish Standard-export Availability

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining standard-export availability.

### Rationale

Advance export disclosure lets users assess whether repository state can be recovered through a standard format.

### Source

- REM-06-505
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-460

### Title

Publish Migration-api Availability

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining migration-API availability.

### Rationale

API disclosure identifies whether interoperable migration can be initiated before provider failure.

### Source

- REM-06-506
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-461

### Title

Publish Backup Options

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining available backup options.

### Rationale

Backup disclosure identifies independent state sources available if ordinary migration becomes impossible.

### Source

- REM-06-507
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-462

### Title

Publish Closure Notice Period

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining the notice period before closure.

### Rationale

Notice-period disclosure communicates the time users should expect for an orderly exit.

### Source

- REM-06-508
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-463

### Title

Publish Unpaid-account Handling

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining how unpaid accounts are handled.

### Rationale

Account-status policy must not remain unknown until a user needs to recover or migrate state.

### Source

- REM-06-509
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-464

### Title

Publish Residual-data Deletion Handling

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining residual-data deletion.

### Rationale

Deletion disclosure communicates how former-provider copies will be handled after exit.

### Source

- REM-06-510
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-465

### Title

Publish Emergency-access Procedure

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Every compliant Provider **SHOULD** publish an exit plan explaining its emergency-access procedure.

### Rationale

Emergency procedure disclosure provides a known path for access or recovery during provider failure.

### Source

- REM-06-511
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-466

### Title

Portability Cannot First Be Discovered At Insolvency

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Provider insolvency **MUST NOT** be the first time users can discover whether their repository is portable.

### Rationale

Portability must be knowable and testable before the provider is unable to assist.

### Source

- REM-06-512
- `design-notes/06-migration-and-portability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-505`–`REM-06-512`.
- All eight entries are represented.
- Section 80 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-458`.
- Current range: `REL-MIG-459`–`REL-MIG-466`.
- The eight identifiers are continuous and unique.

### Normative-strength verification

- Exit-plan disclosures retain `SHOULD`.
- Insolvency-as-first-discovery retains `MUST NOT`.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 37 makes practical portability, backup, closure and emergency-access arrangements discoverable before Provider insolvency or shutdown creates an urgent migration.

This part is ready for founder review and later canonical assembly.

<!-- Part 38 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 38 — Provider Shutdown

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines recommended Provider shutdown conduct and ecosystem assistance for affected users.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 80 and verified REM-06 entries `REM-06-513` through `REM-06-521`.

Residual-data deletion retains the applicable-policy qualification, and transitional resolution is limited to a transition period.

---

# 3. Requirements

---

## REL-MIG-467

### Title

Notify Users Of Planned Shutdown

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** notify users.

### Rationale

Notice gives users time to export, back up or migrate before service ends.

### Source

- REM-06-513
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-468

### Title

Stop Accepting Long-term Commitments

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** stop accepting long-term commitments.

### Rationale

New long-term commitments would conflict with the known end of Provider service.

### Source

- REM-06-514
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-469

### Title

Provide Migration Tools

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** provide migration tools.

### Rationale

Available tooling enables an orderly user exit while the Provider can still participate.

### Source

- REM-06-515
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-470

### Title

Permit Bulk Transfer

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** permit bulk transfer.

### Rationale

Bulk transfer supports practical migration of complete repositories before closure.

### Source

- REM-06-516
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-471

### Title

Publish Signed Shutdown Status

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** publish signed shutdown status.

### Rationale

A signed status makes closure information attributable and verifiable.

### Source

- REM-06-517
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-472

### Title

Maintain Transitional Resolution Or Redirection

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** maintain resolution or redirection for a transition period.

### Rationale

Time-bounded transitional routing helps clients discover migrated services without making the former provider a permanent continuity dependency.

### Source

- REM-06-518
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-473

### Title

Support Recovery Exports

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** support recovery exports.

### Rationale

Recovery exports provide independently held state if ordinary migration cannot complete before closure.

### Source

- REM-06-519
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-474

### Title

Delete Residual Data According To Policy

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Provider planning shutdown **SHOULD** delete residual data according to applicable policy.

### Rationale

Shutdown does not remove the governance conditions applicable to residual user data.

### Source

- REM-06-520
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-475

### Title

Permit Ecosystem Assistance

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** permit ecosystem services to assist users affected by Provider shutdown.

### Rationale

Ecosystem assistance can extend migration and recovery capacity when the shutting-down Provider is constrained.

### Source

- REM-06-521
- `design-notes/06-migration-and-portability-model.md`, Section 80

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Qualification Accounting

- Transitional resolution or redirection remains limited to a transition period.
- Residual-data deletion remains governed by applicable policy.
- Ecosystem assistance does not itself transfer Controller or Recovery Authority.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-513`–`REM-06-521`.
- All nine entries are represented.
- Section 81 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-466`.
- Current range: `REL-MIG-467`–`REL-MIG-475`.
- The nine identifiers are continuous and unique.

### Normative-strength verification

- All shutdown actions and ecosystem assistance retain `SHOULD`.
- Transitional and policy qualifications remain explicit.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 38 supports an orderly Provider shutdown through notice, migration tooling, bulk transfer, signed status, transitional routing, recovery exports and policy-governed cleanup.

This part is ready for founder review and later canonical assembly.

<!-- Part 39 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 39 — Provider Removal and Portability Certification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines identity continuity after ecosystem-directory removal and behavioural verification for portability certification.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 81–82 and verified REM-06 entries `REM-06-522` through `REM-06-526`.

Directory-removal reasons and certification scenarios remain non-normative examples. Directory removal does not determine the status of hosted identities.

---

# 3. Requirements

---

## REL-MIG-476

### Title

Directory Removal Does Not Terminate Hosted Identities

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Removal of a Provider from an ecosystem directory **MUST NOT** by itself terminate Relay Identities hosted by that Provider.

### Rationale

Directory governance cannot become authority to terminate user identities or collapse provider-independent continuity.

### Source

- REM-06-523
- `design-notes/06-migration-and-portability-model.md`, Section 81

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-477

### Title

Users Retain Qualified Migration Ability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Users **MUST** remain able to migrate from a removed Provider where migration is technically and legally possible.

### Rationale

Directory removal must not itself strand user state, while the technical and legal feasibility qualification remains controlling.

### Source

- REM-06-524
- `design-notes/06-migration-and-portability-model.md`, Section 81

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-478

### Title

Certification Verifies Behaviour

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Portability certification **SHOULD** verify Provider behaviour rather than merely reviewing policy documents.

### Rationale

Behavioural testing establishes practical portability instead of relying only on untested claims.

### Source

- REM-06-526
- `design-notes/06-migration-and-portability-model.md`, Section 82

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-522 — Provider-removal reasons

Fraud, security failure, false portability claims, repeated data loss and protocol non-compliance remain **non-normative examples** of possible ecosystem-directory removal reasons. They do not determine hosted-identity status and generate no catalogue identifier.

## REM-06-525 — Certification scenarios

Complete export, independent verification, cross-implementation migration, unknown-schema preservation, Record URI continuity, application reconnection, Source Provider token invalidation and emergency restore remain **non-normative examples** of certification scenarios. They generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-522`–`REM-06-526`.
- All five entries are represented or explicitly accounted for.
- Section 83 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-475`.
- Current range: `REL-MIG-476`–`REL-MIG-478`.
- The three identifiers are continuous and unique.

### Normative-strength verification

- Identity termination prohibition retains `MUST NOT`.
- Qualified migration ability retains `MUST` and “where technically and legally possible”.
- Behavioural certification retains `SHOULD`.
- Removal reasons and certification scenarios remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example entries remain outside normative numbering.

---

# Editorial Review Notes

Part 39 prevents directory governance from terminating hosted identities, preserves qualified migration ability and makes portability certification behavioural rather than documentary.

This part is ready for founder review and later canonical assembly.

<!-- Part 40 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 40 — Required Relay v0.1 Migration Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the operations a compliant Relay v0.1 implementation must support and preserves the provisional first-reference-implementation deferral for advanced partial-service migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 83 and verified REM-06 entries `REM-06-527` through `REM-06-555`.

The required-operation list is retained as independently testable requirements. The final partial-service item remains an explicit provisional implementation deferral rather than a mandatory v0.1 operation.

---

# 3. Requirements

---

## REL-MIG-479

### Title

Request Migration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to request migration.

### Rationale

A defined request operation initiates the migration lifecycle.

### Source

- REM-06-527
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-480

### Title

Describe Migration Scope

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to describe the migration scope.

### Rationale

Scope description makes the authorised transfer boundary explicit.

### Source

- REM-06-528
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-481

### Title

Verify Destination Provider

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to verify the Destination Provider.

### Rationale

Destination verification prevents transfer to an untrusted or unsuitable provider.

### Source

- REM-06-529
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-482

### Title

Authorise Migration

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to authorise migration.

### Rationale

Explicit authorisation binds transfer to valid Controller authority.

### Source

- REM-06-530
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-483

### Title

Create Complete Export

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to create a complete export.

### Rationale

A complete export provides the portable source state required for independent transfer and verification.

### Source

- REM-06-531
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-484

### Title

Create Migration Snapshot

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to create a Migration Snapshot.

### Rationale

A snapshot establishes a stable initial repository boundary for migration.

### Source

- REM-06-532
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-485

### Title

Transfer Repository

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to transfer the repository.

### Rationale

Repository transfer moves canonical history and record state to the destination.

### Source

- REM-06-533
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-486

### Title

Transfer Blobs

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to transfer blobs.

### Rationale

Blob transfer preserves content referenced by migrated repository records.

### Source

- REM-06-534
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-487

### Title

Resume Interrupted Transfer

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to resume an interrupted transfer.

### Rationale

Resumption prevents transient failures from forcing complete transfer restart.

### Source

- REM-06-535
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-488

### Title

Verify Repository History

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to verify repository history.

### Rationale

History verification establishes integrity and continuity of the migrated commit chain.

### Source

- REM-06-536
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-489

### Title

Verify Blob Integrity

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to verify blob integrity.

### Rationale

Blob verification detects missing or corrupted transferred content.

### Source

- REM-06-537
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-490

### Title

Produce Verification Report

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to produce a verification report.

### Rationale

A report records verification outcomes and unresolved migration limitations.

### Source

- REM-06-538
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-491

### Title

Transfer Incremental Commits

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to transfer incremental commits.

### Rationale

Incremental transfer closes changes made after the initial snapshot.

### Source

- REM-06-539
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-492

### Title

Enter Write Freeze

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to enter a write freeze.

### Rationale

A controlled freeze can establish a precise final-cutover boundary.

### Source

- REM-06-540
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-493

### Title

Perform Final Synchronisation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to perform final synchronisation.

### Rationale

Final synchronisation aligns destination state immediately before activation.

### Source

- REM-06-541
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-494

### Title

Confirm Final Repository Head

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to confirm the final Repository Head.

### Rationale

Head confirmation fixes the canonical history boundary accepted for cutover.

### Source

- REM-06-542
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-495

### Title

Update Identity Document

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to update the Identity Document.

### Rationale

The update enables authoritative discovery of destination services.

### Source

- REM-06-543
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-496

### Title

Activate Destination Provider

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to activate the Destination Provider.

### Rationale

Activation establishes destination operational authority.

### Source

- REM-06-544
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-497

### Title

Deactivate Source-provider Writes

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to deactivate Source Provider writes.

### Rationale

Source write deactivation prevents competing canonical histories after cutover.

### Source

- REM-06-545
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-498

### Title

Redirect Source Requests

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to redirect Source Provider requests.

### Rationale

Redirection supports transitional discovery while clients refresh resolution.

### Source

- REM-06-546
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-499

### Title

Reissue Application Credentials

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to reissue application credentials.

### Rationale

Credential reissue binds continued application access to destination authority.

### Source

- REM-06-547
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-500

### Title

Complete Migration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to complete migration.

### Rationale

Completion closes the migration lifecycle with an explicit outcome.

### Source

- REM-06-548
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-501

### Title

Cancel Migration Before Activation

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to cancel migration before activation.

### Rationale

Pre-activation cancellation preserves Controller choice before authority changes.

### Source

- REM-06-549
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-502

### Title

Produce Migration Receipt

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to produce a Migration Receipt.

### Rationale

The receipt provides durable evidence of moved scope and authority transition.

### Source

- REM-06-550
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-503

### Title

Export Recovery Copy

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to export a recovery copy.

### Rationale

Recovery export reduces dependence on current provider availability.

### Source

- REM-06-551
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-504

### Title

Restore From Recovery Copy

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to restore from a recovery copy.

### Rationale

Restoration enables recovery when ordinary source participation is unavailable.

### Source

- REM-06-552
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-505

### Title

Detect Migration Fork

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to detect a migration fork.

### Rationale

Fork detection identifies conflicting histories and possible split-brain authority.

### Source

- REM-06-553
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-506

### Title

Initiate Explicit Fork Resolution

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to initiate explicit fork resolution.

### Rationale

Explicit resolution prevents silent loss or arbitrary branch selection.

### Source

- REM-06-554
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-507

### Title

Advanced Partial-service Migration May Remain Outside First Reference Implementation

**Level:** Architectural — **PROVISIONAL First Reference Implementation**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL — First reference implementation:** advanced partial-service migration **MAY** remain outside the first reference implementation.

### Rationale

The provisional deferral limits initial implementation scope without weakening the data-model separation or later partial-service migration direction.

### Source

- REM-06-555
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- AI-04

---

# 4. Provisional Accounting

`REL-MIG-507` preserves the explicit provisional allowance for advanced partial-service migration to remain outside the first reference implementation. It does not remove the architectural requirement to preserve service separation or promote the deferral beyond the first reference implementation.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-527`–`REM-06-555`.
- All twenty-nine entries are represented.
- Section 84 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-478`.
- Current range: `REL-MIG-479`–`REL-MIG-507`.
- The twenty-nine identifiers are continuous and unique.

### Normative-strength verification

- All twenty-eight required Relay v0.1 operations retain `MUST`.
- Advanced partial-service migration retains provisional `MAY` deferral status for the first reference implementation.
- No required operation is weakened or collapsed into another requirement.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section. Each independently testable operation remains separately catalogued.

---

# Editorial Review Notes

Part 40 provides the complete Relay v0.1 operational migration surface from request and verification through cutover, cancellation, recovery and explicit fork resolution.

This part is ready for founder review and later canonical assembly.

<!-- Part 41 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 41 — Migration Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the identity, repository, record, authority, schema, encryption and failure-state invariants that every migration must preserve.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 84 and verified REM-06 entries `REM-06-556` through `REM-06-570`.

The explicit multi-provider-protocol exception remains attached only to the single-canonical-writer invariant.

---

# 3. Requirements

---

## REL-MIG-508

### Title

Migration Preserves Relay Identifier

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Migration **MUST NOT** change the Relay Identifier.

### Rationale

Identity continuity requires the stable Relay Identifier to survive provider movement.

### Source

- REM-06-556
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-509

### Title

Migration Preserves Repository Identifier

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Migration **MUST NOT** change the Repository Identifier.

### Rationale

Repository continuity requires the canonical repository identifier to remain stable.

### Source

- REM-06-557
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-510

### Title

Migration Preserves Existing Record URIs

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Migration **MUST NOT** change existing Record URIs.

### Rationale

Stable Record URIs preserve references across physical relocation.

### Source

- REM-06-558
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-511

### Title

Destination Authority Requires Controller Approval

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** become authoritative without valid Controller approval.

### Rationale

Operational authority cannot move without the identity's governing approval.

### Source

- REM-06-559
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-512

### Title

Destination Verifies Integrity Before Activation

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** verify repository integrity before activation.

### Rationale

Integrity verification prevents activation over incomplete or corrupted state.

### Source

- REM-06-560
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-513

### Title

Download Alone Does Not Prove Completion

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A data download alone **MUST NOT** be treated as proof of completed migration.

### Rationale

Completion requires verification and authority transition beyond data possession.

### Source

- REM-06-561
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-514

### Title

Single Canonical Writer After Cutover

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

After cutover, an implementation **MUST NOT** permit more than one Provider to accept canonical writes unless an explicit multi-provider protocol is used.

### Rationale

The rule prevents split brain while preserving the explicit multi-provider exception.

### Source

- REM-06-562
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-515

### Title

Provider Tokens Are Not Portable Identity Authority

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

Provider-specific access tokens **MUST NOT** be treated as portable Identity authority.

### Rationale

Provider credentials cannot substitute for continuing identity or Controller authority.

### Source

- REM-06-563
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-516

### Title

Unknown Valid Schemas Survive Migration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Unknown valid schemas **MUST** survive migration.

### Rationale

Destination capability cannot determine whether valid portable state is preserved.

### Source

- REM-06-564
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-517

### Title

Disclose Missing, Unsupported Or Unverified Data

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** disclose missing, unsupported or unverified data.

### Rationale

Disclosure prevents incomplete or uncertain state from being represented as fully migrated.

### Source

- REM-06-565
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-518

### Title

Source Suspension Does Not Terminate Identity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Source Provider suspension **MUST NOT** automatically terminate the Relay Identity.

### Rationale

Provider status is distinct from the continuing protocol identity.

### Source

- REM-06-566
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-519

### Title

Source Cannot Retain Control Through Provider-only Keys

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Source Provider **MUST NOT** retain permanent control through provider-only encryption keys.

### Rationale

Cryptographic dependence must not allow the former provider to retain permanent control.

### Source

- REM-06-567
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-520

### Title

Rollback Cannot Create Competing Canonical Repositories

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A rollback **MUST NOT** create two competing canonical repositories.

### Rationale

Rollback must preserve one canonical authority rather than create split brain.

### Source

- REM-06-568
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-521

### Title

Relationships Reference Stable Identities

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relationships **MUST** continue to reference stable identities rather than Provider locations.

### Rationale

Relationship continuity depends on stable identity targets rather than hosting locations.

### Source

- REM-06-569
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-522

### Title

Failure Leaves Clear Authoritative State

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A migration failure **MUST** leave a clearly identified authoritative repository state.

### Rationale

Failure handling must not leave clients uncertain which repository remains authoritative.

### Source

- REM-06-570
- `design-notes/06-migration-and-portability-model.md`, Section 84

### Related Invariants

- CI-01
- CI-03
- CI-07

---

# 4. Qualification Accounting

`REL-MIG-514` preserves the exception for an explicit multi-provider protocol. The exception does not permit accidental or ambiguous concurrent canonical writers.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-556`–`REM-06-570`.
- All fifteen entries are represented.
- Section 85 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-507`.
- Current range: `REL-MIG-508`–`REL-MIG-522`.
- The fifteen identifiers are continuous and unique.

### Normative-strength verification

- Positive preservation, verification, disclosure and authoritative-state duties retain `MUST`.
- Identifier changes, unauthorised activation, download-only completion, ambiguous writers, portable provider-token authority, identity termination, provider-key control and competing rollback repositories retain `MUST NOT`.
- The explicit multi-provider exception remains visible.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section. Each independently testable invariant remains separately catalogued.

---

# Editorial Review Notes

Part 41 preserves stable identifiers, one accountable authority, schema and encryption portability, truthful disclosure and a clearly authoritative state after failure.

This part is ready for founder review and later canonical assembly.

<!-- Part 42 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 42 — Basic Compliance Scenario

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the recommended outcome of the basic migration compliance test and accounts for the non-normative worked scenario.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 85 and verified REM-06 entries `REM-06-571` through `REM-06-572`.

The concrete Alice scenario remains illustrative and adds no independent protocol requirements.

---

# 3. Requirements

---

## REL-MIG-523

### Title

Basic Implementation Passes Compliance Test

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A basic migration implementation **SHOULD** pass the Section 85 compliance test without changing the Relay Identity, record identifiers, relationships or canonical history.

### Rationale

The test validates an end-to-end migration outcome while preserving the core continuity properties independently specified by the model.

### Source

- REM-06-571
- `design-notes/06-migration-and-portability-model.md`, Section 85

### Related Invariants

- CI-01
- CI-03
- CI-07

---

# 4. Non-Normative Accounting

## REM-06-572 — Alice compliance scenario

The scenario involving Alice, Provider A, Provider B, Repository Heads 100 and 102, continued activity, final synchronisation, activation, application continuity, Record URI continuity and Source Provider cleanup remains a **non-normative example**.

Its concrete identities, Providers, Repository Heads and application names add no protocol requirements and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-571`–`REM-06-572`.
- Both entries are represented or explicitly accounted for.
- Section 86 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-522`.
- Current identifier: `REL-MIG-523`.
- The identifier is continuous and unique.

### Normative-strength verification

- Basic compliance-test success retains `SHOULD`.
- Identity, record, relationship and canonical-history outcomes remain explicit.
- The Alice scenario remains non-normative.

### Traceability verification

The normative requirement cites its verified REM-06 entry and source section. The worked scenario remains outside normative numbering.

---

# Editorial Review Notes

Part 42 concludes the basic compliance scenario without converting its illustrative actors, identifiers or repository heads into normative protocol text.

This part is ready for founder review and later canonical assembly.

<!-- Part 43 -->

# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 43 — Emergency Scenario, Open Questions and Provisional v0.1 Decisions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part accounts for the final emergency scenario, unresolved design questions, provisional Relay v0.1 decisions and the controlling Provider-replaceability principle.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 86–89 and verified REM-06 entries `REM-06-573` through `REM-06-604`.

The emergency scenario remains non-normative. All twelve open questions remain unresolved. Provisional assumptions without explicit RFC 2119 wording remain unnumbered rather than receiving invented normative strength.

---

# 3. Requirements

---

## REL-MIG-524

### Title

Compatible Permission Grants May Continue

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** compatible Permission Grants **MAY** continue after migration.

### Rationale

The permission allows compatible delegated authority to survive while retaining provisional status for the v0.1 grant model.

### Source

- REM-06-595
- `design-notes/06-migration-and-portability-model.md`, Section 88

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-525

### Title

Unknown Schemas Must Be Preserved

**Level:** Constitutional — **PROVISIONAL v0.1**

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** unknown schemas **MUST** be preserved during migration.

### Rationale

Provisional v0.1 preservation prevents destination capability from destroying valid portable state.

### Source

- REM-06-596
- `design-notes/06-migration-and-portability-model.md`, Section 88

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-526

### Title

Source May Provide Temporary Signed Redirects

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** the Source Provider **MAY** provide temporary signed redirects.

### Rationale

Temporary signed redirection can bridge stale discovery without becoming permanent identity authority.

### Source

- REM-06-598
- `design-notes/06-migration-and-portability-model.md`, Section 88

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-527

### Title

Loss Of Unreplicated Recent Commits Is Disclosed

**Level:** Compliance — **PROVISIONAL v0.1**

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** loss of unreplicated recent commits **MUST** be disclosed.

### Rationale

The disclosure prevents emergency recovery from implying complete record continuity where recent history is unavailable.

### Source

- REM-06-602
- `design-notes/06-migration-and-portability-model.md`, Section 88

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-528

### Title

Advanced Migration Modes May Be Deferred

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** advanced zero-downtime migration and partial-service migration **MAY** be deferred.

### Rationale

The deferral bounds initial implementation scope without converting advanced modes into rejected architecture.

### Source

- REM-06-603
- `design-notes/06-migration-and-portability-model.md`, Section 88

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-529

### Title

Provider Must Remain Technically Replaceable

**Level:** Constitutional

**Normative Keyword:** **MAY / MUST**

### Statement

A Relay Provider **MAY** operate a person's digital continuity, but it **MUST** remain technically replaceable without requiring the person to become someone new.

### Rationale

The principle permits Provider operation while making replaceability and continuing identity the controlling portability constraint.

### Source

- REM-06-604
- `design-notes/06-migration-and-portability-model.md`, Section 89

### Related Invariants

- CI-01
- CI-03
- AI-04

---

# 4. Non-Normative Scenario Accounting

## REM-06-573 — Emergency restore scenario

Alice's restoration from Repository Head 98, disclosure of unavailable commits 99 and 100, stable Relay Identifier and application reconnection remain a **non-normative compliance scenario**. It demonstrates identity continuity with incomplete record continuity and generates no catalogue identifier.

---

# 5. Open Questions

The following questions remain unresolved and generate no canonical identifiers:

- `REM-06-574` — mechanism for publishing a replacement Identity Document after Provider disappearance.
- `REM-06-575` — exact keys, devices or Recovery Authorities required for migration.
- `REM-06-576` — portable signed Permission Grants versus destination re-authorisation.
- `REM-06-577` — duration of Source Provider redirects and read-only token support.
- `REM-06-578` — safe transfer or rewrapping of private-encryption keys.
- `REM-06-579` — whether every blob must transfer before cutover.
- `REM-06-580` — eventual temporary dual-provider coordination.
- `REM-06-581` — mandatory independent backup or user-held recovery export.
- `REM-06-582` — evidence determining valid branch authority during split brain.
- `REM-06-583` — representation of records legally unable to move jurisdiction.
- `REM-06-584` — timing for independent Identity, repository, vault and blob Providers.
- `REM-06-585` — reasonable transfer costs and expression of anti-lock-in rules.

---

# 6. Non-Modal Provisional Assumptions

The following Relay v0.1 assumptions remain provisional and unnumbered because the source assigns no explicit RFC 2119 strength:

- `REM-06-586` — one primary active Relay Provider at a time.
- `REM-06-587` — high-authority Controller approval for migration.
- `REM-06-588` — complete provider-independent source export.
- `REM-06-589` — destination repository verification before activation.
- `REM-06-590` — incremental synchronisation after initial transfer.
- `REM-06-591` — acceptability of a short write freeze.
- `REM-06-592` — Identity Document update as authoritative cutover.
- `REM-06-593` — preservation of stable Relay Identifiers, Repository Identifiers and Record URIs.
- `REM-06-594` — replacement of Provider-specific tokens after migration.
- `REM-06-597` — content-hash verification of blobs.
- `REM-06-599` — cessation of Source Provider canonical writes after activation.
- `REM-06-600` — user receipt of a Migration Receipt.
- `REM-06-601` — emergency restoration from a verified export.

The explicit modal decisions `REM-06-595`, `596`, `598`, `602` and `603` are catalogued as `REL-MIG-524`–`528` with visible provisional markers.

---

# 7. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-573`–`REM-06-604`.
- All thirty-two entries are represented or explicitly accounted for.
- Section 89 is the final numbered source section.

### Numbering verification

- Previous final identifier: `REL-MIG-523`.
- Current range: `REL-MIG-524`–`REL-MIG-529`.
- The six identifiers are continuous and unique.

### Normative-strength verification

- No open question receives a normative requirement or identifier.
- Non-modal provisional assumptions receive no invented RFC 2119 keyword.
- Explicit provisional `MAY` and `MUST` decisions retain their source strength and provisional markers.
- The final core principle preserves its `MAY` permission and controlling `MUST` replaceability constraint.

### Traceability verification

Every canonical requirement cites its verified REM-06 entry and source section. The scenario, open questions and non-modal assumptions remain individually traceable outside normative numbering.

---

# Editorial Review Notes

Part 43 closes the extraction catalogue while preserving incomplete emergency recovery, twelve unresolved questions, revisable v0.1 assumptions and Provider replaceability as the controlling migration principle.

This part is ready for founder review and later canonical assembly.
