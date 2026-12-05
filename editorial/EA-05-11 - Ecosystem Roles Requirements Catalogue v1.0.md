# EA-05-11 — Ecosystem Roles Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Ecosystem Roles

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

---

## Abstract

This document is the canonical Ecosystem Roles Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-11 Parts 1–17 and preserves bidirectional traceability to REM-11 and the authoritative Ecosystem Roles Model.

All eleven open questions remain explicitly unresolved. The exact role-Identifier boundary and all nineteen Section 87 assumptions remain visibly provisional and outside ordinary requirement numbering. Non-normative examples, contexts, rationales and compliance fixtures remain outside the normative requirement set.

## Catalogue Statistics

| Measure | Value |
|---|---:|
| Source sections | 88 |
| REM entries accounted for | 327 |
| Catalogue parts | 17 |
| Normative requirements | 265 |
| Requirement range | REL-ECO-001 through REL-ECO-265 |
| Non-normative entries excluded | 31 |
| Open design questions carried forward | 11 |
| Provisional entries carried forward | 20 |

## Table of Contents

1. Ecosystem Foundations and Identity Controller
2. Relay Identity, Recovery and Core Infrastructure Roles
3. Blob, Mirror, Backup, Migration and Application Roles
4. Application Control, Automation, AI, Resolution and Discovery
5. Index, Feed, Schema and Verification Roles
6. Witness, Transparency and Credential Roles
7. Moderation, Governance and Combined Roles
8. Provider-Operated Roles, Internal Barriers and Explicit Authority
9. Least Authority, Delegation, Sub-Processors and Revocation
10. Role Identity, Manifests, Verification and Reputation
11. Actor Interaction Boundaries
12. Credential, Witness and Prohibited Role Confusion
13. Canonicality, Verification, Moderation and Schema Boundaries
14. AI Purpose Separation and Required Role Declarations
15. Required Capabilities and Role Invariants
16. Multi-Role Compliance Scenario
17. Open Questions, Provisional Decisions and Core Principle

---

<!-- Part 1 -->

# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 1 — Ecosystem Foundations and Identity Controller

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the Relay Ecosystem, its authority-separation purpose, its core v0.1 role taxonomy and the Identity Controller's authority and limitations.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 1–5 and `REM-11-001–023`. Section 6 and later Relay Identity requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-001

### Title

Relay Ecosystem definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relay Ecosystem **MUST** be treated as consisting of independent actors that create, host, resolve, interpret, verify, transport, index or interact with Relay Identities and Relay Records.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-001
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-002

### Title

Multi-role organisation permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A single organisation **MAY** perform several Relay ecosystem roles.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-002
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-003

### Title

Conceptual role separation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Roles performed by one organisation **MUST** remain conceptually separate.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-004
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-004

### Title

No silent cross-role authority

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Performing one role **MUST NOT** silently grant the organisation authority associated with another role.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-005
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-005

### Title

Ecosystem Roles Model responsibilities

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Ecosystem Roles Model **MUST** define:

1. who participates in Relay;
2. which authority each participant may exercise;
3. which services each participant may provide;
4. where one role ends and another begins;
5. which forms of control are explicitly prohibited; and
6. how responsibilities remain understandable when one organisation performs several roles.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-007
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-006

### Title

Anti-lock-in purpose

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Ecosystem Roles Model **SHOULD** prevent Relay from recreating platform lock-in through role confusion.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-008
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-007

### Title

Explicit-role and delegation authority principle

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay authority **MUST** derive from an explicit role and valid delegation and **MUST NOT** derive merely from technical access or commercial power.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-009
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-008

### Title

Distinct role functions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay **MUST** distinguish:

1. ownership or control;
2. hosting;
3. access;
4. interpretation;
5. verification;
6. discovery;
7. replication;
8. derived processing; and
9. governance.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-010
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-009

### Title

Combined functions without authority conflation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Role functions **MAY** be combined operationally, but their authority **MUST NOT** be conflated.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-011
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-010

### Title

No independent function grants identity control

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Hosting, access, interpretation, verification, discovery, replication, derived processing or governance **MUST NOT** independently grant control of a Relay Identity.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-013
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-011

### Title

Primary v0.1 ecosystem roles

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay v0.1 **MUST** recognise the following primary roles:

