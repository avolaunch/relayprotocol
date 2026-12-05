# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 12 — Credential, Witness and Prohibited Role Confusion

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Credential Issuer and Holder, Witness and Provider, and the first prohibited-role-confusion cases.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-11-224–237`. Section 61 and later role-confusion requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-201

### Title

Issuer control of signed claim

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Credential Issuer **MUST** retain control of its signed claim.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-224
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-202

### Title

Holder control of Credential presentation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Credential Holder **MUST** control whether and how a Credential is presented.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-225
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-203

### Title

Issuer-Holder broader-authority boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Credential Issuer and Holder **MUST NOT** control the other's broader identity or Repository merely through the Credential relationship.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-226
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-204

### Title

Witness observation of Provider-served state

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Witness **MAY** observe states served by a Provider.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-227
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-205

### Title

Witness inconsistency exposure

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Witness **MAY** expose inconsistency in observed Provider-served states.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-228
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-206

### Title

Witness cannot replace Controller authority

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Witness **MUST NOT** replace the Controller's identity authority merely because it observed one state.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-229
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-207

### Title

No Provider hosting-ownership claim

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** claim that hosting a Repository makes the Provider the owner of the identity or Records.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-230
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-208

### Title

Hosting authority is operational and replaceable

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Hosting authority **MUST** remain operational and replaceable.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-232
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-209

### Title

No Application-local durable identity dependency

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** require a user's durable identity to exist only as an Application-local identifier.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-233
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-210

### Title

Application-local identifiers permitted

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Application-local identifiers **MAY** exist.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-235
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-211

### Title

Relay Identifier portable anchor

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relay Identifier **MUST** remain the portable identity anchor when Application-local identifiers exist.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-236
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-212

### Title

Indexer cache is not authoritative over newer or deleted state

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Indexer **MUST NOT** present its cached Record as authoritative when the source Repository reports a newer state or deletion.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-237
- `design-notes/11-ecosystem-roles.md`, Sections 56–60

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-231`: Hosting-ownership statement is non-normative example remains non-normative.
- `REM-11-234`: Application-local identifier is non-normative example remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-224–237` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-11-224–237`.
- Numbering: `REL-ECO-201–212`, continuous after `REL-ECO-200`.
- Normative entries: 12; accounted non-normative, unresolved or provisional entries: 2.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example, open question or provisional decision is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 12 preserves role-bound authority and keeps canonicality, ownership, purpose limitation, migration and digital continuity boundaries explicit.

This part is ready for founder review and later canonical assembly.
