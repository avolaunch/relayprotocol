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
