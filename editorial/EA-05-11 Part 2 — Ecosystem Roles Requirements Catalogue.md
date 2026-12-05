# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 2 — Relay Identity, Recovery and Core Infrastructure Roles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Relay Identity, Recovery Authority, Relay Provider, Repository Service and Authorisation Service roles.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 6–10 and `REM-11-024–053`. Section 11 and later Blob Storage Provider requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-021

### Title

Relay Identity definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Identity **MUST** be treated as the persistent protocol entity represented by a Relay Identifier.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-024
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-022

### Title

Relay Identity service-operator boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Identity **MUST NOT** be treated as itself being a service operator.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-025
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-023

### Title

Relay Identity authority-anchor role

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Identity **MUST** remain the subject and authority anchor around which other ecosystem roles operate.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-026
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-024

### Title

Permitted Identity representations

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** represent:

1. a person;
2. an organisation;
3. a project;
4. a publication;
5. a group;
6. an automated agent; or
7. another recognised entity.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-027
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-025

### Title

Relay Identity capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY**:

1. control a Repository;
2. hold Records;
3. issue Grants;
4. participate in Relationships;
5. receive Credentials;
6. issue signed statements; and
7. delegate authority.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-028
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-026

### Title

Relay Identity implication limits

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Identity **MUST NOT** automatically imply:

1. legal personhood;
2. verified real-world identity;
3. human control;
4. trustworthiness;
5. factual truth; or
6. eligibility for every service.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-029
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-027

### Title

Recovery Authority definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Recovery Authority **MUST** be treated as an actor or mechanism authorised to help restore control of a Relay Identity.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-030
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-028

### Title

Permitted Recovery Authority forms

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Recovery Authority **MAY** be:

1. a recovery key;
2. a trusted person;
3. a group of trusted people;
4. a managed recovery provider;
5. a hardware device;
6. an organisational quorum; or
7. a legal representative.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-031
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-029

### Title

Recovery Authority capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Recovery Authority **MAY** be permitted to:

1. replace compromised keys;
2. recover identity control;
3. publish a replacement Identity Document;
4. authorise emergency migration; and
5. restore from a verified Repository backup.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-032
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-030

### Title

Recovery Authority automatic-access limits

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Recovery Authority **MUST NOT** automatically gain:

1. routine access to Repository contents;
2. Application permission;
3. authority to create ordinary Records;
4. permanent control after recovery; or
5. the right to inspect private data.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-033
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-031

### Title

Recovery authority separation principle

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

The ability to restore control **MUST NOT** silently become the ability to exercise ordinary control.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-034
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-032

### Title

Relay Provider definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Provider **MUST** be treated as an organisation or individual that operates one or more Relay services for Controllers.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-035
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-033

### Title

Permitted Provider service offerings

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY** offer:

1. identity hosting;
2. Repository hosting;
3. authorisation;
4. Events;
5. Blobs;
6. recovery;
7. migration;
8. backups; and
9. public-profile hosting.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-036
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-034

### Title

Relay Provider capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY**:

1. store Repository data;
2. validate Commits;
3. serve Records;
4. operate service endpoints;
5. enforce hosting policy;
6. process migrations;
7. issue operational Credentials;
8. maintain backups; and
9. provide support.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-037
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-035

### Title

Provider ownership limits

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Provider **MUST NOT** automatically own:

1. the Relay Identity;
2. the Repository Identifier;
3. Record URIs;
4. Relationships;
5. Application Grants;
6. public reputation; or
7. imported or created Records.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-038
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-036

### Title

Hosting is not identity ownership

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Provider **MUST NOT** represent hosting as identity ownership.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-039
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-037

### Title

Provider replaceability

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Provider **MUST** remain replaceable.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-040
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-038

### Title

Controller migration continuity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** be able to migrate to another compatible Relay Provider while preserving identity continuity.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-041
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-039

### Title

Multi-role Provider permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY** also operate a Relay Application, Resolver or Indexer.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-042
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-040

### Title

Multi-role Provider disclosure and authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

When a Relay Provider also operates another ecosystem role, it **MUST** disclose the separate roles and **MUST** apply the correct authority model to each role.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-043
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-041

### Title

Repository Service definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Repository Service **MUST** be treated as the service that stores and operates the canonical Relay Repository.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-044
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-042

### Title

Repository Service operator options

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository Service **MAY** be operated by the Relay Provider or by a separate infrastructure operator.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-045
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-043

### Title

Repository Service capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Repository Service **MAY**:

1. accept authorised Commits;
2. validate operations;
3. maintain the Repository Head;
4. serve Records;
5. provide exports;
6. support migration;
7. generate Repository Events; and
8. produce verification proofs.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-046
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-044

### Title

Repository Service limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Repository Service **MUST NOT**:

1. create arbitrary canonical Records without authority;
2. expand Application Grants;
3. reassign Record URIs;
4. rewrite valid history silently;
5. treat internal database identifiers as protocol identifiers; or
6. continue authoritative writes after completed migration.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-047
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-045

### Title

Repository Service canonical-authority duration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Repository Service **MUST** operate canonical state only while validly designated by the current Identity Document and Repository authority.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-048
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-046

### Title

Authorisation Service definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Authorisation Service **MUST** be treated as the service that manages Permission Requests, Permission Grants, tokens and Application sessions.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-049
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-047

### Title

Authorisation Service capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Authorisation Service **MAY**:

1. display Permission Requests;
2. issue Permission Grants;
3. issue access tokens;
4. validate Application identity;
5. renew valid access;
6. revoke Grants;
7. record consent receipts;
8. expose connected Applications; and
9. enforce user policies.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-050
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-048

### Title

Authorisation Service limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Authorisation Service **MUST NOT**:

1. broaden a Grant beyond approval;
2. substitute vague consent for explicit scope;
3. give Applications hidden access;
4. treat a token as identity ownership;
5. preserve access after revocation; or
6. make itself permanently required after Provider migration.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-051
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-049

### Title

Authorisation Service delegated-access scope

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Authorisation Service **MUST** operate only delegated access.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-052
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-050

### Title

Authorisation Service Controller boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Authorisation Service **MUST NOT** become the Identity Controller merely by operating delegated access.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-053
- `design-notes/11-ecosystem-roles.md`, Sections 6–10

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

Every normative identifier in `REM-11-024–053` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 6–10; `REM-11-024–053`.
- Numbering: `REL-ECO-021–050`, continuous after `REL-ECO-020`.
- Normative entries: 30; accounted non-normative, unresolved or provisional entries: 0.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 2 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.
