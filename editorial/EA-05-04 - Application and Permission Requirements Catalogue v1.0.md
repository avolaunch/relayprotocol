# EA-05-04 — Application and Permission Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Application and Permission

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

---

## Abstract

This document is the canonical Application and Permission Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-04 Parts 1–15 and preserves bidirectional traceability to REM-04 and the authoritative Application and Permission Model.

The twelve Section 68 open design questions remain explicitly non-normative and unresolved. The seventeen Section 69 requirements remain marked **PROVISIONAL v0.1** under the founder-approved carry-forward disposition recorded after EA-05R-04.

## Catalogue statistics

| Measure | Value |
|---|---:|
| Source sections | 70 |
| REM entries accounted for | 831 |
| Catalogue parts | 15 |
| Normative requirements | 328 |
| Requirement range | REL-APP-001 through REL-APP-328 |
| Non-normative model examples excluded | 134 |
| Non-normative open questions carried forward | 12 |
| Provisional v0.1 requirements | 17 |
| Non-normative model-boundary entries | 1 |

## Table of contents

1. Application Foundations, Authority, Identity and Controllers
2. Application Manifests, Verification, Permission Requests and Grants
3. Scope, Resource Boundaries and Read/Write Authority
4. Purpose, Retention, Onward Sharing and AI Processing
5. AI Declarations, Grant Duration, One-Time Authority and Inheritance
6. Consent, Partial Approval, Authorisation Sessions and Access Tokens
7. Long-Running Access, Capability Tokens, Delegated Keys and Installations
8. Interaction Modes, High Authority and Revocation
9. Revocation Effects, Grant Narrowing and Re-Authorisation
10. Auditability, Attribution, Suspension and Key Compromise
11. Application Security, Portability, Replacement and Provider Authority
12. First-Party Clients, Service Actors, Indexers and Delegated Consent
13. Denial, Standing Policy, Emergency Revocation and Required Operations
14. Permission Invariants and Compliance Scenario
15. Open Issues, Provisional v0.1 Decisions and Core Application Principle

---

<!-- Part 1 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 1 — Application Foundations, Authority, Identity and Controllers

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the foundations of the Relay Application and Permission subsystem. It establishes applications as limited delegated actors, preserves separation between application experience and a person's digital continuity, defines the core permission-model components, and specifies stable Application Identity and controller-accountability requirements.

This catalogue part is generated from the completed and verified REM-04 extraction series. The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers source Sections 1–5 and REM-04 entries `REM-04-001` through `REM-04-069`.

It defines requirements governing:

- limited application authority;
- application non-ownership;
- explicit, valid and revocable Permission Grants;
- separation of digital continuity, service experience and delegated authority;
- transparent, selective and limited permission approval;
- revocation, inspection and application replacement;
- core Application and Permission Model components;
- stable machine-readable Application Identity;
- application identity continuity; and
- controller identification, responsibility and role separation.

`REM-04-006` is an explicitly non-normative model example and generates no catalogue requirement.

Section 6 and later are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-APP-001

### Title

Application Actor with Limited Authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Application **MUST** be treated as software that interacts with a Relay Identity or Relay Repository only through limited requested authority rather than unrestricted control.

### Rationale

This defines the application as a delegated protocol actor and prevents application participation from becoming general control over a person's identity or repository.

### Source

- REM-04-001
- REM-04-002
- `design-notes/04-application-and-permission-model.md`, Sections 1

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-002

### Title

Read-Authority Requests

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A Relay Application **MAY** request authority to read specified information from a Relay Identity or Relay Repository.

### Rationale

Read access is a permitted application capability, but it remains subject to the scope and approval of a valid Permission Grant.

### Source

- REM-04-003
- `design-notes/04-application-and-permission-model.md`, Section 1

### Related Invariants

- CI-06

---

## REL-APP-003

### Title

Write-Authority Requests

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A Relay Application **MAY** request authority to submit specified information or operations to a Relay Identity or Relay Repository.

### Rationale

Write interaction is permitted only as delegated authority and does not give the application ownership of resulting repository state.

### Source

- REM-04-004
- `design-notes/04-application-and-permission-model.md`, Section 1

### Related Invariants

- CI-06
- CI-07

---

## REL-APP-004

### Title

Other Defined Interaction Requests

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A Relay Application **MAY** request explicitly defined interaction capabilities beyond reading and writing.

### Rationale

The model permits extensible application interactions while requiring their authority to remain explicit and bounded.

### Source

- REM-04-005
- `design-notes/04-application-and-permission-model.md`, Section 1

### Related Invariants

- CI-06
- CI-12

---

## REL-APP-005

### Title

No Application Ownership

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Application **MUST NOT** be treated as acquiring ownership of a Relay Identity, Relay Repository or Relay Record merely because it creates, reads, edits, displays or otherwise accesses that object.

### Rationale

Application interaction is delegated activity. Ownership and constitutional control remain separate from the application experience.

### Source

- REM-04-007
- REM-04-008
- REM-04-009
- `design-notes/04-application-and-permission-model.md`, Section 1

### Related Invariants

- CI-02
- CI-04
- AI-07

---

## REL-APP-006

### Title

Explicit Permission Grant Basis

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Application **MUST NOT** exercise non-public authority unless that authority is established through an explicit Permission Grant.

### Rationale

An explicit grant makes delegated authority inspectable and prevents authority from arising implicitly through installation, login or application use.

### Source

- REM-04-010
- `design-notes/04-application-and-permission-model.md`, Section 1

### Related Invariants

- CI-06

---

## REL-APP-007

### Title

Valid Permission Grant Basis

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Application **MUST NOT** exercise authority under an invalid, expired, malformed, superseded or otherwise non-effective Permission Grant.

### Rationale

Authority must remain tied to an effective grant rather than the application's possession of stale or defective authorisation material.

### Source

- REM-04-011
- `design-notes/04-application-and-permission-model.md`, Section 1

### Related Invariants

- CI-06

---

## REL-APP-008

### Title

Revocable Permission Grant Basis

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Application authority **MUST** be established through a Permission Grant that can be revoked.

### Rationale

Revocability preserves the controller's continuing ability to withdraw delegated authority.

### Source

- REM-04-012
- `design-notes/04-application-and-permission-model.md`, Section 1

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-009

### Title

Separation of Continuity, Experience and Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Application and Permission Model **MUST** keep a person's underlying digital continuity, an application's service experience and the authority granted to that application conceptually and technically distinct.

### Rationale

This separation prevents an application experience or its permission state from becoming the user's identity or owning the user's continuing repository state.

### Source

- REM-04-013
- REM-04-014
- REM-04-015
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-01
- CI-02
- CI-04
- CI-06

---

## REL-APP-010

### Title

Connection Without Identity Surrender

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The model **MUST** allow a person to connect a Relay Application without surrendering control of their Relay Identity.

### Rationale

Application use must not require transferring constitutional identity authority to the application.

### Source

- REM-04-016
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-02
- CI-04

---

## REL-APP-011

### Title

Permission-Request Transparency

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

The model **MUST** provide sufficient information for a person to understand exactly what authority an application is requesting.

### Rationale

Meaningful approval depends on the approving person being able to identify the requested capabilities before a grant is issued.

### Source

- REM-04-017
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-06

---

## REL-APP-012

### Title

Selective Capability Approval

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

The model **MUST** allow a person to approve only the capabilities required for the intended application function.

### Rationale

Selective approval limits authority to the capabilities the person chooses rather than forcing acceptance of an indivisible request.

### Source

- REM-04-018
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-06

---

## REL-APP-013

### Title

Resource-Limited Authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The model **MUST** allow application authority to be limited by resource.

### Rationale

Resource limits prevent a grant for one object or collection from becoming general repository access.

### Source

- REM-04-019
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-06

---

## REL-APP-014

### Title

Action-Limited Authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The model **MUST** allow application authority to be limited by permitted action.

### Rationale

Separating read, create, update, delete and other actions prevents one approved capability from implying another.

### Source

- REM-04-020
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-06

---

## REL-APP-015

### Title

Duration-Limited Authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The model **MUST** allow application authority to be limited by duration.

### Rationale

Time limits constrain the period during which an application may exercise delegated authority.

### Source

- REM-04-021
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-06

---

## REL-APP-016

### Title

Purpose-Limited Authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The model **MUST** allow application authority to be limited by declared purpose.

### Rationale

Purpose limitation distinguishes permission to access information from permission to use it for every possible application purpose.

### Source

- REM-04-022
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-017

### Title

Application Access Revocation

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

The model **MUST** allow a person to revoke an application's granted access.

### Rationale

A person must retain continuing control over whether delegated application authority remains active.

### Source

- REM-04-023
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-018

### Title

Application Activity Inspection

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

The model **MUST** allow a person to inspect material activity performed by an application under delegated authority.

### Rationale

Inspection makes application use of authority accountable and supports detection of misuse or unexpected behaviour.

### Source

- REM-04-024
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-019

### Title

Application Replacement Without Repository-State Loss

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The model **MUST** allow a person to replace an application without losing canonical Relay Repository state.

### Rationale

Repository continuity must survive application replacement so that applications remain replaceable interfaces rather than owners of user state.

### Source

- REM-04-025
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-04
- AI-01

---

## REL-APP-020

### Title

Authorised Action on a Person's Behalf

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A Relay Application **MAY** perform actions on behalf of a person where those actions are authorised by a valid Permission Grant.

### Rationale

Applications may act as delegated agents within approved limits without acquiring the person's identity or constitutional authority.

### Source

- REM-04-026
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-06

---

## REL-APP-021

### Title

Application and Person Distinction

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Application **MUST NOT** be represented or treated as the person or Relay Identity on whose behalf it acts.

### Rationale

Delegated action does not merge the application actor with the identity that authorised it.

### Source

- REM-04-027
- `design-notes/04-application-and-permission-model.md`, Section 2

### Related Invariants

- CI-01
- CI-02
- CI-04

---

## REL-APP-022

### Title

Core Permission-Model Components

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Application and Permission Model **MUST** include an Application Identity, Application Manifest, Permission Request, Permission Grant, Scope, Capability, Authorisation Session, authority-exercising Access Token or Capability Token, Audit Event, Revocation Record and Consent Receipt.

### Rationale

These components separate application identity, declared behaviour, requested and granted authority, credential exercise, accountability, revocation and consent evidence into distinct protocol objects or functions.

### Source

- REM-04-028
- REM-04-029
- REM-04-030
- REM-04-031
- REM-04-032
- REM-04-033
- REM-04-034
- REM-04-035
- REM-04-037
- REM-04-038
- REM-04-039
- `design-notes/04-application-and-permission-model.md`, Section 3

### Related Invariants

- CI-06
- CI-08
- CI-10

---

## REL-APP-023

### Title

Delegated-Key Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Where cryptographic delegation is supported, the Application and Permission Model **MUST** include a Delegated Key component.

### Rationale

A distinct delegated-key component permits cryptographic application authority to be bounded and evaluated separately from root identity authority.

### Source

- REM-04-036
- `design-notes/04-application-and-permission-model.md`, Section 3

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-APP-024

### Title

Stable Machine-Readable Application Identity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every Relay Application **MUST** have a stable, machine-readable Application Identity.

### Rationale

A stable protocol identity allows grants, manifests, activity and revocation to refer to the application independently of changeable presentation or deployment details.

### Source

- REM-04-040
- REM-04-041
- `design-notes/04-application-and-permission-model.md`, Section 4

### Related Invariants

- CI-05
- CI-08

---

## REL-APP-025

### Title

Application Identity Distinct from Mutable or Local Attributes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application Identity **MUST** remain distinct from any associated company name, visible product or brand name, domain, callback URL, installation, device or application version number.

### Rationale

Mutable branding, infrastructure and installation attributes cannot provide the stable protocol identity needed for grant continuity and accountability.

### Source

- REM-04-042
- REM-04-043
- REM-04-044
- REM-04-045
- REM-04-046
- REM-04-047
- REM-04-048
- `design-notes/04-application-and-permission-model.md`, Section 4

### Related Invariants

- CI-05

---

## REL-APP-026

### Title

Branding and Infrastructure Change with Identity Continuity

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** change its branding or infrastructure without creating a new Application Identity, provided identity continuity is authorised and verifiable.

### Rationale

Application identity should survive legitimate presentation and hosting changes when continuity can be established safely.

### Source

- REM-04-049
- REM-04-050
- `design-notes/04-application-and-permission-model.md`, Section 4

### Related Invariants

- CI-05

---

## REL-APP-027

### Title

Authorised Application Identity Continuity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Application Identity continuity across branding or infrastructure changes **MUST** be authorised by a valid authority for that Application Identity.

### Rationale

Continuity must not be self-asserted by an unauthorised party after a change of brand, domain or hosting infrastructure.

### Source

- REM-04-051
- `design-notes/04-application-and-permission-model.md`, Section 4

### Related Invariants

- CI-02
- CI-05

---

## REL-APP-028

### Title

Verifiable Application Identity Continuity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Application Identity continuity across branding or infrastructure changes **MUST** be verifiable.

### Rationale

Other actors must be able to distinguish legitimate continuity from impersonation or an unauthorised takeover.

### Source

- REM-04-052
- `design-notes/04-application-and-permission-model.md`, Section 4

### Related Invariants

- CI-05
- CI-08

---

## REL-APP-029

### Title

Responsible Application Controller Identification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every Application Identity **MUST** identify the person, organisation or other authority responsible for controlling the application.

### Rationale

A stable application actor requires an accountable controller responsible for its declarations, credentials and use of authority.

### Source

- REM-04-053
- `design-notes/04-application-and-permission-model.md`, Section 5

### Related Invariants

- CI-02
- CI-10

---

## REL-APP-030

### Title

Supported Application Controller Categories

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Application and Permission Model **MUST** support an individual person, organisation, open-source project or Relay Identity as the responsible controller of an Application Identity.

### Rationale

Applications may be governed by different accountable authority structures, and the model must represent those structures without assuming a single corporate form.

### Source

- REM-04-054
- REM-04-055
- REM-04-056
- REM-04-057
- `design-notes/04-application-and-permission-model.md`, Section 5

### Related Invariants

- CI-02
- CI-12

---

## REL-APP-031

### Title

Application Controller Responsibilities

**Level:** Governance

**Normative Keyword:** **MUST**

### Statement

An application controller **MUST** be responsible for the accuracy of the Application Manifest, handling of granted access, security of credentials and keys, compliance with declared purposes and retention commitments, processing of revocation, and reporting of material security incidents affecting Relay authority or accessed information.

### Rationale

Concentrating these duties on the identified controller creates an accountable authority for the application's declarations, security posture and exercise of delegated access.

### Source

- REM-04-058
- REM-04-059
- REM-04-060
- REM-04-061
- REM-04-062
- REM-04-063
- REM-04-064
- `design-notes/04-application-and-permission-model.md`, Section 5

### Related Invariants

- CI-02
- CI-10
- CI-11

---

## REL-APP-032

### Title

Application Actor Role Distinctions

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** distinguish the Application Identity, application controller, hosting provider, software publisher and individual installation from one another.

### Rationale

Separating these roles prevents responsibility, identity and installation-specific state from being collapsed into one ambiguous application actor.

### Source

- REM-04-065
- REM-04-066
- REM-04-067
- REM-04-068
- REM-04-069
- `design-notes/04-application-and-permission-model.md`, Section 5

### Related Invariants

- CI-02
- CI-05
- CI-11

---

# 4. REM coverage, consolidation and exclusions

| REM range | Catalogue treatment | Catalogue identifier or reason |
|---|---|---|
| `REM-04-001`–`REM-04-002` | Consolidated | `REL-APP-001` |
| `REM-04-003`–`REM-04-005` | Represented separately | `REL-APP-002`–`REL-APP-004` |
| `REM-04-006` | Non-normative model example | Excluded; no `REL-APP` identifier |
| `REM-04-007`–`REM-04-009` | Consolidated | `REL-APP-005` |
| `REM-04-010`–`REM-04-012` | Represented separately | `REL-APP-006`–`REL-APP-008` |
| `REM-04-013`–`REM-04-015` | Consolidated | `REL-APP-009` |
| `REM-04-016`–`REM-04-027` | Direct or one-to-one representation | `REL-APP-010`–`REL-APP-021` |
| `REM-04-028`–`REM-04-035`, `REM-04-037`–`REM-04-039` | Consolidated component set | `REL-APP-022` |
| `REM-04-036` | Direct | `REL-APP-023` |
| `REM-04-040`–`REM-04-041` | Consolidated | `REL-APP-024` |
| `REM-04-042`–`REM-04-048` | Consolidated distinction set | `REL-APP-025` |
| `REM-04-049`–`REM-04-050` | Consolidated | `REL-APP-026` |
| `REM-04-051`–`REM-04-052` | Represented separately | `REL-APP-027`–`REL-APP-028` |
| `REM-04-053` | Direct | `REL-APP-029` |
| `REM-04-054`–`REM-04-057` | Consolidated controller-category set | `REL-APP-030` |
| `REM-04-058`–`REM-04-064` | Consolidated responsibility set | `REL-APP-031` |
| `REM-04-065`–`REM-04-069` | Consolidated role-distinction set | `REL-APP-032` |

Every in-scope REM entry is represented directly, consolidated without loss of its independently testable clauses, or explicitly excluded because of verified non-normative status.

---

# 5. Editorial QA record

## Scope verification

- Authoritative source content is limited to Sections 1–5.
- The verified extraction range is `REM-04-001` through `REM-04-069`.
- No requirement from Section 6 or later is imported.

## Identifier verification

- First identifier: `REL-APP-001`.
- Final identifier: `REL-APP-032`.
- Total catalogue requirements in this part: 32.
- Identifiers are continuous and unique.

## Source-status verification

- `REM-04-006` remains a non-normative example and generates no catalogue requirement.
- No example product category or interface type is made mandatory.
- Conditional support for Delegated Keys remains conditional on cryptographic delegation being supported.
- Branding or infrastructure continuity retains the requirements that continuity be authorised and verifiable.

## Consolidation verification

- Consolidated component, distinction and responsibility lists preserve each source-defined clause.
- Read, write and other interactions remain separately traceable.
- Explicit, valid and revocable grant properties remain separately testable.
- Resource, action, duration and purpose limitations remain separately testable.

---

# 6. Part conclusion

Part 1 establishes the Application and Permission Model's foundational authority boundaries, stable application identity and accountable controller requirements.

Part 2 should begin with source Section 6 and `REM-04-070`.

<!-- Part 2 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 2 — Application Manifests, Verification, Permission Requests and Grants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Application Manifest integrity and contents, material-change versioning, bounded application verification, complete Permission Request declarations and the foundational semantics of Permission Grants.

This catalogue part is generated from the completed and verified REM-04 extraction series. The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers source Sections 6–10 and REM-04 entries `REM-04-070` through `REM-04-148`.

The following verified non-normative examples generate no catalogue requirements:

- `REM-04-091` through `REM-04-097`, example material-manifest changes;
- `REM-04-104` through `REM-04-110`, example verification statuses; and
- `REM-04-139` through `REM-04-146`, illustrative Permission Grant fields.

The Section 6 example manifest structure remains non-final and non-exhaustive. No illustrative field name or JSON structure is made mandatory.

Section 11 and later are intentionally deferred.

---

# 3. Requirements

---

## REL-APP-033

### Title

Signed Application Manifest

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every Application Manifest **MUST** be signed by an authority valid for the corresponding Application Identity.

### Rationale

A valid signature binds the manifest's declarations to the stable application actor and permits integrity and authority verification.

### Source

- REM-04-070
- REM-04-098
- `design-notes/04-application-and-permission-model.md`, Sections 6 and 7

### Related Invariants

- CI-02
- CI-08

---

## REL-APP-034

### Title

Versioned Application Manifest

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every Application Manifest **MUST** be versioned.

### Rationale

Versioning makes application declarations and later material changes traceable over time.

### Source

- REM-04-071
- `design-notes/04-application-and-permission-model.md`, Section 6

### Related Invariants

- CI-10

---

## REL-APP-035

### Title

Application Description

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application Manifest **MUST** describe the application associated with its Application Identity.

### Rationale

The manifest must identify the application behaviour and declarations to which consent and policy evaluation apply.

### Source

- REM-04-072
- `design-notes/04-application-and-permission-model.md`, Section 6

### Related Invariants

- CI-08

---

## REL-APP-036

### Title

Recommended Manifest Information

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

An Application Manifest **SHOULD** contain the applicable stable Application Identity, user-visible name, controller identity, application type, verified domains, authorised redirect or callback locations, supported protocol versions, requestable scope catalogue, privacy-policy reference, retention practices, AI or model-training declaration, contact details, security-incident contact mechanism, current verification keys, manifest version identifier and verifiable signature or signature reference.

### Rationale

This source-defined information set supports identification, consent presentation, automated policy evaluation, contact, incident response and cryptographic verification without selecting the illustrative JSON structure as final syntax.

### Source

