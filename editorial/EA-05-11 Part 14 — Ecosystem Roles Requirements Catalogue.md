# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 14 — AI Purpose Separation and Required Role Declarations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines AI inference and training separation, minimum and multi-role declarations, material role change and undeclared roles.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-11-247–255`. Section 71 and later required role capabilities are deferred.

---

# 3. Requirements

---

## REL-ECO-222

### Title

AI inference does not grant training permission

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An AI Service permitted to perform inference **MUST NOT** infer permission to train a broader model.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-247
- `design-notes/11-ecosystem-roles.md`, Sections 66–70

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-223

### Title

Minimum service-role declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Relay service actor **SHOULD** declare:

1. stable identity;
2. role or roles;
3. operator;
4. service endpoints;
5. public keys;
6. protocol versions;
7. jurisdiction where relevant;
8. capabilities;
9. limitations;
10. data practices; and
11. security contact.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-248
- `design-notes/11-ecosystem-roles.md`, Sections 66–70

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-224

### Title

Multi-role identity and purpose declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Where one actor performs several roles, its declaration **SHOULD** identify each role and the purpose for which that role is performed.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-249
- `design-notes/11-ecosystem-roles.md`, Sections 66–70

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-225

### Title

Separate multi-role authority and data-use descriptions

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Each declared role **SHOULD** have separate authority and data-use descriptions.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-251
- `design-notes/11-ecosystem-roles.md`, Sections 66–70

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-226

### Title

Material role-change responses

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A material role change **MAY** require:

1. a Manifest update;
2. user notification;
3. re-authorisation;
4. new conformance testing; and
5. an updated service designation.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-252
- `design-notes/11-ecosystem-roles.md`, Sections 66–70

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-227

### Title

No undeclared materially different role

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Relay actor **MUST NOT** perform a materially different processing role without declaring it.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-254
- `design-notes/11-ecosystem-roles.md`, Sections 66–70

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-250`: Multi-role declaration example is non-normative remains non-normative.
- `REM-11-253`: AI-training role-change example is non-normative remains non-normative.
- `REM-11-255`: Undeclared-role examples are non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-247–255` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-11-247–255`.
- Numbering: `REL-ECO-222–227`, continuous after `REL-ECO-221`.
- Normative entries: 6; accounted non-normative, unresolved or provisional entries: 3.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example, open question or provisional decision is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 14 preserves role-bound authority and keeps canonicality, ownership, purpose limitation, migration and digital continuity boundaries explicit.

This part is ready for founder review and later canonical assembly.
