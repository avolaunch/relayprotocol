# REM-11 Part 1 — Ecosystem Roles Requirement Extraction Matrix (Sections 1–5)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 1–5 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part begins the REM-11 sequence.

---

## Extraction scope

This part covers the Relay Ecosystem definition, model purpose, role separation, the primary v0.1 role taxonomy and the Identity Controller.

Requirement identifiers begin at `REM-11-001`.

---

## REM-11-001 — Relay Ecosystem definition

**Source**  
Section 1 defines the Relay Ecosystem by the independent actors and functions that compose it.

**Requirement**  
The Relay Ecosystem **MUST** be treated as consisting of independent actors that create, host, resolve, interpret, verify, transport, index or interact with Relay Identities and Relay Records.

**Classification**  
Ecosystem definition; independent actors; covered functions.

---

## REM-11-002 — Multi-role organisation permission

**Source**  
Section 1 states that a single organisation may perform several roles.

**Requirement**  
A single organisation **MAY** perform several Relay ecosystem roles.

**Classification**  
Role combination; organisation; permission.

---

## REM-11-003 — Multi-role organisation example is non-normative

**Source**  
Section 1 illustrates one company operating five roles.

**Requirement**  
**Non-normative Example:** one company may operate as a Relay Provider, Resolver, Application, Backup Service and Discovery Service.

**Classification**  
Non-normative; multi-role organisation; illustrative roles.

---

## REM-11-004 — Conceptual role separation

**Source**  
Section 1 states that combined roles remain conceptually separate.

**Requirement**  
Roles performed by one organisation **MUST** remain conceptually separate.

**Classification**  
Role separation; combined organisation; mandatory boundary.

---

## REM-11-005 — No silent cross-role authority

**Source**  
Section 1 states that performing one role must not silently grant authority associated with another role.

**Requirement**  
Performing one role **MUST NOT** silently grant the organisation authority associated with another role.

**Classification**  
Role authority; no inference; prohibition.

---

## REM-11-006 — Role-confusion examples are non-normative

**Source**  
Section 1 gives Provider, Application and Backup Provider role-confusion examples.

**Requirement**  
**Non-normative Examples:** Repository hosting does not by itself grant Application permission to analyse private Records; displaying Records does not by itself make an Application an Identity Resolver; and backup custody does not by itself make a Backup Provider the active Repository Provider.

**Classification**  
Non-normative; role confusion; illustrative boundaries.

---

## REM-11-007 — Ecosystem Roles Model responsibilities

**Source**  
Section 2 lists the responsibilities of the Ecosystem Roles Model.

**Requirement**  
The Ecosystem Roles Model **MUST** define:

1. who participates in Relay;
2. which authority each participant may exercise;
3. which services each participant may provide;
4. where one role ends and another begins;
5. which forms of control are explicitly prohibited; and
6. how responsibilities remain understandable when one organisation performs several roles.

**Classification**  
Model purpose; role authority; responsibility boundaries.

---

## REM-11-008 — Anti-lock-in purpose

**Source**  
Section 2 states that the model is intended to prevent Relay from recreating platform lock-in through role confusion.

**Requirement**  
The Ecosystem Roles Model **SHOULD** prevent Relay from recreating platform lock-in through role confusion.

**Classification**  
Anti-lock-in; role confusion; model objective.

---

## REM-11-009 — Explicit-role and delegation authority principle

**Source**  
Section 2 states the governing principle that authority comes from an explicit role and valid delegation, not technical access or commercial power.

**Requirement**  
Relay authority **MUST** derive from an explicit role and valid delegation and **MUST NOT** derive merely from technical access or commercial power.

**Classification**  
Governing principle; explicit role; valid delegation.

---

## REM-11-010 — Distinct role functions

**Source**  
Section 3 distinguishes nine role functions.

**Requirement**  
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

**Classification**  
Role functions; separation; required taxonomy.

---

## REM-11-011 — Combined functions without authority conflation

**Source**  
Section 3 states that functions may be combined operationally but their authority must not be conflated.

**Requirement**  
Role functions **MAY** be combined operationally, but their authority **MUST NOT** be conflated.

**Classification**  
Operational combination; authority separation; qualification.

---

## REM-11-012 — Role-function example is non-normative

**Source**  
Section 3 illustrates Provider, Application, Resolver, Indexer and Witness functions.

**Requirement**  
**Non-normative Example:** a Provider may store a Repository, an Application may read selected Records, a Resolver may locate an identity, an Indexer may build search and a Witness may observe Repository state.

**Classification**  
Non-normative; role functions; illustrative allocation.

---

## REM-11-013 — No independent function grants identity control

**Source**  
Section 3 states that none of the listed functions independently grants control of the Relay Identity.

**Requirement**  
Hosting, access, interpretation, verification, discovery, replication, derived processing or governance **MUST NOT** independently grant control of a Relay Identity.