- REM-04-073
- REM-04-074
- REM-04-075
- REM-04-076
- REM-04-077
- REM-04-078
- REM-04-079
- REM-04-080
- REM-04-081
- REM-04-082
- REM-04-083
- REM-04-084
- REM-04-085
- REM-04-086
- REM-04-087
- REM-04-088
- `design-notes/04-application-and-permission-model.md`, Section 6

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-APP-037

### Title

No Finalisation of Illustrative Manifest Structure

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Relay v0.1 implementations **MUST NOT** treat the Section 6 example Application Manifest structure as a final or exhaustive wire-format specification.

### Rationale

The example illustrates manifest semantics but does not select final physical field names, syntax or a closed metadata set.

### Source

- REM-04-089
- `design-notes/04-application-and-permission-model.md`, Section 6

### Related Invariants

- CI-12

---

## REL-APP-038

### Title

New Version for Material Manifest Change

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every material change to an Application Manifest **MUST** create a new manifest version.

### Rationale

Material changes must remain distinguishable from the declarations under which existing consent or trust decisions were made.

### Source

- REM-04-090
- `design-notes/04-application-and-permission-model.md`, Section 7

### Related Invariants

- CI-10

---

## REL-APP-039

### Title

Current Manifest Resolution Before Consent

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

A Relay Provider **MUST** be able to resolve an application's current valid Application Manifest before displaying a Permission Request to a user.

### Rationale

Consent must be based on the current authoritative application declarations rather than an unavailable, stale or invalid manifest.

### Source

- REM-04-099
- `design-notes/04-application-and-permission-model.md`, Section 7

### Related Invariants

- CI-06
- CI-08

---

## REL-APP-040

### Title

Human-Readable Consent Support

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

An Application Manifest **MUST** contain sufficient information for a consent interface to explain the application and its request in ordinary language.

### Rationale

A person cannot make an informed authorisation decision from opaque identifiers or machine-only declarations.

### Source

- REM-04-100
- `design-notes/04-application-and-permission-model.md`, Section 7

### Related Invariants

- CI-06

---

## REL-APP-041

### Title

Machine-Readable Policy Support

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application Manifest **MUST** expose relevant declarations in a machine-readable form that supports automated policy evaluation.

### Rationale

Machine-readable declarations permit consistent enforcement of user and provider policies without replacing human-readable consent.

### Source

- REM-04-101
- `design-notes/04-application-and-permission-model.md`, Section 7

### Related Invariants

- CI-06
- CI-08

---

## REL-APP-042

### Title

Automated User-Policy Evaluation

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Provider **SHOULD** be capable of evaluating a user's configured policy preferences against machine-readable application declarations.

### Rationale

Automated evaluation can enforce standing preferences consistently while leaving approval requirements and risk controls intact.

### Source

- REM-04-102
- `design-notes/04-application-and-permission-model.md`, Section 7

### Related Invariants

- CI-06

---

## REL-APP-043

### Title

Application Verification Status

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

The Application and Permission Model **MAY** represent an application verification status.

### Rationale

Verification status can communicate specific established facts or completed reviews without becoming a universal trust guarantee.

### Source

- REM-04-103
- `design-notes/04-application-and-permission-model.md`, Section 8

### Related Invariants

- CI-08

---

## REL-APP-044

### Title

No Universal Trust Guarantee from Verification

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application verification status **MUST NOT** be represented as a universal guarantee that the application is trustworthy, secure or compliant in all respects.

### Rationale

Verification establishes only the facts or review outcomes within its defined scope.

### Source

- REM-04-111
- `design-notes/04-application-and-permission-model.md`, Section 8

### Related Invariants

- CI-08
- CI-11

---

## REL-APP-045

### Title

Verification-Fact Representation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application verification status **MAY** indicate established control of a specified domain, established controller identity, completion of a specified security review or acceptance into a defined provider catalogue.

### Rationale

These are bounded facts that a verification status may communicate without selecting a closed status vocabulary.

### Source

- REM-04-112
- REM-04-113
- REM-04-114
- REM-04-115
- `design-notes/04-application-and-permission-model.md`, Section 8

### Related Invariants

- CI-08

---

## REL-APP-046

### Title

Verification Explanation in Consent

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A consent screen **SHOULD** explain the specific fact, review or certification represented by an application's verification status.

### Rationale

Users need the scope of verification to avoid interpreting a badge or status as a broader guarantee.

### Source

- REM-04-116
- `design-notes/04-application-and-permission-model.md`, Section 8

### Related Invariants

- CI-06
- CI-08

---

## REL-APP-047

### Title

Permission Request Representation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Permission Request **MUST** represent an application's proposed access to a specified Relay Identity or Relay Repository.

### Rationale

The request is the explicit proposal from which consent and any resulting grant are derived.

### Source

- REM-04-117
- `design-notes/04-application-and-permission-model.md`, Section 9

### Related Invariants

- CI-06

---

## REL-APP-048

### Title

Permission Request Contents

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Permission Request **MUST** identify the requesting Application Identity, the Relay Identity from whom authority is requested, requested resources, requested actions, proposed duration, declared purposes, proposed retention, onward-sharing status, AI processing, requested model training, interactive or continuous access mode, and any high-authority operations.

### Rationale

These independently reviewable declarations define what the user is being asked to authorise and prevent approval from being inferred for undisclosed resources, uses or risk levels.

### Source

- REM-04-118
- REM-04-119
- REM-04-120
- REM-04-121
- REM-04-122
- REM-04-123
- REM-04-124
- REM-04-125
- REM-04-126
- REM-04-127
- REM-04-128
- REM-04-129
- `design-notes/04-application-and-permission-model.md`, Section 9

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-049

### Title

Permission Grant Issuance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Permission Grant **MUST** be an authorisation issued by the relevant Relay Identity in response to a Permission Request.

### Rationale

The grant records approved authority and must originate from the identity whose resources or repository are affected.

### Source

- REM-04-130
- `design-notes/04-application-and-permission-model.md`, Section 10

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-050

### Title

Cryptographically Authorised Permission Grant

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Permission Grant **MUST** be signed or otherwise cryptographically authorised by valid authority for the issuing Relay Identity.

### Rationale

Cryptographic authorisation permits independent verification that the grant was issued by valid identity authority.

### Source

- REM-04-131
- `design-notes/04-application-and-permission-model.md`, Section 10

### Related Invariants

- CI-02
- CI-08

---

## REL-APP-051

### Title

Explicit Permission Grant

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Permission Grant **MUST** express the granted authority explicitly.

### Rationale

Explicit authority prevents applications and providers from deriving permission from ambiguous context or application possession.

### Source

- REM-04-132
- `design-notes/04-application-and-permission-model.md`, Section 10

### Related Invariants

- CI-06

---

## REL-APP-052

### Title

Limited Permission Grant

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Permission Grant **MUST** be limited to defined resources, actions and applicable conditions.

### Rationale

The grant must bound what an application may access and do rather than confer general repository control.

### Source

- REM-04-133
- `design-notes/04-application-and-permission-model.md`, Section 10

### Related Invariants

- CI-06

---

## REL-APP-053

### Title

Attributable Permission Grant

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Permission Grant **MUST** be attributable to its issuing Relay Identity and receiving Application Identity.

### Rationale

Attribution identifies both the authority that granted access and the application actor permitted to exercise it.

### Source

- REM-04-134
- `design-notes/04-application-and-permission-model.md`, Section 10

### Related Invariants

- CI-08
- CI-10

---

## REL-APP-054

### Title

Inspectable Permission Grant

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

A Permission Grant **MUST** be available for inspection by the issuing identity through an authorised interface or service.

### Rationale

Inspection supports informed control, review and revocation of active application authority.

### Source

- REM-04-135
- `design-notes/04-application-and-permission-model.md`, Section 10

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-055

### Title

Revocable Permission Grant

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

A Permission Grant **MUST** be revocable by valid authority for the issuing Relay Identity.

### Rationale

The issuing identity must retain the ability to terminate delegated authority.

### Source

- REM-04-136
- `design-notes/04-application-and-permission-model.md`, Section 10

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-056

### Title

Risk-Appropriate Temporal Boundary

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Permission Grant **MUST** include an appropriate temporal boundary where the nature or risk of the authority calls for time limitation.

### Rationale

Time bounds reduce the persistence of authority where indefinite access would create disproportionate risk.

### Source

- REM-04-137
- `design-notes/04-application-and-permission-model.md`, Section 10

### Related Invariants

- CI-06

---

## REL-APP-057

### Title

Grant No Broader Than Approved Request

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Permission Grant **MUST NOT** authorise resources, actions, purposes, duration or other authority broader than the Permission Request approved by the user.

### Rationale

The grant must faithfully encode the approved request and cannot expand authority during issuance.

### Source

- REM-04-138
- `design-notes/04-application-and-permission-model.md`, Section 10

### Related Invariants

- CI-06

---

## REL-APP-058

### Title

Permission Grant Storage Location

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Permission Grant **MAY** be stored as an authority record in the Relay Repository or in a dedicated authorisation service.

### Rationale

The source permits more than one storage boundary and does not yet require a single physical grant location.

### Source

- REM-04-147
- REM-04-148
- `design-notes/04-application-and-permission-model.md`, Section 10

### Related Invariants

- CI-08

---

# 4. REM coverage, consolidation and exclusions

| REM range | Catalogue treatment | Catalogue identifier or reason |
|---|---|---|
| `REM-04-070`, `REM-04-098` | Consolidated equivalent signature rules | `REL-APP-033` |
| `REM-04-071`–`REM-04-072` | Direct | `REL-APP-034`–`REL-APP-035` |
| `REM-04-073`–`REM-04-088` | Consolidated source-defined information set | `REL-APP-036` |
| `REM-04-089`–`REM-04-090` | Direct | `REL-APP-037`–`REL-APP-038` |
| `REM-04-091`–`REM-04-097` | Non-normative examples | Excluded |
| `REM-04-099`–`REM-04-102` | Direct | `REL-APP-039`–`REL-APP-042` |
| `REM-04-103` | Direct | `REL-APP-043` |
| `REM-04-104`–`REM-04-110` | Non-normative examples | Excluded |
| `REM-04-111` | Direct | `REL-APP-044` |
| `REM-04-112`–`REM-04-115` | Consolidated bounded verification facts | `REL-APP-045` |
| `REM-04-116`–`REM-04-117` | Direct | `REL-APP-046`–`REL-APP-047` |
| `REM-04-118`–`REM-04-129` | Consolidated Permission Request contents | `REL-APP-048` |
| `REM-04-130`–`REM-04-138` | Direct | `REL-APP-049`–`REL-APP-057` |
| `REM-04-139`–`REM-04-146` | Non-normative example fields | Excluded |
| `REM-04-147`–`REM-04-148` | Consolidated permitted storage locations | `REL-APP-058` |

Every in-scope REM entry is represented, consolidated with its material clauses intact, or excluded because of verified non-normative status.

---

# 5. Editorial QA record

- Source scope is limited to Sections 6–10 and `REM-04-070` through `REM-04-148`.
- Previous catalogue endpoint: `REL-APP-032`.
- First identifier in this part: `REL-APP-033`.
- Final identifier in this part: `REL-APP-058`.
- Total requirements in this part: 26.
- Catalogue numbering is continuous and unique.
- Example material changes, verification statuses and grant fields generate no normative catalogue requirements.
- The manifest example remains non-final and non-exhaustive.
- Verification remains bounded to specific facts and is not a universal trust guarantee.
- Permission Request declarations and Permission Grant constraints remain independently testable within their consolidated lists.
- No requirement from Section 11 or later is imported.

---

# 6. Part conclusion

Part 2 establishes signed, versioned and policy-readable Application Manifests, bounded verification semantics, complete Permission Requests and explicit, limited, inspectable and revocable Permission Grants.

Part 3 should begin with source Section 11 and `REM-04-149`.

<!-- Part 3 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 3 — Scope, Resource Boundaries and Read/Write Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines how Relay application authority is bounded by composable scopes, resource levels and independently grantable actions. It also separates materially different read states and write operations so that access to one category does not silently confer another.

This catalogue part is generated from the completed and verified REM-04 extraction series. The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers source Sections 11–15 and REM-04 entries `REM-04-149` through `REM-04-212`.

It governs:

- composable permission scopes;
- optional scope constraints;
- resource-scope levels;
- repository-wide authority;
- the recommended v0.1 action vocabulary;
- separation of high-authority actions;
- current, historical, metadata, blob, provenance, restricted and private reads; and
- distinct creation, update, deletion, visibility, rights, draft and publication authority.

Section 16 and later are intentionally deferred.

---

# 3. Requirements

---

## REL-APP-059

### Title

Defined Scope Boundary

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Each permission scope **MUST** define the boundary within which an application is authorised to act.

### Rationale

A precise boundary separates authorised operations from activity that must be rejected.

### Source

- REM-04-149
- `design-notes/04-application-and-permission-model.md`, Section 11

### Related Invariants

- CI-06

---

## REL-APP-060

### Title

Composable Narrow Scopes

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay scopes **SHOULD** be composable from narrower access dimensions rather than represented only through broad, undifferentiated labels.

### Rationale

Composable scopes allow authority to be expressed by resource, action, purpose and other constraints without hiding the actual permission behind a general account-access label.

### Source

- REM-04-150
- REM-04-151
- `design-notes/04-application-and-permission-model.md`, Section 11

### Related Invariants

- CI-06

---

## REL-APP-061

### Title

Available Scope Constraints

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A permission scope **MAY** be limited by repository, collection, specific record, record field, action, audience, time, purpose, application installation, device, frequency, geographic jurisdiction or legal context.

### Rationale

These independently applicable dimensions allow authority to be tailored to the application function and relevant security, privacy and policy constraints.

### Source

- REM-04-152
- REM-04-153
- REM-04-154
- REM-04-155
- REM-04-156
- REM-04-157
- REM-04-158
- REM-04-159
- REM-04-160
- REM-04-161
- REM-04-162
- REM-04-163
- `design-notes/04-application-and-permission-model.md`, Section 11

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-062

### Title

Scope-Narrowness Evaluation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Implementations **MUST** be able to represent and evaluate relative scope narrowness, including the difference between public and all-record access and between individual-record and collection-wide authority.

### Rationale

Consent, policy evaluation and enforcement require implementations to determine whether a requested or exercised scope exceeds the approved boundary.

### Source

- REM-04-164
- `design-notes/04-application-and-permission-model.md`, Section 11

### Related Invariants

- CI-06
- CI-08

---

## REL-APP-063

### Title

Resource-Scope Identification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Each resource scope **MUST** identify the resources that the application is authorised to access.

### Rationale

Resource identification defines what is accessible independently of the action scope that defines what may be done.

### Source

- REM-04-165
- `design-notes/04-application-and-permission-model.md`, Section 12

### Related Invariants

- CI-06

---

## REL-APP-064

### Title

Repository-Wide Resource Scope

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Permission Model **MAY** represent a resource scope covering an entire Relay Repository.

### Rationale

Repository-wide authority remains possible for exceptional functions, but it is not the default or preferred scope.

### Source

- REM-04-166
- `design-notes/04-application-and-permission-model.md`, Section 12

### Related Invariants

- CI-06

---

## REL-APP-065

### Title

Rare Repository-Wide Grants

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Repository-wide resource scopes **SHOULD** be granted only rarely.

### Rationale

A narrower collection, record, field, blob or derived-service scope should be used whenever it can support the declared purpose.

### Source

- REM-04-167
- `design-notes/04-application-and-permission-model.md`, Section 12

### Related Invariants

- CI-06

---

## REL-APP-066

### Title

Sensitive Treatment of Repository-Wide Authority

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A repository-wide resource scope **SHOULD** be presented, reviewed and handled as highly sensitive authority.

### Rationale

Repository-wide access exposes a much broader state boundary than ordinary content permissions and requires correspondingly clear consent and controls.

### Source

- REM-04-168
- `design-notes/04-application-and-permission-model.md`, Section 12

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-067

### Title

Supported Narrow Resource Scopes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Permission Model **MUST** support resource scopes limited to a specified collection, Relay Record, set of record fields, blob or blob category, or derived service or event stream.

### Rationale

These scope levels permit access to be matched to the actual application function without granting unrelated repository content.

### Source

- REM-04-169
- REM-04-170
- REM-04-171
- REM-04-172
- REM-04-173
- `design-notes/04-application-and-permission-model.md`, Section 12

### Related Invariants

- CI-06
- CI-09

---

## REL-APP-068

### Title

Narrowest Practical Resource Scope

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol and consent interfaces **SHOULD** prefer the narrowest practical resource scope capable of supporting the declared application purpose.

### Rationale

The qualification permits a broader scope where a narrower representation would make the intended function infeasible, while rejecting unnecessary access based only on convenience.

### Source

- REM-04-174
- `design-notes/04-application-and-permission-model.md`, Section 12

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-069

### Title

Explicit Allowed Actions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every Permission Grant **MUST** explicitly identify the actions the application is authorised to perform.

### Rationale

An action absent from the grant cannot safely be inferred from access to the resource or from another approved action.

### Source

- REM-04-175
- `design-notes/04-application-and-permission-model.md`, Section 13

### Related Invariants

- CI-06

---

## REL-APP-070

### Title

Recommended v0.1 Action Distinctions

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay v0.1 **SHOULD** distinguish the following independently grantable actions: discover, read, list, create, update, delete, restore, upload-blob, attach-blob, change-visibility, change-audience, subscribe-events, export, import, migrate, manage-permissions, manage-keys and manage-recovery.

### Rationale

The source-defined action vocabulary separates materially different capabilities, including destructive, continuous and high-authority operations, without implying that one action authorises another.

### Source

- REM-04-176
- REM-04-177
- REM-04-178
- REM-04-179
- REM-04-180
- REM-04-181
- REM-04-182
- REM-04-183
- REM-04-184
- REM-04-185
- REM-04-186
- REM-04-187
- REM-04-188
- REM-04-189
- REM-04-190
- REM-04-191
- REM-04-192
- REM-04-193
- `design-notes/04-application-and-permission-model.md`, Section 13

### Related Invariants

- CI-06
- CI-12

---

## REL-APP-071

### Title

Separation of High-Authority Actions

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

High-authority actions, including migration, key management, recovery management and permission management, **MUST NOT** be bundled into ordinary content-access permissions.

### Rationale

These actions can alter constitutional authority or broad repository control and therefore require separate explicit approval.

### Source

- REM-04-194
- `design-notes/04-application-and-permission-model.md`, Section 13

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-072

### Title

Selectable Read-Access Categories

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Permission Grant **MAY** separately authorise current record content, historical versions, metadata only, associated blobs, structured provenance, restricted content or private content within its resource scope.

### Rationale

Separating these categories permits data-state and sensitivity boundaries to be granted without turning ordinary current-content access into access to history, media or private information.

### Source

- REM-04-195
- REM-04-196
- REM-04-197
- REM-04-198
- REM-04-199
- REM-04-200
- REM-04-201
- `design-notes/04-application-and-permission-model.md`, Section 14

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-073

### Title

Distinguishable Read-Access Categories

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Permission Grant **MUST** distinguish current content, historical versions, metadata, blobs, provenance, restricted content and private content where any of those categories are requested.

### Rationale

An undifferentiated read label is insufficient where the requested data states or sensitivity levels differ materially.

### Source

- REM-04-202
- `design-notes/04-application-and-permission-model.md`, Section 14

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-074

### Title

No Private or Historical Access from Public-Current Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Authority to read current public records **MUST NOT** automatically grant authority to read deleted, historical or private versions of records.

### Rationale

Current state, history and visibility are separate access dimensions and require separate authority.

### Source

- REM-04-203
- `design-notes/04-application-and-permission-model.md`, Section 14

### Related Invariants

- CI-06
- AI-07

---

## REL-APP-075

### Title

Distinct Write Authorities

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Write authority **MUST** distinguish permission to create new records, update existing records, delete records, change visibility, change structured usage rights, create or submit drafts, and publish records as canonical repository state.

### Rationale

Each write operation has a different effect on repository state, visibility, rights or lifecycle and must remain independently grantable.

### Source

- REM-04-204
- REM-04-205
- REM-04-206
- REM-04-207
- REM-04-208
- REM-04-209
- REM-04-210
- `design-notes/04-application-and-permission-model.md`, Section 15

### Related Invariants

- CI-06
- CI-07
- AI-07

---

## REL-APP-076

### Title

Draft Authority Does Not Imply Publication

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

Permission to create or edit a draft **SHOULD NOT** automatically grant permission to publish that draft as a canonical Relay Record.

### Rationale

Draft preparation and canonical publication are distinct lifecycle steps and may require separate user action or approval.

### Source

- REM-04-211
- `design-notes/04-application-and-permission-model.md`, Section 15

### Related Invariants

- CI-06
- CI-07

---

## REL-APP-077

### Title

Text-Update Authority Does Not Imply Public Visibility

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

Permission to update a record's text **SHOULD NOT** automatically grant permission to make the record public.

### Rationale

Content modification and audience exposure are separate authorities, allowing a user to delegate editing while retaining visibility control.

### Source

- REM-04-212
- `design-notes/04-application-and-permission-model.md`, Section 15

