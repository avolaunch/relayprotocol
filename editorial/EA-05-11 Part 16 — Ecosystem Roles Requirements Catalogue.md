# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 16 — Multi-Role Compliance Scenario

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the multi-role company compliance scenario and its Provider, Application, Resolver, Indexer, AI and migration boundaries.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Section 75 and `REM-11-275–295`. Section 76 and later open design questions are deferred.

---

# 3. Requirements

---

## REL-ECO-247

### Title

Hosting-role capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Provider operating the hosting role **MAY** validate Commits, serve Records, create exports and support migration.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-276
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-248

### Title

Hosting does not grant AI-training authority

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** use hosted private Records for AI training merely because it stores them.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-277
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-249

### Title

Application action within approved Grant

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** act only within its approved Permission Grant.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-279
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-250

### Title

Shared ownership does not remove Grant requirement

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Shared corporate ownership between an Application and Provider **MUST NOT** remove the requirement for a valid Permission Grant.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-280
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-251

### Title

Resolver returns signed Identity Document

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Resolver **MUST** resolve a Relay Identifier to the current signed Identity Document.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-281
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-252

### Title

Resolver cross-Provider operation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Resolver **MUST** resolve supported identities hosted by other Providers.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-282
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-253

### Title

Resolver migration accuracy

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

After migration, a Resolver **MUST NOT** falsely return the source Provider as current.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-283
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-254

### Title

Public Indexer scope

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Indexer **MAY** index public Records.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-284
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-255

### Title

No private-draft indexing

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Indexer **MUST NOT** index private Records without authority.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-285
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-256

### Title

Indexer deletion processing

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

When a source Repository deletes an indexed public Record, the Indexer **MUST** process the deletion Event and update its index.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-286
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-257

### Title

AI summary production within approval

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An AI Service **MAY** produce an output only within its approved processing scope.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-288
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-258

### Title

No AI general training outside approval

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An AI Service **MUST NOT** use authorised Records for general model training without separate authority.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-289
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-259

### Title

Source Provider stops canonical writes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The source Provider **MUST** stop canonical writes after migration cutover.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-290
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-260

### Title

Application continuity after migration

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** remain connected after migration if its Permission Grant continues.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-291
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-261

### Title

Public Indexer continuity after migration

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Indexer **MAY** continue indexing public Records from the destination Provider after migration.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-292
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-262

### Title

Resolver destination update

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

After migration, a Resolver **MUST** return the destination Provider as current when designated by valid identity authority.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-293
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-263

### Title

Shared-owner roles remain separate

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Roles **MUST** remain operationally separate despite shared corporate ownership.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-294
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-264

### Title

Compliance-scenario boundary condition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A system claiming compliance with the basic Ecosystem Roles objective **MUST** maintain the authority, Permission, privacy, migration and role-separation boundaries demonstrated by the scenario.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-295
- `design-notes/11-ecosystem-roles.md`, Section 75

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-275`: Scenario actors and values are non-normative remains non-normative.
- `REM-11-278`: Application Permission Request is non-normative example remains non-normative.
- `REM-11-287`: AI feature request is non-normative example remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-275–295` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Section 75; `REM-11-275–295`.
- Numbering: `REL-ECO-247–264`, continuous after `REL-ECO-246`.
- Normative entries: 18; accounted non-normative, unresolved or provisional entries: 3.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example, open question or provisional decision is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 16 preserves role-bound authority and keeps canonicality, ownership, purpose limitation, migration and digital continuity boundaries explicit.

This part is ready for founder review and later canonical assembly.