1. Identity Controller;
2. Relay Identity;
3. Relay Provider;
4. Repository Service;
5. Authorisation Service;
6. Relay Application;
7. Application Controller;
8. Resolver;
9. Discovery Service;
10. Schema Publisher;
11. Schema Registry;
12. Indexer;
13. Feed Generator;
14. Mirror;
15. Backup Provider;
16. Migration Service;
17. Recovery Authority;
18. Witness;
19. Transparency Service;
20. Credential Issuer;
21. Credential Holder;
22. Credential Verifier;
23. Moderation Label Provider;
24. Automation Service;
25. AI Service;
26. Blob Storage Provider;
27. Independent Verifier; and
28. Relay Governance Body.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-014
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-012

### Title

Future role extensibility

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Later Relay protocol versions **MAY** introduce additional ecosystem roles.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-015
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-013

### Title

Identity Controller definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Identity Controller **MUST** be treated as the human, organisation or authorised authority that holds ultimate control over a Relay Identity.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-016
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-014

### Title

Controller-authorised actions

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Identity Controller **MAY** authorise:

1. Identity Document updates;
2. key rotation;
3. Provider migration;
4. recovery configuration;
5. Application permissions;
6. Repository termination; and
7. delegated authority.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-017
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-015

### Title

Permitted Controller forms

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Identity Controller **MAY** be:

1. one person;
2. several people operating through a threshold rule;
3. an organisation;
4. a guardian;
5. an estate representative; or
6. another legally or technically recognised authority.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-018
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-016

### Title

High-authority action qualification

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Identity Controller **MAY** exercise high-authority actions only according to the Relay Identity's control rules.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-019
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-017

### Title

Controller non-equivalence boundaries

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Identity Controller **MUST NOT** be assumed necessarily to be:

1. the current account user;
2. the active device;
3. the current Relay Provider;
4. the person who created a particular Record; or
5. the holder of every operational key.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-020
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-018

### Title

Controller limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Identity Controller **MUST NOT**:

1. rewrite another identity's Repository;
2. alter another party's signed Credential;
3. force an Application to display content;
4. compel a Provider to violate law; or
5. make self-declared statements externally verified merely through control of the identity.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-021
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-019

### Title

Controller-retained authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Identity Controller **MUST** retain authority over:

1. the Relay Identity;
2. its Identity Document;
3. its Repository authority;
4. Application grants;
5. migration;
6. recovery; and
7. Records controlled by the identity.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-022
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-020

### Title

Controller external-ownership boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Identity Controller authority **MUST NOT** be interpreted as automatically granting ownership of:

1. externally issued Credentials;
2. third-party replies;
3. other identities' relationship declarations;
4. Application software; or
5. Provider infrastructure.

### Rationale

This requirement preserves explicit role authority, conceptual separation and user-controlled identity boundaries across the Relay ecosystem.

### Source

- REM-11-023
- `design-notes/11-ecosystem-roles.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-11-003`: Multi-role organisation example is non-normative remains non-normative.
- `REM-11-006`: Role-confusion examples are non-normative remains non-normative.
- `REM-11-012`: Role-function example is non-normative remains non-normative.