### Related Invariants

- CI-06
- AI-07

---

# 4. REM coverage and consolidation

| REM range | Catalogue treatment | Catalogue identifier |
|---|---|---|
| `REM-04-149` | Direct | `REL-APP-059` |
| `REM-04-150`–`REM-04-151` | Consolidated composability guidance | `REL-APP-060` |
| `REM-04-152`–`REM-04-163` | Consolidated optional constraint set | `REL-APP-061` |
| `REM-04-164`–`REM-04-168` | Direct | `REL-APP-062`–`REL-APP-066` |
| `REM-04-169`–`REM-04-173` | Consolidated required scope levels | `REL-APP-067` |
| `REM-04-174`–`REM-04-175` | Direct | `REL-APP-068`–`REL-APP-069` |
| `REM-04-176`–`REM-04-193` | Consolidated source-defined action vocabulary | `REL-APP-070` |
| `REM-04-194` | Direct | `REL-APP-071` |
| `REM-04-195`–`REM-04-201` | Consolidated selectable read categories | `REL-APP-072` |
| `REM-04-202`–`REM-04-203` | Direct | `REL-APP-073`–`REL-APP-074` |
| `REM-04-204`–`REM-04-210` | Consolidated distinct write authorities | `REL-APP-075` |
| `REM-04-211`–`REM-04-212` | Direct | `REL-APP-076`–`REL-APP-077` |

All independently testable clauses remain explicit within the consolidated constraint, vocabulary, read-category and write-authority requirements.

---

# 5. Editorial QA record

- Source scope is limited to Sections 11–15 and `REM-04-149` through `REM-04-212`.
- Previous catalogue endpoint: `REL-APP-058`.
- First identifier: `REL-APP-059`.
- Final identifier: `REL-APP-077`.
- Total requirements in this part: 19.
- Numbering is continuous and unique.
- Source `MUST`, `SHOULD`, `SHOULD NOT` and `MAY` strengths are preserved.
- Repository-wide access remains permitted but rare and highly sensitive.
- The v0.1 action vocabulary remains a `SHOULD`, while high-authority bundling retains `MUST NOT`.
- Public-current read authority does not imply historical or private access.
- Draft, publication, content update, visibility and rights authority remain distinct.
- No requirement from Section 16 or later is imported.

---

# 6. Part conclusion

Part 3 establishes composable scope boundaries and independently grantable resource, action, read and write authority.

Part 4 should begin with source Section 16 and `REM-04-213`.

<!-- Part 4 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 4 — Purpose, Retention, Onward Sharing and AI Processing

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines purpose limitation, external-retention disclosure and accountability, onward-sharing transparency, and granular representation of AI processing activities.

This catalogue part is generated from the completed and verified REM-04 extraction series. The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers source Sections 16–20 and REM-04 entries `REM-04-213` through `REM-04-273`.

Verified non-normative vocabulary examples generate no catalogue requirements:

- `REM-04-220` through `REM-04-237`, possible purpose values;
- `REM-04-241` through `REM-04-246`, possible retention declarations; and
- `REM-04-255` through `REM-04-259`, possible onward-sharing values.

No example vocabulary, retention syntax or sharing value is selected as final protocol content.

Section 21 and later are intentionally deferred.

---

# 3. Requirements

---

## REL-APP-078

### Title

Purpose Declaration for Non-Trivial Requests

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Every non-trivial Permission Request **SHOULD** declare the purpose for which access is requested.

### Rationale

Purpose disclosure supports meaningful consent while preserving the source qualification for non-trivial requests.

### Source

- REM-04-213
- `design-notes/04-application-and-permission-model.md`, Section 16

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-079

### Title

Purpose Separate from Action

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Permission Model **MUST** represent purpose independently from the requested action and support different declared purposes for otherwise equivalent actions.

### Rationale

What an application may do and why it may do it are distinct permission dimensions.

### Source

- REM-04-214
- REM-04-215
- `design-notes/04-application-and-permission-model.md`, Section 16

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-080

### Title

User-Serving Inference and Commercial Training Distinction

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Permission Model **MUST** distinguish access used to answer the user's questions from access used to improve a commercial AI model.

### Rationale

The same read operation can create materially different consequences depending on its purpose.

### Source

- REM-04-216
- `design-notes/04-application-and-permission-model.md`, Section 16

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-081

### Title

Explicit Representation of Materially Different Purposes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Permission Model **MUST** represent materially different purposes explicitly enough for users, providers and automated policy engines to distinguish them.

### Rationale

Purpose must be comparable and evaluable rather than ambiguous unstructured wording.

### Source

- REM-04-217
- `design-notes/04-application-and-permission-model.md`, Section 16

### Related Invariants

- CI-06
- CI-08
- CI-11

---

## REL-APP-082

### Title

Basic Machine-Readable Purpose Vocabulary

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** define a basic machine-readable vocabulary for declaring permission purposes.

### Rationale

A shared vocabulary enables consistent consent and automated policy evaluation.

### Source

- REM-04-218
- `design-notes/04-application-and-permission-model.md`, Section 17

### Related Invariants

- CI-08
- CI-12

---

## REL-APP-083

### Title

Extensible Purpose Vocabulary

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Relay purpose vocabulary **SHOULD** allow extension beyond its core terms.

### Rationale

Extensions permit new purposes without redefining established semantics.

### Source

- REM-04-219
- `design-notes/04-application-and-permission-model.md`, Section 17

### Related Invariants

- CI-12

---

## REL-APP-084

### Title

Supplementary Purpose Explanation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** provide human-readable explanatory text in addition to a machine-readable purpose declaration.

### Rationale

Additional text can explain context while structured purpose remains available for policy evaluation.

### Source

- REM-04-238
- `design-notes/04-application-and-permission-model.md`, Section 17

### Related Invariants

- CI-06

---

## REL-APP-085

### Title

No Vague Custom Wording as Sole Purpose Declaration

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

An application **SHOULD NOT** rely solely on vague custom wording to declare the purpose of requested access.

### Rationale

Vague free text prevents reliable comparison and informed understanding.

### Source

- REM-04-239
- `design-notes/04-application-and-permission-model.md`, Section 17

### Related Invariants

- CI-06
- CI-08

---

## REL-APP-086

### Title

External-Retention Declaration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every Permission Request **MUST** declare whether the application retains accessed data outside the Relay Repository.

### Rationale

External copies, caches and derived data can persist outside repository control.

### Source

- REM-04-240
- `design-notes/04-application-and-permission-model.md`, Section 18

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-087

### Title

Machine-Readable Retention Period

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Where a retention period is declared, that period **SHOULD** be expressed in a machine-readable form.

### Rationale

Machine-readable duration supports consent, expiry checks and auditing without selecting the illustrative syntax.

### Source

- REM-04-247
- `design-notes/04-application-and-permission-model.md`, Section 18

### Related Invariants

- CI-08

---

## REL-APP-088

### Title

No Guarantee of Complete External Deletion

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The protocol **MUST NOT** represent itself as technically guaranteeing deletion of all external copies retained by an application or third party.

### Rationale

Relay cannot prove universal deletion from systems outside protocol control.

### Source

- REM-04-248
- `design-notes/04-application-and-permission-model.md`, Section 18

### Related Invariants

- CI-08
- CI-10

---

## REL-APP-089

### Title

Explicit Retention Commitment

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Permission Model **MUST** be capable of expressing an application's retention commitment explicitly.

### Rationale

An attributable commitment allows retention behaviour to be understood and reviewed.

### Source

- REM-04-249
- `design-notes/04-application-and-permission-model.md`, Section 18

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-090

### Title

Recording Approved Retention Terms

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Permission Model **MUST** be capable of recording the retention terms approved by the user.

### Rationale

Recorded approval distinguishes requested retention from the terms granted.

### Source

- REM-04-250
- `design-notes/04-application-and-permission-model.md`, Section 18

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-091

### Title

Retention Audit Support

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The Permission Model **SHOULD** support auditing of declared and approved retention commitments.

### Rationale

Audit support creates accountability without claiming complete technical enforcement.

### Source

- REM-04-251
- `design-notes/04-application-and-permission-model.md`, Section 18

### Related Invariants

- CI-10
- CI-11

---

## REL-APP-092

### Title

Retention Non-Compliance Identification

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** support identifying applications that do not comply with declared or granted retention commitments.

### Rationale

Detectable non-compliance enables user, provider and governance responses.

### Source

- REM-04-252
- `design-notes/04-application-and-permission-model.md`, Section 18

### Related Invariants

- CI-10
- CI-11

---

## REL-APP-093

### Title

Contractual Retention-Enforcement Support

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

The protocol **MAY** provide records and declarations that support contractual enforcement of retention commitments.

### Rationale

Protocol evidence can support external accountability without adjudicating contracts.

### Source

- REM-04-253
- `design-notes/04-application-and-permission-model.md`, Section 18

### Related Invariants

- CI-10
- CI-11

---

## REL-APP-094

### Title

Onward-Sharing Declaration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every application requesting access **MUST** declare whether accessed data may be disclosed to third parties.

### Rationale

Approval for an application must not silently become approval for undisclosed partners.

### Source

- REM-04-254
- `design-notes/04-application-and-permission-model.md`, Section 19

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-095

### Title

Onward-Sharing Details

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Where possible, a Permission Request involving onward sharing **SHOULD** identify the receiving third party, shared data category, third-party purpose, third-party retention period, and whether the recipient receives direct repository access or a copy.

### Rationale

These details support meaningful consent while preserving the source qualification.

### Source

- REM-04-260
- REM-04-261
- REM-04-262
- REM-04-263
- REM-04-264
- `design-notes/04-application-and-permission-model.md`, Section 19

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-096

### Title

No Partner-Network Distribution Under No-Sharing Grant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Permission Grant that prohibits onward sharing **MUST NOT** be interpreted as permitting distribution through an application partner network.

### Rationale

Application partnerships cannot override the approved sharing restriction.

### Source

- REM-04-265
- `design-notes/04-application-and-permission-model.md`, Section 19

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-097

### Title

Distinct AI-Use Activities

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Permission Model **MUST** represent different forms of AI use as distinct activities rather than one undifferentiated permission.

### Rationale

Distinct representation permits different approval, retention and sharing treatment.

### Source

- REM-04-266
- `design-notes/04-application-and-permission-model.md`, Section 20

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-098

### Title

Representable AI-Use Categories

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The AI-use model **MUST** separately represent inference, personalisation, embedding or indexing, fine-tuning, general model training and evaluation.

### Rationale

These activities differ in purpose, persistence, audience and model effect.

### Source

- REM-04-267
- REM-04-268
- REM-04-269
- REM-04-270
- REM-04-271
- REM-04-272
- `design-notes/04-application-and-permission-model.md`, Section 20

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-099

### Title

No Generic Allow-AI Choice

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

Consent interfaces and permission representations **SHOULD NOT** collapse inference, personalisation, embedding, fine-tuning, general training and evaluation into one generic `Allow AI` choice.

### Rationale

A single control obscures materially different processing.

### Source

- REM-04-273
- `design-notes/04-application-and-permission-model.md`, Section 20

### Related Invariants

- CI-06
- CI-11

---

# 4. REM coverage, consolidation and exclusions

| REM range | Catalogue treatment | Catalogue identifier or reason |
|---|---|---|
| `REM-04-213` | Direct | `REL-APP-078` |
| `REM-04-214`–`REM-04-215` | Consolidated purpose/action separation | `REL-APP-079` |
| `REM-04-216`–`REM-04-219` | Direct | `REL-APP-080`–`REL-APP-083` |
| `REM-04-220`–`REM-04-237` | Non-normative vocabulary examples | Excluded |
| `REM-04-238`–`REM-04-240` | Direct | `REL-APP-084`–`REL-APP-086` |
| `REM-04-241`–`REM-04-246` | Non-normative declaration examples | Excluded |
| `REM-04-247`–`REM-04-254` | Direct | `REL-APP-087`–`REL-APP-094` |
| `REM-04-255`–`REM-04-259` | Non-normative sharing examples | Excluded |
| `REM-04-260`–`REM-04-264` | Consolidated qualified disclosures | `REL-APP-095` |
| `REM-04-265`–`REM-04-266` | Direct | `REL-APP-096`–`REL-APP-097` |
| `REM-04-267`–`REM-04-272` | Consolidated AI-use category set | `REL-APP-098` |
| `REM-04-273` | Direct | `REL-APP-099` |

Every normative REM entry is represented directly or through consolidation that preserves its source-defined clause. Every verified example-only entry is explicitly excluded.

---

# 5. Editorial QA record

- Source scope is limited to Sections 16–20 and `REM-04-213` through `REM-04-273`.
- Previous endpoint: `REL-APP-077`.
- First identifier: `REL-APP-078`.
- Final identifier: `REL-APP-099`.
- Total requirements in this part: 22.
- Numbering remains continuous and unique.
- Purpose remains distinct from action.
- Non-trivial purpose declaration retains `SHOULD` strength.
- Retention commitments remain distinct from any claim that external deletion is technically guaranteed.
- The source qualification remains explicit for onward-sharing details.
- AI inference, personalisation, embeddings, fine-tuning, general training and evaluation remain distinct.
- No possible vocabulary value or illustrative syntax became mandatory.
- No content from Section 21 or later is imported.

---

# 6. Part conclusion

Part 4 establishes purpose limitation, external-retention accountability, onward-sharing transparency and granular AI-use permission semantics.

Part 5 should begin with source Section 21 and `REM-04-274`.

<!-- Part 5 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 5 — AI Declarations, Grant Duration, One-Time Authority and Inheritance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines structured AI-use disclosure, Permission Grant duration models, one-time capability lifecycle, conditional grants and explicit permission-inheritance boundaries.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers source Sections 21–25 and REM-04 entries `REM-04-274` through `REM-04-322`.

Verified non-normative examples generate no catalogue requirements:

- `REM-04-275`–`REM-04-281`, illustrative AI-declaration fields;
- `REM-04-299`–`REM-04-304`, example one-time capability uses;
- `REM-04-311`–`REM-04-317`, example grant conditions and JSON fields; and
- `REM-04-319`–`REM-04-321`, permission-inheritance examples.

No example field name, structure, threshold, condition type or one-time operation is selected as mandatory.

Section 26 and later are deferred.

---

# 3. Requirements

---

## REL-APP-100

### Title

Structured AI-Use Declaration

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

An AI-related Permission Request **SHOULD** include a structured declaration of the AI activities for which access is requested.

### Rationale

Structured disclosure permits distinct AI activities to be reviewed without making the illustrative Section 21 fields mandatory.

### Source

- REM-04-274
- `design-notes/04-application-and-permission-model.md`, Section 21

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-101

### Title

AI Consent Explanation

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The consent interface for AI-related access **SHOULD** explain which data will be used, which AI activities will occur, where processing occurs, whether a third-party model provider is involved, whether data is retained, and whether humans may review inputs or outputs.

### Rationale

These disclosures expose the data, processing, location, external actors, persistence and human-access consequences needed for informed consent.

### Source

- REM-04-282
- REM-04-283
- REM-04-284
- REM-04-285
- REM-04-286
- REM-04-287
- `design-notes/04-application-and-permission-model.md`, Section 21

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-102

### Title

Explicit Grant Validity Conditions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Permission Grant model **MUST** support grants with explicitly defined validity conditions.

### Rationale

An implementation must be able to determine when authority begins, continues and ceases rather than treating every grant as indefinite.

### Source

- REM-04-288
- `design-notes/04-application-and-permission-model.md`, Section 22

### Related Invariants

- CI-06

---

## REL-APP-103

### Title

Supported Grant Duration Models

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Permission Grant **MAY** be limited to one operation, one session, a specified expiration time, a defined duration, the period until revocation, the validity of a defined relationship, or the validity of a specified credential.

### Rationale

The source permits multiple duration and dependency models without requiring one universal model.

### Source

- REM-04-289
- REM-04-290
- REM-04-291
- REM-04-292
- REM-04-293
- REM-04-294
- REM-04-295
- `design-notes/04-application-and-permission-model.md`, Section 22

### Related Invariants

- CI-06

---

## REL-APP-104

### Title

Reviewability of Indefinite Grants

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

An indefinite Permission Grant **SHOULD** remain reviewable by the person or authorised controller.

### Rationale

Indefinite duration must not remove visibility into continuing authority.

### Source

- REM-04-296
- `design-notes/04-application-and-permission-model.md`, Section 22

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-105

### Title

Revocability of Indefinite Grants

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

An indefinite Permission Grant **SHOULD** remain revocable.

### Rationale

Until-revoked or indefinite authority does not become irrevocable authority.

### Source

- REM-04-297
- `design-notes/04-application-and-permission-model.md`, Section 22

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-106

### Title

One-Time Capability Preference

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

An operation requiring only isolated authority **SHOULD** use a one-time capability rather than a long-lived Permission Grant.

### Rationale

One-time authority reduces the period and breadth of exposure for an isolated operation.

### Source

- REM-04-298
- `design-notes/04-application-and-permission-model.md`, Section 23

### Related Invariants

- CI-06

---

## REL-APP-107

### Title

One-Time Capability Invalidation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A one-time capability **MUST** become invalid after successful use, expiration, revocation, reaching its defined failure threshold, or a relevant repository-state change that makes the authorised operation stale or unsafe.

### Rationale

Invalidation prevents replay, use after withdrawal or expiry, brute-force reuse and execution against obsolete repository state.

### Source

- REM-04-305
- REM-04-306
- REM-04-307
- REM-04-308
- REM-04-309
- `design-notes/04-application-and-permission-model.md`, Section 23

### Related Invariants

- CI-06
- CI-07

---

## REL-APP-108

### Title

Conditional Permission Grants

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Permission Grant **MAY** include explicit conditions that further restrict when or how an approved capability may be exercised.

### Rationale

Conditions narrow already approved authority and must not silently broaden the underlying grant.

### Source

- REM-04-310
- `design-notes/04-application-and-permission-model.md`, Section 24

### Related Invariants

- CI-06

---

## REL-APP-109

### Title

No Implicit Permission Inheritance

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

Permission **SHOULD NOT** be inherited implicitly solely because records, identities, repositories or collections are related.

### Rationale

A relationship or nesting structure is not itself an authorisation grant.

### Source

- REM-04-318
- `design-notes/04-application-and-permission-model.md`, Section 25

### Related Invariants

- CI-06

---

## REL-APP-110

### Title

Explicit Permission-Inheritance Rules

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Any permission-inheritance rule **MUST** be explicitly defined in the applicable schema or Permission Grant.

### Rationale

Explicit rules prevent applications and providers from inferring authority from user-interface grouping, nesting or relationship links.

### Source

- REM-04-322
- `design-notes/04-application-and-permission-model.md`, Section 25

### Related Invariants

- CI-06
- CI-08

---

# 4. REM coverage, consolidation and exclusions

| REM range | Catalogue treatment | Catalogue identifier or reason |
|---|---|---|
| `REM-04-274` | Direct | `REL-APP-100` |
| `REM-04-275`–`REM-04-281` | Non-normative example fields | Excluded |
| `REM-04-282`–`REM-04-287` | Consolidated consent disclosure set | `REL-APP-101` |
| `REM-04-288` | Direct | `REL-APP-102` |
| `REM-04-289`–`REM-04-295` | Consolidated permitted duration models | `REL-APP-103` |
| `REM-04-296`–`REM-04-298` | Direct | `REL-APP-104`–`REL-APP-106` |
| `REM-04-299`–`REM-04-304` | Non-normative operation examples | Excluded |
| `REM-04-305`–`REM-04-309` | Consolidated invalidation events | `REL-APP-107` |
| `REM-04-310` | Direct | `REL-APP-108` |
| `REM-04-311`–`REM-04-317` | Non-normative condition examples | Excluded |
| `REM-04-318` | Direct | `REL-APP-109` |
| `REM-04-319`–`REM-04-321` | Non-normative inheritance examples | Excluded |
| `REM-04-322` | Direct | `REL-APP-110` |

Every normative entry is represented and each non-normative example range is explicitly accounted for.

---

# 5. Editorial QA record

- Source scope is limited to Sections 21–25 and `REM-04-274` through `REM-04-322`.
- Previous endpoint: `REL-APP-099`.
- First identifier: `REL-APP-100`.
- Final identifier: `REL-APP-110`.
- Total requirements: 11.
- Numbering is continuous and unique.
- AI-request declaration and consent explanation retain `SHOULD` strength.
- Duration alternatives retain `MAY` strength.
- Indefinite grants remain reviewable and revocable recommendations.
- One-time invalidation events retain `MUST` strength.
- Conditions narrow authority and permission inheritance remains explicit.
- No illustrative field or example operation became mandatory.
- No Section 26 or later material is imported.

---

# 6. Part conclusion

Part 5 establishes structured AI disclosure, grant-validity options, one-time authority lifecycle and explicit permission-inheritance rules.

Part 6 should begin with source Section 26 and `REM-04-323`.

