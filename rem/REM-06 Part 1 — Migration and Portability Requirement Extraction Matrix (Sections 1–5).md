# REM-06 Part 1 — Migration and Portability Requirement Extraction Matrix (Sections 1–5)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 1–5 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. No requirements from earlier chat-generated drafts have been retained.

---

## Extraction scope

This part covers:

1. Definition
2. Purpose
3. Portability layers
4. Migration actors
5. Controller

Requirement identifiers begin with `REM-06-001`.

---

# 1. Definition

## REM-06-001 — Migration is a controlled transfer of operational responsibility

**Source**  
Section 1: “Relay Migration is the controlled transfer of operational responsibility for a Relay Identity, Relay Repository or related service from one compatible provider to another without breaking continuity.”

**Requirement**  
A Relay Migration MUST be performed as a controlled transfer of operational responsibility from one compatible provider to another.

**Classification**  
Core object definition; operational transfer; provider interoperability.

**Notes**  
Migration is not satisfied by an uncoordinated copy or by making a second provider available without defined authority and cutover.

---

## REM-06-002 — Identity migration scope

**Source**  
Section 1: migration transfers operational responsibility for “a Relay Identity, Relay Repository or related service”.

**Requirement**  
The Migration and Portability Model MUST support transfer of operational responsibility for a Relay Identity between compatible providers.

**Classification**  
Migration scope; identity portability; provider interoperability.

---

## REM-06-003 — Repository migration scope

**Source**  
Section 1: migration transfers operational responsibility for “a Relay Identity, Relay Repository or related service”.

**Requirement**  
The Migration and Portability Model MUST support transfer of operational responsibility for a Relay Repository between compatible providers.

**Classification**  
Migration scope; repository portability; provider interoperability.

---

## REM-06-004 — Related-service migration scope

**Source**  
Section 1: migration transfers operational responsibility for “a Relay Identity, Relay Repository or related service”.

**Requirement**  
The Migration and Portability Model MUST be capable of transferring operational responsibility for a related Relay service where that service is included in the authorised migration scope.

**Classification**  
Migration scope; service portability; extensibility.

**Notes**  
The source does not make every related service mandatory in every migration. The authorised scope determines which services are transferred.

---

## REM-06-005 — Migration must not break continuity

**Source**  
Section 1: migration occurs “without breaking continuity.”

**Requirement**  
A Relay Migration MUST preserve continuity across the transfer of operational responsibility.

**Classification**  
Core migration invariant; continuity; provider independence.

**Notes**  
Sections 1 and 2 identify the continuity properties decomposed below. This requirement does not imply that every migration must be free of a short, controlled service interruption.

---

## REM-06-006 — Relay Identifier continuity

**Source**  
Section 1: “A successful migration must preserve: the Relay Identifier”.

**Requirement**  
A successful migration MUST preserve the Relay Identifier.

**Classification**  
Identity continuity; stable identifier; migration invariant.

---

## REM-06-007 — Repository identity continuity

**Source**  
Section 1: “A successful migration must preserve: repository identity”.

**Requirement**  
A successful migration MUST preserve the identity of each migrated Relay Repository.

**Classification**  
Repository continuity; stable identifier; migration invariant.

---

## REM-06-008 — Record URI continuity

**Source**  
Section 1: “A successful migration must preserve: Record URIs”.

**Requirement**  
A successful migration MUST preserve Record URIs for migrated records.

**Classification**  
Record continuity; reference stability; migration invariant.

---

## REM-06-009 — Valid repository history continuity

**Source**  
Section 1: “A successful migration must preserve: valid repository history”.

**Requirement**  
A successful migration MUST preserve valid repository history within the authorised migration scope.

**Classification**  
Repository history; integrity; migration invariant.

**Notes**  
“Valid” does not require invalid or unverifiable history to be accepted as canonical. Later verification requirements govern detection and handling of such material.

---

## REM-06-010 — Active relationship continuity

**Source**  
Section 1: “A successful migration must preserve: active relationships”.

**Requirement**  
A successful migration MUST preserve active Relay Relationships within the authorised migration scope.

**Classification**  
Relationship continuity; migration invariant; provider independence.

---

