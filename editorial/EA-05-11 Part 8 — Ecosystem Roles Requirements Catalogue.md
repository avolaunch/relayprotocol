# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 8 — Provider-Operated Roles, Internal Barriers and Explicit Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider-operated Resolver and Indexer roles, combined-role disclosure, internal data barriers and explicit authority.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-11-167–179`. Section 41 and later least-authority requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-156

### Title

Provider-operated Resolver permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY** operate a Resolver.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-167
- `design-notes/11-ecosystem-roles.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-157

### Title

Provider-operated Resolver interoperability

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider-operated Resolver **MUST** be capable of resolving identities hosted by other Providers where the Relay protocol supports those identities.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-168
- `design-notes/11-ecosystem-roles.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-158

### Title

No anti-migration Resolver degradation

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider-operated Resolver **MUST NOT** return preferentially false or incomplete results merely to discourage migration.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-169
- `design-notes/11-ecosystem-roles.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-159

### Title

Provider-operated public Indexer permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY** index public content hosted by itself and other Providers.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-170
- `design-notes/11-ecosystem-roles.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-160

### Title

Provider-operated Indexer data distinctions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider-operated Indexer **MUST** distinguish:

1. canonical Repository data;
2. indexed copies;
3. Provider-internal administrative data; and
4. private hosting data.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-171
- `design-notes/11-ecosystem-roles.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-161

### Title

Hosting access does not grant private indexing authority

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Hosting access **MUST NOT** grant indexing authority over private Records.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-172
- `design-notes/11-ecosystem-roles.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-162

### Title

Combined-role disclosure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

An organisation performing several Relay roles **SHOULD** disclose:

1. each role;
2. which legal entity operates each role;
3. which data each role accesses;
4. which Permissions apply;
5. whether data crosses role boundaries;
6. how users can disable optional roles; and
7. whether the roles share infrastructure.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-173
- `design-notes/11-ecosystem-roles.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-163

### Title

No authority from technical access

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Relay ecosystem role **MUST NOT** receive authority merely because it possesses technical access.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-177
- `design-notes/11-ecosystem-roles.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-164

### Title

Valid authority bases

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay authority **MUST** be established by one or more of:

1. protocol role;
2. Permission Grant;
3. Controller delegation;
4. public-access rule;
5. signed Credential;
6. service designation; or
7. lawful requirement.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-179
- `design-notes/11-ecosystem-roles.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-174`: Internal-barrier need is non-normative context remains non-normative.
- `REM-11-175`: Internal-barrier examples are non-normative remains non-normative.
- `REM-11-176`: Policy-only insufficiency is non-normative consideration remains non-normative.
- `REM-11-178`: Technical-access examples are non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-167–179` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-11-167–179`.
- Numbering: `REL-ECO-156–164`, continuous after `REL-ECO-155`.
- Normative entries: 9; accounted non-normative, unresolved or provisional entries: 4.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 8 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.