<!-- Part 6 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 6 — Consent, Partial Approval, Authorisation Sessions and Access Tokens

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines consent presentation, partial approval, Consent Receipts, secure Authorisation Sessions and bounded Access Token semantics.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers source Sections 26–30 and REM-04 entries `REM-04-323` through `REM-04-390`.

`REM-04-338` and `REM-04-339` are verified non-normative consent examples and generate no catalogue requirements. Their wording does not become a mandatory consent template.

Section 31 and later are deferred.

---

# 3. Requirements

---

## REL-APP-111

### Title

Consent Presentation

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Provider or trusted authorisation service **SHOULD** present each Permission Request to the affected user before approval.

### Rationale

Presentation enables review before a grant is issued.

### Source

- REM-04-323
- `design-notes/04-application-and-permission-model.md`, Section 26

### Related Invariants

- CI-06

---

## REL-APP-112

### Title

Required Consent Disclosures

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

The consent interface **MUST** display the application's visible name, controller and verification status, and explain requested data, actions, duration, purpose, retention, AI processing, onward sharing, high-risk capabilities and material changes from previous requests or approvals.

### Rationale

These disclosures expose the actor, authority and consequences before consent.

### Source

- REM-04-324
- REM-04-325
- REM-04-326
- REM-04-327
- REM-04-328
- REM-04-329
- REM-04-330
- REM-04-331
- REM-04-332
- REM-04-333
- REM-04-334
- REM-04-335
- `design-notes/04-application-and-permission-model.md`, Section 26

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-113

### Title

No Sole Reliance on Vague Legalistic Descriptions

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

The consent interface **SHOULD NOT** rely solely on vague or legalistic phrases that fail to describe the practical effect of a request.

### Rationale

Formal wording alone may conceal the actual consequences.

### Source

- REM-04-336
- `design-notes/04-application-and-permission-model.md`, Section 26

### Related Invariants

- CI-06

---

## REL-APP-114

### Title

Concrete Consequence Explanation

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The consent interface **SHOULD** explain the concrete consequences of approval in ordinary language.

### Rationale

Concrete explanations support informed approval without making example wording mandatory.

### Source

- REM-04-337
- `design-notes/04-application-and-permission-model.md`, Section 26

### Related Invariants

- CI-06

---

## REL-APP-115

### Title

Granular Partial Approval

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Where practical, the authorisation system **SHOULD** allow distinct scopes or capabilities to be approved or denied independently.

### Rationale

Granularity reduces unnecessary authority while preserving the source qualification.

### Source

- REM-04-340
- REM-04-341
- `design-notes/04-application-and-permission-model.md`, Section 27

### Related Invariants

- CI-06

---

## REL-APP-116

### Title

Application Response to Reduced Approval

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** operate with the approved subset, explain unavailable features, or decline to continue where a genuinely essential permission was refused.

### Rationale

The application may adapt without receiving denied authority.

### Source

- REM-04-342
- REM-04-343
- REM-04-344
- `design-notes/04-application-and-permission-model.md`, Section 27

### Related Invariants

- CI-06

---

## REL-APP-117

### Title

No False Essentiality Claims

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** describe optional access as essential to pressure the user into granting it.

### Rationale

False essentiality undermines voluntary consent.

### Source

- REM-04-345
- `design-notes/04-application-and-permission-model.md`, Section 27

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-118

### Title

Grant Limited to Approved Subset

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Permission Grant following partial approval **MUST** contain only the approved scopes and capabilities.

### Rationale

Partial approval must produce correspondingly limited authority.

### Source

- REM-04-346
- `design-notes/04-application-and-permission-model.md`, Section 27

### Related Invariants

- CI-06

---

## REL-APP-119

### Title

Consent Receipt Issuance

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

After approval, the user **SHOULD** receive a Consent Receipt.

### Rationale

The receipt provides durable evidence of consent.

### Source

- REM-04-347
- `design-notes/04-application-and-permission-model.md`, Section 28

### Related Invariants

- CI-10

---

## REL-APP-120

### Title

Consent Receipt Contents

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Consent Receipt **SHOULD** identify the application, manifest version and resulting grant; record approved and denied scopes, purpose, retention and AI declarations, issue time and expiration; preserve the user-facing explanation; and permit reconstruction of the approved authority, purposes and conditions.

### Rationale

The receipt must show what was requested, denied, approved and explained.

### Source

- REM-04-348
- REM-04-349
- REM-04-350
- REM-04-351
- REM-04-352
- REM-04-353
- REM-04-354
- REM-04-355
- REM-04-356
- REM-04-357
- REM-04-358
- REM-04-359
- `design-notes/04-application-and-permission-model.md`, Section 28

### Related Invariants

- CI-10

---

## REL-APP-121

### Title

Consent Receipt Storage

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Consent Receipt **MAY** be stored privately in the user's Relay Repository or by the trusted authorisation service.

### Rationale

The source permits either storage boundary.

### Source

- REM-04-360
- REM-04-361
- `design-notes/04-application-and-permission-model.md`, Section 28

### Related Invariants

- CI-10

---

## REL-APP-122

### Title

Temporary Authorisation Session

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Authorisation Session **MUST** be a temporary interaction for reviewing and approving a specific Permission Request.

### Rationale

The session is bounded to an authorisation decision.

### Source

- REM-04-362
- `design-notes/04-application-and-permission-model.md`, Section 29

### Related Invariants

- CI-06

---

## REL-APP-123

### Title

Authorisation-Session Attack Protections

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

An Authorisation Session **SHOULD** protect against callback substitution, replay, request tampering, cross-site request forgery, session fixation and malicious redirects.

### Rationale

These protections address distinct flow-hijacking risks.

### Source

- REM-04-363
- REM-04-364
- REM-04-365
- REM-04-366
- REM-04-367
- REM-04-368
- `design-notes/04-application-and-permission-model.md`, Section 29

### Related Invariants

- CI-06
- CI-08

---

## REL-APP-124

### Title

Current Secure-Authorisation Practices

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Implementations **SHOULD** follow current secure-authorisation practices appropriate to the application and threat model.

### Rationale

Security must remain suitable for current threats.

### Source

- REM-04-369
- `design-notes/04-application-and-permission-model.md`, Section 29

### Related Invariants

- CI-08

---

## REL-APP-125

### Title

Authorisation-Flow Validation Controls

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Authorisation flows **SHOULD** use exact callback matching, short-lived codes, an appropriate proof-key mechanism where applicable, state validation, and nonce validation where the selected mechanism uses nonces.

### Rationale

These controls bind the response to the correct client and session.

### Source

- REM-04-370
- REM-04-371
- REM-04-372
- REM-04-373
- REM-04-374
- `design-notes/04-application-and-permission-model.md`, Section 29

### Related Invariants

- CI-08

---

## REL-APP-126

### Title

Secure Authorisation Transport

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Authorisation Sessions **MUST** use secure transport appropriate to protect requests, credentials and responses in transit.

### Rationale

Transport compromise can invalidate consent and authority.

### Source

- REM-04-375
- `design-notes/04-application-and-permission-model.md`, Section 29

### Related Invariants

- CI-08

---

## REL-APP-127

### Title

Reuse of Established Authorisation Mechanisms

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay implementations **MAY** use established low-level authorisation standards and mechanisms rather than defining new ones unnecessarily.

### Rationale

Reuse can reduce protocol-specific security risk.

### Source

- REM-04-376
- `design-notes/04-application-and-permission-model.md`, Section 29

### Related Invariants

- CI-08
- CI-12

---

## REL-APP-128

### Title

Access Token Authority Boundaries

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Access Token **MUST** authorise only authority in its approved Permission Grant, remain grant-limited, have bounded validity, be audience-bound, resist undetected modification, and either support revocation or be sufficiently short-lived.

### Rationale

A token must not broaden, outlive or escape its grant context.

### Source

- REM-04-377
- REM-04-378
- REM-04-379
- REM-04-380
- REM-04-381
- REM-04-382
- `design-notes/04-application-and-permission-model.md`, Section 30

### Related Invariants

- CI-06
- CI-08

---

## REL-APP-129

### Title

Access Token Is Not Identity Ownership

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Access Token **MUST NOT** be treated as proof that the application owns or controls the Relay Identity.

### Rationale

A token proves delegated authority, not identity ownership.

### Source

- REM-04-383
- `design-notes/04-application-and-permission-model.md`, Section 30

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-130

### Title

Recommended Access Token References

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

An Access Token **SHOULD** identify or reference the Application Identity, Relay Identity, Permission Grant, approved capabilities, expiration and intended provider or service.

### Rationale

These references permit validation against the authority context.

### Source

- REM-04-384
- REM-04-385
- REM-04-386
- REM-04-387
- REM-04-388
- REM-04-389
- `design-notes/04-application-and-permission-model.md`, Section 30

### Related Invariants

- CI-08
- CI-10

---

## REL-APP-131

### Title

Access Token Validation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A receiving provider or service **MUST** validate an Access Token against the relevant grant, expiry, audience and revocation conditions before accepting it.

### Rationale

Possession is insufficient where authority is no longer effective.

### Source

- REM-04-390
- `design-notes/04-application-and-permission-model.md`, Section 30

### Related Invariants

- CI-06
- CI-08

---

# 4. REM coverage, consolidation and exclusions

| REM range | Catalogue treatment | Catalogue identifier or reason |
|---|---|---|
| `REM-04-323` | Direct | `REL-APP-111` |
| `REM-04-324`–`REM-04-335` | Consolidated required disclosures | `REL-APP-112` |
| `REM-04-336`–`REM-04-337` | Direct | `REL-APP-113`–`REL-APP-114` |
| `REM-04-338`–`REM-04-339` | Non-normative consent examples | Excluded |
| `REM-04-340`–`REM-04-341` | Consolidated | `REL-APP-115` |
| `REM-04-342`–`REM-04-344` | Consolidated permitted responses | `REL-APP-116` |
| `REM-04-345`–`REM-04-347` | Direct | `REL-APP-117`–`REL-APP-119` |
| `REM-04-348`–`REM-04-359` | Consolidated receipt contents | `REL-APP-120` |
| `REM-04-360`–`REM-04-361` | Consolidated storage alternatives | `REL-APP-121` |
| `REM-04-362` | Direct | `REL-APP-122` |
| `REM-04-363`–`REM-04-368` | Consolidated attack protections | `REL-APP-123` |
| `REM-04-369` | Direct | `REL-APP-124` |
| `REM-04-370`–`REM-04-374` | Consolidated validation controls | `REL-APP-125` |
| `REM-04-375`–`REM-04-376` | Direct | `REL-APP-126`–`REL-APP-127` |
| `REM-04-377`–`REM-04-382` | Consolidated token boundaries | `REL-APP-128` |
| `REM-04-383` | Direct | `REL-APP-129` |
| `REM-04-384`–`REM-04-389` | Consolidated token references | `REL-APP-130` |
| `REM-04-390` | Direct | `REL-APP-131` |

All normative clauses remain explicit within the consolidated requirements.

---

# 5. Editorial QA record

- Source scope is limited to Sections 26–30.
- Previous endpoint: `REL-APP-110`.
- First identifier: `REL-APP-111`.
- Final identifier: `REL-APP-131`.
- Total requirements: 21.
- Partial approval retains its practicality qualification.
- Consent examples generated no normative wording.
- Authorisation security recommendations remain `SHOULD`; secure transport remains `MUST`.
- Tokens remain grant-limited, time-bound, audience-bound and distinct from identity ownership.
- No Section 31 or later material is imported.

---

# 6. Part conclusion

Part 6 establishes meaningful consent, granular approval, durable consent evidence, secure authorisation flows and bounded token exercise.

Part 7 should begin with source Section 31 and `REM-04-391`.

<!-- Part 7 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 7 — Long-Running Access, Capability Tokens, Delegated Keys and Installations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines renewable long-running access, capability-based authority, delegated application keys, multi-installation identity and background access.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-04-391` through `REM-04-439`.

Verified non-normative entries `REM-04-400`–`REM-04-408`, `REM-04-420`–`REM-04-424` and `REM-04-432`–`REM-04-436` generate no catalogue requirements. No example capability, installation category or background use case is made mandatory.

Section 36 and later are deferred.

---

# 3. Requirements

---

## REL-APP-132

### Title

Preference for Short-Lived Access Tokens

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay implementations **SHOULD** prefer short-lived Access Tokens over unnecessarily long-lived tokens.

### Rationale

Short validity limits continued exercise after authority changes.

### Source

- REM-04-391
- `design-notes/04-application-and-permission-model.md`, Section 31

### Related Invariants

- CI-06

---

## REL-APP-133

### Title

Long-Running Access Mechanisms

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An implementation **MAY** support long-running access through refresh tokens, renewable capability sessions, delegated application keys, or periodic or event-triggered re-authorisation.

### Rationale

The source permits several renewable mechanisms without selecting one universal design.

### Source

- REM-04-392
- REM-04-393
- REM-04-394
- REM-04-395
- `design-notes/04-application-and-permission-model.md`, Section 31

### Related Invariants

- CI-06
- CI-12

---

## REL-APP-134

### Title

Independent Revocation of Refresh Authority

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Refresh authority **MUST** be revocable independently of Access Tokens that have already expired.

### Rationale

Long-running renewal authority remains a distinct revocable capability.

### Source

- REM-04-396
- `design-notes/04-application-and-permission-model.md`, Section 31

### Related Invariants

- CI-06

---

## REL-APP-135

### Title

Fresh Authentication for High-Authority Actions

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

High-authority actions **SHOULD** require fresh authentication.

### Rationale

Fresh authentication reduces reliance on stale background authority for constitutional or high-risk operations.

### Source

- REM-04-397
- `design-notes/04-application-and-permission-model.md`, Section 31

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-136

### Title

No Sole Reliance on Long-Lived Background Sessions

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

High-authority actions **SHOULD NOT** rely solely on a long-lived background session.

### Rationale

A persistent session alone is insufficient assurance for high-authority operations.

### Source

- REM-04-397
- `design-notes/04-application-and-permission-model.md`, Section 31

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-137

### Title

Capability-Based Access Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay implementations **MAY** support capability-based access in addition to conventional scope-based access.

### Rationale

Capability access can express bounded object or operation authority without replacing ordinary scopes.

### Source

- REM-04-398
- `design-notes/04-application-and-permission-model.md`, Section 32

### Related Invariants

- CI-06
- CI-12

---

## REL-APP-138

### Title

Specific Capability Authority Target

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Capability Token **MUST** grant authority over a specifically identified object, operation or both.

### Rationale

A capability must define its authority target rather than confer ambiguous general access.

### Source

- REM-04-399
- `design-notes/04-application-and-permission-model.md`, Section 32

### Related Invariants

- CI-06

---

## REL-APP-139

### Title

Delegated Key Bound to an Identifiable Grant

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** receive a delegated key only where that key is associated with an identifiable Permission Grant.

### Rationale

Grant association keeps delegated cryptographic authority traceable and bounded.

### Source

- REM-04-409
- `design-notes/04-application-and-permission-model.md`, Section 33

### Related Invariants

- CI-06
- CI-08

---

## REL-APP-140

### Title

Delegated Signing Within Grant Limits

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A delegated application key **MAY** sign repository submissions only within the limits of its associated Permission Grant.

### Rationale

Signature capability does not expand the underlying delegated authority.

### Source

- REM-04-410
- `design-notes/04-application-and-permission-model.md`, Section 33

### Related Invariants

- CI-06
- CI-07

---

## REL-APP-141

### Title

Delegated-Key Prohibited Authorities

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A delegated application key **MUST NOT** alter the Relay Identity, expand its own permissions, change recovery authority, migrate the repository, or create a valid operation outside its associated Permission Grant.

### Rationale

Delegated application keys remain subordinate to identity authority and their grants.

### Source

- REM-04-411
- REM-04-412
- REM-04-413
- REM-04-414
- REM-04-415
- `design-notes/04-application-and-permission-model.md`, Section 33

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-142

### Title

Delegated Submission Validation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Before accepting a delegated submission, the repository **MUST** verify both the delegated key's signature and the continuing validity of the underlying Permission Grant.

### Rationale

Both the cryptographic act and its authority basis must remain valid.

### Source

- REM-04-416
- REM-04-417
- `design-notes/04-application-and-permission-model.md`, Section 33

### Related Invariants

- CI-07
- CI-08

---

## REL-APP-143

### Title

No Acceptance Without Dual Validity

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A delegated repository operation **MUST NOT** be accepted unless both the delegated signature and underlying Permission Grant are valid.

### Rationale

Failure of either validation removes the operation's authority basis.

### Source

- REM-04-418
- `design-notes/04-application-and-permission-model.md`, Section 33

### Related Invariants

- CI-07
- CI-08

---

## REL-APP-144

### Title

Multiple Installations per Application

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Permission Model **MUST** support one Application Identity being used across multiple installations.

### Rationale

Stable application identity must remain separate from installation-local execution contexts.

### Source

- REM-04-419
- `design-notes/04-application-and-permission-model.md`, Section 34

### Related Invariants

- CI-05

---

## REL-APP-145

### Title

Application, Installation, Device and Session Distinctions

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Permission Model **SHOULD** distinguish the stable Application Identity, a specific installation, its device and a specific authorisation or application session.

### Rationale

These layers have different continuity, credential and revocation boundaries.

### Source

- REM-04-425
- REM-04-426
- REM-04-427
- `design-notes/04-application-and-permission-model.md`, Section 34

### Related Invariants

- CI-05
- CI-11

---

## REL-APP-146

### Title

Application and Installation Revocation Options

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

The Permission Model **MAY** support revocation of all application authority across installations and, where implementation support exists, revocation of one installation without revoking the entire application.

### Rationale

Granular revocation allows a lost or obsolete installation to be removed while preserving other valid installations.

### Source

- REM-04-428
- REM-04-429
- `design-notes/04-application-and-permission-model.md`, Section 34

### Related Invariants

- CI-06

---

## REL-APP-147

### Title

Continuous and Background Access Declaration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An application requesting continuous or background access **MUST** explicitly declare the applicable access mode.

### Rationale

Persistent user-absent authority must be visible rather than inferred from ordinary interactive consent.

### Source

- REM-04-430
- REM-04-431
- `design-notes/04-application-and-permission-model.md`, Section 35

### Related Invariants

- CI-06

---

## REL-APP-148

### Title

Background Operation Explanation

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

The user-facing consent interface **MUST** explain that an application with background authority may act while the user is not actively using it.

### Rationale

The user must understand that authority can be exercised outside an active interaction.

### Source

- REM-04-437
- `design-notes/04-application-and-permission-model.md`, Section 35

### Related Invariants

- CI-06

---

## REL-APP-149

### Title

Narrow Renewable Background Authority

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Background access **SHOULD** use narrowly scoped, renewable authority wherever practical rather than unnecessarily permanent authority.

### Rationale

Narrow renewal limits persistent exposure while preserving legitimate background functions.

### Source

- REM-04-438
- REM-04-439
- `design-notes/04-application-and-permission-model.md`, Section 35

### Related Invariants

- CI-06

---

# 4. REM coverage, consolidation and exclusions

| REM range | Catalogue treatment | Catalogue identifier or reason |
|---|---|---|
| `REM-04-391` | Direct | `REL-APP-132` |
| `REM-04-392`–`REM-04-395` | Consolidated alternatives | `REL-APP-133` |
| `REM-04-396` | Direct | `REL-APP-134` |
| `REM-04-397` | Decomposed | `REL-APP-135`–`REL-APP-136` |
| `REM-04-398`–`REM-04-399` | Direct | `REL-APP-137`–`REL-APP-138` |
| `REM-04-400`–`REM-04-408` | Non-normative examples | Excluded |
| `REM-04-409`–`REM-04-410` | Direct | `REL-APP-139`–`REL-APP-140` |
| `REM-04-411`–`REM-04-415` | Consolidated prohibitions | `REL-APP-141` |
| `REM-04-416`–`REM-04-417` | Consolidated validation | `REL-APP-142` |
| `REM-04-418`–`REM-04-419` | Direct | `REL-APP-143`–`REL-APP-144` |
| `REM-04-420`–`REM-04-424` | Non-normative installation examples | Excluded |
| `REM-04-425`–`REM-04-427` | Consolidated distinctions | `REL-APP-145` |
| `REM-04-428`–`REM-04-429` | Consolidated revocation options | `REL-APP-146` |
| `REM-04-430`–`REM-04-431` | Consolidated declarations | `REL-APP-147` |
| `REM-04-432`–`REM-04-436` | Non-normative background examples | Excluded |
| `REM-04-437` | Direct | `REL-APP-148` |
| `REM-04-438`–`REM-04-439` | Consolidated recommendation | `REL-APP-149` |

---

# 5. Editorial QA record

- Previous endpoint: `REL-APP-131`; this part runs `REL-APP-132`–`REL-APP-149`.
- Total requirements: 18; numbering is continuous and unique.
- Long-running mechanisms retain `MAY`; short-lived preference retains `SHOULD`.
- High-authority fresh authentication is decomposed without losing either recommendation.
- Delegated keys cannot acquire identity, recovery, migration or self-expansion authority.
- Example capabilities, installations and background functions remain non-normative.
- No Section 36 or later content is imported.

---

# 6. Part conclusion

Part 7 establishes renewable long-running access and bounded cryptographic delegation across application installations.

Part 8 should begin with Section 36 and `REM-04-440`.

<!-- Part 8 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 8 — Interaction Modes, High Authority and Revocation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part distinguishes interactive and background authority, protects high-authority operations, bounds delegated permission management and defines granular revocation.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-04-440` through `REM-04-494`.

