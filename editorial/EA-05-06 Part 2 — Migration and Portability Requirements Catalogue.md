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

