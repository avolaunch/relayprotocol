# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 9 — Least Authority, Delegation, Sub-Processors and Revocation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines least authority, authority inference, delegated authority, sub-processors and role revocation.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-11-180–192`. Section 46 and later role-identity requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-165

### Title

Least-authority principle

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Each Relay actor **SHOULD** exercise the minimum authority required for its role.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-180
- `design-notes/11-ecosystem-roles.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-166

### Title

No authority by relationship inference

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** infer authority merely from:

1. the same company;
2. the same domain;
3. the same cloud account;
4. the same administrator;
5. the same user session;
6. the same database; or
7. the same commercial contract.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-182
- `design-notes/11-ecosystem-roles.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-167

### Title

Explicit machine-verifiable authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay authority **MUST** remain explicit and, where possible, machine-verifiable.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-183
- `design-notes/11-ecosystem-roles.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-168

### Title

Delegated authority permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay role **MAY** delegate limited authority to another actor.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-184
- `design-notes/11-ecosystem-roles.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-169

### Title

Delegation declaration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A delegation **MUST** identify:

1. the delegator;
2. the recipient;
3. the capabilities;
4. the scope;
5. the duration;
6. onward-delegation authority; and
7. revocation.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-186
- `design-notes/11-ecosystem-roles.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-170

### Title

Sub-processor permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay actor **MAY** rely on a sub-processor.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-187
- `design-notes/11-ecosystem-roles.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-171

### Title

Primary-actor sub-processor responsibility

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The primary actor **MUST** remain responsible for representing:

1. the sub-processor's role;
2. the data accessed;
3. the purpose;
4. the retention;
5. the onward sharing; and
6. the security implications.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-189
- `design-notes/11-ecosystem-roles.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-172

### Title

Hidden sub-processor access limit

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A hidden sub-processor **MUST NOT** receive broader access than the primary actor.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-190
- `design-notes/11-ecosystem-roles.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-173

### Title

Role-authority termination conditions

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Authority associated with a Relay role **MAY** end when:

1. a Permission Grant is revoked;
2. a Provider migration completes;
3. an Application is suspended;
4. a Credential expires;
5. a recovery Relationship is replaced;
6. an organisation changes Controllers; or
7. a service designation is withdrawn.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-191
- `design-notes/11-ecosystem-roles.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-174

### Title

Historical-action record after revocation

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Ending a role's authority **MUST NOT** be assumed necessarily to erase historical Records of actions performed while that authority was valid.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-192
- `design-notes/11-ecosystem-roles.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-181`: Least-authority examples are non-normative remains non-normative.
- `REM-11-185`: Delegation examples are non-normative remains non-normative.
- `REM-11-188`: Sub-processor examples are non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-180–192` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-11-180–192`.
- Numbering: `REL-ECO-165–174`, continuous after `REL-ECO-164`.
- Normative entries: 10; accounted non-normative, unresolved or provisional entries: 3.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 9 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.