`REM-04-444` and `REM-04-481`–`REM-04-493` are verified non-normative examples. They generate no catalogue requirements and select no interaction field, Revocation Record schema or reason vocabulary.

Section 41 and later are deferred.

---

# 3. Requirements

---

## REL-APP-150

### Title

Interaction-Mode Distinction

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** distinguish user-present and user-absent actions when representing or evaluating application authority.

### Rationale

The modes have different consent and risk characteristics.

### Source

- REM-04-440
- `design-notes/04-application-and-permission-model.md`, Section 36

### Related Invariants

- CI-06

---

## REL-APP-151

### Title

User-Present Action Semantics

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A user-present classification **MUST** mean that the user is actively interacting with the application when the action occurs.

### Rationale

The classification must describe an actual contemporaneous interaction.

### Source

- REM-04-441
- `design-notes/04-application-and-permission-model.md`, Section 36

### Related Invariants

- CI-06

---

## REL-APP-152

### Title

User-Absent Action Semantics

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A user-absent classification **MUST** mean that the application acts later, automatically or continuously without active user interaction at execution time.

### Rationale

Background authority must remain distinguishable from interactive authority.

### Source

- REM-04-442
- `design-notes/04-application-and-permission-model.md`, Section 36

### Related Invariants

- CI-06

---

## REL-APP-153

### Title

Independent Interaction-Mode Authority

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Permission Grant **MAY** authorise an action in one interaction mode while withholding it in the other.

### Rationale

Authority can be limited to the risk profile the user approved.

### Source

- REM-04-443
- `design-notes/04-application-and-permission-model.md`, Section 36

### Related Invariants

- CI-06

---

## REL-APP-154

### Title

No Implicit Background Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Authority for a user-present action **MUST NOT** be interpreted as authority to perform the same action while the user is absent.

### Rationale

Interactive approval does not silently become continuing background authority.

### Source

- REM-04-445
- `design-notes/04-application-and-permission-model.md`, Section 36

### Related Invariants

- CI-06

---

## REL-APP-155

### Title

Stronger Protection for High-Authority Operations

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Operations classified as high-authority **MUST** receive stronger protection than ordinary content operations.

### Rationale

These operations can alter constitutional control or broad repository state.

### Source

- REM-04-446
- `design-notes/04-application-and-permission-model.md`, Section 37

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-156

### Title

High-Authority Operation Classes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Provider migration, export containing private records, controlling-key rotation, recovery changes, identity-control transfer, repository-wide erasure and delegation of permission management **MUST** be treated as high-authority operations.

### Rationale

The source identifies each operation as requiring heightened protection.

### Source

- REM-04-447
- REM-04-448
- REM-04-449
- REM-04-450
- REM-04-451
- REM-04-452
- REM-04-453
- `design-notes/04-application-and-permission-model.md`, Section 37

### Related Invariants

- CI-02
- CI-03
- CI-06

---

## REL-APP-157

### Title

No High Authority in Ordinary Content Tokens

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A normal content-application token **MUST NOT** authorise a protocol-defined high-authority operation.

### Rationale

Ordinary content access cannot become identity, recovery, migration or permission-control authority.

### Source

- REM-04-454
- `design-notes/04-application-and-permission-model.md`, Section 37

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-158

### Title

High-Authority Safeguards

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A high-authority action **SHOULD** require fresh and stronger authentication, explicit confirmation and an operation-specific capability, and should support delay, secondary approval or an equivalent safeguard where risk warrants it.

### Rationale

Layered safeguards reduce accidental or compromised execution of consequential operations.

### Source

- REM-04-455
- REM-04-456
- REM-04-457
- REM-04-458
- REM-04-459
- `design-notes/04-application-and-permission-model.md`, Section 37

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-159

### Title

No Ordinary Application Self-Escalation

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

An application **SHOULD NOT** normally be permitted to grant itself additional permissions.

### Rationale

Applications should not control expansion of their own authority.

### Source

- REM-04-460
- `design-notes/04-application-and-permission-model.md`, Section 38

### Related Invariants

- CI-06

---

## REL-APP-160

### Title

No Ordinary Third-Party Permission Granting

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

An application **SHOULD NOT** normally be permitted to grant additional permissions to other applications.

### Rationale

Delegating authority to other actors is a separate high-authority capability.

### Source

- REM-04-461
- `design-notes/04-application-and-permission-model.md`, Section 38

### Related Invariants

- CI-06

---

## REL-APP-161

### Title

Permission Management Is High Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Permission-management authority **MUST** be classified and protected as a high-authority capability.

### Rationale

Permission management can expand, narrow or revoke access across applications.

### Source

- REM-04-462
- `design-notes/04-application-and-permission-model.md`, Section 38

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-162

### Title

Delegated Permission-Management Boundaries

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A delegated permission-management grant **MUST** define the applications the delegate may manage, maximum scopes, maximum grant duration, whether individual actions require user confirmation, and whether the delegate may revoke grants.

### Rationale

Explicit boundaries prevent a permission delegate from acquiring open-ended authorisation power.

### Source

- REM-04-463
- REM-04-464
- REM-04-465
- REM-04-466
- REM-04-467
- `design-notes/04-application-and-permission-model.md`, Section 38

### Related Invariants

- CI-06

---

## REL-APP-163

### Title

Managed-Identity Permission Delegation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The protocol **MAY** support delegated permission management for enterprise-managed or guardian-managed identities.

### Rationale

The model permits managed contexts without making delegation the default for every user.

### Source

- REM-04-468
- `design-notes/04-application-and-permission-model.md`, Section 38

### Related Invariants

- CI-12

---

## REL-APP-164

### Title

No Default Consumer Permission Delegation

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

Delegated permission-management authority **SHOULD NOT** be enabled as standard consumer behaviour.

### Rationale

High-impact delegation should require an explicit managed-identity context and approval.

### Source

- REM-04-469
- `design-notes/04-application-and-permission-model.md`, Section 38

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-165

### Title

User Grant Revocation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The user **MUST** be able to revoke an issued Permission Grant.

### Rationale

Continuing user authority requires the ability to terminate delegated access.

### Source

- REM-04-470
- `design-notes/04-application-and-permission-model.md`, Section 39

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-166

### Title

Whole-Application Revocation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The revocation model **MUST** support revocation of all authority granted to an application.

### Rationale

A user must be able to disconnect an application comprehensively.

### Source

- REM-04-471
- `design-notes/04-application-and-permission-model.md`, Section 39

### Related Invariants

- CI-06

---

## REL-APP-167

### Title

Installation-Specific Revocation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Where installations are distinguished, the revocation model **SHOULD** support revocation of one installation without necessarily revoking the Application Identity.

### Rationale

Installation-level revocation limits disruption when only one device or installation is affected.

### Source

- REM-04-472
- `design-notes/04-application-and-permission-model.md`, Section 39

### Related Invariants

- CI-06

---

## REL-APP-168

### Title

Granular Revocation Targets

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The revocation model **MUST** support withdrawal of one scope, one collection, one record, one delegated key, refresh authority or a specified active session without requiring revocation of unrelated authority.

### Rationale

Granular revocation allows the affected authority to end while preserving independent valid permissions.

### Source

- REM-04-473
- REM-04-474
- REM-04-475
- REM-04-476
- REM-04-477
- REM-04-478
- `design-notes/04-application-and-permission-model.md`, Section 39

### Related Invariants

- CI-06

---

## REL-APP-169

### Title

Prompt Future Effect of Revocation

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

A revocation **MUST** become effective against future access as quickly as practical.

### Rationale

The qualification recognises propagation realities while requiring prompt termination of new authority exercise.

### Source

- REM-04-479
- `design-notes/04-application-and-permission-model.md`, Section 39

### Related Invariants

- CI-06

---

## REL-APP-170

### Title

Revocation Record Semantics

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Revocation Record **MUST** identify authority that is no longer valid.

### Rationale

The record provides persistent evidence that an authority object cannot support future access.

### Source

- REM-04-480
- `design-notes/04-application-and-permission-model.md`, Section 40

### Related Invariants

- CI-10

---

## REL-APP-171

### Title

Privacy-Preserving Revocation Reason

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A Revocation Record **MAY** keep its detailed reason private or expose only a generalised reason where fuller disclosure would create security, privacy or safety risk.

### Rationale

Revocation can remain effective without revealing sensitive policy or incident details.

### Source

- REM-04-494
- `design-notes/04-application-and-permission-model.md`, Section 40

### Related Invariants

- CI-10
- CI-11

---

# 4. REM coverage, consolidation and exclusions

| REM range | Treatment | Catalogue identifier or reason |
|---|---|---|
| `REM-04-440`–`REM-04-443` | Direct | `REL-APP-150`–`REL-APP-153` |
| `REM-04-444` | Non-normative example | Excluded |
| `REM-04-445`–`REM-04-446` | Direct | `REL-APP-154`–`REL-APP-155` |
| `REM-04-447`–`REM-04-453` | Consolidated operation classes | `REL-APP-156` |
| `REM-04-454` | Direct | `REL-APP-157` |
| `REM-04-455`–`REM-04-459` | Consolidated safeguards | `REL-APP-158` |
| `REM-04-460`–`REM-04-462` | Direct | `REL-APP-159`–`REL-APP-161` |
| `REM-04-463`–`REM-04-467` | Consolidated boundaries | `REL-APP-162` |
| `REM-04-468`–`REM-04-472` | Direct | `REL-APP-163`–`REL-APP-167` |
| `REM-04-473`–`REM-04-478` | Consolidated revocation targets | `REL-APP-168` |
| `REM-04-479`–`REM-04-480` | Direct | `REL-APP-169`–`REL-APP-170` |
| `REM-04-481`–`REM-04-493` | Non-normative example schema and vocabulary | Excluded |
| `REM-04-494` | Direct | `REL-APP-171` |

---

# 5. Editorial QA record

- Previous endpoint: `REL-APP-149`; this part runs `REL-APP-150`–`REL-APP-171`.
- Total requirements: 22; numbering is continuous.
- User-present authority does not imply background authority.
- High-authority classifications and ordinary-token prohibition retain `MUST` or `MUST NOT`.
- Granular revocation preserves the source's promptness qualification.
- Illustrative Revocation Record fields and reasons remain non-normative.
- No Section 41 or later content is imported.

---

# 6. Part conclusion

Part 8 establishes interaction-mode separation, heightened protection for constitutional operations and granular revocation.

Part 9 should begin with Section 41 and `REM-04-495`.

<!-- Part 9 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 9 — Revocation Effects, Grant Narrowing and Re-Authorisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the future effects of revocation, application-independent record continuity, partial grant narrowing and re-authorisation after material change.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-04-495` through `REM-04-538`.

`REM-04-508`–`REM-04-511` and `REM-04-515` are verified non-normative examples and generate no requirements.

Section 46 and later are deferred.

---

# 3. Requirements

---

## REL-APP-172

### Title

No New Tokens After Revocation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

After a Permission Grant is revoked, the authorisation system **MUST NOT** issue a new Access Token under that grant.

### Rationale

Revoked authority cannot support new credentials.

### Source

- REM-04-495
- `design-notes/04-application-and-permission-model.md`, Section 41

### Related Invariants

- CI-06

---

## REL-APP-173

### Title

Operational Revocation Effects

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

After revocation, refresh authority and delegated keys **MUST** become invalid, background subscriptions and event delivery **MUST** cease, repositories **MUST** reject new submissions under the grant, and retained data **MUST** be handled according to the approved retention declaration.

### Rationale

Revocation must terminate every future exercise path while preserving approved data-handling obligations.

### Source

- REM-04-496
- REM-04-497
- REM-04-498
- REM-04-499
- REM-04-500
- REM-04-501
- `design-notes/04-application-and-permission-model.md`, Section 41

### Related Invariants

- CI-06
- AI-05

---

## REL-APP-174

### Title

No Automatic Erasure from Revocation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Revocation **MUST NOT** automatically erase canonical records, lawfully disclosed copies or audit history, and **MUST NOT** be represented as overriding another party's lawful retention obligation.

### Rationale

Revocation terminates future authority but does not rewrite valid history or external legal duties.

### Source

- REM-04-502
- REM-04-503
- REM-04-504
- REM-04-505
- `design-notes/04-application-and-permission-model.md`, Section 41

### Related Invariants

- CI-10
- AI-07

---

## REL-APP-175

### Title

Prospective Effect of Revocation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Revocation **MUST** terminate future authority under the affected grant without retroactively invalidating actions that were validly authorised before revocation.

### Rationale

The protocol separates future authority from the validity of completed authorised operations.

### Source

- REM-04-506
- `design-notes/04-application-and-permission-model.md`, Section 41

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-176

### Title

No Record Deletion Solely from Application Revocation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Revoking an application **MUST NOT** delete a record solely because that application created or submitted it.

### Rationale

Canonical records belong to repository continuity rather than application availability.

### Source

- REM-04-507
- `design-notes/04-application-and-permission-model.md`, Section 42

### Related Invariants

- CI-04
- AI-01

---

## REL-APP-177

### Title

Separate User-Directed Record Deletion

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

The user **MAY** separately authorise deletion of records previously created through a revoked application.

### Rationale

Application revocation and record deletion remain distinct decisions.

### Source

- REM-04-512
- `design-notes/04-application-and-permission-model.md`, Section 42

### Related Invariants

- CI-02
- AI-07

---

## REL-APP-178

### Title

Application-Independent Record Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Permission and Record Models **MUST** preserve canonical records independently of the continued availability or authorisation of the application that created them.

### Rationale

Application replacement requires repository state to survive the originating client.

### Source

- REM-04-513
- `design-notes/04-application-and-permission-model.md`, Section 42

### Related Invariants

- CI-04
- AI-01

---

## REL-APP-179

### Title

Partial Grant Narrowing

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A user **MUST** be able to narrow a Permission Grant without revoking it in full.

### Rationale

The user can remove excessive authority while preserving unrelated approved access.

### Source

- REM-04-514
- `design-notes/04-application-and-permission-model.md`, Section 43

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-180

### Title

Safe Grant-Narrowing Lifecycle

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A narrowed grant **SHOULD** supersede the previous grant, invalidate removed tokens, capabilities and delegated keys, preserve an audit trail of the change, and avoid unnecessary full reconnection where remaining authority can safely continue.

### Rationale

These lifecycle steps make narrowing effective, traceable and minimally disruptive.

### Source

- REM-04-516
- REM-04-517
- REM-04-518
- REM-04-519
- `design-notes/04-application-and-permission-model.md`, Section 43

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-181

### Title

Revised Grant Defines Maximum Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

After narrowing, the revised Permission Grant **MUST** define the application's maximum current authority.

### Rationale

Superseded or removed authority cannot remain exercisable beside the revised grant.

### Source

- REM-04-520
- `design-notes/04-application-and-permission-model.md`, Section 43

### Related Invariants

- CI-06

---

## REL-APP-182

### Title

Re-Authorisation Triggers

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

An application **MUST** request re-authorisation after grant expiration, before broader scopes, after controller change, before relying on materially changed retention or AI use, before new onward sharing, after a materially different manifest, or after a security event invalidates existing authority.

### Rationale

Each trigger changes or removes the basis on which the existing approval was granted.

### Source

- REM-04-521
- REM-04-522
- REM-04-523
- REM-04-524
- REM-04-525
- REM-04-526
- REM-04-527
- REM-04-528
- `design-notes/04-application-and-permission-model.md`, Section 44

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-183

### Title

No Silent Reliance on Old Approval

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** rely silently on an earlier approval to justify materially new behaviour.

### Rationale

Existing consent cannot be reinterpreted to cover an undisclosed material change.

### Source

- REM-04-529
- `design-notes/04-application-and-permission-model.md`, Section 44

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-184

### Title

Re-Authorisation Before Changed Behaviour

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

Where re-authorisation is required, the application **MUST** obtain the new Permission Grant before performing the materially changed behaviour.

### Rationale

Review must precede exercise of the changed authority.

### Source

- REM-04-530
- `design-notes/04-application-and-permission-model.md`, Section 44

### Related Invariants

- CI-06

---

## REL-APP-185

### Title

Manifest-Version Comparison

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Provider **SHOULD** compare the manifest version approved by the user with the application's current valid manifest.

### Rationale

Comparison detects drift from the declarations on which consent was based.

### Source

- REM-04-531
- `design-notes/04-application-and-permission-model.md`, Section 45

### Related Invariants

- CI-10

---

## REL-APP-186

### Title

Provider Responses to Material Manifest Drift

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Where material manifest drift is detected, a Relay Provider **MAY** pause access, restrict the application to previously approved behaviour, require user review, or revoke the affected grant where severe risk warrants it.

### Rationale

The source permits proportionate responses rather than mandating one response for every change.

### Source

- REM-04-532
- REM-04-533
- REM-04-534
- REM-04-535
- `design-notes/04-application-and-permission-model.md`, Section 45

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-187

### Title

No Mandatory Re-Authorisation for Non-Material Change

**Level:** Behavioural

**Normative Keyword:** **NEED NOT**

### Statement

A minor, non-material Application Manifest change **NEED NOT** trigger a full re-authorisation flow.

### Rationale

This avoids unnecessary consent repetition where the approved behaviour and risk have not materially changed.

### Source

- REM-04-536
- `design-notes/04-application-and-permission-model.md`, Section 45

### Related Invariants

- CI-06

---

## REL-APP-188

### Title

Defined Manifest-Change Materiality

**Level:** Governance

**Normative Keyword:** **SHOULD**

### Statement

The Relay protocol **SHOULD** define which Application Manifest changes are material for re-authorisation and provider enforcement.

### Rationale

Shared materiality rules improve consistent treatment across providers.

### Source

- REM-04-537
- `design-notes/04-application-and-permission-model.md`, Section 45

### Related Invariants

- CI-12

---

## REL-APP-189

### Title

Proportionate Manifest-Drift Response

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A provider's response to manifest drift **SHOULD** be proportionate to the materiality and risk of the detected change.

### Rationale

Minor and severe changes should not automatically receive identical treatment.

### Source

- REM-04-538
- `design-notes/04-application-and-permission-model.md`, Section 45

### Related Invariants

- CI-11

---

# 4. REM coverage, consolidation and exclusions

| REM range | Treatment | Catalogue identifier or reason |
|---|---|---|
| `REM-04-495` | Direct | `REL-APP-172` |
| `REM-04-496`–`REM-04-501` | Consolidated revocation effects | `REL-APP-173` |
| `REM-04-502`–`REM-04-505` | Consolidated non-erasure rules | `REL-APP-174` |
| `REM-04-506`–`REM-04-507` | Direct | `REL-APP-175`–`REL-APP-176` |
| `REM-04-508`–`REM-04-511` | Non-normative examples | Excluded |
| `REM-04-512`–`REM-04-514` | Direct | `REL-APP-177`–`REL-APP-179` |
| `REM-04-515` | Non-normative example | Excluded |
| `REM-04-516`–`REM-04-519` | Consolidated narrowing lifecycle | `REL-APP-180` |
| `REM-04-520` | Direct | `REL-APP-181` |
| `REM-04-521`–`REM-04-528` | Consolidated triggers | `REL-APP-182` |
| `REM-04-529`–`REM-04-531` | Direct | `REL-APP-183`–`REL-APP-185` |
| `REM-04-532`–`REM-04-535` | Consolidated provider options | `REL-APP-186` |
| `REM-04-536`–`REM-04-538` | Direct | `REL-APP-187`–`REL-APP-189` |

---

# 5. Editorial QA record

- Previous endpoint: `REL-APP-171`; this part runs `REL-APP-172`–`REL-APP-189`.
- Total requirements: 18; numbering is continuous.
- Revocation terminates future authority without erasing valid history.
- Record continuity remains independent of application authorisation.
- Grant narrowing does not require full revocation.
- Material-change triggers and prior-approval limits retain `MUST` or `MUST NOT`.
- Non-material changes retain `NEED NOT`.
- No Section 46 or later content is imported.

---

# 6. Part conclusion

Part 9 defines prospective revocation, record continuity, grant narrowing and re-authorisation.

Part 10 should begin with Section 46 and `REM-04-539`.

<!-- Part 10 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 10 — Auditability, Attribution, Suspension and Key Compromise

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines authorisation audit events, user-visible activity history, application submission attribution, suspension and application-key-compromise handling.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-04-539` through `REM-04-595`.

`REM-04-570`–`REM-04-573` are verified non-normative attribution fields. They generate no catalogue requirements and select no physical attribution schema.

Section 51 and later are deferred.

---

# 3. Requirements

---

## REL-APP-190

### Title

Structured Authorisation Audit Events

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The authorisation system **SHOULD** produce structured audit events for material permission, token, application and security actions.