No deployment structure, organisation, role combination, role-function allocation or legal ownership rule is selected by the examples.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-001–023` appears in a Source field. All non-normative entries remain accounted for. All twenty-eight primary v0.1 roles and all Controller action, form, limitation, retained-authority and ownership-boundary lists remain represented.

---

# 6. Editorial QA

- Coverage: Sections 1–5; `REM-11-001–023`.
- Numbering: `REL-ECO-001–020`.
- Normative entries: 20; non-normative entries: 3.
- Explicit role and valid delegation remain the basis of authority.
- Operational role combination does not conflate authority.
- Controller authority remains qualified by identity control rules and third-party boundaries.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 1 establishes role separation without converting illustrative organisations or role allocations into protocol requirements.

This part is ready for founder review and later canonical assembly.

<!-- Part 2 -->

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

<!-- Part 3 -->

# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 3 — Blob, Mirror, Backup, Migration and Application Roles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Blob Storage Provider, Mirror, Backup Provider, Migration Service and Relay Application roles.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 11–15 and `REM-11-054–080`. Section 16 and later Application Controller requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-051

### Title

Blob Storage Provider definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Blob Storage Provider **MUST** be treated as a service that stores binary content referenced by Relay Records.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-054
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-052

### Title

Blob Storage Provider capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Blob Storage Provider **MAY**:

1. store Blobs;
2. serve Blobs;
3. replicate Blobs;
4. scan for malware;
5. enforce storage limits;
6. support content-addressed retrieval; and
7. transfer Blobs during migration.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-056
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-053

### Title

Blob Storage Provider limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Blob Storage Provider **MUST NOT**:

1. redefine Blob Identifiers;
2. claim Record ownership through storage;
3. change Blob contents without changing integrity references;
4. make Provider URLs permanent Blob identities; or
5. prevent migration through Provider-only encryption.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-057
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-054

### Title

Blob storage authority boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Blob storage **MUST NOT** by itself establish authorship, rights ownership or factual provenance.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-058
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-055

### Title

Mirror definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Mirror **MUST** be treated as a non-canonical copy of a Repository or selected public Records.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-059
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-056

### Title

Mirror availability benefits

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Mirror **MAY** improve availability, geographic performance, resilience, censorship resistance or archival access.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-060
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-057

### Title

Mirror capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Mirror **MAY**:

1. synchronise canonical Commits;
2. serve read-only Records;
3. expose its mirrored Repository Head;
4. provide availability during source disruption; and
5. participate in verification.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-061
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-058

### Title

Mirror limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Mirror **MUST NOT**:

1. accept canonical writes;
2. present itself as the active Provider;
3. expand Record visibility;
4. omit its replication status; or
5. silently become authoritative.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-062
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-059

### Title

Mirror disclosure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Mirror **MUST** identify:

1. its canonical source;
2. its mirrored Repository Head;
3. its synchronisation time;
4. its lag; and
5. its read-only status.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-063
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-060

### Title

Backup Provider definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Backup Provider **MUST** be treated as a service that maintains recoverable copies of Relay data.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-064
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-061

### Title

Permitted backup contents

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A backup **MAY** include:

1. Commits;
2. Records;
3. Blobs;
4. Identity Document history;
5. Schemas;
6. verification metadata; and
7. encrypted private data.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-065
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-062

### Title

Backup Provider capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Backup Provider **MAY**:

1. receive incremental updates;
2. verify Repository continuity;
3. store encrypted backups;
4. produce recovery exports; and
5. restore data to an authorised destination.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-066
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-063

### Title

Backup Provider limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Backup Provider **MUST NOT**:

1. become canonical automatically;
2. activate a Repository without authority;
3. inspect encrypted private data without permission;
4. issue Application Grants; or
5. publish Records merely because it stores them.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-067
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-064

### Title

Backup and Mirror distinction

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Mirror **MUST** be treated primarily as serving available copies, while a Backup Provider **MUST** be treated primarily as preserving recoverable copies.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-068
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-065

### Title

Combined Mirror and Backup roles

**Level:** Architectural

**Normative Keyword:** **MAY / MUST**

### Statement

One service **MAY** perform both Mirror and Backup Provider roles, but the distinction **MUST** remain explicit.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-069
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-066

### Title

Migration Service definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Migration Service **MUST** be treated as a service that coordinates or performs movement between Providers.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-070
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-067

### Title

Permitted Migration Service operators

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Migration Service **MAY** be operated by:

1. the source Provider;
2. the destination Provider;
3. an independent company;
4. the Controller; or
5. an open-source tool.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-071
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-068

### Title

Migration Service capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Migration Service **MAY**:

1. request exports;
2. transfer Records and Blobs;
3. verify Repository integrity;
4. synchronise final Commits;
5. produce migration reports;
6. coordinate cutover; and
7. assist with Application reconnection.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-072
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-069

### Title

Migration Service limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Migration Service **MUST NOT**:

1. initiate migration without valid authority;
2. change the Relay Identifier;
3. alter Record URIs;
4. discard unsupported Schemas silently;
5. retain copied private data beyond approved policy; or
6. become the active Provider merely through possession of an export.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-073
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-070

### Title

Migration Service process boundary

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Migration Service **MUST** be treated as performing the migration process rather than holding the Controller's authority.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-074
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-071

### Title

Controller migration-authority boundary

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** authorise the change of operational authority during migration.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-075
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-072

### Title

Relay Application definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Application **MUST** be treated as software that interacts with Relay Identities and Records through public access or valid Permission Grants.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-076
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-073

### Title

Relay Application capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Application **MAY**:

1. request permission;
2. read authorised Records;
3. create Records;
4. update Records;
5. render Records;
6. subscribe to authorised Events;
7. create derived views; and
8. maintain local caches.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-078
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-074

### Title

Relay Application limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Application **MUST NOT**:

1. own the user's identity;
2. expand its own Grant;
3. retain hidden access;
4. convert local copies into canonical truth;
5. delete Repository Records after revocation unless separately authorised;
6. misrepresent unsupported Records; or
7. treat cached Handles as permanent identity references.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-079
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-075

### Title

Relay Application replaceability

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A user **MUST** be able to replace a Relay Application without losing supported canonical Records and Relationships.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-080
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-055`: Blob-content examples are non-normative remains non-normative.
- `REM-11-077`: Relay Application examples are non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-054–080` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 11–15; `REM-11-054–080`.
- Numbering: `REL-ECO-051–075`, continuous after `REL-ECO-050`.
- Normative entries: 25; accounted non-normative, unresolved or provisional entries: 2.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 3 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 4 -->

# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 4 — Application Control, Automation, AI, Resolution and Discovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Application Controller, Automation Service, AI Service, Resolver and Discovery Service roles.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 16–20 and `REM-11-081–107`. Section 21 and later Indexer requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-076

### Title

Application Controller definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application Controller **MUST** be treated as the person or organisation responsible for a Relay Application.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-081
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-077

### Title

Application Controller accountability

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application Controller **MUST** be accountable for:

1. the Application Manifest;
2. Permission Requests;
3. data handling;
4. security;
5. retention;
6. onward sharing; and
7. incident response.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-082
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-078

### Title

Application Controller identity-control boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Application Controller **MUST NOT** be treated as the Controller of a user's Relay Identity merely because it controls the Application.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-083
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-079

### Title

Software ownership does not grant Record ownership

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Ownership of Application software **MUST NOT** grant ownership of Records created through that software.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-084
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-080

### Title

Automation Service definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Automation Service **MUST** be treated as a service that performs actions in response to schedules, rules or Events.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-085
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-081

### Title

Automation Service capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Automation Service **MAY**:

1. subscribe to authorised Events;
2. create or update Records under a Grant;
3. run user-defined rules;
4. trigger approved workflows; and
5. act while the user is absent.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-087
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-082

### Title

Automation Service limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Automation Service **MUST NOT**:

1. infer authority from Event receipt;
2. act outside its granted conditions;
3. create hidden self-expanding workflows;
4. ignore revocation;
5. conceal automated authorship; or
6. trigger indefinite Event loops.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-088
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-083

### Title

Automation attribution

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Automated changes **SHOULD** identify:

1. the Automation Service;
2. the Permission Grant;
3. the triggering Event or schedule; and
4. the controlling identity.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-089
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-084

### Title

AI Service definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An AI Service **MUST** be treated as a service that processes Relay data using machine-learning or generative systems.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-090
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-085

### Title

AI Service offerings

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An AI Service **MAY** provide summarisation, recommendations, generation, search, classification, personal assistance, translation, moderation or analysis.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-091
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-086

### Title

AI Service capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An AI Service **MAY**:

1. read authorised Records;
2. generate derived outputs;
3. create Records where permitted;
4. build private indexes or embeddings where permitted; and
5. provide personalised assistance.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-092
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-087

### Title

No blanket AI permission

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An AI Service **MUST NOT** treat one permission labelled “AI” as permission for all AI activities.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-093
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-088

### Title

Separate AI activity authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An AI Service **MUST** separately declare and obtain authority for:

1. inference;
2. personalisation;
3. embeddings;
4. fine-tuning;
5. evaluation;
6. general model training;
7. human review; and
8. external model processing.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-094
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-089

### Title

AI output canonicality boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An AI output **MUST NOT** be treated as automatically canonical.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-095
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-090

### Title

AI output Record acceptance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An AI output **MUST** become a Relay Record only when accepted into a Repository through valid authority.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-096
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-091

### Title

AI reasoning and model-training separation

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Permission to reason over a person's Records **MUST NOT** be treated as permission to absorb those Records permanently into a general model.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-097
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-092

### Title

Resolver definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Resolver **MUST** be treated as a service that translates a Relay Identifier or verified Handle into the current valid Identity Document and service locations.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-098
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-093

### Title

Resolver capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Resolver **MAY**:

1. resolve Relay Identifiers;
2. resolve Handles;
3. return Identity Documents;
4. return Handle proofs;
5. detect stale documents;
6. report migration; and
7. report resolution conflicts.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-099
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-094

### Title

Resolver limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Resolver **MUST NOT**:

1. assign ownership of an identity;
2. choose identity authority based on search rank;
3. silently prefer one Provider's document;
4. treat its own response as unverifiable truth; or
5. become the only permanent route to an identity.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-100
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-095

### Title

Verifiable Resolver output

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Resolver output **MUST** contain enough evidence for independent verification.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-101
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-096

### Title

Discovery Service definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Discovery Service **MUST** be treated as a service that helps users find identities, Records, Applications, Schemas or Providers.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-102
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-097

### Title

Discovery Service capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Discovery Service **MAY**:

1. index public metadata;
2. rank results;
3. recommend identities;
4. surface verified Handles;
5. suggest compatible Applications; and
6. show Provider options.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-104
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-098

### Title

Discovery Service limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Discovery Service **MUST NOT**:

1. become identity authority;
2. treat absence from its index as non-existence;
3. transfer identity continuity through ranking;
4. present inferred matches as verified identities; or
5. hide the Relay Identifier behind Application-only identity.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-105
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-099

### Title

Discovery candidate boundary

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Discovery **MUST** be treated as producing candidates rather than verified identity truth.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-106
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-100

### Title

Resolution verification role

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Resolution **MUST** verify identities returned as Discovery candidates.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-107
- `design-notes/11-ecosystem-roles.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-086`: Automation examples are non-normative remains non-normative.
- `REM-11-103`: Discovery examples are non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-081–107` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-11-081–107`.
- Numbering: `REL-ECO-076–100`, continuous after `REL-ECO-075`.
- Normative entries: 25; accounted non-normative, unresolved or provisional entries: 2.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 4 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 5 -->

# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 5 — Index, Feed, Schema and Verification Roles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Indexer, Feed Generator, Schema Publisher, Schema Registry and Independent Verifier roles.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-11-108–127`. Section 26 and later Witness requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-101

