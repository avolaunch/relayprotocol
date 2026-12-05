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