### Rationale

Structured events support accountability and later inspection.

### Source

- REM-04-539
- `design-notes/04-application-and-permission-model.md`, Section 46

### Related Invariants

- CI-10

---

## REL-APP-191

### Title

Audited Authorisation Events

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The authorisation system **SHOULD** record audit events for permission requests, grants and denials; token issuance; high-authority actions; grant narrowing, renewal and revocation; manifest changes; reported application security incidents; and rejected unauthorised attempts.

### Rationale

These lifecycle and security events create a traceable history of delegated authority.

### Source

- REM-04-540
- REM-04-541
- REM-04-542
- REM-04-543
- REM-04-544
- REM-04-545
- REM-04-546
- REM-04-547
- REM-04-548
- REM-04-549
- REM-04-550
- `design-notes/04-application-and-permission-model.md`, Section 46

### Related Invariants

- CI-10

---

## REL-APP-192

### Title

Audit Event Attribution

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Each audit event **SHOULD** identify its time, associated Application Identity, applicable Permission Grant, affected resource, attempted or performed action, result, and relevant installation where available.

### Rationale

Attribution makes the event useful for investigation without requiring every field where it is inapplicable or unavailable.

### Source

- REM-04-551
- REM-04-552
- REM-04-553
- REM-04-554
- REM-04-555
- REM-04-556
- REM-04-557
- `design-notes/04-application-and-permission-model.md`, Section 46

### Related Invariants

- CI-10

---

## REL-APP-193

### Title

Private Sensitive Audit Information

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Sensitive audit information **MAY** be restricted from public disclosure and retained in a private audit context.

### Rationale

Auditability does not require exposure of private or security-sensitive evidence.

### Source

- REM-04-558
- `design-notes/04-application-and-permission-model.md`, Section 46

### Related Invariants

- CI-10
- CI-11

---

## REL-APP-194

### Title

User-Inspectable Application Activity

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A person **SHOULD** be able to inspect connected and revoked applications, current grants, recently used permissions, last access times, records created or changed, exports, active installations and background subscriptions.

### Rationale

The user needs a coherent view of current and historical application authority and activity.

### Source

- REM-04-559
- REM-04-560
- REM-04-561
- REM-04-562
- REM-04-563
- REM-04-564
- REM-04-565
- REM-04-566
- REM-04-567
- `design-notes/04-application-and-permission-model.md`, Section 47

### Related Invariants

- CI-02
- CI-10

---

## REL-APP-195

### Title

Human-Readable Activity History

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The access-history interface **SHOULD** present activity in meaningful human-readable terms rather than only token, grant or internal identifier values.

### Rationale

Users must be able to understand activity without interpreting implementation identifiers.

### Source

- REM-04-568
- `design-notes/04-application-and-permission-model.md`, Section 47

### Related Invariants

- CI-10

---

## REL-APP-196

### Title

Application Activity Attribution

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Repository changes made through an application **SHOULD** retain attribution identifying how the operation entered the repository.

### Rationale

Submission-path attribution supports accountability while remaining distinct from authorship.

### Source

- REM-04-569
- `design-notes/04-application-and-permission-model.md`, Section 48

### Related Invariants

- CI-10

---

## REL-APP-197

### Title

Attribution Does Not Establish Application Authorship

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application activity attribution **MUST NOT** be interpreted as establishing the application as author of the affected record.

### Rationale

The authorising identity and submitting application have different roles.

### Source

- REM-04-574
- `design-notes/04-application-and-permission-model.md`, Section 48

### Related Invariants

- CI-02
- AI-07

---

## REL-APP-198

### Title

Attribution Does Not Establish Application Ownership

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application activity attribution **MUST NOT** give the application ownership or control of the affected record.

### Rationale

Operational participation does not transfer repository authority.

### Source

- REM-04-575
- `design-notes/04-application-and-permission-model.md`, Section 48

### Related Invariants

- CI-02
- CI-04

---

## REL-APP-199

### Title

Attribution Represents Repository Entry Path

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Application activity attribution **MUST** represent the submission path by which the operation entered the repository.

### Rationale

The attribution records operational provenance rather than authorship or ownership.

### Source

- REM-04-576
- `design-notes/04-application-and-permission-model.md`, Section 48

### Related Invariants

- CI-10

---

## REL-APP-200

### Title

Application Suspension

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A Relay Provider or recognised ecosystem authority **MAY** mark an application as suspended.

### Rationale

Suspension permits ecosystem protection without deleting the application's identity or user records.

### Source

- REM-04-577
- `design-notes/04-application-and-permission-model.md`, Section 49

### Related Invariants

- CI-11

---

## REL-APP-201

### Title

Application Suspension Grounds

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** be suspended for compromised keys, malware, fraud, manifest deception, repeated permission abuse, an authorised controller request or an applicable legal restriction.

### Rationale

The source permits these grounds without requiring suspension in every case.

### Source

- REM-04-578
- REM-04-579
- REM-04-580
- REM-04-581
- REM-04-582
- REM-04-583
- REM-04-584
- `design-notes/04-application-and-permission-model.md`, Section 49

### Related Invariants

- CI-11

---

## REL-APP-202

### Title

Application Suspension Effects

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Application suspension **MAY** prevent new grants, token or refresh renewal, repository submissions, event delivery and background subscriptions.

### Rationale

Suspension may terminate future interaction paths proportionately to the risk.

### Source

- REM-04-585
- REM-04-586
- REM-04-587
- REM-04-588
- `design-notes/04-application-and-permission-model.md`, Section 49

### Related Invariants

- CI-06
- AI-05

---

## REL-APP-203

### Title

Suspension Does Not Delete User Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Suspending an application **MUST NOT** delete records under user repository authority merely because the application created, submitted or accessed them.

### Rationale

Application enforcement remains separate from user-controlled canonical state.

### Source

- REM-04-589
- `design-notes/04-application-and-permission-model.md`, Section 49

### Related Invariants

- CI-04
- AI-01

---

## REL-APP-204

### Title

Manifest Update After Key Compromise

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

After application-key compromise, the controller **SHOULD** publish an updated Application Manifest reflecting the changed key state.

### Rationale

The current manifest should allow providers to discover valid replacement key information.

### Source

- REM-04-590
- `design-notes/04-application-and-permission-model.md`, Section 50

### Related Invariants

- CI-08
- CI-10

---

## REL-APP-205

### Title

Compromised-Key Revocation and Rejection

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Compromised application keys **SHOULD** be revoked, and providers **SHOULD** reject new permission requests, token requests and repository operations signed by known compromised keys.

### Rationale

Known compromised credentials must cease to support new authority or operations.

### Source

- REM-04-591
- REM-04-592
- `design-notes/04-application-and-permission-model.md`, Section 50

### Related Invariants

- CI-08

---

## REL-APP-206

### Title

Re-Authorisation After Application-Key Compromise

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Permission Grants affected by application-key compromise **MAY** require user re-authorisation.

### Rationale

The response can depend on whether grant continuity can be established safely.

### Source

- REM-04-593
- `design-notes/04-application-and-permission-model.md`, Section 50

### Related Invariants

- CI-06

---

## REL-APP-207

### Title

User Visibility of Suspicious Activity

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Suspicious activity associated with application-key compromise **SHOULD** be made visible to affected users in a meaningful and safe form.

### Rationale

Users need actionable awareness without unsafe disclosure of sensitive incident details.

### Source

- REM-04-594
- `design-notes/04-application-and-permission-model.md`, Section 50

### Related Invariants

- CI-10
- CI-11

---

## REL-APP-208

### Title

Application-Key Compromise Does Not Establish Root Identity Compromise

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Compromise of an application key **MUST NOT**, by itself, be treated as compromise of the user's root Relay Identity authority.

### Rationale

Application credentials and root identity authority remain cryptographically and constitutionally distinct.

### Source

- REM-04-595
- `design-notes/04-application-and-permission-model.md`, Section 50

### Related Invariants

- CI-02
- CI-08

---

# 4. REM coverage, consolidation and exclusions

| REM range | Treatment | Catalogue identifier or reason |
|---|---|---|
| `REM-04-539` | Direct | `REL-APP-190` |
| `REM-04-540`–`REM-04-550` | Consolidated audited event set | `REL-APP-191` |
| `REM-04-551`–`REM-04-557` | Consolidated event attribution | `REL-APP-192` |
| `REM-04-558` | Direct | `REL-APP-193` |
| `REM-04-559`–`REM-04-567` | Consolidated user inspection set | `REL-APP-194` |
| `REM-04-568`–`REM-04-569` | Direct | `REL-APP-195`–`REL-APP-196` |
| `REM-04-570`–`REM-04-573` | Non-normative example fields | Excluded |
| `REM-04-574`–`REM-04-577` | Direct | `REL-APP-197`–`REL-APP-200` |
| `REM-04-578`–`REM-04-584` | Consolidated suspension grounds | `REL-APP-201` |
| `REM-04-585`–`REM-04-588` | Consolidated suspension effects | `REL-APP-202` |
| `REM-04-589`–`REM-04-590` | Direct | `REL-APP-203`–`REL-APP-204` |
| `REM-04-591`–`REM-04-592` | Consolidated compromise response | `REL-APP-205` |
| `REM-04-593`–`REM-04-595` | Direct | `REL-APP-206`–`REL-APP-208` |

---

# 5. Editorial QA record

- Previous endpoint: `REL-APP-189`; this part runs `REL-APP-190`–`REL-APP-208`.
- Total requirements: 19; numbering is continuous.
- Sensitive audit data may remain private.
- Attribution remains distinct from authorship and ownership.
- Suspension and key-compromise responses do not erase user records or imply root identity compromise.
- Example attribution fields remain non-normative.
- No Section 51 or later content is imported.

---

# 6. Part conclusion

Part 10 establishes accountable authorisation history, submission-path attribution and proportionate application-security responses.

Part 11 should begin with Section 51 and `REM-04-596`.

<!-- Part 11 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 11 — Application Security, Portability, Replacement and Provider Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines damage limitation for malicious applications, application infrastructure portability and replacement, grant continuity during provider migration, and provider operational authority.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-04-596` through `REM-04-647`. No later material is imported.

---

# 3. Requirements

---

## REL-APP-209

### Title

No Claim of Eliminating Malicious Software

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay implementations and documentation **MUST NOT** represent the protocol as capable of eliminating malicious or deceptive software.

### Rationale

The model limits damage and improves accountability but cannot guarantee benign software.

### Source

- REM-04-596
- `design-notes/04-application-and-permission-model.md`, Section 51

### Related Invariants

- CI-08

---

## REL-APP-210

### Title

Mandatory Application Damage-Limitation Controls

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Application and Permission Model **MUST** use narrow grants, signed manifests, verified callback locations, explicit purpose declarations where required, prompt future-effective revocation and separation of high-authority operations from ordinary permissions.

### Rationale

These controls reduce the authority and opportunity available to malicious, deceptive or compromised applications.

### Source

- REM-04-597
- REM-04-598
- REM-04-599
- REM-04-600
- REM-04-603
- REM-04-604
- `design-notes/04-application-and-permission-model.md`, Section 51

### Related Invariants

- CI-06
- CI-08

---

## REL-APP-211

### Title

Recommended Damage-Limitation Controls

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Implementations **SHOULD** use short-lived Access Tokens and auditable material permission activity.

### Rationale

Short credential lifetimes and auditability reduce exposure and improve detection.

### Source

- REM-04-601
- REM-04-602
- `design-notes/04-application-and-permission-model.md`, Section 51

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-212

### Title

Application Reputation and Verification Inputs

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Providers and ecosystem services **MAY** use application reputation and verification layers as additional decision inputs before granting or continuing access.

### Rationale

Trust signals can inform decisions without becoming authority themselves.

### Source

- REM-04-605
- `design-notes/04-application-and-permission-model.md`, Section 51

### Related Invariants

- CI-08
- CI-11

---

## REL-APP-213

### Title

Pre-Approval Trust Policies

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Providers and users **MAY** apply trust policies before approving a Permission Request.

### Rationale

Trust policy can filter or require review before consent.

### Source

- REM-04-606
- `design-notes/04-application-and-permission-model.md`, Section 51

### Related Invariants

- CI-11

---

## REL-APP-214

### Title

Trust Policy Does Not Expand Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A favourable trust-policy result **MUST NOT** create or expand application authority beyond the explicit Permission Grant.

### Rationale

Trust and authority remain separate.

### Source

- REM-04-607
- `design-notes/04-application-and-permission-model.md`, Section 51

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-215

### Title

Application Infrastructure Portability

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** change hosting provider or infrastructure while retaining the same Application Identity.

### Rationale

Stable application identity need not change solely because infrastructure changes.

### Source

- REM-04-608
- `design-notes/04-application-and-permission-model.md`, Section 52

### Related Invariants

- CI-05

---

## REL-APP-216

### Title

Authorised Manifest Update for Infrastructure Change

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An infrastructure change affecting manifest information **MUST** be represented through an authorised Application Manifest update.

### Rationale

Current operational information must remain authoritative and traceable.

### Source

- REM-04-609
- `design-notes/04-application-and-permission-model.md`, Section 52

### Related Invariants

- CI-08
- CI-10

---

## REL-APP-217

### Title

Controller Continuity Across Infrastructure Change

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Retention of an Application Identity across an infrastructure move **MUST** require verifiable continuity of controller authority.

### Rationale

Infrastructure portability cannot enable an unauthorised takeover.

### Source

- REM-04-610
- `design-notes/04-application-and-permission-model.md`, Section 52

### Related Invariants

- CI-02
- CI-05

---

## REL-APP-218

### Title

Updated Infrastructure Manifest Information

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

After an infrastructure move, the current Application Manifest **MUST** identify changed service locations and any new authorised keys or callback locations.

### Rationale

Providers must resolve the current authorised endpoints and credentials.

### Source

- REM-04-611
- REM-04-612
- `design-notes/04-application-and-permission-model.md`, Section 52

### Related Invariants

- CI-08

---

## REL-APP-219

### Title

No Permission Expansion Through Infrastructure Move

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application infrastructure move **MUST NOT** silently expand existing grant scope, purpose, duration or other authority.

### Rationale

Portability changes location, not approved authority.

### Source

- REM-04-613
- `design-notes/04-application-and-permission-model.md`, Section 52

### Related Invariants

- CI-06

---

## REL-APP-220

### Title

No New Identity Solely for Server Movement

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

Users **SHOULD NOT** be required to approve an entirely new Application Identity solely because an application moved servers or hosting infrastructure.

### Rationale

Legitimate infrastructure portability should preserve application continuity.

### Source

- REM-04-614
- `design-notes/04-application-and-permission-model.md`, Section 52

### Related Invariants

- CI-05

---

## REL-APP-221

### Title

No Bypass of Material-Change Review

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application portability **MUST NOT** bypass re-authorisation or review required by material changes to controller, data practices, purposes or requested authority.

### Rationale

Infrastructure movement cannot conceal a substantive application change.

### Source

- REM-04-615
- `design-notes/04-application-and-permission-model.md`, Section 52

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-222

### Title

Application Replacement Support

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Application and Permission Model **MUST** allow a person to stop using one application and begin using another.

### Rationale

Application choice must not be locked to the original client.

### Source

- REM-04-616
- `design-notes/04-application-and-permission-model.md`, Section 53

### Related Invariants

- CI-04

---

## REL-APP-223

### Title

Replacement Application Authority

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A replacement application **MAY** receive permission to read the same profile and posts, update existing records and interact with the same relationships, subject to ordinary scope, schema and authority rules.

### Rationale

Portable state can be used by another authorised application without inheriting the prior application's grant.

### Source

- REM-04-617
- REM-04-618
- REM-04-619
- REM-04-620
- `design-notes/04-application-and-permission-model.md`, Section 53

### Related Invariants

- CI-04
- CI-06

---

## REL-APP-224

### Title

No Repository-State Recreation for Application Replacement

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Replacing an application **MUST NOT** require recreation of portable underlying repository state.

### Rationale

Existing canonical state survives client replacement.

### Source

- REM-04-621
- `design-notes/04-application-and-permission-model.md`, Section 53

### Related Invariants

- CI-04
- AI-01

---

## REL-APP-225

### Title

Unsupported Application-Specific Records

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A replacement application **MAY** decline to interpret or render application-specific record types it does not support.

### Rationale

Application replacement does not require universal schema understanding.

### Source

- REM-04-622
- `design-notes/04-application-and-permission-model.md`, Section 53

### Related Invariants

- CI-09

---

## REL-APP-226

### Title

Preservation of Unsupported Records

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Valid application-specific records **MUST** be preserved even where the replacement application does not support their schema or presentation.

### Rationale

Lack of interpretation does not justify loss of valid state.

### Source

- REM-04-623
- `design-notes/04-application-and-permission-model.md`, Section 53

### Related Invariants

- CI-09

---

## REL-APP-227

### Title

Replacement Application Requires Its Own Grant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A replacement application **MUST** receive its own explicit Permission Grant.

### Rationale

Authority is application-specific even when repository state is portable.

### Source

- REM-04-624
- `design-notes/04-application-and-permission-model.md`, Section 53

### Related Invariants

- CI-04
- CI-06

---

## REL-APP-228

### Title

No Automatic Grant Inheritance Between Applications

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A replacement application **MUST NOT** automatically inherit the previous application's Permission Grant.

### Rationale

Application replacement does not transfer delegated authority.

### Source

- REM-04-624
- `design-notes/04-application-and-permission-model.md`, Section 53

### Related Invariants

- CI-04
- CI-06

---

## REL-APP-229

### Title

Conditional Grant Continuity After Provider Migration

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An existing Permission Grant **MAY** continue after provider migration only when every applicable continuation condition is satisfied.

### Rationale

Migration continuity is conditional rather than automatic.

### Source

- REM-04-625
- `design-notes/04-application-and-permission-model.md`, Section 54

### Related Invariants

- CI-03
- CI-06

---

## REL-APP-230

### Title

Provider-Independent Continuing Grant

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Permission Grant **MUST** be provider-independent to remain valid across provider migration.

### Rationale

Provider-bound authority cannot automatically survive a provider change.

### Source

- REM-04-626
- `design-notes/04-application-and-permission-model.md`, Section 54

### Related Invariants

- CI-03
- CI-06

---

## REL-APP-231

### Title

New-Provider Capability Condition

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A grant **MAY** continue after migration only where the new provider supports its required capabilities.

### Rationale

A provider cannot safely honour unsupported authority semantics.

### Source

- REM-04-627
- `design-notes/04-application-and-permission-model.md`, Section 54

### Related Invariants

- CI-03

---

## REL-APP-232

### Title

Secure Discovery of New Provider

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Before exercising a continuing grant, the application **MUST** securely discover and verify the new authoritative provider.

### Rationale

The application must not redirect authority to an unverified service.

### Source

- REM-04-628
- `design-notes/04-application-and-permission-model.md`, Section 54

### Related Invariants

- CI-03
- CI-08

---

## REL-APP-233

### Title

No Revival of Revoked Grant Through Migration

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A revoked grant **MUST NOT** regain validity because the repository migrated.

### Rationale

Migration cannot undo revocation.

### Source

- REM-04-629
- `design-notes/04-application-and-permission-model.md`, Section 54

### Related Invariants

- CI-06

---

## REL-APP-234

### Title

Migration-Policy Continuation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A grant **MAY** continue after migration only where applicable migration policy permits continuation.

### Rationale

Migration policy can impose additional safety conditions.

### Source

- REM-04-630
- `design-notes/04-application-and-permission-model.md`, Section 54

### Related Invariants

- CI-03

---

## REL-APP-235

### Title

No Direct Copying of Provider-Specific Tokens

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Provider-specific tokens **SHOULD NOT** be copied directly to the new provider as the mechanism for continuing access.

### Rationale

Provider-bound tokens should be replaced rather than reused outside their audience.

### Source

- REM-04-631
- `design-notes/04-application-and-permission-model.md`, Section 54

### Related Invariants

- CI-03
- CI-08

---

## REL-APP-236

### Title

New Tokens from Continuing Grant

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

The new provider **MAY** issue new Access Tokens based on a continuing valid Permission Grant.

### Rationale

New credentials can reflect the new provider audience while preserving valid authority.

### Source

- REM-04-632
- `design-notes/04-application-and-permission-model.md`, Section 54

### Related Invariants

- CI-03
- CI-06

---

## REL-APP-237

### Title

Migration Re-Authorisation for High-Risk Grants

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Migration policy **MAY** require high-risk grants to be re-authorised after migration.

### Rationale

Higher-risk authority may warrant renewed consent despite otherwise valid continuity.

### Source

- REM-04-633
- `design-notes/04-application-and-permission-model.md`, Section 54

### Related Invariants

- CI-03
- CI-06

---

## REL-APP-238

### Title

Preservation of Continuing Grant Constraints

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A grant continued after migration **MUST** retain its approved scope, purpose, duration, restrictions and revocation status unless the user explicitly authorises a change.

### Rationale

Migration cannot silently broaden or reset authority.

### Source

- REM-04-634
- `design-notes/04-application-and-permission-model.md`, Section 54

### Related Invariants

- CI-03
- CI-06

---

## REL-APP-239

### Title

Explicit Provider Operational Access

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Provider's access to a hosted repository **MUST** be explicitly defined.

### Rationale

Hosting does not itself justify undefined access.

### Source

- REM-04-635
- `design-notes/04-application-and-permission-model.md`, Section 55

### Related Invariants

- CI-11

---

## REL-APP-240

### Title

Permitted Provider Hosting Operations

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A hosting agreement and protocol role **MAY** authorise a provider to store and serve records, validate commits, deliver authorised events, create backups, scan for malware within its documented role, and enforce applicable legal restrictions.

### Rationale

The source permits defined operational authority without converting it into application authority.

### Source

- REM-04-636
- REM-04-637
- REM-04-638
- REM-04-639
- REM-04-640
- REM-04-641
- REM-04-642
- `design-notes/04-application-and-permission-model.md`, Section 55

### Related Invariants

- CI-11

---

## REL-APP-241

### Title

Hosting Access Is Not an Unrestricted Application Grant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Provider **MUST NOT** treat repository-hosting access as an unrestricted application Permission Grant.

### Rationale

Provider operations and optional application access have different authority bases.

### Source

- REM-04-643
- `design-notes/04-application-and-permission-model.md`, Section 55

### Related Invariants

- CI-11

---

## REL-APP-242

### Title

Separate Provider Operational Documentation

**Level:** Governance

**Normative Keyword:** **SHOULD**

### Statement

Provider operational authority **SHOULD** be documented separately from application Permission Grants.

### Rationale

Separate documentation makes the provider's hosting role and user-facing applications distinguishable.

### Source

- REM-04-644
- `design-notes/04-application-and-permission-model.md`, Section 55

### Related Invariants

- CI-11

---

## REL-APP-243

### Title

Provider Operational Authority Boundaries

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Provider's operational authority **MUST** remain limited to its hosting agreement and defined protocol role.

### Rationale

Provider access cannot expand beyond the documented operational basis.

### Source

- REM-04-645
- REM-04-646
- `design-notes/04-application-and-permission-model.md`, Section 55

### Related Invariants

- CI-11

---

## REL-APP-244

### Title

Separate Authority for Provider Applications

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An optional user-facing application operated by a provider **MUST** use its own Application Identity and applicable Permission Grant rather than the provider's hosting authority.

### Rationale

First-party applications remain applications and cannot evade the Permission Model.

### Source

- REM-04-647
- `design-notes/04-application-and-permission-model.md`, Section 55

### Related Invariants

- CI-04
- CI-11

---

# 4. REM coverage and consolidation

All entries `REM-04-596` through `REM-04-647` are represented directly, through source-compatible consolidation, or through decomposition of `REM-04-624` into separate own-grant and non-inheritance obligations.

Key consolidations preserve:

- mandatory and recommended damage-limitation controls;
- application infrastructure continuity and manifest updates;
- replacement-application access categories;
- every provider-migration continuation condition; and
- the provider's permitted operational functions and mandatory authority boundaries.

---

# 5. Editorial QA record

- Previous endpoint: `REL-APP-208`.
- First identifier: `REL-APP-209`.
- Final identifier: `REL-APP-244`.
- Total requirements: 36; numbering is continuous.
- Protocol damage limitation is not represented as eliminating malicious software.
- Application replacement preserves records but never transfers grants automatically.
- Provider migration preserves grant restrictions and revocation status.
- Hosting authority remains distinct from application authority.
- No Section 56 or later content is imported.

---

# 6. Part conclusion

Part 11 establishes secure application continuity and strict separation between provider operations and application permissions.

Part 12 should begin with Section 56 and `REM-04-648`.

<!-- Part 12 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 12 — First-Party Clients, Service Actors, Indexers and Delegated Consent

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part governs provider-built clients, service-to-service applications, indexers, delegated consent and multi-party organisational approval.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-04-648` through `REM-04-693`.

