# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 11 — Actor Interaction Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider and Backup Provider, Resolver and Provider, Application and AI Service, Indexer and Feed Generator, and Schema Publisher and Application interactions.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-11-208–223`. Section 56 and later Credential interaction requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-185

### Title

Provider-to-Backup transfer

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY**, under Controller authority, send the following to a Backup Provider:

1. Commits;
2. encrypted Blobs;
3. Schemas; and
4. Identity Document history.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-208
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-186

### Title

Backup replication is not canonical authority

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Backup Provider **MUST NOT** become canonical merely through replication.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-209
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-187

### Title

Resolver locates designated Provider

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Resolver **MUST** locate the Provider designated by the current Identity Document.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-210
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-188

### Title

Provider does not own Resolver

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** own the Resolver merely because the Resolver locates that Provider.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-211
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-189

### Title

Resolver does not assign Provider

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Resolver **MUST NOT** assign the Provider.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-212
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-190

### Title

Resolver and Provider identity-authority basis

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Resolver and Provider **MUST** rely on valid identity authority.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-213
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-191

### Title

Application delegation to AI Service

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** delegate processing to an AI Service.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-214
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-192

### Title

AI delegation permission disclosure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The user-facing Permission model **SHOULD** identify:

1. the AI Service where relevant;
2. Records shared;
3. activity performed;
4. retention;
5. training use; and
6. human review.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-215
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-193

### Title

Application responsibility for AI scope

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** remain responsible for ensuring that a delegated AI Service operates within the granted scope.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-216
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-194

### Title

Indexer data provision to Feed Generator

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Indexer **MAY** provide searchable data to a Feed Generator.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-217
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-195

### Title

Feed Generator ranking permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Feed Generator **MAY** rank indexed Records.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-218
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-196

### Title

Indexer and Feed Generator canonicality boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Indexer or Feed Generator **MUST NOT** become canonical merely through indexing or ranking.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-219
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-197

### Title

Indexer and Feed Generator provenance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Indexer and Feed Generator **MUST** retain source provenance.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-220
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-198

### Title

Schema Publisher format role

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Schema Publisher **MUST** be treated as defining a Record format rather than owning Records using that format.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-221
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-199

### Title

Application Schema implementation role

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** implement a Record format defined by a Schema Publisher.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-222
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-200

### Title

No Publisher exclusion of compatible Applications

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Publisher **MUST NOT** prevent compatible Applications from reading user-owned Records merely because it originally designed the Schema.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-223
- `design-notes/11-ecosystem-roles.md`, Sections 51–55

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- No non-normative, unresolved or provisional entries occur in this range.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-208–223` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-11-208–223`.
- Numbering: `REL-ECO-185–200`, continuous after `REL-ECO-184`.
- Normative entries: 16; accounted non-normative, unresolved or provisional entries: 0.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example, open question or provisional decision is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 11 preserves role-bound authority and keeps canonicality, ownership, purpose limitation, migration and digital continuity boundaries explicit.

This part is ready for founder review and later canonical assembly.
