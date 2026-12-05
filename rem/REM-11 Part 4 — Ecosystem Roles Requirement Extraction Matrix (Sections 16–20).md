# REM-11 Part 4 — Ecosystem Roles Requirement Extraction Matrix (Sections 16–20)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 16–20 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-080`.

---

## Extraction scope

This part covers Application Controller, Automation Service, AI Service, Resolver and Discovery Service roles.

Requirement identifiers continue at `REM-11-081`.

---

## REM-11-081 — Application Controller definition

**Source**  
Section 16 defines the Application Controller.

**Requirement**  
An Application Controller **MUST** be treated as the person or organisation responsible for a Relay Application.

**Classification**  
Application Controller; definition; Application responsibility.

---

## REM-11-082 — Application Controller accountability

**Source**  
Section 16 lists matters for which the Application Controller is accountable.

**Requirement**  
An Application Controller **MUST** be accountable for:

1. the Application Manifest;
2. Permission Requests;
3. data handling;
4. security;
5. retention;
6. onward sharing; and
7. incident response.

**Classification**  
Application Controller; accountability; required responsibilities.

---

## REM-11-083 — Application Controller identity-control boundary

**Source**  
Section 16.1 states that the Controller of an Application is not the Controller of the user's Relay Identity.

**Requirement**  
An Application Controller **MUST NOT** be treated as the Controller of a user's Relay Identity merely because it controls the Application.

**Classification**  
Application Controller; Identity Controller boundary; prohibition.

---

## REM-11-084 — Software ownership does not grant Record ownership

**Source**  
Section 16.1 states that owning software does not grant ownership of Records created through it.

**Requirement**  
Ownership of Application software **MUST NOT** grant ownership of Records created through that software.

**Classification**  
Application Controller; software ownership; Record ownership boundary.

---

## REM-11-085 — Automation Service definition

**Source**  
Section 17 defines an Automation Service.

**Requirement**  
An Automation Service **MUST** be treated as a service that performs actions in response to schedules, rules or Events.

**Classification**  
Automation Service; definition; triggers.

---

## REM-11-086 — Automation examples are non-normative

**Source**  
Section 17 lists examples of automation.

**Requirement**  
**Non-normative Examples:** automation may include scheduled publishing, content transformation, workflow automation, periodic backups and cross-Application Synchronisation.

**Classification**  
Non-normative; Automation Service; illustrative workflows.

---

## REM-11-087 — Automation Service capabilities

**Source**  
Section 17.1 lists Automation Service capabilities.

**Requirement**  
An Automation Service **MAY**:

1. subscribe to authorised Events;
2. create or update Records under a Grant;
3. run user-defined rules;
4. trigger approved workflows; and
5. act while the user is absent.

**Classification**  
Automation Service; capabilities; permission.

---

## REM-11-088 — Automation Service limitations

**Source**  
Section 17.2 lists prohibited Automation Service actions.

**Requirement**  
An Automation Service **MUST NOT**:

1. infer authority from Event receipt;
2. act outside its granted conditions;
3. create hidden self-expanding workflows;
4. ignore revocation;
5. conceal automated authorship; or
6. trigger indefinite Event loops.

**Classification**  
Automation Service; limitations; prohibitions.

---

## REM-11-089 — Automation attribution

**Source**  
Section 17.3 states what automated changes should identify.

**Requirement**  
Automated changes **SHOULD** identify:

1. the Automation Service;
2. the Permission Grant;
3. the triggering Event or schedule; and
4. the controlling identity.

**Classification**  
Automation Service; attribution; recommended provenance.

---

## REM-11-090 — AI Service definition

**Source**  
Section 18 defines an AI Service.

**Requirement**  
An AI Service **MUST** be treated as a service that processes Relay data using machine-learning or generative systems.

**Classification**  
AI Service; definition; Relay data processing.

---

## REM-11-091 — AI Service offerings

**Source**  
Section 18 lists functions an AI Service may provide.

**Requirement**  
An AI Service **MAY** provide summarisation, recommendations, generation, search, classification, personal assistance, translation, moderation or analysis.

**Classification**  
AI Service; service offerings; permission.

---

## REM-11-092 — AI Service capabilities

**Source**  
Section 18.1 lists AI Service capabilities.

**Requirement**  
An AI Service **MAY**:

1. read authorised Records;
2. generate derived outputs;
3. create Records where permitted;
4. build private indexes or embeddings where permitted; and
5. provide personalised assistance.

**Classification**  
AI Service; capabilities; authority qualifications.

---

## REM-11-093 — No blanket AI permission

**Source**  
Section 18.2 states that one permission labelled AI must not be treated as permission for all AI activities.

**Requirement**  
An AI Service **MUST NOT** treat one permission labelled “AI” as permission for all AI activities.

**Classification**  
AI Service; Permission Grant; purpose limitation.

---

## REM-11-094 — Separate AI activity authority

**Source**  
Section 18.2 lists AI activities for which authority must be separately declared and obtained.

**Requirement**  
An AI Service **MUST** separately declare and obtain authority for:

1. inference;
2. personalisation;
3. embeddings;
4. fine-tuning;
5. evaluation;
6. general model training;
7. human review; and
8. external model processing.

**Classification**  
AI Service; separate authority; declared processing.

---

## REM-11-095 — AI output canonicality boundary

**Source**  
Section 18.3 states that an AI output is not automatically canonical.