`REM-04-655`–`REM-04-659` and `REM-04-679`–`REM-04-683` are verified non-normative examples and generate no catalogue requirements.

Section 61 and later are deferred.

---

# 3. Requirements

---

## REL-APP-245

### Title

First-Party Client Identifies as Application

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An application built or supplied by the current Relay Provider **MUST** identify itself as a Relay Application.

### Rationale

Provider involvement does not remove application-actor status.

### Source

- REM-04-648
- `design-notes/04-application-and-permission-model.md`, Section 56

### Related Invariants

- CI-04
- CI-11

---

## REL-APP-246

### Title

Provider and Application Role Visibility

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be able to distinguish provider infrastructure, provider administration, optional first-party clients and third-party applications.

### Rationale

Visible separation prevents hosting and administrative roles from being confused with application permission.

### Source

- REM-04-649
- REM-04-650
- REM-04-651
- REM-04-652
- `design-notes/04-application-and-permission-model.md`, Section 56

### Related Invariants

- CI-11

---

## REL-APP-247

### Title

No First-Party Evasion of Permission Model

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Provider **MUST NOT** evade the Permission Model because it developed, distributes or operates the user interface.

### Rationale

First-party clients remain subject to the same authority boundaries as other applications.

### Source

- REM-04-653
- `design-notes/04-application-and-permission-model.md`, Section 56

### Related Invariants

- CI-04
- CI-11

---

## REL-APP-248

### Title

Applications Without Direct User Interfaces

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Application and Permission Model **MUST** support application actors that operate without a direct end-user interface.

### Rationale

Backend and service actors can exercise consequential authority and must remain governed.

### Source

- REM-04-654
- `design-notes/04-application-and-permission-model.md`, Section 57

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-249

### Title

Service-to-Service Application Requirements

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every service-to-service application actor **MUST** have an Application Identity and Manifest, operate under defined scopes, declare its purpose, remain limited by approved resources, actions, purpose, duration and conditions, and define and support revocation behaviour.

### Rationale

Lack of a direct user interface does not remove identity, disclosure, scope or revocation obligations.

### Source

- REM-04-660
- REM-04-661
- REM-04-662
- REM-04-663
- REM-04-664
- REM-04-665
- `design-notes/04-application-and-permission-model.md`, Section 57

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-250

### Title

Hidden Backend Integrations Remain Applications

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A backend integration **MUST NOT** be excluded from the Application and Permission Model merely because it is hidden or invoked indirectly.

### Rationale

Invisible execution does not remove application-actor responsibility.

### Source

- REM-04-666
- `design-notes/04-application-and-permission-model.md`, Section 57

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-251

### Title

Conditional Public Indexing

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A public indexer **MAY** read public records without a private Permission Grant only where applicable protocol policy permits such access.

### Rationale

Public availability is conditioned by protocol policy and does not imply private authority.

### Source

- REM-04-667
- `design-notes/04-application-and-permission-model.md`, Section 58

### Related Invariants

- CI-06

---

## REL-APP-252

### Title

Explicit Authority for Non-Public Indexing

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Indexing restricted or private records **MUST** require explicit authority.

### Rationale

Public indexing rules cannot be extended to non-public repository state.

### Source

- REM-04-668
- REM-04-669
- `design-notes/04-application-and-permission-model.md`, Section 58

### Related Invariants

- CI-06
- AI-07

---

## REL-APP-253

### Title

Indexer Declarations

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

An indexer **SHOULD** declare its indexing purpose, refresh behaviour, deletion handling, retention, creation of embeddings or comparable representations, model-training use, and user index-removal process.

### Rationale

These declarations expose persistence, derived processing and removal behaviour beyond ordinary reading.

### Source

- REM-04-670
- REM-04-671
- REM-04-672
- REM-04-673
- REM-04-674
- REM-04-675
- REM-04-676
- `design-notes/04-application-and-permission-model.md`, Section 58

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-254

### Title

Indexer Is Not Canonical Source

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An indexer **MUST NOT** be treated as the canonical source of a Relay Record because it stores, transforms, ranks or exposes an indexed representation.

### Rationale

Canonical state remains anchored in the Relay Repository.

### Source

- REM-04-677
- `design-notes/04-application-and-permission-model.md`, Section 58

### Related Invariants

- AI-01

---

## REL-APP-255

### Title

Delegated Consent Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Permission Model **MAY** support another authority approving permissions on behalf of a Relay Identity.

### Rationale

Delegated consent is permitted where a valid authority basis exists.

### Source

- REM-04-678
- `design-notes/04-application-and-permission-model.md`, Section 59

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-256

### Title

Delegated Consent Evidence

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

For delegated consent, the system **MUST** record the approving identity or authority, the delegation basis, the controller's override rights and the delegation expiration.

### Rationale

These records establish who approved, why they could approve, how the controller remains involved and when authority ends.

### Source

- REM-04-684
- REM-04-685
- REM-04-686
- REM-04-687
- `design-notes/04-application-and-permission-model.md`, Section 59

### Related Invariants

- CI-02
- CI-10

---

## REL-APP-257

### Title

No Delegation Inferred from Account Access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Consent delegation **MUST NOT** be inferred solely from access to an account, session, device or repository interface.

### Rationale

Possession or access is not proof of representative authority.

### Source

- REM-04-688
- `design-notes/04-application-and-permission-model.md`, Section 59

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-258

### Title

Multi-Party Organisational Approval

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Permission Model **MAY** support organisational Relay Identities that require approval from multiple authorised parties.

### Rationale

Organisational authority may be distributed rather than controlled by one individual.

### Source

- REM-04-689
- `design-notes/04-application-and-permission-model.md`, Section 60

### Related Invariants

- CI-02
- CI-12

---

## REL-APP-259

### Title

Threshold Organisational Approval

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An organisational grant **MAY** require a defined threshold of authorised approvers for a sensitive operation or capability.

### Rationale

Threshold approval permits governance proportional to organisational risk.

### Source

- REM-04-690
- `design-notes/04-application-and-permission-model.md`, Section 60

### Related Invariants

- CI-02

---

## REL-APP-260

### Title

Pending Organisational Grant

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An organisational Permission Grant **MAY** remain pending before its required approval threshold is satisfied.

### Rationale

Pending state represents incomplete authority without rejecting the request outright.

### Source

- REM-04-691
- `design-notes/04-application-and-permission-model.md`, Section 60

### Related Invariants

- CI-02

---

## REL-APP-261

### Title

No Exercise Before Approval Threshold

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A pending organisational Permission Grant **MUST NOT** become exercisable before its required approval threshold is satisfied.

### Rationale

Incomplete multi-party approval cannot create active authority.

### Source

- REM-04-691
- `design-notes/04-application-and-permission-model.md`, Section 60

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-262

### Title

Basic v0.1 Multi-Controller Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay v0.1 **MAY** implement only basic multi-controller and multi-approver functionality.

### Rationale

The model permits an incremental first implementation.

### Source

- REM-04-692
- `design-notes/04-application-and-permission-model.md`, Section 60

### Related Invariants

- CI-12

---

## REL-APP-263

### Title

No Universal Single-Click Consent Assumption

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

The Permission Model **SHOULD NOT** assume that every Permission Grant results from one person's approval action or a single interface click.

### Rationale

The model must accommodate organisational and delegated approval patterns.

### Source

- REM-04-693
- `design-notes/04-application-and-permission-model.md`, Section 60

### Related Invariants

- CI-02
- CI-12

---

# 4. REM coverage, consolidation and exclusions

| REM range | Treatment | Catalogue identifier or reason |
|---|---|---|
| `REM-04-648` | Direct | `REL-APP-245` |
| `REM-04-649`–`REM-04-652` | Consolidated role visibility | `REL-APP-246` |
| `REM-04-653`–`REM-04-654` | Direct | `REL-APP-247`–`REL-APP-248` |
| `REM-04-655`–`REM-04-659` | Non-normative service examples | Excluded |
| `REM-04-660`–`REM-04-665` | Consolidated service obligations | `REL-APP-249` |
| `REM-04-666`–`REM-04-667` | Direct | `REL-APP-250`–`REL-APP-251` |
| `REM-04-668`–`REM-04-669` | Consolidated | `REL-APP-252` |
| `REM-04-670`–`REM-04-676` | Consolidated declarations | `REL-APP-253` |
| `REM-04-677`–`REM-04-678` | Direct | `REL-APP-254`–`REL-APP-255` |
| `REM-04-679`–`REM-04-683` | Non-normative delegation examples | Excluded |
| `REM-04-684`–`REM-04-687` | Consolidated evidence | `REL-APP-256` |
| `REM-04-688`–`REM-04-690` | Direct | `REL-APP-257`–`REL-APP-259` |
| `REM-04-691` | Decomposed | `REL-APP-260`–`REL-APP-261` |
| `REM-04-692`–`REM-04-693` | Direct | `REL-APP-262`–`REL-APP-263` |

---

# 5. Editorial QA record

- Previous endpoint: `REL-APP-244`; this part runs `REL-APP-245`–`REL-APP-263`.
- Total requirements: 19; numbering is continuous.
- Provider-built and hidden service actors remain subject to the Permission Model.
- Public indexing remains policy-qualified; non-public indexing requires explicit authority.
- Delegated consent requires evidence and is never inferred from access alone.
- Pending organisational grants cannot be exercised before threshold approval.
- Example service and delegate categories remain non-normative.
- No Section 61 or later content is imported.

---

# 6. Part conclusion

Part 12 establishes consistent application treatment across first-party, backend, indexing, delegated and organisational contexts.

Part 13 should begin with Section 61 and `REM-04-694`.

