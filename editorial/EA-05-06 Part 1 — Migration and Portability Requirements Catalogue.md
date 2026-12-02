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

