# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 15 — Required Capabilities and Role Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines required Controller capabilities, recommended service-role and audit capabilities, and the fifteen Ecosystem Roles invariants.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 71–74 and `REM-11-256–274`. Section 75 and the compliance scenario are deferred.

---

# 3. Requirements

---

## REL-ECO-228

### Title

Controller inspection and replacement capabilities

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant implementation **MUST** allow the Controller to:

1. inspect service roles;
2. inspect connected Applications;
3. inspect the current Provider;
4. inspect Recovery Authority;
5. inspect backups and Mirrors;
6. inspect active Subscriptions;
7. revoke delegated authority;
8. change Provider; and
9. replace Applications.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-256
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-229

### Title

Service-role capabilities

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A service actor **SHOULD** support:

1. publishing a role Manifest;
2. publishing public keys;
3. declaring protocol versions;
4. declaring capabilities;
5. declaring data practices;
6. rotating keys;
7. reporting a security incident;
8. reporting service suspension;
9. updating its role Manifest; and
10. terminating service cleanly.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-257
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-230

### Title

Role-audit capabilities

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Relay ecosystem **SHOULD** make it possible to determine:

1. which actor performed an action;
2. under which role;
3. under which authority;
4. against which resource;
5. at what time; and
6. with what result.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-258
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-231

### Title

Role-invariant permanence

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Ecosystem Roles Model invariants **MUST** always remain true.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-259
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-232

### Title

No automatic cross-role authority invariant

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Performing one Relay role **MUST NOT** automatically grant the authority of another role.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-260
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-233

### Title

Provider identity-ownership invariant

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** own the Relay Identities it hosts.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-261
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-234

### Title

Application Record-ownership invariant

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** own Records it creates under user authority.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-262
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-235

### Title

Resolver authority-assignment invariant

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Resolver **MUST NOT** assign identity authority.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-263
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-236

### Title

Indexer canonical-source invariant

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Indexer **MUST NOT** become the canonical source of indexed Records.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-264
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-237

### Title

Backup activation invariant

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Backup Provider **MUST NOT** become active merely because it holds a copy.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-265
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-238

### Title

Schema Publisher Record-ownership invariant

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Publisher **MUST NOT** own Records encoded with its Schema.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-266
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-239

### Title

Witness authority invariant

**Level:** Architectural

**Normative Keyword:** **MAY / MUST NOT**

### Statement

A Witness **MAY** observe authority but **MUST NOT** become authority merely through observation.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-267
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-240

### Title

Credential Verifier integrity invariant

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Credential Verifier **MUST NOT** own or rewrite the Credential it verifies.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-268
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-241

### Title

Moderation target-integrity invariant

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Moderation Label Provider **MUST NOT** alter the target Record.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-269
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-242

### Title

AI activity-separation invariant

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An AI Service **MUST** distinguish inference from training and other AI activities.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-270
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-243

### Title

Combined-role declaration and authorisation invariant

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Combined roles **MUST** remain separately declared and separately authorised.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-271
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-244

### Title

Technical-possession purpose invariant

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Technical possession of data **MUST NOT** imply permission to use it for another purpose.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-272
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-245

### Title

Delegated-authority invariant

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Delegated authority **MUST** remain limited, attributable and revocable.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-273
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-246

### Title

Governance ownership invariant

**Level:** Architectural

**Normative Keyword:** **MAY / MUST NOT**

### Statement

The Relay Governance Body **MAY** govern the protocol but **MUST NOT** own Relay Identities or Repositories.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-274
- `design-notes/11-ecosystem-roles.md`, Sections 71–74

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

Every normative identifier in `REM-11-256–274` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 71–74; `REM-11-256–274`.
- Numbering: `REL-ECO-228–246`, continuous after `REL-ECO-227`.
- Normative entries: 19; accounted non-normative, unresolved or provisional entries: 0.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example, open question or provisional decision is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 15 preserves role-bound authority and keeps canonicality, ownership, purpose limitation, migration and digital continuity boundaries explicit.

This part is ready for founder review and later canonical assembly.
