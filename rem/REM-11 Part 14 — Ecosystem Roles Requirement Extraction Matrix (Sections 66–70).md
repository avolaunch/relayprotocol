# REM-11 Part 14 — Ecosystem Roles Requirement Extraction Matrix (Sections 66–70)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 66–70 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-246`.

---

## Extraction scope

This part covers AI inference and training separation, minimum and multi-role declarations, role changes and undeclared roles.

Requirement identifiers continue at `REM-11-247`.

---

## REM-11-247 — AI inference does not grant training permission

**Source**  
Section 66 states that an AI Service permitted to perform inference must not infer permission to train a broader model.

**Requirement**  
An AI Service permitted to perform inference **MUST NOT** infer permission to train a broader model.

**Classification**  
AI Service; inference; model-training prohibition.

---

## REM-11-248 — Minimum service-role declaration

**Source**  
Section 67 lists information a Relay service actor should declare.

**Requirement**  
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

**Classification**  
Role declaration; minimum fields; recommendation.

---

## REM-11-249 — Multi-role identity and purpose declaration

**Source**  
Section 68 states that a multi-role actor should identify each role.

**Requirement**  
Where one actor performs several roles, its declaration **SHOULD** identify each role and the purpose for which that role is performed.

**Classification**  
Multi-role declaration; role; purpose.

---

## REM-11-250 — Multi-role declaration example is non-normative

**Source**  
Section 68 illustrates Provider, Application and Indexer role-purpose declarations.

**Requirement**  
**Non-normative Example:** a multi-role declaration may distinguish Repository hosting as Provider purpose, a social client as Application purpose and public search as Indexer purpose.

**Classification**  
Non-normative; multi-role declaration; illustrative purposes.

---

## REM-11-251 — Separate multi-role authority and data-use descriptions

**Source**  
Section 68 states that each role should have separate authority and data-use descriptions.

**Requirement**  
Each declared role **SHOULD** have separate authority and data-use descriptions.

**Classification**  
Multi-role declaration; authority; data use.

---

## REM-11-252 — Material role-change responses

**Source**  
Section 69 lists responses that a material role change may require.

**Requirement**  
A material role change **MAY** require:

1. a Manifest update;
2. user notification;
3. re-authorisation;
4. new conformance testing; and
5. an updated service designation.

**Classification**  
Role change; materiality; permitted responses.

---

## REM-11-253 — AI-training role-change example is non-normative

**Source**  
Section 69 gives an example of a material role change.

**Requirement**  
**Non-normative Example:** an Application becoming an AI training service is a material role change.

**Classification**  
Non-normative; role change; AI training.

---

## REM-11-254 — No undeclared materially different role

**Source**  
Section 70 states that an actor must not perform a materially different processing role without declaring it.

**Requirement**  
A Relay actor **MUST NOT** perform a materially different processing role without declaring it.

**Classification**  
Role declaration; materially different processing; prohibition.

---

## REM-11-255 — Undeclared-role examples are non-normative

**Source**  
Section 70 lists examples of undeclared role changes.

**Requirement**  
**Non-normative Examples:** undeclared roles may include a Provider acting as an advertising profiler, an Application acting as a general-model trainer, a Backup Provider acting as a commercial data broker or a Resolver acting as a behaviour-tracking service.

**Classification**  
Non-normative; undeclared role; illustrative processing.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 66–70; Section 71 and later required v0.1 role capabilities are excluded.
- Multi-role, AI-training and undeclared-role examples remain non-normative.
- No role-Identifier, Manifest encoding, jurisdiction rule or conformance-test suite is selected.

## Numbering verification

- Previous endpoint: `REM-11-246`.
- Current range: `REM-11-247` through `REM-11-255`.
- Nine identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All eleven minimum-declaration fields and five material-change responses remain represented.
- Multi-role role-purpose, authority and data-use declarations remain separately traceable.

## Normative-language verification

- Inference permission does not create broader model-training permission.
- Service-role and multi-role declarations retain SHOULD strength.
- Material changes retain MAY strength rather than becoming universally mandatory responses.
- Materially different processing cannot remain undeclared.

## Non-normative verification

- Role-purpose, AI-training and covert-processing examples generate no fixed role taxonomy beyond the source.

## Editorial verification

- “Where relevant” remains attached to jurisdiction disclosure.
- Materiality remains a qualification for role-change responses.
- No new legal responsibility or notification rule is invented.