**Classification**  
Identity control; function boundary; prohibition.

---

## REM-11-014 — Primary v0.1 ecosystem roles

**Source**  
Section 4 lists the primary roles recognised by Relay v0.1.

**Requirement**  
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

**Classification**  
Core roles; v0.1 taxonomy; required recognition.

---

## REM-11-015 — Future role extensibility

**Source**  
Section 4 states that later protocol versions may introduce additional roles.

**Requirement**  
Later Relay protocol versions **MAY** introduce additional ecosystem roles.

**Classification**  
Role extensibility; later versions; permission.

---

## REM-11-016 — Identity Controller definition

**Source**  
Section 5 defines the Identity Controller.

**Requirement**  
An Identity Controller **MUST** be treated as the human, organisation or authorised authority that holds ultimate control over a Relay Identity.

**Classification**  
Identity Controller; definition; ultimate control.

---

## REM-11-017 — Controller-authorised actions

**Source**  
Section 5 lists actions the Controller may authorise.

**Requirement**  
The Identity Controller **MAY** authorise:

1. Identity Document updates;
2. key rotation;
3. Provider migration;
4. recovery configuration;
5. Application permissions;
6. Repository termination; and
7. delegated authority.

**Classification**  
Identity Controller; authorised actions; permission.

---

## REM-11-018 — Permitted Controller forms

**Source**  
Section 5 lists the forms an Identity Controller may take.

**Requirement**  
An Identity Controller **MAY** be:

1. one person;
2. several people operating through a threshold rule;
3. an organisation;
4. a guardian;
5. an estate representative; or
6. another legally or technically recognised authority.

**Classification**  
Identity Controller; permitted forms; threshold control.

---

## REM-11-019 — High-authority action qualification

**Source**  
Section 5.1 states that the Controller may exercise high-authority actions according to the identity's control rules.

**Requirement**  
An Identity Controller **MAY** exercise high-authority actions only according to the Relay Identity's control rules.

**Classification**  
Identity Controller; high-authority action; control-rule qualification.

---

## REM-11-020 — Controller non-equivalence boundaries

**Source**  
Section 5.1 states that the Controller is not necessarily five named operational actors or holders.

**Requirement**  
An Identity Controller **MUST NOT** be assumed necessarily to be:

1. the current account user;
2. the active device;
3. the current Relay Provider;
4. the person who created a particular Record; or
5. the holder of every operational key.

**Classification**  
Identity Controller; non-equivalence; operational boundary.

---

## REM-11-021 — Controller limitations

**Source**  
Section 5.2 lists actions the Controller cannot perform.

**Requirement**  
An Identity Controller **MUST NOT**:

1. rewrite another identity's Repository;
2. alter another party's signed Credential;
3. force an Application to display content;
4. compel a Provider to violate law; or
5. make self-declared statements externally verified merely through control of the identity.

**Classification**  
Identity Controller; limitations; prohibited authority.

---

## REM-11-022 — Controller-retained authority

**Source**  
Section 5.3 lists the objects and actions over which the Controller retains authority.

**Requirement**  
An Identity Controller **MUST** retain authority over:

1. the Relay Identity;
2. its Identity Document;
3. its Repository authority;
4. Application grants;
5. migration;
6. recovery; and
7. Records controlled by the identity.

**Classification**  
Identity Controller; retained authority; controlled objects.

---

## REM-11-023 — Controller external-ownership boundary

**Source**  
Section 5.3 states that Controller authority does not automatically grant ownership of five external categories.

**Requirement**  
Identity Controller authority **MUST NOT** be interpreted as automatically granting ownership of:

1. externally issued Credentials;
2. third-party replies;
3. other identities' relationship declarations;
4. Application software; or
5. Provider infrastructure.

**Classification**  
Identity Controller; ownership boundary; external artefacts.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 1–5; Section 6 and later Relay Identity requirements are excluded.
- Multi-role, function-allocation and role-confusion illustrations remain non-normative.
- No role-manifest format, legal ownership rule or implementation topology is selected.

## Numbering verification

- Current range: `REM-11-001` through `REM-11-023`.
- Twenty-three identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All twenty-eight primary v0.1 roles remain represented.
- All Controller action, form, limitation, retained-authority and external-ownership lists remain complete.

## Normative-language verification

- Cross-role authority does not arise silently.
- Operational role combination does not conflate authority.
- Explicit role and valid delegation remain the authority basis.
- Identity Controller authority remains qualified by control rules and external boundaries.
- Source “cannot” limitations are preserved as **MUST NOT** prohibitions.

## Non-normative verification

- Organisation, role-confusion and functional-allocation examples generate no required deployment structure.

## Editorial verification

- Technical access and commercial power do not create Relay authority.
- Hosting, Application, resolution, indexing, witnessing and backup remain distinct roles.
- Controller authority does not rewrite third-party authority or ownership.
