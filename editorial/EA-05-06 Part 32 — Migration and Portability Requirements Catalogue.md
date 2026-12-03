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
