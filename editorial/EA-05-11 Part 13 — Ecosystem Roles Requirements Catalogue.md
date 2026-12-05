# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 13 — Canonicality, Verification, Moderation and Schema Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Resolver, Backup Provider, Verifier, moderation and Schema Publisher role-confusion boundaries.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-11-238–246`. Section 66 and later AI-processing requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-213

### Title

Resolver returns verifiable identity information

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Resolver **MUST** return verifiable identity information.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-238
- `design-notes/11-ecosystem-roles.md`, Sections 61–65

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-214

### Title

Resolver consultation does not create identity ownership

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Resolver **MUST NOT** own or assign an identity merely because Applications consult it.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-239
- `design-notes/11-ecosystem-roles.md`, Sections 61–65

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-215

### Title

Backup Provider activation authority

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Backup Provider **MUST NOT** begin serving canonical writes without valid activation or migration authority.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-240
- `design-notes/11-ecosystem-roles.md`, Sections 61–65

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-216

### Title

Verifier signed-claim proof

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Verifier **MAY** prove that a signed claim exists.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-241
- `design-notes/11-ecosystem-roles.md`, Sections 61–65

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-217

### Title

Verification does not necessarily prove factual correctness

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Verification that a signed claim exists **MUST NOT** be treated as necessarily proving that the claim is factually correct.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-242
- `design-notes/11-ecosystem-roles.md`, Sections 61–65

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-218

### Title

Policy-based Record hiding permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Application or Moderation Label Provider **MAY** hide a valid Record under its policy.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-243
- `design-notes/11-ecosystem-roles.md`, Sections 61–65

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-219

### Title

Policy violation is not cryptographic invalidity

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Application or Moderation Label Provider **MUST NOT** present a Record as cryptographically invalid merely because it violates a policy.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-244
- `design-notes/11-ecosystem-roles.md`, Sections 61–65

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-220

### Title

Schema Publisher format definition

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Schema Publisher **MAY** define a Record format.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-245
- `design-notes/11-ecosystem-roles.md`, Sections 61–65

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-221

### Title

Schema format does not create Record ownership

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Publisher **MUST NOT** own Records merely because they are encoded in a format it defined.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-246
- `design-notes/11-ecosystem-roles.md`, Sections 61–65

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

Every normative identifier in `REM-11-238–246` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-11-238–246`.
- Numbering: `REL-ECO-213–221`, continuous after `REL-ECO-212`.
- Normative entries: 9; accounted non-normative, unresolved or provisional entries: 0.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example, open question or provisional decision is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 13 preserves role-bound authority and keeps canonicality, ownership, purpose limitation, migration and digital continuity boundaries explicit.

This part is ready for founder review and later canonical assembly.