## REM-06-011 — Supported application-access continuity

**Source**  
Section 1: “A successful migration must preserve: supported application access”.

**Requirement**  
A successful migration MUST preserve supported application access or provide a protocol-valid continuity mechanism for that access.

**Classification**  
Application continuity; access portability; migration invariant.

**Notes**  
The source qualifies this property as “supported”. It does not require the destination to support every source-specific application feature or credential. Later sections distinguish provider-independent grants from provider-specific tokens.

---

## REM-06-012 — Public discoverability continuity

**Source**  
Section 1: “A successful migration must preserve: public discoverability”.

**Requirement**  
A successful migration MUST preserve public discoverability of the migrated Relay Identity and its publicly discoverable services.

**Classification**  
Discovery continuity; resolution; migration invariant.

---

## REM-06-013 — Authorised-controller continuity

**Source**  
Section 1: “A successful migration must preserve: control by the same authorised identity.”

**Requirement**  
A successful migration MUST preserve control by the same authorised Relay Identity.

**Classification**  
Control continuity; authority; migration invariant.

**Notes**  
Provider replacement must not transfer identity control to the destination provider or to a different identity merely because that party operates the destination service.

---

## REM-06-014 — Data download alone is not migration

**Source**  
Section 1: “Migration is not merely downloading data.”

**Requirement**  
An implementation MUST NOT claim completion of Relay Migration solely because it permits data download or export.

**Classification**  
Compliance boundary; operational portability; anti-lock-in.

---

## REM-06-015 — Destination operational capability

**Source**  
Section 1: migration is “the process through which a new provider becomes capable of serving and operating the same persistent digital identity.”

**Requirement**  
A completed migration MUST result in the destination provider being capable of serving and operating the same persistent digital identity within the authorised migration scope.

**Classification**  
Operational portability; destination capability; identity continuity.

---

# 2. Purpose

## REM-06-016 — Provider independence must be operationally real

**Source**  
Section 2: “The Migration and Portability Model exists to make provider independence real.”

**Requirement**  
The Migration and Portability Model MUST provide operationally effective provider independence rather than portability limited to nominal data ownership.

**Classification**  
Core purpose; provider independence; anti-lock-in.

---

## REM-06-017 — Data ownership claims are insufficient where the provider remains indispensable

**Source**  
Section 2: “Without migration, a provider may claim that the user owns their data while still remaining operationally indispensable.”

**Requirement**  
An implementation MUST NOT treat a claim of user data ownership as sufficient evidence of Relay portability where the incumbent provider remains operationally indispensable to the identity or repository.

**Classification**  
Compliance boundary; anti-lock-in; operational portability.

---

## REM-06-018 — Provider exit without a new identity

**Source**  
Section 2: Relay portability must allow a person to “leave a provider without creating a new identity”.

**Requirement**  
Relay portability MUST allow a person to leave a provider without creating a new Relay Identity.

**Classification**  
Identity portability; provider exit; continuity.

---

## REM-06-019 — Canonical-record continuity

**Source**  
Section 2: Relay portability must allow a person to “retain the same canonical records”.

**Requirement**  
Relay portability MUST allow a person to retain the same canonical Relay Records across a compatible provider migration.

**Classification**  
Record portability; canonical continuity; provider independence.

---

## REM-06-020 — Incoming-reference continuity

**Source**  
Section 2: Relay portability must allow a person to “preserve references from other identities”.

**Requirement**  
Relay portability MUST preserve valid references made by other identities to the migrated identity, repositories and records.

**Classification**  
Reference continuity; relationship portability; interoperability.

---

## REM-06-021 — Continued use of compatible applications

**Source**  
Section 2: Relay portability must allow a person to “continue using compatible applications”.

**Requirement**  
Relay portability MUST allow a person to continue using compatible applications after migration, subject to destination capabilities and any protocol-required credential renewal or re-authorisation.

**Classification**  
Application portability; continuity; qualified compatibility.

---

## REM-06-022 — Proof that transferred records were not altered

**Source**  
Section 2: Relay portability must allow a person to “prove that transferred records were not altered”.

**Requirement**  
Relay portability MUST provide verifiable evidence that transferred records were not altered during migration.

