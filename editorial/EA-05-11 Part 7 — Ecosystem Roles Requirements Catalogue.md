# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 7 — Moderation, Governance and Combined Roles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Moderation Label Provider, Relay Governance Body, combined roles, role-bound access and first-party Applications.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-11-148–166`. Section 36 and later Provider-operated Resolver requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-139

### Title

Moderation Label Provider definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Moderation Label Provider **MUST** be treated as an actor that issues labels or assessments about identities or Records.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-148
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-140

### Title

Permitted moderation labels

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Moderation Label Provider **MAY** issue labels for spam, malware, graphic content, impersonation, misinformation category, age restriction or community-policy status.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-149
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-141

### Title

Moderation Label Provider capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Moderation Label Provider **MAY**:

1. issue labels;
2. revoke labels;
3. attach reason codes;
4. provide evidence;
5. publish label feeds; and
6. process appeals.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-150
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-142

### Title

Moderation Label Provider limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Moderation Label Provider **MUST NOT**:

1. alter the target Record;
2. claim universal authority over moderation;
3. present Application policy as protocol invalidity;
4. conceal Issuer identity; or
5. use one label outside its declared context.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-151
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-143

### Title

Multiple moderation-label systems

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** choose which Moderation Label Providers to trust.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-152
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-144

### Title

Relay Governance Body definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Governance Body **MUST** be treated as an organisation or process responsible for maintaining the Relay specification and core namespace.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-153
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-145

### Title

Permitted governance structures

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Governance Body **MAY** be a foundation, standards consortium, open technical committee or another transparent governance structure.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-154
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-146

### Title

Relay Governance Body capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Governance Body **MAY**:

1. publish protocol versions;
2. maintain core Schemas;
3. coordinate security advisories;
4. define conformance tests;
5. manage reserved namespaces;
6. publish implementation guidance; and
7. oversee specification-change procedures.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-155
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-147

### Title

Relay Governance Body limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Governance Body **MUST NOT**:

1. own Relay Identities;
2. operate as the mandatory global Provider;
3. access user Repositories by default;
4. approve every third-party Schema;
5. require all Applications to use one commercial service; or
6. convert protocol governance into ecosystem ownership.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-156
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-148

### Title

Governance commercial separation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The organisation governing Relay **SHOULD** be structurally distinguishable from companies selling Relay hosting or Applications.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-157
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-149

### Title

Combined-role permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

One organisation **MAY** perform several Relay ecosystem roles.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-158
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-150

### Title

No cross-role authority reuse

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An organisation **MUST NOT** use authority obtained in one role as though it were granted in another role.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-160
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-151

### Title

Role-bound access

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Access **MUST** be tied to the role under which it is exercised.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-161
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-152

### Title

Action-role attribution

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Relay system **SHOULD** record which role performed an action.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-163
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-153

### Title

First-party Application permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY** offer its own first-party Application.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-164
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-154

### Title

First-party Application obligations

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A first-party Application **MUST**:

1. publish an Application Manifest;
2. request Permissions;
3. respect revocation;
4. separate optional Application processing from required hosting operations; and
5. identify its data-retention practices.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-165
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-155

### Title

No hidden Application access

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Provider **MUST NOT** hide Application access inside infrastructure access.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-166
- `design-notes/11-ecosystem-roles.md`, Sections 31–35

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-159`: Combined-role company example is non-normative remains non-normative.
- `REM-11-162`: Role-bound access examples are non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-148–166` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-11-148–166`.
- Numbering: `REL-ECO-139–155`, continuous after `REL-ECO-138`.
- Normative entries: 17; accounted non-normative, unresolved or provisional entries: 2.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 7 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.
