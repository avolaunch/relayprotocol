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