### Title

Indexer definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Indexer **MUST** be treated as a service that processes public or authorised Records into searchable or queryable structures.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-108
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-102

### Title

Indexer capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Indexer **MAY**:

1. ingest public Events;
2. retrieve public Records;
3. maintain search indexes;
4. calculate reverse Relationships;
5. expose derived counts; and
6. process authorised restricted data.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-110
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-103

### Title

Indexer limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Indexer **MUST NOT**:

1. claim indexed Records as canonical;
2. ignore deletion and visibility changes;
3. expose restricted content publicly;
4. present incomplete graph coverage as complete;
5. remove source provenance; or
6. retain private access after revocation.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-111
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-104

### Title

Indexer incompleteness disclosure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Indexer **MUST** disclose that its view may be incomplete, delayed or filtered.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-112
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-105

### Title

Feed Generator definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Feed Generator **MUST** be treated as a service that produces ordered or recommended collections of Relay Records.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-113
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-106

### Title

Permitted feed forms

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Feed Generator **MAY** generate chronological, topic, Relationship, personalised or editorial feeds.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-114
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-107

### Title

Feed Generator capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Feed Generator **MAY**:

1. consume public or authorised Events;
2. retrieve Records;
3. rank Records;
4. apply filters; and
5. produce feed projections.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-115
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-108