<!-- Part 13 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 13 — Denial, Standing Policy, Emergency Revocation and Required Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines denial, standing policies, stale-grant handling, emergency revocation and required Relay v0.1 application operations.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-04-694` through `REM-04-747`.

`REM-04-702`–`REM-04-706` are verified non-normative standing-policy examples and generate no requirements.

Section 66 and later are deferred.

---

# 3. Requirements

---

## REL-APP-264

### Title

Permission Request Denial

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A user **MAY** deny a Permission Request.

### Rationale

Consent remains voluntary.

### Source

- REM-04-694
- `design-notes/04-application-and-permission-model.md`, Section 61

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-265

### Title

Supported Denial Modes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The authorisation model **MUST** support complete, partial, temporary and standing-policy-based denial of a Permission Request.

### Rationale

Different denial modes allow authority to be withheld proportionately and conditionally.

### Source

- REM-04-695
- REM-04-696
- REM-04-697
- REM-04-698
- `design-notes/04-application-and-permission-model.md`, Section 61

### Related Invariants

- CI-06

---

## REL-APP-266

### Title

Private Denial Policy Protection

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The authorisation system **SHOULD** avoid disclosing unnecessary private policy details and support a generic denial response where detail would reveal such information.

### Rationale

An application needs the denial result but not every private reason behind it.

### Source

- REM-04-699
- REM-04-700
- `design-notes/04-application-and-permission-model.md`, Section 61

### Related Invariants

- CI-11

---

## REL-APP-267

### Title

Standing Authorisation Policies

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A user **MAY** define standing rules governing evaluation of Permission Requests.

### Rationale

Standing policy supports consistent preconfigured decisions.

### Source

- REM-04-701
- `design-notes/04-application-and-permission-model.md`, Section 62

### Related Invariants

- CI-06

---

## REL-APP-268

### Title

Authorisation-Service Policy Evaluation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An authorisation service **MAY** evaluate Permission Requests against applicable standing policies.

### Rationale

Policy evaluation can automate constraints while remaining subordinate to user authority.

### Source

- REM-04-707
- `design-notes/04-application-and-permission-model.md`, Section 62

### Related Invariants

- CI-06

---

## REL-APP-269

### Title

Low-Risk Limit on Automatic Approval

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Automatic approval **SHOULD** be limited to low-risk conditions explicitly pre-authorised by the user or governing authority.

### Rationale

Automation must not silently create broad or high-risk authority.

### Source

- REM-04-708
- `design-notes/04-application-and-permission-model.md`, Section 62

### Related Invariants

- CI-06

---

## REL-APP-270

### Title

Inactive-Grant Policy Responses

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An inactive Permission Grant **MAY** be flagged for review, expire under applicable user policy, be restricted pending re-authentication, or remain unchanged where policy and risk controls permit.

### Rationale

The source permits risk-sensitive treatment rather than one universal inactivity rule.

### Source

- REM-04-709
- REM-04-710
- REM-04-711
- REM-04-712
- `design-notes/04-application-and-permission-model.md`, Section 63

### Related Invariants

- CI-06

---

## REL-APP-271

### Title

Visibility of Stale Permissions

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The system **SHOULD** allow users to identify stale or long-unused permissions.

### Rationale

Visibility supports informed review and revocation.

### Source

- REM-04-713
- `design-notes/04-application-and-permission-model.md`, Section 63

### Related Invariants

- CI-02
- CI-10

---

## REL-APP-272

### Title

Discourage Forgotten Indefinite Access

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Relay implementations **SHOULD** discourage indefinite access that remains active but forgotten by the user.

### Rationale

Long-unused authority creates avoidable risk.

### Source

- REM-04-714
- `design-notes/04-application-and-permission-model.md`, Section 63

### Related Invariants

- CI-06

---

## REL-APP-273

### Title

Emergency Revocation

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A user **SHOULD** be able to invoke an emergency revocation action affecting all applications.

### Rationale

A broad emergency control supports rapid containment.

### Source

- REM-04-715
- `design-notes/04-application-and-permission-model.md`, Section 64

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-274

### Title

Emergency Revocation Scenarios

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Emergency revocation **SHOULD** support containment after device theft, during or after identity recovery, on suspected compromise and after malicious application activity.

### Rationale

These scenarios require rapid termination of application authority.

### Source

- REM-04-716
- REM-04-717
- REM-04-718
- REM-04-719
- `design-notes/04-application-and-permission-model.md`, Section 64

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-275

### Title

Emergency Revocation Preservation

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

Emergency revocation **SHOULD NOT** delete repository records, terminate the Relay Identity or erase audit history.

### Rationale

Emergency containment affects authority, not identity existence, canonical records or evidence.

### Source

- REM-04-720
- REM-04-721
- REM-04-722
- `design-notes/04-application-and-permission-model.md`, Section 64

### Related Invariants

- CI-01
- CI-10
- AI-01

---

## REL-APP-276

### Title

Application Identity and Manifest Operations

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support registering an Application Identity and resolving and verifying an Application Manifest.

### Rationale

These operations establish and validate the application actor and its declarations.

### Source

- REM-04-723
- REM-04-724
- REM-04-725
- `design-notes/04-application-and-permission-model.md`, Section 65

### Related Invariants

- CI-05
- CI-08

---

## REL-APP-277

### Title

Permission Request Decision Operations

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support submitting and displaying Permission Requests and approving them fully, approving them partially or denying them.

### Rationale

These operations cover the complete consent decision path.

### Source

- REM-04-726
- REM-04-727
- REM-04-728
- REM-04-729
- REM-04-730
- `design-notes/04-application-and-permission-model.md`, Section 65

### Related Invariants

- CI-06

---

## REL-APP-278

### Title

Permission Grant Operations

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support issuing, reading, narrowing, revoking and expiring Permission Grants, and requiring re-authorisation where continuing authority is invalid or insufficient.

### Rationale

These operations manage the grant through its complete lifecycle.

### Source

- REM-04-731
- REM-04-732
- REM-04-739
- REM-04-740
- REM-04-743
- REM-04-744
- `design-notes/04-application-and-permission-model.md`, Section 65

### Related Invariants

- CI-06

---

## REL-APP-279

### Title

Token and Renewable Access Operations

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support issuing short-lived Access Tokens, renewing access while authority remains valid and validating tokens before use.

### Rationale

Credential operations must remain tied to continuing authority.

### Source

- REM-04-733
- REM-04-734
- REM-04-735
- `design-notes/04-application-and-permission-model.md`, Section 65

### Related Invariants

- CI-06
- CI-08

---

## REL-APP-280

### Title

Delegated Key and Installation Operations

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support creating a delegated application key associated with a Permission Grant and revoking a specific installation or delegated key.

### Rationale

These operations provide bounded cryptographic delegation and granular revocation.

### Source

- REM-04-736
- REM-04-741
- REM-04-742
- `design-notes/04-application-and-permission-model.md`, Section 65

### Related Invariants

- CI-06
- CI-08

---

## REL-APP-281

### Title

Application Inspection Operations

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support listing connected applications and inspecting application activity.

### Rationale

Users need visibility into actors and their use of authority.

### Source

- REM-04-737
- REM-04-738
- `design-notes/04-application-and-permission-model.md`, Section 65

### Related Invariants

- CI-02
- CI-10

---

## REL-APP-282

### Title

Consent and Audit Recording Operations

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support recording Consent Receipts and relevant authorisation Audit Events.

### Rationale

Receipts and events provide consent and activity evidence.

### Source

- REM-04-745
- REM-04-746
- `design-notes/04-application-and-permission-model.md`, Section 65

### Related Invariants

- CI-10

---

## REL-APP-283

### Title

Limited Initial High-Authority Capability Support

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

The first Relay v0.1 reference implementation **MAY** limit support for high-authority capability grants.

### Rationale

The initial implementation can remain narrower without changing the model's authority distinctions.

### Source

- REM-04-747
- `design-notes/04-application-and-permission-model.md`, Section 65

### Related Invariants

- CI-12

---

# 4. REM coverage, consolidation and exclusions

All normative entries `REM-04-694` through `REM-04-747` are represented directly or through source-compatible consolidation. The required operation list is grouped by lifecycle domain without omitting any operation. `REM-04-702` through `REM-04-706` remain non-normative policy examples and generate no catalogue identifiers.

---

# 5. Editorial QA record

- Previous endpoint: `REL-APP-263`; this part runs `REL-APP-264`–`REL-APP-283`.
- Total requirements: 20; numbering is continuous.
- Denial modes remain mandatory capabilities while denial itself remains a user permission.
- Automatic approval retains its low-risk and explicit-pre-authorisation qualifications.
- Emergency revocation preserves identity, records and audit history.
- Every Section 65 operation is represented.
- No example standing policy became mandatory.
- No Section 66 or later content is imported.

---

# 6. Part conclusion

Part 13 establishes denial and policy controls, emergency containment and the required v0.1 operational surface.

Part 14 should begin with Section 66 and `REM-04-748`.

<!-- Part 14 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 14 — Permission Invariants and Compliance Scenario

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft

---

# 1. Purpose

This part catalogues the mandatory permission invariants and the recommendation-level end-to-end compliance scenario.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers Sections 66–67 and `REM-04-748` through `REM-04-792`.

Section 67 remains a `SHOULD`-level scenario. Its decomposition does not promote scenario narrative to invariant-level `MUST`.

Section 68 and later are deferred.

---

# 3. Requirements

---

## REL-APP-284

### Title

Continuous Permission Invariants

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Every compliant Relay Application and Permission implementation **MUST** preserve all Section 66 permission invariants at all times.

### Rationale

The invariants govern every lifecycle stage and are not optional guidance.

### Source

- REM-04-748
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-06

---

## REL-APP-285

### Title

Authority Requires a Valid Basis

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** exercise protected authority without a currently valid Permission Grant or applicable public-access rule.

### Rationale

Registration, authentication or credential possession alone does not create authority.

### Source

- REM-04-749
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-06

---

## REL-APP-286

### Title

Grant Cannot Exceed Approval

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Permission Grant **MUST NOT** authorise resources, actions, purposes, duration, interaction modes, retention, onward sharing, AI use or conditions beyond explicit approval.

### Rationale

Issued authority must faithfully encode the approval.

### Source

- REM-04-750
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-06

---

## REL-APP-287

### Title

No Application Grant Self-Expansion

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** expand, replace or reinterpret its own grant to obtain additional authority without valid approval.

### Rationale

Applications cannot control expansion of their authority.

### Source

- REM-04-751
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-06

---

## REL-APP-288

### Title

Revocation Does Not Delete Canonical Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Revocation **MUST NOT**, solely because of revocation, delete canonical records created or submitted through the application.

### Rationale

Revocation affects future authority, not valid repository state.

### Source

- REM-04-752
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-04
- AI-01

---

## REL-APP-289

### Title

Read Permission Has No Implied Secondary Uses

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Permission to read a resource **MUST NOT** be interpreted as permission to retain an external copy, redistribute or disclose it, or use it for model training.

### Rationale

Reading, retention, sharing and training are independent authorities.

### Source

- REM-04-753
- REM-04-754
- REM-04-755
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-290

### Title

Create Permission Has No Implied Destructive or Visibility Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Permission to create a record **MUST NOT** be interpreted as permission to delete records or change record visibility or audience.

### Rationale

Creation does not include destructive or exposure-changing actions.

### Source

- REM-04-756
- REM-04-757
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-06
- AI-07

---

## REL-APP-291

### Title

Ordinary Content Access Has No Constitutional Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Ordinary content access **MUST NOT** be interpreted as authority over the Relay Identity, controlling keys, recovery mechanisms or provider or repository migration.

### Rationale

Constitutional authority remains separate from content permissions.

### Source

- REM-04-758
- REM-04-759
- REM-04-760
- REM-04-761
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-292

### Title

Visible Name Is Not Protocol Identity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application's visible product name, brand or display label **MUST NOT** be used as its permanent protocol identity.

### Rationale

Mutable presentation cannot replace stable Application Identity.

### Source

- REM-04-762
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-05

---

## REL-APP-293

### Title

Renewed Approval for Material Purpose Change

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An application **MUST** obtain renewed approval before using previously granted access for a materially changed purpose.

### Rationale

Prior consent does not cover materially new use.

### Source

- REM-04-763
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-294

### Title

Provider-Built Clients Remain Applications

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A client built, distributed or operated by the current provider **MUST** remain subject to the Application and Permission Model.

### Rationale

Provider affiliation does not remove application obligations.

### Source

- REM-04-764
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-04
- CI-11

---

## REL-APP-295

### Title

Inspectable Active Grants

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The user or authorised controller **MUST** be able to inspect all active Permission Grants affecting the Relay Identity or Repository.

### Rationale

Active authority must remain visible.

### Source

- REM-04-765
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-296

### Title

Revocable Active Grants

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The user or authorised controller **MUST** be able to revoke active Permission Grants.

### Rationale

Continuing control requires withdrawal capability.

### Source

- REM-04-766
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-297

### Title

Migration Cannot Broaden Application Access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Provider or repository migration **MUST NOT** silently broaden application resources, actions, purposes, duration or other authority.

### Rationale

Migration preserves constraints unless a change is explicitly approved.

### Source

- REM-04-767
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-03
- CI-06

---

## REL-APP-298

### Title

Suspension Cannot Erase User Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application suspension **MUST NOT** erase user-controlled or user-owned repository records.

### Rationale

Application enforcement remains separate from repository ownership.

### Source

- REM-04-768
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-04
- AI-01

---

## REL-APP-299

### Title

Tokens Evidence Delegated Authority Only

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An Access Token, Capability Token, refresh token or equivalent credential **MUST** be treated only as evidence of delegated authority within its grant and not as proof of ownership or broader control of the Relay Identity.

### Rationale

Credential possession establishes bounded authority, not constitutional ownership.

### Source

- REM-04-769
- `design-notes/04-application-and-permission-model.md`, Section 66

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-300

### Title

Basic Compliance Scenario

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A basic implementation **SHOULD** pass the complete Section 67 compliance scenario while preserving user authority and application replaceability.

### Rationale

The scenario tests the permission lifecycle end to end.

### Source

- REM-04-770
- `design-notes/04-application-and-permission-model.md`, Section 67

### Related Invariants

- CI-02
- CI-04

---

## REL-APP-301

### Title

Scenario Request and Partial Approval

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** represent requested resources, actions and AI purposes distinctly and support approval of a proper subset without requiring full approval.

### Rationale

The scenario must demonstrate granular consent.

### Source

- REM-04-771
- REM-04-772
- `design-notes/04-application-and-permission-model.md`, Section 67

### Related Invariants

- CI-06

---

## REL-APP-302

### Title

Scenario Grant Excludes Denied Authority

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The scenario's grant **SHOULD** exclude denied deletion, private-draft and model-training authority and contain only expressly approved capabilities.

### Rationale

The issued grant must reflect the partial decision.

### Source

- REM-04-773
- REM-04-774
- REM-04-775
- REM-04-776
- `design-notes/04-application-and-permission-model.md`, Section 67

### Related Invariants

- CI-06

---

## REL-APP-303

### Title

Scenario Operation Attribution

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

For a record created under the scenario grant, the repository **SHOULD** record the authorising Relay Identity, submitting Application Identity and a verifiable reference to the Permission Grant.

### Rationale

The scenario must demonstrate attributable delegated submission.

### Source

- REM-04-777
- REM-04-778
- REM-04-779
- `design-notes/04-application-and-permission-model.md`, Section 67

### Related Invariants

- CI-10

---

## REL-APP-304

### Title

Scenario Rejection of Unauthorised Deletion

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The repository **SHOULD** reject the scenario application's deletion attempt where its grant lacks deletion authority.

### Rationale

The scenario verifies action-scope enforcement.

### Source

- REM-04-780
- `design-notes/04-application-and-permission-model.md`, Section 67

### Related Invariants

- CI-06
- CI-07

---

## REL-APP-305

### Title

Scenario Material Purpose Change

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A manifest or policy change permitting general model training **SHOULD** leave the existing grant unchanged and require user review and approval before the changed purpose is exercised.

### Rationale

The scenario verifies that material purpose change cannot expand prior consent.

### Source

- REM-04-781
- REM-04-782
- `design-notes/04-application-and-permission-model.md`, Section 67

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-306

### Title

Scenario Revocation Effects

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

After scenario revocation, new token issuance, update submissions and private event delivery **SHOULD** cease while the validly created record remains in the repository.

### Rationale

The scenario verifies prospective revocation without record deletion.

### Source

- REM-04-783
- REM-04-784
- REM-04-785
- REM-04-786
- `design-notes/04-application-and-permission-model.md`, Section 67

### Related Invariants

- CI-04
- CI-06
- AI-01

---

## REL-APP-307

### Title

Scenario Application Replacement

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The scenario **SHOULD** allow a separately authorised replacement application to read and update the existing record without export, copying, identity recreation or repository-state recreation.

### Rationale

The scenario verifies application replaceability over portable state.

### Source

- REM-04-787
- REM-04-788
- REM-04-789
- REM-04-790
- `design-notes/04-application-and-permission-model.md`, Section 67

### Related Invariants

- CI-04

---

## REL-APP-308

### Title

Scenario Preservation of User Authority and Replaceability

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The scenario **SHOULD** preserve the user's underlying authority and ability to replace applications without losing or recreating repository state.

### Rationale

These properties define successful completion of the scenario.

### Source

- REM-04-791
- REM-04-792
- `design-notes/04-application-and-permission-model.md`, Section 67

### Related Invariants

- CI-02
- CI-04

---

# 4. REM coverage and consolidation

All entries `REM-04-748` through `REM-04-792` are represented. Related invariant clauses and scenario steps are consolidated only where their independently testable effects remain explicit.

---

# 5. Editorial QA record

- Previous endpoint: `REL-APP-283`; this part runs `REL-APP-284`–`REL-APP-308`.
- Total requirements: 25; numbering is continuous.
- Section 66 invariants retain `MUST` or `MUST NOT`.
- Read, create and ordinary-content permissions do not imply distinct secondary or constitutional authority.
- Section 67 remains entirely at `SHOULD` strength.
- The scenario preserves partial approval, enforcement, attribution, prospective revocation and application replacement.
- No Section 68 or later content is imported.

---

# 6. Part conclusion

Part 14 preserves the Application and Permission Model's invariants and executable compliance scenario.

Part 15 should begin with Section 68 and `REM-04-793`.

<!-- Part 15 -->

# EA-05-04 — Application and Permission Requirements Catalogue

## Part 15 — Open Issues, Provisional v0.1 Decisions and Core Application Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft — Catalogue Complete

---

# 1. Purpose

This part accounts for the unresolved Application and Permission design questions, catalogues the provisional v0.1 decisions without presenting them as final protocol decisions, and preserves the model's core application principle.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers Sections 68–70 and `REM-04-793` through `REM-04-831`.

Section 68 contains twelve unresolved, non-normative open design issues. They are accounted for in this part but generate no `REL-APP` requirements.

Section 69 contains sixteen provisional v0.1 source bullets represented by twenty-three REM entries. Their catalogue requirements remain explicitly provisional.

Section 70 supplies three normative core-principle requirements. Its final Relationship Model hand-off is a non-normative boundary note and generates no Application and Permission requirement.

---

# 3. Requirements

---

## REL-APP-309

### Title

Stable Application Identity

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Every Relay Application **MUST** have a stable Application Identity.

### Rationale

Stable protocol identity permits durable attribution, grant binding and application recognition independently of mutable presentation.

### Source

- REM-04-805
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-05

---

## REL-APP-310

### Title

Signed and Versioned Application Manifest

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Every Relay Application **MUST** publish a signed Application Manifest, and every Application Manifest **MUST** be versioned.

### Rationale

Signing supports provenance while versioning distinguishes the application declarations to which approval and review apply.

### Source

- REM-04-806
- REM-04-807
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-05
- CI-10

---

## REL-APP-311

### Title

Explicit and Revocable Permission Grants

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Permission Grants **MUST** be explicit and **MUST** be revocable.

### Rationale

Delegated authority must be positively expressed and capable of withdrawal.

### Source

- REM-04-808
- REM-04-809
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-312

### Title

Resource-and-Action Permission Scopes

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Permission scopes **MUST** be defined by resource and action.

### Rationale

Resource-and-action scoping prevents undifferentiated authority.

### Source

- REM-04-810
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-313

### Title

Separate Use and Handling Declarations

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Purpose, retention, onward sharing and AI use **MUST** each be declared separately.

### Rationale

These are independently significant dimensions of authority and data handling and cannot be collapsed into a general access declaration.

### Source

- REM-04-811
- REM-04-812
- REM-04-813
- REM-04-814
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-314

### Title

Partial Permission Approval

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** The Permission Model **MUST** support partial approval of an application's requested authority.

### Rationale

A user must be able to approve an acceptable subset without accepting the complete request.

### Source

- REM-04-815
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-315

### Title

Short-Lived Ordinary Access

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Ordinary application access **MUST** use short-lived tokens.

### Rationale

Short-lived ordinary access limits the duration of exposed operational authority.

### Source

- REM-04-816
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-316

### Title

Renewable Long-Running Authority

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Long-running application access **MUST** use renewable authority.

### Rationale

Long-running access must remain subject to an authority lifecycle rather than becoming permanent merely through continued operation.

### Source

- REM-04-817
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-317

### Title

Separate Approval for High-Authority Operations

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** High-authority operations **MUST** require separate approval.

### Rationale

Elevated authority must not be implied by ordinary application approval.

### Source

- REM-04-818
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-318

### Title

Canonical Record Continuity After Revocation

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Canonical records created through an application **MUST** remain after application revocation unless they are separately and validly deleted.

### Rationale

Revocation ends application authority but does not itself erase valid repository state.

### Source

- REM-04-819
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-04
- AI-01

---

## REL-APP-319

### Title

Re-authorisation for Materially Expanded Behaviour

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Materially expanded application behaviour **MUST** require re-authorisation before the expanded behaviour is exercised.

### Rationale

Existing approval cannot silently authorise a material expansion of application behaviour.

### Source

- REM-04-820
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-320

### Title

Private Provider Authorisation Audit Records

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Relay Providers **MUST** maintain private authorisation audit records.

### Rationale

Private audit records support accountability without making authorisation history public by default.

### Source

- REM-04-821
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-10
- CI-11

---

## REL-APP-321

### Title

Connected-Application Inspection and Revocation

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Users **MUST** be able to inspect connected applications and **MUST** be able to revoke application access.

### Rationale

Continuing user control requires visibility of connected applications and the ability to withdraw their access.

### Source

- REM-04-822
- REM-04-823
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-322

### Title

Safe Permission Grant Continuity During Migration

**Level:** Provisional v0.1

**Normative Keyword:** **SHOULD**

### Statement

**PROVISIONAL v0.1.** Provider migration **SHOULD** preserve Permission Grants where continuation is safe.

### Rationale

Safe grant continuity reduces unnecessary reconfiguration while retaining the qualification that unsafe authority must not be carried forward.

### Source

- REM-04-824
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-03
- CI-06

---

## REL-APP-323

### Title

Provider-Specific Token Replacement During Migration

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Provider migration **MUST** replace provider-specific tokens rather than copying or continuing them unchanged.

### Rationale

Provider-specific credentials cannot remain valid merely by being transferred to a new provider context.

### Source

- REM-04-825
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-03
- CI-06

---

## REL-APP-324

### Title

OAuth-Compatible Authorisation Preference

**Level:** Provisional v0.1

**Normative Keyword:** **SHOULD**

### Statement

**PROVISIONAL v0.1.** Relay v0.1 **SHOULD** prefer OAuth-compatible authorisation practices over a wholly proprietary login mechanism.

### Rationale

Compatibility with established authorisation practices supports interoperability while preserving the source's preference-level strength.

### Source

- REM-04-826
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

None identified.

---

## REL-APP-325

### Title

Initially Contractual and Auditable Purpose Restrictions

**Level:** Provisional v0.1

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1.** Relay v0.1 **MAY** initially represent some purpose restrictions as contractual and auditable commitments rather than fully technically enforceable controls.

### Rationale

The provisional baseline permits staged technical enforcement while retaining explicit and auditable purpose commitments.

### Source

- REM-04-827
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-326

### Title

Temporary Application Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Application **MUST** receive only temporary authority to interact with a person's digital continuity.

### Rationale

Application authority is delegated for a bounded period or renewable lifecycle and does not become permanent merely because an application or installation persists.

### Source

- REM-04-828
- `design-notes/04-application-and-permission-model.md`, Section 70

### Related Invariants

- CI-06

---

## REL-APP-327

### Title

Limited Application Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Application **MUST** receive only authority limited by its valid approval basis, resources, actions, purposes, duration and applicable conditions.

### Rationale

The Application and Permission Model delegates bounded authority rather than general control over the Relay Identity, Repository or digital continuity.

### Source

- REM-04-829
- `design-notes/04-application-and-permission-model.md`, Section 70

### Related Invariants

- CI-06

---

## REL-APP-328

### Title

No Application Ownership of Digital Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Application **MUST NOT** receive or be represented as receiving ownership of the person's digital continuity.

### Rationale

Delegated application authority does not transfer ownership of the Relay Identity, Repository, records, relationships or other continuity objects.

### Source

- REM-04-830
- `design-notes/04-application-and-permission-model.md`, Section 70

### Related Invariants

- CI-02
- CI-04

---

# 4. Non-normative open-design accounting

The following Section 68 entries are retained for founder and design review but generate no settled catalogue requirement:

| REM identifier | Open design issue | Catalogue treatment |
|---|---|---|
| REM-04-793 | Authorisation standard | Excluded as unresolved and non-normative |
| REM-04-794 | Grant storage | Excluded as unresolved and non-normative |
| REM-04-795 | Purpose enforcement | Excluded as unresolved and non-normative |
| REM-04-796 | Field-level access | Excluded as unresolved and non-normative |
| REM-04-797 | Delegated keys | Excluded as unresolved and non-normative |
| REM-04-798 | Cross-provider grants | Excluded as unresolved and non-normative |
| REM-04-799 | Application trust registry | Excluded as unresolved and non-normative |
| REM-04-800 | Material manifest change | Excluded as unresolved and non-normative |
| REM-04-801 | AI vocabulary | Excluded as unresolved and non-normative |
| REM-04-802 | Legal terms | Excluded as unresolved and non-normative |
| REM-04-803 | Public data access | Excluded as unresolved and non-normative |
| REM-04-804 | Installation identity | Excluded as unresolved and non-normative |

No candidate answer is selected or implied.

---

# 5. Non-normative model-boundary accounting

`REM-04-831` identifies the Relationship Model as the next design model. It is an editorial transition, generates no `REL-APP` requirement and imports no Relationship Model obligation.

---

# 6. REM coverage and consolidation

All entries `REM-04-793` through `REM-04-831` are explicitly accounted for.

- `REM-04-793`–`REM-04-804` are excluded as unresolved, non-normative open design issues.
- `REM-04-805`–`REM-04-827` are represented by `REL-APP-309`–`REL-APP-325` with visible provisional status.
- `REM-04-828`–`REM-04-830` are represented by `REL-APP-326`–`REL-APP-328`.
- `REM-04-831` is excluded as a non-normative model-boundary note.

Compatible entries are consolidated only where their source strength and independently testable effects remain explicit. Migration grant continuity and provider-specific token replacement remain separate because they carry different normative keywords.

---

# 7. Editorial QA record

- Previous endpoint: `REL-APP-308`; this part runs `REL-APP-309`–`REL-APP-328`.
- Total requirements: 20; numbering is continuous.
- All twenty-three Section 69 REM entries remain explicitly labelled `PROVISIONAL v0.1`.
- Section 69 preserves fourteen `MUST`-level catalogue requirements, two `SHOULD`-level catalogue requirements and one `MAY`-level catalogue requirement.
- Safe migration continuity retains the qualification “where continuation is safe”.
- OAuth compatibility remains a preference, not an unconditional mandate.
- Contractual and auditable purpose restrictions remain permitted by `MAY`, not required.
- Section 70 preserves temporary authority, limited authority and non-ownership without selecting a token lifetime, renewal mechanism or implementation structure.
- The twelve Section 68 questions generate no normative catalogue requirements.
- The Relationship Model hand-off generates no Application and Permission requirement.
- No example field, vocabulary, physical schema or unresolved design answer is selected.

---

# 8. Catalogue closure

EA-05-04 Parts 1–15 collectively cover Sections 1–70 and `REM-04-001` through `REM-04-831`.

The catalogue sequence begins at `REL-APP-001` and concludes at `REL-APP-328`. Subject to end-to-end catalogue review, the Application and Permission Requirements Catalogue is complete.