**Classification**  
Integrity; verification; record portability.

---

## REM-06-023 — Recovery from provider failure

**Source**  
Section 2: Relay portability must allow a person to “recover from provider failure”.

**Requirement**  
The Migration and Portability Model MUST support recovery from provider failure without requiring abandonment of the persistent Relay Identity.

**Classification**  
Resilience; provider failure; identity continuity.

---

## REM-06-024 — Repeat migration

**Source**  
Section 2: Relay portability must allow a person to “move again in the future”.

**Requirement**  
A successful migration MUST preserve the ability to migrate again to another compatible provider in the future.

**Classification**  
Repeat portability; anti-lock-in; provider independence.

---

## REM-06-025 — Provider-replacement test

**Source**  
Section 2: “The primary test is: Can the user replace the current provider while remaining recognisably and technically the same Relay Identity?”

**Requirement**  
An implementation MUST NOT claim full Relay portability unless the user can replace the current provider while remaining recognisably and technically the same Relay Identity.

**Classification**  
Primary compliance test; identity continuity; provider replaceability.

**Notes**  
This test requires both human-recognisable continuity and protocol-level identity continuity; either property alone is insufficient.

---

# 3. Portability layers

## REM-06-026 — Data portability

**Source**  
Section 3.1: “The user can obtain a usable copy of their records and blobs.”

**Requirement**  
Relay portability MUST support data portability by allowing the user to obtain a usable copy of their records and blobs.

**Classification**  
Data portability; records; blobs.

---

## REM-06-027 — Identity portability

**Source**  
Section 3.2: “The same Relay Identifier remains valid after the provider changes.”

**Requirement**  
Relay portability MUST support identity portability by preserving validity of the same Relay Identifier after a provider change.

**Classification**  
Identity portability; stable identifier; provider independence.

---

## REM-06-028 — Operational portability

**Source**  
Section 3.3: “The new provider can accept authorised commits and serve the repository.”

**Requirement**  
Relay portability MUST support operational portability by enabling the destination provider to accept authorised commits and serve the migrated repository after valid activation.

**Classification**  
Operational portability; repository service; authorised writes.

---

## REM-06-029 — Relationship portability

**Source**  
Section 3.4: “Existing relationships continue to point to the same identities and records.”

**Requirement**  
Relay portability MUST support relationship portability by ensuring that existing relationships continue to point to the same identities and records after migration.

**Classification**  
Relationship portability; reference continuity; interoperability.

---

## REM-06-030 — Application portability

**Source**  
Section 3.5: “Compatible applications can discover and interact with the new provider without requiring the user to rebuild their digital presence.”

**Requirement**  
Relay portability MUST support application portability by allowing compatible applications to discover and interact with the destination provider without requiring the user to rebuild their digital presence.

**Classification**  
Application portability; discovery; user continuity.

---

## REM-06-031 — Data portability alone is insufficient

**Source**  
Section 3: “A system does not satisfy Relay portability merely by supporting data portability.”

**Requirement**  
A system MUST NOT claim Relay portability solely because it supports data portability.

**Classification**  
Compliance boundary; layered portability; anti-lock-in.

---

# 4. Migration actors

## REM-06-032 — Migration actor roles

**Source**  
Section 4 lists Controller, Source Provider, Destination Provider, Identity Resolution Service, Authorised Applications, Repository Verifier, Blob Storage Provider and Recovery Authority as actors that a migration may involve.

**Requirement**  
The Migration and Portability Model MUST be capable of representing the Controller, Source Provider, Destination Provider, Identity Resolution Service, Authorised Applications, Repository Verifier, Blob Storage Provider and Recovery Authority roles where those roles participate in a migration.

**Classification**  
Actor model; role representation; migration coordination.

**Notes**  
The source states that a migration “may involve” these actors. It does not require every role to be present as a separate participant in every migration.

---

## REM-06-033 — Conceptual separation of actor roles

**Source**  
Section 4: “Some of these roles may be performed by the same organisation, but they remain conceptually distinct.”

**Requirement**  
An implementation MUST preserve the conceptual distinction between migration actor roles even where one organisation performs more than one role.

**Classification**  
Role separation; accountability; security architecture.