### Title

Feed Generator limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Feed Generator **MUST NOT**:

1. become the canonical owner of feed content;
2. alter source Records;
3. imply that ranking is neutral or universal;
4. use private Records without authority; or
5. convert following Relationships into Application-owned audiences.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-116
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-109

### Title

Feed algorithm independence

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Several Feed Generators **MAY** operate over the same underlying Records and Relationships.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-117
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-110

### Title

Schema Publisher definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Schema Publisher **MUST** be treated as an actor that defines and publishes a Relay Schema under a controlled namespace.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-118
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-111

### Title

Schema Publisher capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Schema Publisher **MAY**:

1. publish Schemas;
2. issue revisions;
3. publish major versions;
4. provide conformance fixtures;
5. publish deprecation notices;
6. issue security advisories; and
7. provide conversion guidance.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-119
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-112

### Title

Schema Publisher limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Publisher **MUST NOT**:

1. own Records using its Schema;
2. rewrite published Schema versions silently;
3. remotely invalidate user Records;
4. prevent competing Applications from implementing the Schema; or
5. reassign its namespace without valid authority.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-120
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-113

### Title

Schema Registry definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Schema Registry **MUST** be treated as a service that indexes and distributes Schema definitions.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-121
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-114

### Title

Schema Registry capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Schema Registry **MAY**:

