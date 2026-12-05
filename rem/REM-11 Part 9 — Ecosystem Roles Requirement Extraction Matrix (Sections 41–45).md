# REM-11 Part 9 — Ecosystem Roles Requirement Extraction Matrix (Sections 41–45)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 41–45 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-179`.

---

## Extraction scope

This part covers least authority, authority inference, delegation, sub-processors and role revocation.

Requirement identifiers continue at `REM-11-180`.

---

## REM-11-180 — Least-authority principle

**Source**  
Section 41 states that each actor should exercise the minimum authority required for its role.

**Requirement**  
Each Relay actor **SHOULD** exercise the minimum authority required for its role.

**Classification**  
Least authority; actor; recommendation.

---

## REM-11-181 — Least-authority examples are non-normative

**Source**  
Section 41 illustrates least-authority boundaries for four roles.

**Requirement**  
**Non-normative Examples:** a Feed Generator may need public Records rather than recovery authority; a Backup Provider may need encrypted Commits rather than Application tokens; a Resolver may need Identity Documents rather than private Repository content; and an AI Service may need selected Records rather than the entire Repository.

**Classification**  
Non-normative; least authority; illustrative role boundaries.

---

## REM-11-182 — No authority by relationship inference

**Source**  
Section 42 prohibits inferring authority from seven relationships.

**Requirement**  
Relay **MUST NOT** infer authority merely from:

1. the same company;
2. the same domain;
3. the same cloud account;
4. the same administrator;
5. the same user session;
6. the same database; or
7. the same commercial contract.

**Classification**  
Authority inference; relationships; prohibition.

---

## REM-11-183 — Explicit machine-verifiable authority

**Source**  
Section 42 states that authority must remain explicit and machine-verifiable where possible.

**Requirement**  
Relay authority **MUST** remain explicit and, where possible, machine-verifiable.

**Classification**  
Explicit authority; machine verification; feasibility qualification.

---

## REM-11-184 — Delegated authority permission

**Source**  
Section 43 states that a role may delegate limited authority to another actor.

**Requirement**  
A Relay role **MAY** delegate limited authority to another actor.

**Classification**  
Delegation; limited authority; permission.

---

## REM-11-185 — Delegation examples are non-normative

**Source**  
Section 43 gives four delegation examples.

**Requirement**  
**Non-normative Examples:** a Provider may delegate Blob storage, an Application may delegate model inference, a Controller may delegate scheduled publishing and a Governance Body may delegate Schema review.

**Classification**  
Non-normative; delegation; illustrative roles.

---

## REM-11-186 — Delegation declaration

**Source**  
Section 43 lists information that delegation must identify.

**Requirement**  
A delegation **MUST** identify:

1. the delegator;
2. the recipient;
3. the capabilities;
4. the scope;
5. the duration;
6. onward-delegation authority; and
7. revocation.

**Classification**  
Delegation; declaration; required fields.

---

## REM-11-187 — Sub-processor permission

**Source**  
Section 44 states that an actor may rely on a sub-processor.

**Requirement**  
A Relay actor **MAY** rely on a sub-processor.

**Classification**  
Sub-processor; actor; permission.

---

## REM-11-188 — Sub-processor examples are non-normative

**Source**  
Section 44 gives three sub-processor examples.

**Requirement**  
**Non-normative Examples:** an Application may use an AI model Provider, a Provider may use object storage and an Indexer may use a search-infrastructure vendor.

**Classification**  
Non-normative; sub-processor; illustrative services.

---

## REM-11-189 — Primary-actor sub-processor responsibility

**Source**  
Section 44 lists sub-processor information for which the primary actor remains responsible.

**Requirement**  
The primary actor **MUST** remain responsible for representing:

1. the sub-processor's role;
2. the data accessed;
3. the purpose;
4. the retention;
5. the onward sharing; and
6. the security implications.

**Classification**  
Sub-processor; primary actor; disclosure responsibility.

---

## REM-11-190 — Hidden sub-processor access limit

**Source**  
Section 44 states that a hidden sub-processor must not receive broader access than the primary actor.

**Requirement**  
A hidden sub-processor **MUST NOT** receive broader access than the primary actor.

**Classification**  
Sub-processor; access boundary; prohibition.

---

## REM-11-191 — Role-authority termination conditions

**Source**  
Section 45 lists conditions under which authority associated with a role may end.

**Requirement**  
Authority associated with a Relay role **MAY** end when:

1. a Permission Grant is revoked;
2. a Provider migration completes;
3. an Application is suspended;
4. a Credential expires;
5. a recovery Relationship is replaced;
6. an organisation changes Controllers; or
7. a service designation is withdrawn.

**Classification**  
Role revocation; termination conditions; permission.

---

## REM-11-192 — Historical-action record after revocation

**Source**  
Section 45 states that ending role authority does not necessarily erase historical Records of actions performed while authority was valid.

**Requirement**  
Ending a role's authority **MUST NOT** be assumed necessarily to erase historical Records of actions performed while that authority was valid.

**Classification**  
Role revocation; historical Records; preservation boundary.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 41–45; Section 46 and later role-identity requirements are excluded.
- Least-authority, delegation and sub-processor examples remain non-normative.
- No delegation encoding, sub-processor registry, revocation transport or retention period is selected.

## Numbering verification

- Previous endpoint: `REM-11-179`.
- Current range: `REM-11-180` through `REM-11-192`.
- Thirteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven inference relationships, delegation fields and revocation conditions remain represented.
- Sub-processor responsibility and access limits remain independent requirements.

## Normative-language verification

- Least authority retains SHOULD strength.
- Organisational, technical and commercial proximity do not create authority.
- Machine verification remains qualified by feasibility.
- Delegation remains limited and explicitly described.
- Hidden sub-processors cannot receive broader access.
- Revocation does not automatically rewrite valid historical action Records.

## Non-normative verification

- Role, delegation and sub-processor examples generate no mandatory deployment arrangement.

## Editorial verification

- All “where possible” and “does not necessarily” qualifications remain intact.
- Historical validity remains distinct from continuing role authority.
- No legal retention rule is invented.