**Notes**  
Organisational consolidation does not merge the authority, duties or verification claims associated with distinct roles.

---

# 5. Controller

## REM-06-034 — Controller is the migration-approval authority

**Source**  
Section 5: “The Controller is the authority that approves migration.”

**Requirement**  
The Controller MUST be the authority that approves a Relay Migration.

**Classification**  
Controller authority; migration approval; governance.

---

## REM-06-035 — Migration is a high-authority operation

**Source**  
Section 5: “Migration is a high-authority operation.”

**Requirement**  
An implementation MUST treat migration as a high-authority operation.

**Classification**  
Security; authority level; migration control.

---

## REM-06-036 — Ordinary application access is insufficient

**Source**  
Section 5: “Approval must not be inferred merely because an application has ordinary repository access.”

**Requirement**  
An implementation MUST NOT infer migration approval solely from an application’s ordinary repository access.

**Classification**  
Authority separation; access control; forced-migration protection.

---

## REM-06-037 — Explicit destination-provider authorisation

**Source**  
Section 5: “The controller must explicitly authorise: the destination provider”.

**Requirement**  
The Controller MUST explicitly authorise the destination provider for a migration.

**Classification**  
Explicit authorisation; destination selection; controller authority.

---

## REM-06-038 — Explicit authorisation of moved repositories or services

**Source**  
Section 5: “The controller must explicitly authorise: the repositories or services being moved”.

**Requirement**  
The Controller MUST explicitly authorise each repository or service being moved.

**Classification**  
Explicit authorisation; resource scope; controller authority.

---

## REM-06-039 — Explicit migration-scope authorisation

**Source**  
Section 5: “The controller must explicitly authorise: the migration scope”.

**Requirement**  
The Controller MUST explicitly authorise the migration scope.

**Classification**  
Explicit authorisation; scope limitation; controller authority.

---

## REM-06-040 — Explicit destination-activation authorisation

**Source**  
Section 5: “The controller must explicitly authorise: the activation of the destination”.

**Requirement**  
The Controller MUST explicitly authorise activation of the destination provider.

**Classification**  
Explicit authorisation; activation; cutover control.

---

## REM-06-041 — Explicit source-retirement authorisation

**Source**  
Section 5: “The controller must explicitly authorise: the retirement of the source provider.”

**Requirement**  
The Controller MUST explicitly authorise retirement of the source provider from the migrated operational role.

**Classification**  
Explicit authorisation; source retirement; cutover control.

**Notes**  
Retirement from the operational role is distinct from later residual-data retention or deletion, which remains governed by applicable policy and requirements.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 1–5 of `design-notes/06-migration-and-portability-model.md`.
- Section 6 and later source-provider, transfer and lifecycle requirements were excluded as independent requirements.
- Later concepts are mentioned only where necessary to preserve an explicit qualification already present in Sections 1–5.

## Numbering verification

- First requirement: `REM-06-001`.
- Final requirement: `REM-06-041`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.
- No requirement identifiers were inherited from earlier chat-generated drafts.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Notes are included wherever a qualification, boundary or role distinction needs preservation.
- Every requirement is traceable to an explicit source sentence, list item, definition or necessary decomposition of a compound statement.
- The eight successful-migration preservation properties, five portability layers and five explicit Controller approvals were extracted individually because each is independently testable.

## Normative-language verification

- Explicit source “must” statements are represented using `MUST` or `MUST NOT`.
- Descriptive definitions and purpose statements were converted into testable requirements without adding obligations beyond the source model.
- Source qualifications including “related service”, “supported application access”, “compatible applications”, “may involve” and “may be performed by the same organisation” remain explicit.
- Data export is not overstated as migration, and short controlled interruption is not prohibited by the general continuity requirement.

## Editorial verification

- Migration remains a controlled transfer of operational responsibility rather than a data-download feature.
- Stable identity, repository, record, history, relationship, application, discovery and controller continuity are preserved as distinct guarantees.
- All five portability layers remain independently represented, and data portability alone remains insufficient.
- Migration actors remain conceptually distinct even when one organisation performs multiple roles.
- Controller approval remains explicit and is not inferred from ordinary application access.