1. resolve Schema Identifiers;
2. verify Publisher identity;
3. retain Schema history;
4. mirror definitions;
5. expose compatibility information; and
6. distribute security notices.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-122
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-115

### Title

Schema Registry limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Registry **MUST NOT**:

1. become the sole owner of Schema meaning;
2. change a signed Schema definition;
3. assign Record ownership;
4. delete historical Schemas silently; or
5. require every Schema to be centrally approved.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-123
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-116

### Title

Independent Verifier definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Independent Verifier **MUST** be treated as an actor that checks Relay identities, Repositories, Commits, exports or migrations without acting as the active Provider.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-124
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-117

### Title

Independent Verifier capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Independent Verifier **MAY**:

1. verify Identity Document chains;
2. verify Commit history;
3. verify Repository Heads;
4. verify Blobs;
5. detect forks;
6. verify exports; and
7. produce reports and receipts.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-125
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-118

### Title

Independent Verifier limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Independent Verifier **MUST NOT**:

1. become canonical authority merely through verification;
2. alter Repository state;
3. resolve disputes beyond its evidence;
4. present cryptographic validity as factual truth; or
5. conceal the scope of verification performed.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-126
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-119

### Title

Independent Verifier scope declaration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Independent Verifier **MUST** state whether it performed:

1. full verification;
2. Snapshot verification;
3. Record verification;
4. migration verification; or
5. limited verification.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-127
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-109`: Indexer examples are non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-108–127` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-11-108–127`.
- Numbering: `REL-ECO-101–119`, continuous after `REL-ECO-100`.
- Normative entries: 19; accounted non-normative, unresolved or provisional entries: 1.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 5 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 6 -->

# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 6 — Witness, Transparency and Credential Roles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Witness, Transparency Service, Credential Issuer, Credential Holder and Credential Verifier roles.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-11-128–147`. Section 31 and later Moderation Label Provider requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-120

### Title

Witness definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Witness **MUST** be treated as an actor that observes and signs a Repository state, Identity Document or checkpoint.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-128
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-121

### Title

Witness capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Witness **MAY**:

1. attest that it observed a state;
2. publish observation time;
3. help detect equivocation;
4. retain signed checkpoints; and
5. support recovery evidence.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-129
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-122

### Title

Witness limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Witness **MUST NOT**:

1. control the identity;
2. make Repository changes;
3. become the sole source of validity;
4. inspect private contents unnecessarily; or
5. claim factual truth beyond what it observed.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-130
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-123

### Title

Witness observation boundary

**Level:** Architectural

**Normative Keyword:** **MUST / MUST NOT**

### Statement

A Witness statement **MUST** prove only observation and **MUST NOT** be treated as proof of ownership or authorship.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-131
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-124

### Title

Transparency Service definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Transparency Service **MUST** be treated as a service that maintains an append-only log of selected high-authority Relay Events.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-132
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-125

### Title

Permitted Transparency log events

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Transparency Service **MAY** log:

1. Identity Document updates;
2. key changes;
3. Provider migrations;
4. Repository checkpoints;
5. Application Manifest changes; and
6. Schema releases.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-133
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-126

### Title

Transparency Service capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Transparency Service **MAY**:

1. publish append-only entries;
2. provide inclusion proofs;
3. expose signed checkpoints;
4. detect inconsistent histories; and
5. support public auditing.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-134
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-127

### Title

Transparency Service limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Transparency Service **MUST NOT**:

1. control the identities it logs;
2. require public disclosure of private Record contents;
3. become a mandatory global ledger; or
4. rewrite or remove valid historical entries silently.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-135
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-128

### Title

Multiple Transparency Services

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support several Transparency Services.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-136
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-129

### Title

No permanently mandatory Transparency Service

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

No single Transparency Service **SHOULD** be permanently mandatory.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-137
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-130

### Title

Credential Issuer definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Credential Issuer **MUST** be treated as an actor that creates signed claims about a subject.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-138
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-131