**Requirement**  
An AI output **MUST NOT** be treated as automatically canonical.

**Classification**  
AI output; canonicality; prohibition.

---

## REM-11-096 — AI output Record acceptance

**Source**  
Section 18.3 states when an AI output becomes a Relay Record.

**Requirement**  
An AI output **MUST** become a Relay Record only when accepted into a Repository through valid authority.

**Classification**  
AI output; Relay Record; valid authority.

---

## REM-11-097 — AI reasoning and model-training separation

**Source**  
Section 18.4 states that permission to reason over Records is not permission to absorb them permanently into a general model.

**Requirement**  
Permission to reason over a person's Records **MUST NOT** be treated as permission to absorb those Records permanently into a general model.

**Classification**  
AI Service; purpose limitation; general model training.

---

## REM-11-098 — Resolver definition

**Source**  
Section 19 defines a Resolver.

**Requirement**  
A Resolver **MUST** be treated as a service that translates a Relay Identifier or verified Handle into the current valid Identity Document and service locations.

**Classification**  
Resolver; definition; Identity Document; service locations.

---

## REM-11-099 — Resolver capabilities

**Source**  
Section 19.1 lists Resolver capabilities.

**Requirement**  
A Resolver **MAY**:

1. resolve Relay Identifiers;
2. resolve Handles;
3. return Identity Documents;
4. return Handle proofs;
5. detect stale documents;
6. report migration; and
7. report resolution conflicts.

**Classification**  
Resolver; capabilities; permission.

---

## REM-11-100 — Resolver limitations

**Source**  
Section 19.2 lists prohibited Resolver actions.

**Requirement**  
A Resolver **MUST NOT**:

1. assign ownership of an identity;
2. choose identity authority based on search rank;
3. silently prefer one Provider's document;
4. treat its own response as unverifiable truth; or
5. become the only permanent route to an identity.

**Classification**  
Resolver; limitations; prohibitions.

---

## REM-11-101 — Verifiable Resolver output

**Source**  
Section 19.3 states that Resolver output must contain enough evidence for independent verification.

**Requirement**  
Resolver output **MUST** contain enough evidence for independent verification.

**Classification**  
Resolver; output evidence; independent verification.

---

## REM-11-102 — Discovery Service definition

**Source**  
Section 20 defines a Discovery Service.

**Requirement**  
A Discovery Service **MUST** be treated as a service that helps users find identities, Records, Applications, Schemas or Providers.

**Classification**  
Discovery Service; definition; findability.

---

## REM-11-103 — Discovery examples are non-normative

**Source**  
Section 20 lists examples of Discovery Services.

**Requirement**  
**Non-normative Examples:** Discovery Services may provide people search, public-profile search, Application directories, Provider directories or topic discovery.

**Classification**  
Non-normative; Discovery Service; illustrative discovery.

---

## REM-11-104 — Discovery Service capabilities

**Source**  
Section 20.1 lists Discovery Service capabilities.

**Requirement**  
A Discovery Service **MAY**:

1. index public metadata;
2. rank results;
3. recommend identities;
4. surface verified Handles;
5. suggest compatible Applications; and
6. show Provider options.

**Classification**  
Discovery Service; capabilities; permission.

---

## REM-11-105 — Discovery Service limitations

**Source**  
Section 20.2 lists prohibited Discovery Service actions.

**Requirement**  
A Discovery Service **MUST NOT**:

1. become identity authority;
2. treat absence from its index as non-existence;
3. transfer identity continuity through ranking;
4. present inferred matches as verified identities; or
5. hide the Relay Identifier behind Application-only identity.

**Classification**  
Discovery Service; limitations; prohibitions.

---

## REM-11-106 — Discovery candidate boundary

**Source**  
Section 20.3 states that Discovery produces candidates.

**Requirement**  
Discovery **MUST** be treated as producing candidates rather than verified identity truth.

**Classification**  
Discovery Service; candidates; truth boundary.

---

## REM-11-107 — Resolution verification role

**Source**  
Section 20.3 states that Resolution verifies identities.

**Requirement**  
Resolution **MUST** verify identities returned as Discovery candidates.

**Classification**  
Resolution; identity verification; Discovery handoff.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 16–20; Section 21 and later Indexer requirements are excluded.
- Automation and Discovery examples remain non-normative.
- No AI model, embedding format, Resolver mechanism, search algorithm or directory implementation is selected.

## Numbering verification

- Previous endpoint: `REM-11-080`.
- Current range: `REM-11-081` through `REM-11-107`.
- Twenty-seven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All role definitions, capabilities, limitations and authority boundaries remain independently traceable.
- AI activities requiring separate authority remain individually represented.
- Discovery candidate production remains distinct from Resolution verification.

## Normative-language verification

- Application control does not create identity or Record ownership.
- Event receipt does not create Automation authority.
- AI permission remains purpose-specific and does not imply general model training.
- AI output becomes canonical only through valid Repository authority.
- Resolver output remains independently verifiable.
- Discovery ranking does not create identity authority or continuity.

## Non-normative verification

- Automation and Discovery examples generate no required product, workflow or search implementation.

## Editorial verification

- All grant, revocation, authorship and valid-authority qualifications remain intact.
- The source SHOULD for Automation attribution retains recommended rather than mandatory strength.
- Resolver and Discovery responsibilities remain conceptually separate.
