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