### Title

Credential Issuer capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Credential Issuer **MAY**:

1. issue Credentials;
2. define expiration;
3. revoke Credentials;
4. publish status;
5. sign claims; and
6. provide supporting evidence.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-140
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-132

### Title

Credential Issuer limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Credential Issuer **MUST NOT**:

1. control the Holder's Relay Identity;
2. rewrite a Holder's Repository;
3. force a Holder to display a Credential;
4. make unrelated claims through one Credential; or
5. prevent the Holder from retaining historical proof of issuance.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-141
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-133

### Title

Credential Holder definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Credential Holder **MUST** be treated as the identity that receives, stores or presents a Credential.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-142
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-134

### Title

Credential Holder capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Credential Holder **MAY**:

1. store the Credential;
2. present it;
3. hide it;
4. grant selective access;
5. prove possession; and
6. remove it from active display.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-143
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-135

### Title

Credential integrity under Holder control

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Credential Holder **MUST NOT** alter the Issuer's signed claim without invalidating the Credential.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-144
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-136

### Title

Credential Verifier definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Credential Verifier **MUST** be treated as an actor that evaluates a Credential presented by a Holder.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-145
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-137

### Title

Credential Verifier capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Credential Verifier **MAY** check:

1. Issuer signature;
2. subject;
3. expiration;
4. revocation;
5. Schema;
6. evidence; and
7. applicability.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-146
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-138

### Title

Credential Verifier limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Credential Verifier **MUST NOT**:

1. infer unrelated facts;
2. retain Credential data without authority;
3. present validation as universal trustworthiness;
4. modify the Credential; or
5. make itself the owner of the claim.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-147
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-139`: Credential Issuer examples are non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-128–147` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-11-128–147`.
- Numbering: `REL-ECO-120–138`, continuous after `REL-ECO-119`.
- Normative entries: 19; accounted non-normative, unresolved or provisional entries: 1.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 6 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 7 -->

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

<!-- Part 8 -->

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

<!-- Part 9 -->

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

<!-- Part 10 -->

# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 10 — Role Identity, Manifests, Verification and Reputation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines role identity, role Manifests, role verification, role reputation and Application-Provider interaction.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-11-193–207`. Section 51 and later actor-interaction requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-175

### Title

Stable actor protocol identity

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Each infrastructure or Application actor **SHOULD** have a stable protocol identity where appropriate.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-193
- `design-notes/11-ecosystem-roles.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-176

### Title

Signed role manifest

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A service actor **SHOULD** publish a signed role manifest describing:

1. identity;
2. operator;
3. roles performed;
4. service endpoints;
5. protocol versions;
6. public keys;
7. jurisdiction;
8. capabilities;
9. policies;
10. contact details;
11. incident endpoint; and
12. manifest version.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-197
- `design-notes/11-ecosystem-roles.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-177

### Title

Application Manifest specialisation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application Manifest **MUST** be treated as a specialised form of role manifest.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-198
- `design-notes/11-ecosystem-roles.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-178

### Title

Role-verification scope declaration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Role verification **MUST** specify what was verified.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-200
- `design-notes/11-ecosystem-roles.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-179

### Title

No universal service-reputation score

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay v0.1 **SHOULD NOT** define a universal service-reputation score.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-202
- `design-notes/11-ecosystem-roles.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-180

### Title

Permitted reputation evidence

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Role reputation **MAY** be derived from:

1. conformance history;
2. uptime;
3. security incidents;
4. migration success;
5. audit results;
6. user reports; and
7. governance actions.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-203
- `design-notes/11-ecosystem-roles.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-181

### Title

Reputation issuer and methodology

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Any derived role reputation **MUST** identify its issuer and methodology.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-204
- `design-notes/11-ecosystem-roles.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-182

### Title

Application-Provider interaction surfaces

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** interact with a Provider through:

1. identity resolution;
2. authorisation;
3. Repository APIs;
4. Event Subscriptions; and
5. Blob APIs.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-205
- `design-notes/11-ecosystem-roles.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-183

### Title

