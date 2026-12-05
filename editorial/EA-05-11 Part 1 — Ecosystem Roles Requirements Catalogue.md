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
