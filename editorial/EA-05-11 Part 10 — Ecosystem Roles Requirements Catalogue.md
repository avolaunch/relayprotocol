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