Application role-authority limit

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** receive only the authority granted to its role.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-206
- `design-notes/11-ecosystem-roles.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-184

### Title

No Provider-owned user identity requirement

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** require an Application to adopt Provider-owned user identities.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-207
- `design-notes/11-ecosystem-roles.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-194`: Role-Identifier examples are non-normative remains non-normative.
- `REM-11-195`: Exact role-Identifier scheme remains provisional remains provisional.
- `REM-11-196`: Stable role-identity benefits are non-normative rationale remains non-normative.
- `REM-11-199`: Role-verification states are non-normative options remains non-normative.
- `REM-11-201`: Verification-label example is non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-193–207` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-11-193–207`.
- Numbering: `REL-ECO-175–184`, continuous after `REL-ECO-174`.
- Normative entries: 10; accounted non-normative, unresolved or provisional entries: 5.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 10 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.

<!-- Part 11 -->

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

<!-- Part 12 -->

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

<!-- Part 13 -->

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

<!-- Part 14 -->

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

<!-- Part 15 -->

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

<!-- Part 16 -->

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

<!-- Part 17 -->

# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 17 — Open Questions, Provisional Decisions and Core Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the unresolved questions, provisional v0.1 role decisions, core ecosystem principle and Provider Compliance handoff.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 76–88 and `REM-11-296–327`. There are no later sections in the authoritative Ecosystem Roles design note.

---

# 3. Requirements

---

## REL-ECO-265

### Title

Core ecosystem authority principle

**Level:** Architectural

**Normative Keyword:** **MUST / MUST NOT**

### Statement

In Relay, authority **MUST** belong only to the role explicitly granted to an actor, and a company **MUST NOT** gain control over a person's digital continuity merely by performing several useful services around it.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-326
- `design-notes/11-ecosystem-roles.md`, Sections 76–88

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-296`: Role identity format remains unresolved.
- `REM-11-297`: Role manifest format remains unresolved.
- `REM-11-298`: Combined-role enforcement remains unresolved.
- `REM-11-299`: Governance Body structure remains unresolved.
- `REM-11-300`: Service certification remains unresolved.
- `REM-11-301`: AI Service identity remains unresolved.
- `REM-11-302`: Sub-processor visibility remains unresolved.
- `REM-11-303`: Role-specific legal responsibility remains unresolved.
- `REM-11-304`: Role reputation remains unresolved.
- `REM-11-305`: Recovery Authority safeguards remains unresolved.
- `REM-11-306`: Service exit remains unresolved.
- `REM-11-307`: Multi-role organisation assumption remains provisional.
- `REM-11-308`: Separate role declaration assumption remains provisional.
- `REM-11-309`: Role-bound and purpose-bound authority assumption remains provisional.
- `REM-11-310`: Stable Application identity and Manifest assumption remains provisional.
- `REM-11-311`: Replaceable Provider assumption remains provisional.
- `REM-11-312`: Designated Repository Service assumption remains provisional.
- `REM-11-313`: Verifiable Resolver-result assumption remains provisional.
- `REM-11-314`: Derived Indexer and Feed views assumption remains provisional.
- `REM-11-315`: Non-canonical Mirror and Backup assumption remains provisional.
- `REM-11-316`: Controller-authorised Migration Service assumption remains provisional.
- `REM-11-317`: Recovery and ordinary access separation assumption remains provisional.
- `REM-11-318`: Schema Publisher ownership boundary assumption remains provisional.
- `REM-11-319`: Verifier and Witness authority boundary assumption remains provisional.
- `REM-11-320`: Credential-role separation assumption remains provisional.
- `REM-11-321`: AI activity separation assumption remains provisional.
- `REM-11-322`: First-party Application parity assumption remains provisional.
- `REM-11-323`: Cross-role data-use disclosure assumption remains provisional.
- `REM-11-324`: Non-global-Provider Governance Body assumption remains provisional.
- `REM-11-325`: Subsequent compliance-requirement assumption remains provisional.
- `REM-11-327`: Provider Compliance Model handoff is non-normative remains non-normative.

Open questions remain unresolved. Provisional v0.1 decisions remain explicitly provisional and outside ordinary requirement numbering. The Provider Compliance handoff remains non-normative.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-296–327` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 76–88; `REM-11-296–327`.
- Numbering: `REL-ECO-265–265`, continuous after `REL-ECO-264`.
- Normative entries: 1; accounted non-normative, unresolved or provisional entries: 31.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example, open question or provisional decision is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 17 preserves role-bound authority and keeps canonicality, ownership, purpose limitation, migration and digital continuity boundaries explicit.

This part is ready for founder review and later canonical assembly.
