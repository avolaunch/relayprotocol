# EA-05-05 — Relationship Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Relationship

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

---

## Abstract

This document is the canonical Relationship Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-05 Parts 1–27 and preserves bidirectional traceability to REM-05 and the authoritative Relationship Model.

The ten Section 58 open design questions remain explicitly non-normative and unresolved. The sixteen Section 59 requirements remain marked **PROVISIONAL v0.1** under the founder-approved carry-forward disposition recorded after EA-05R-05.

## Catalogue statistics

| Measure | Value |
|---|---:|
| Source sections | 60 |
| REM entries accounted for | 673 |
| Catalogue parts | 27 |
| Normative requirements | 432 |
| Requirement range | REL-REL-001 through REL-REL-432 |
| Non-normative model examples excluded | 5 |
| Non-normative open questions carried forward | 10 |
| Provisional v0.1 requirements | 16 |
| Non-normative model-boundary entries | 1 |

## Table of contents

1. Relationship Foundations, Portability and Canonical Representation
2. Relationship Structure, Source and Target
3. Relationship Types, Direction and Independent Authorisation
4. Relationship Status, Lifecycle and Ownership
5. Relationship Continuity and Follows
6. Subscriptions, Followers and Derived Audiences
7. Private Relationships and Visibility
8. Relationship Context and Validity Period
9. Relationship Evidence and Verification
10. Authority-Bearing Relationships and Groups
11. Personal Groups, Formal Groups and Membership
12. Relationship Requests and Acceptance
13. Relationship Termination, Revocation and Disputes
14. Blocks and Mutes
15. Trust, Endorsements and Derived Reputation
16. Relationship Privacy and Discovery
17. Reverse Relationships, Indexes and Event Delivery
18. Relationship Imports and Legacy External Targets
19. Relationship Duplication, Uniqueness and Application Metadata
20. Algorithmic Use and Relationship-Based Access
21. Relationship Authority, Provider Migration and Application Replacement
22. Relationship Schema Governance
23. Required v0.1 Relationship Operations
24. Relationship Invariants
25. Basic Relationship Compliance Scenario
26. Open Design Issues and Provisional v0.1 Decisions
27. Core Relationship Principle and Catalogue Closure

---

<!-- Part 1 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 1 — Relationship Foundations, Portability and Canonical Representation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the foundational requirements of the Relay Relationship subsystem.

It establishes what a Relay Relationship is, the continuity and portability properties that distinguish it from application-local social state, and the canonical record model through which a relationship declaration exists independently of the application or provider that facilitated it.

This catalogue part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 1–3 and REM-05 requirements `REM-05-001` through `REM-05-030`.

It defines normative requirements governing:

- relationship representation;
- relationship portability and continuity;
- supported relationship domains;
- application independence and application participation;
- cross-application operation;
- provider independence;
- visibility and lifecycle control;
- authorisation traceability;
- operational portability;
- canonical relationship-record placement;
- unilateral declaration independence.

Sections 4 and later are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-001

### Title

Relationship Record Representation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every canonical Relay Relationship **MUST** be represented as a structured Relay Record.

### Rationale

A relationship must exist as protocol-governed state rather than only as unstructured or application-local social data. Representation as a Relay Record gives the relationship a portable, independently interpretable canonical form.

### Source

- REM-05-001
- REM-05-026
- `design-notes/05-relationship-model.md`, Sections 1 and 3

### Related Invariants

- CI-08
- AI-01

---

## REL-REL-002

### Title

Relationship Portability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Relationship **MUST** remain portable across compatible Relay implementations.

### Rationale

A relationship that cannot leave the implementation in which it was created cannot satisfy Relay's relationship-continuity objective.

### Source

- REM-05-002
- `design-notes/05-relationship-model.md`, Section 1

### Related Invariants

- CI-03
- CI-04

---

## REL-REL-003

### Title

Identity-to-Identity Relationship Support

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support relationships connecting one Relay Identity to another Relay Identity.

### Rationale

Identity-to-identity connections are a primary relationship domain and underpin social, collaborative, organisational and authority-bearing relationship types.

### Source

- REM-05-003
- `design-notes/05-relationship-model.md`, Section 1

### Related Invariants

- CI-01

---

## REL-REL-004

### Title

Record-Related Relationship Support

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support relationships involving Relay Records as a source or target where permitted by the governing relationship schema.

### Rationale

Relationships may describe connections involving protocol records as well as identities, while schema governance determines which source-target combinations are valid.

### Source

- REM-05-004
- `design-notes/05-relationship-model.md`, Section 1

### Related Invariants

- CI-08

---

## REL-REL-005

### Title

External-Entity Relationship Support

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support relationships involving recognised external entities where no suitable Relay-native entity exists.

### Rationale

External-entity support permits staged interoperability and import without requiring every relationship target to possess a Relay Identity at the time the relationship is represented.

### Source

- REM-05-005
- `design-notes/05-relationship-model.md`, Section 1

### Related Invariants

- CI-12

---

## REL-REL-006

### Title

Relationship Semantic Extensibility

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support multiple schema-defined categories of connection rather than restricting Relay Relationships to a single social or organisational relationship type.

### Rationale

The source model identifies social, subscription, collaboration, employment, membership, endorsement, trust, blocking, representation, authorship, ownership, management and general association semantics as illustrative relationship categories.

### Source

- REM-05-006
- `design-notes/05-relationship-model.md`, Section 1

### Related Invariants

- CI-12

---

## REL-REL-007

### Title

Relationship Independence from Originating Applications

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The continued validity, resolution, access to portable state and protocol interpretation of a Relay Relationship **MUST NOT** depend solely on continued use, availability or existence of the application through which the relationship was created.

### Rationale

Relationships exist between protocol entities rather than inside the client that introduced or displayed them. Application replacement must therefore not convert relationship continuity into platform lock-in.

### Source

- REM-05-007
- REM-05-022
- `design-notes/05-relationship-model.md`, Sections 1 and 2

### Related Invariants

- CI-04

---

## REL-REL-008

### Title

Application-Assisted Relationship Establishment

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An authorised Relay Application **MAY** assist a person or Relay Identity in establishing a Relay Relationship subject to applicable repository authority, permissions and relationship-schema rules.

### Rationale

Applications are valid interfaces for relationship establishment without becoming the constitutional owners of the resulting relationship state.

### Source

- REM-05-008
- REM-05-014
- `design-notes/05-relationship-model.md`, Sections 1 and 2

### Related Invariants

- CI-04
- CI-06

---

## REL-REL-009

### Title

Application Relationship Display

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** display a Relay Relationship that it is authorised to access.

### Rationale

Presentation is an application capability and does not transfer ownership or canonical authority over the relationship.

### Source

- REM-05-009
- `design-notes/05-relationship-model.md`, Section 1

### Related Invariants

- AI-07

---

## REL-REL-010

### Title

Application Relationship Filtering

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** filter authorised Relay Relationships for presentation or application-specific use without altering their canonical protocol meaning or state.

### Rationale

Application-specific views may differ while the underlying portable relationship remains unchanged.

### Source

- REM-05-010
- `design-notes/05-relationship-model.md`, Section 1

### Related Invariants

- AI-01
- AI-07

---

## REL-REL-011

### Title

Application Relationship Interpretation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** provide an application-specific interpretation or presentation of a Relay Relationship provided that it does not falsely represent the relationship's schema-defined meaning or authority.

### Rationale

Relay permits application diversity without permitting applications to rewrite protocol semantics through presentation.

### Source

- REM-05-011
- `design-notes/05-relationship-model.md`, Section 1

### Related Invariants

- CI-06
- AI-07

---

## REL-REL-012

### Title

Application Participation Does Not Confer Relationship Ownership

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** acquire ownership or controlling authority over a Relay Relationship solely because it established, submitted, displayed, filtered or interpreted that relationship.

### Rationale

Application participation is operational. Canonical authority remains with the identities, records and repositories authorised by the protocol model.

### Source

- REM-05-012
- `design-notes/05-relationship-model.md`, Section 1

### Related Invariants

- CI-04
- AI-07

---

## REL-REL-013

### Title

Relationship Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** preserve relationship continuity across changes in applications, Relay Providers and compatible service environments.

### Rationale

Relationship continuity is the explicit purpose of the Relationship Model and ensures that a connection remains independently resolvable and interpretable as operational surroundings change.

### Source

- REM-05-013
- `design-notes/05-relationship-model.md`, Section 2

### Related Invariants

- CI-03
- CI-04

---

## REL-REL-014

### Title

Cross-Application Relationship Viewing

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** allow a relationship established through one application to be viewed through another compatible application when that application is authorised to access it.

### Rationale

Portable relationship state must remain usable when a user changes compatible applications.

### Source

- REM-05-015
- `design-notes/05-relationship-model.md`, Section 2

### Related Invariants

- CI-04

---

## REL-REL-015

### Title

Cross-Application Relationship Operation

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** allow a compatible application to perform authorised operations on or in relation to an existing relationship subject to the governing schema, relationship state and applicable Permission Grant.

### Rationale

Application replaceability requires more than passive export or display; authorised relationship functionality must remain available through compatible clients.

### Source

- REM-05-016
- `design-notes/05-relationship-model.md`, Section 2

### Related Invariants

- CI-04
- CI-06

---

## REL-REL-016

### Title

Relationship Continuity Across Provider Change

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Changing Relay Provider **MUST NOT**, by itself, terminate or invalidate a portable Relay Relationship.

### Rationale

Provider replacement changes operational hosting rather than the persistent identities or portable relationship between them.

### Source

- REM-05-017
- `design-notes/05-relationship-model.md`, Section 2

### Related Invariants

- CI-03

---

## REL-REL-017

### Title

Public and Private Relationship Distinction

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** distinguish public relationships from private relationships through protocol-understandable visibility or access semantics.

### Rationale

Relationship privacy cannot depend solely on an application's visual presentation of otherwise indistinguishable protocol state.

### Source

- REM-05-018
- `design-notes/05-relationship-model.md`, Section 2

### Related Invariants

- AI-07

---

## REL-REL-018

### Title

Relationship-Side Revocation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Identity **MUST** be able to revoke its own relationship declaration or its own independently authorised side of a relationship, subject to the governing schema and repository rules.

### Rationale

A participant must retain control over the relationship claim that it independently authorised without gaining authority to erase another participant's independent declaration.

### Source

- REM-05-019
- `design-notes/05-relationship-model.md`, Section 2

### Related Invariants

- CI-02
- AI-08

---

## REL-REL-019

### Title

Relationship-Side Modification

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

A Relay Identity **MUST** be able to change its own relationship declaration or relationship-side state where the governing schema permits modification.

### Rationale

Relationship state must remain controllable by its authorising identity while respecting schema-defined lifecycle and history rules.

### Source

- REM-05-020
- `design-notes/05-relationship-model.md`, Section 2

### Related Invariants

- CI-02
- AI-09

---

## REL-REL-020

### Title

Relationship Authorisation Traceability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** provide sufficient information to verify which Relay Identity authorised each relationship claim.

### Rationale

Relationship meaning, consent and authority depend on independently identifying the identity responsible for each declaration rather than merely the application that transmitted it.

### Source

- REM-05-021
- `design-notes/05-relationship-model.md`, Section 2

### Related Invariants

- CI-06
- CI-08
- AI-08

---

## REL-REL-021

### Title

Username Export Is Not Operational Relationship Portability

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** claim operational relationship portability solely because it can export usernames or display handles.

### Rationale

Mutable or provider-specific names do not provide the stable identity resolution and relationship semantics required for continued operation by another compatible service.

### Source

- REM-05-023
- `design-notes/05-relationship-model.md`, Section 2

### Related Invariants

- CI-05
- AI-10

---

## REL-REL-022

### Title

Identity Resolution Required for Operational Portability

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement

A relationship **MUST NOT** be considered operationally portable unless another compatible service can resolve the identities involved.

### Rationale

A relationship cannot continue operationally when its participants cannot be resolved independently of the originating service.

### Source

- REM-05-024
- `design-notes/05-relationship-model.md`, Section 2

### Related Invariants

- CI-05
- AI-10

---

## REL-REL-023

### Title

Semantic Interpretation Required for Operational Portability

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement

A relationship **MUST NOT** be considered operationally portable unless another compatible service can continue interpreting the relationship's type and meaning.

### Rationale

Stable participant identifiers alone are insufficient if the receiving implementation cannot understand the connection represented between them.

### Source

- REM-05-025
- `design-notes/05-relationship-model.md`, Section 2

### Related Invariants

- AI-10

---

## REL-REL-024

### Title

Declarant Repository Placement

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship declaration **SHOULD** normally be stored in the repository controlled by the Relay Identity making that declaration.

### Rationale

Declarant-controlled placement aligns relationship state with the identity that authorised it while preserving the source model's allowance for authorised exceptions.

### Source

- REM-05-027
- `design-notes/05-relationship-model.md`, Section 3

### Related Invariants

- CI-02
- AI-01

---

## REL-REL-025

### Title

Declarant Repository Canonical Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The repository of the identity making a relationship declaration **MUST** serve as the canonical source of that identity's declaration unless the protocol defines an authorised equivalent repository arrangement.

### Rationale

Canonical authority over one identity's declaration must not be inferred from the target identity, an application or a derived graph service.

### Source

- REM-05-028
- `design-notes/05-relationship-model.md`, Section 3

### Related Invariants

- CI-02
- AI-01

---

## REL-REL-026

### Title

Unilateral Declaration Independence

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A unilateral relationship declaration **MUST** be capable of existing as a valid declaration without requiring duplication of that declaration as a matching record in the target identity's repository.

### Rationale

A directed declaration belongs to its declarant. Requiring target-side duplication would incorrectly turn unilateral relationship existence into reciprocal repository state.

### Source

- REM-05-029
- REM-05-030
- `design-notes/05-relationship-model.md`, Section 3

### Related Invariants

- AI-01
- AI-08

---

# 4. Consolidation Record

Part 1 performs only consolidations where the contributing REM entries express the same catalogue-level obligation or a necessary inseparable formulation of that obligation.

| Catalogue requirement | Consolidated REM-05 entries | Basis |
|---|---|---|
| REL-REL-001 | REM-05-001, REM-05-026 | The general structured-record definition and the explicit Relay Record representation describe one canonical representation requirement. |
| REL-REL-007 | REM-05-007, REM-05-022 | Both prohibit application dependence as the basis of relationship continuity; the latter states the anti-lock-in consequence of the former. |
| REL-REL-008 | REM-05-008, REM-05-014 | Both establish that an authorised application may be the interface through which a relationship is established. |
| REL-REL-026 | REM-05-029, REM-05-030 | Both establish that a unilateral declaration does not require a matching target-repository copy for validity. |

No other REM-05 entries in the covered range were merged merely because they concern the same topic. In particular, viewing and acting across applications remain separate; revocation and modification remain separate; identity resolution and semantic interpretation remain separate operational-portability conditions.

---

# 5. Traceability and Editorial QA

### Source-range verification

- Authoritative design source: `design-notes/05-relationship-model.md`, Sections 1–3.
- Verified extraction input: `REM-05-001` through `REM-05-030`.
- Section 4 begins a distinct structural-component topic and is intentionally reserved for the next catalogue part.

### Catalogue numbering verification

- First catalogue requirement: `REL-REL-001`.
- Final catalogue requirement: `REL-REL-026`.
- Catalogue identifiers are continuous and unique within Part 1.
- Part 2 must continue from `REL-REL-027`.

### Normative-strength verification

- `MUST`, `MUST NOT`, `SHOULD` and `MAY` strengths are inherited from the verified REM-05 requirements and their authoritative source.
- Consolidation does not strengthen a weaker source statement.
- The `SHOULD` qualification governing normal declarant-repository placement remains intact.
- Permitted application behaviour remains `MAY` and is not promoted into implementation obligations.

### Status verification

- The non-normative exclusions identified by `REM-05R-02` occur outside this part's covered range and therefore do not enter Part 1.
- Section 58 remains untouched and unresolved.
- Section 59 provisional decisions remain untouched and will retain explicit `PROVISIONAL v0.1` status when their range is reached.

### Traceability verification

Every catalogue requirement maps to one or more verified REM-05 identifiers and to the corresponding authoritative source section. Consolidated requirements retain all contributing REM identifiers rather than discarding duplicate source traces.

---

# Editorial Review Notes

Part 1 establishes the constitutional and architectural basis of the Relationship subsystem: relationships are structured Relay Records whose existence and meaning survive application and provider change; applications may facilitate and present relationships without owning them; identities retain control of their own declarations; and operational portability requires both stable participant resolution and continued semantic interpretation.

The bounded range of Sections 1–3 was selected because it forms a coherent foundational unit comparable in scale to established EA-05 catalogue parts while ending before Section 4 begins the detailed relationship-component model.

This part is ready for founder review and subsequent assembly into the eventual `EA-05-05 — Relationship Requirements Catalogue v1.0`.

<!-- Part 2 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 2 — Relationship Structure, Source and Target

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the structural components of a Relay Relationship and the protocol semantics governing relationship Source and Target.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-027`, following Part 1's coverage of relationship foundations, portability and canonical representation. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 4–6 and REM-05 requirements `REM-05-031` through `REM-05-064`.

It defines normative requirements governing:

- relationship component representation;
- schema-dependent component requirements;
- Source identification and semantics;
- correspondence between Source and repository authority;
- delegated application submission;
- separation of submitter and Source roles;
- Target identification and supported Target categories;
- stable Target references;
- avoidance of provider-local URLs and mutable Handles as sole permanent Target references.

Section 7 and later Relationship Type and direction semantics are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-027

### Title

Relationship Source Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support a Source component identifying the identity or record making the relationship declaration.

### Rationale

Every relationship claim requires an identifiable declarant. Combining the structural Source capability with its semantic definition ensures that Source is not treated as an uninterpreted field.

### Source

- REM-05-031
- REM-05-045
- `design-notes/05-relationship-model.md`, Sections 4 and 5

### Related Invariants

- CI-08

---

## REL-REL-028

### Title

Relationship Target Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support a Target component identifying the identity, record or recognised external entity to which the relationship declaration points.

### Rationale

A portable relationship requires a protocol-understandable object of the declaration rather than an application-local display value.

### Source

- REM-05-032
- REM-05-054
- `design-notes/05-relationship-model.md`, Sections 4 and 6

### Related Invariants

- CI-05
- CI-08

---

## REL-REL-029

### Title

Relationship Type Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support representation of the Relationship Type defining the semantic meaning of a connection.

### Rationale

Relationship Type allows compatible implementations to distinguish the meaning of different connections. Detailed Relationship Type schema requirements are defined in the next catalogue part.

### Source

- REM-05-033
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- CI-12

---

## REL-REL-030

### Title

Relationship Direction Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support representation of relationship Direction where relevant to the governing schema.

### Rationale

Direction permits schemas to distinguish directed, reciprocal and other direction-sensitive relationship semantics without requiring every relationship to use the component identically.

### Source

- REM-05-034
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- AI-08

---

## REL-REL-031

### Title

Relationship Status Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support representation of relationship Status where required by the governing schema.

### Rationale

Schema-defined lifecycle state must be representable for relationship types that distinguish pending, active, revoked, expired or other statuses.

### Source

- REM-05-035
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- AI-09

---

## REL-REL-032

### Title

Relationship Visibility Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support representation of relationship Visibility.

### Rationale

Relationship visibility is protocol state and must be distinguishable from application presentation or ownership.

### Source

- REM-05-036
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- AI-07

---

## REL-REL-033

### Title

Relationship Audience Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support representation of an Audience where relationship access requires audience-specific restriction.

### Rationale

Audience restrictions allow relationship access to be narrower than a broad visibility classification when the applicable schema or policy requires it.

### Source

- REM-05-037
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- AI-07

---

## REL-REL-034

### Title

Relationship Context Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support representation of Context where context is necessary to interpret a relationship accurately.

### Rationale

The same participants and Relationship Type may have materially different meanings in different projects, organisations or other contexts.

### Source

- REM-05-038
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- CI-08

---

## REL-REL-035

### Title

Relationship Provenance Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support representation of relationship Provenance.

### Rationale

Relationship claims must be attributable to their authorising and submission context so that authority and origin can be independently evaluated.

### Source

- REM-05-039
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- CI-08
- CI-10

---

## REL-REL-036

### Title

Relationship Validity Period Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support representation of a Validity Period where a relationship is time-bound.

### Rationale

Some relationship types are temporary or expire and therefore require protocol-level temporal validity without imposing a validity period on every relationship.

### Source

- REM-05-040
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- AI-09

---

## REL-REL-037

### Title

Relationship Reciprocal Reference Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support representation of a Reciprocal Reference where a relationship depends upon or is associated with another participant's independently authorised declaration.

### Rationale

Reciprocal references allow independently controlled relationship records to be associated without collapsing their separate authority or ownership.

### Source

- REM-05-041
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- AI-08

---

## REL-REL-038

### Title

Relationship Authority Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support representation of the Authority under which a relationship declaration or relationship-conveyed power exists.

### Rationale

Authority-bearing relationships require explicit protocol state distinguishing social meaning from delegated or otherwise consequential authority.

### Source

- REM-05-042
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- CI-06

---

## REL-REL-039

### Title

Relationship Conditions Component

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support representation of Conditions that limit or qualify a relationship where required by the governing schema.

### Rationale

Relationship semantics may be constrained by duration, context, evidence, permitted actions or other schema-defined conditions and must be able to express those constraints explicitly.

### Source

- REM-05-043
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- CI-06

---

## REL-REL-040

### Title

Schema-Dependent Relationship Components

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** require every Relationship Model component for every Relationship Type unless the governing schema requires that component.

### Rationale

The component model defines representational capability rather than a universal mandatory field set. Individual schemas determine which components are required, optional or inapplicable.

### Source

- REM-05-044
- `design-notes/05-relationship-model.md`, Section 4

### Related Invariants

- CI-12

---

## REL-REL-041

### Title

Relay Identity as Relationship Source

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support a Relay Identity as the Source of a relationship declaration.

### Rationale

Identity-authored declarations are the normal basis for social, organisational and authority-bearing relationship records.

### Source

- REM-05-046
- `design-notes/05-relationship-model.md`, Section 5

### Related Invariants

- CI-02

---

## REL-REL-042

### Title

Relay Record as Relationship Source

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support a Relay Record as the Source of a relationship declaration where the governing schema permits record-originated semantics.

### Rationale

The source model permits relationships to originate semantically from records while preserving the independently verifiable identity and repository authority behind those records.

### Source

- REM-05-047
- `design-notes/05-relationship-model.md`, Section 5

### Related Invariants

- CI-08

---

## REL-REL-043

### Title

Relationship Source Semantic Integrity

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

The Source **MUST** correspond to the declarant of the relationship statement defined by the governing schema.

### Rationale

Reversing Source and Target changes the meaning of a relationship claim and would therefore create a semantically different relationship.

### Source

- REM-05-048
- `design-notes/05-relationship-model.md`, Section 5

### Related Invariants

- CI-08

---

## REL-REL-044

### Title

Source and Repository Controller Correspondence

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Source **SHOULD** normally correspond to the Relay Identity controlling the repository in which the relationship record is stored.

### Rationale

Normal Source-to-controller correspondence makes declaration authority directly attributable while retaining the source model's allowance for authorised exceptions.

### Source

- REM-05-049
- `design-notes/05-relationship-model.md`, Section 5

### Related Invariants

- CI-02
- AI-01

---

## REL-REL-045

### Title

Validation of Source-Controller Exceptions

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

Where a relationship Source does not directly correspond to the repository-controlling Relay Identity, the implementation **MUST** be able to validate the authority and schema basis permitting that exception.

### Rationale

An exception to normal Source placement cannot be accepted merely because software submitted the record; it must remain grounded in valid protocol authority and semantics.

### Source

- REM-05-050
- `design-notes/05-relationship-model.md`, Section 5

### Related Invariants

- CI-06
- AI-01

---

## REL-REL-046

### Title

Delegated Relationship Submission

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** submit a relationship declaration on behalf of its Source only under valid delegated authority.

### Rationale

Applications may act as authorised submitters without thereby becoming the declarant or gaining independent authority over the relationship.

### Source

- REM-05-051
- `design-notes/05-relationship-model.md`, Section 5

### Related Invariants

- CI-06

---

## REL-REL-047

### Title

Relationship Submitter and Source Separation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application submitting a relationship declaration under delegated authority **MUST NOT** be treated as the relationship Source solely because it transmitted or submitted the operation.

### Rationale

Submission is an operational role. Relationship Source identifies the entity making the declaration and must remain distinct from the software acting on that entity's behalf.

### Source

- REM-05-052
- `design-notes/05-relationship-model.md`, Section 5

### Related Invariants

- CI-06
- AI-07

---

## REL-REL-048

### Title

Application Acting as Relationship Source

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** be the Source of a relationship only where it is intentionally represented and authorised as a Relay Identity rather than merely acting as software for another identity.

### Rationale

The exception preserves the distinction between an application as software and an entity that intentionally participates in Relay as an identity in its own right.

### Source

- REM-05-053
- `design-notes/05-relationship-model.md`, Section 5

### Related Invariants

- CI-06

---

## REL-REL-049

### Title

Relay Identity as Relationship Target

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support a Relay Identity as a valid Target.

### Rationale

Identity targets underpin direct social, trust, blocking, representation and other identity-to-identity relationships.

### Source

- REM-05-055
- `design-notes/05-relationship-model.md`, Section 6

### Related Invariants

- CI-01

---

## REL-REL-050

### Title

Relay Record as Relationship Target

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support a Relay Record as a valid Target.

### Rationale

Record targets allow relationships such as authorship, ownership or endorsement to refer to a stable protocol record rather than only to an identity.

### Source

- REM-05-056
- `design-notes/05-relationship-model.md`, Section 6

### Related Invariants

- CI-08

---

## REL-REL-051

### Title

Defined Group as Relationship Target

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support a defined group as a valid Target where that group is represented by a resolvable or schema-recognised identifier.

### Rationale

Group-target relationships require enough stable identity or schema recognition to remain interoperable beyond an application's local grouping model.

### Source

- REM-05-057
- `design-notes/05-relationship-model.md`, Section 6

### Related Invariants

- CI-05

---

## REL-REL-052

### Title

Organisation as Relationship Target

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support an organisation as a valid Target.

### Rationale

Organisational relationships such as membership, employment, collaboration and representation require organisations to be addressable as relationship targets.

### Source

- REM-05-058
- `design-notes/05-relationship-model.md`, Section 6

### Related Invariants

- CI-05

---

## REL-REL-053

### Title

Credential as Relationship Target

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support a credential as a valid Target.

### Rationale

Credential-target relationships allow schemas to represent connections involving a specific credential while retaining its independent identity and verification semantics.

### Source

- REM-05-059
- `design-notes/05-relationship-model.md`, Section 6

### Related Invariants

- CI-08

---

## REL-REL-054

### Title

Relay Application as Relationship Target

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support a Relay Application as a valid Target.

### Rationale

Applications may themselves be the objects of relationship claims such as trust, subject to stable application identification and the governing schema.

### Source

- REM-05-060
- `design-notes/05-relationship-model.md`, Section 6

### Related Invariants

- CI-05

---

## REL-REL-055

### Title

External Identifier as Relationship Target

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

The Relationship Model **MAY** represent a recognised external identifier as the Target where no suitable Relay Identity exists.

### Rationale

External identifiers permit staged interoperability without falsely treating an external reference as a Relay-native identity.

### Source

- REM-05-061
- `design-notes/05-relationship-model.md`, Section 6

### Related Invariants

- CI-12

---

## REL-REL-056

### Title

Stable Relay Target Identifier Preference

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A relationship Target **SHOULD** use a stable Relay identifier wherever one is available.

### Rationale

Stable identifiers improve portability, resolution and continuity across applications and Relay Providers.

### Source

- REM-05-062
- `design-notes/05-relationship-model.md`, Section 6

### Related Invariants

- CI-05

---

## REL-REL-057

### Title

Provider URL Is Not a Sole Permanent Target Reference

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

A relationship record **SHOULD NOT** use a temporary provider URL as its sole permanent Target reference.

### Rationale

Provider-local routing information may change during migration and therefore cannot reliably define the enduring Target of a portable relationship.

### Source

- REM-05-063
- `design-notes/05-relationship-model.md`, Section 6

### Related Invariants

- CI-03
- CI-05

---

## REL-REL-058

### Title

Visible Handle Is Not a Sole Permanent Target Reference

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

A relationship record **SHOULD NOT** use a mutable visible Handle as its sole permanent Target reference.

### Rationale

Handles may change, collide or be reassigned and therefore should not independently anchor the enduring identity of a relationship Target.

### Source

- REM-05-064
- `design-notes/05-relationship-model.md`, Section 6

### Related Invariants

- CI-05

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express the same independently testable protocol behaviour:

- `REM-05-031` and `REM-05-045` are consolidated into `REL-REL-027`, combining support for the Source component with the definition of what that component identifies.
- `REM-05-032` and `REM-05-054` are consolidated into `REL-REL-028`, combining support for the Target component with the definition of what that component identifies.

No other REM-05 entries in the covered range are consolidated. In particular, individual relationship components remain separate because support for each is independently testable; Source authority and delegation requirements remain separate because they govern distinct behaviours; and each Target category remains separate because support for one category does not demonstrate support for another.

All REM-05 requirements from `REM-05-031` through `REM-05-064` are represented exactly once in the catalogue mapping, either independently or through the two explicit consolidations above.

---

# 5. Editorial QA Record

## Scope verification

- Part 2 begins at `REM-05-031`, immediately after Part 1's final covered requirement `REM-05-030`.
- Coverage ends at `REM-05-064`, the end of source Section 6.
- Section 7 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 4–6.

## Numbering verification

- First catalogue requirement: `REL-REL-027`.
- Final catalogue requirement: `REL-REL-058`.
- Catalogue numbering continues directly from Part 1's `REL-REL-026`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- `SHOULD`, `SHOULD NOT` and `MAY` requirements have not been silently promoted to `MUST`.
- Illustrative examples have not been promoted into additional catalogue requirements.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. The catalogue rules remain binding for later parts:

- `REM-05-291` through `REM-05-295` must remain outside ordinary normative catalogue treatment;
- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part establishes the common structural vocabulary needed by all later Relationship requirements. It preserves the distinction between declarant, submitter and repository authority; defines the Target categories the model must be capable of addressing; and anchors portable Target references in stable protocol identifiers rather than provider-local URLs or mutable Handles.

The next catalogue part should begin with `REM-05-065` / source Section 7 and continue catalogue numbering from `REL-REL-059`.

<!-- Part 3 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 3 — Relationship Types, Direction and Independent Authorisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the schema semantics of Relationship Types, the supported direction models, and the authorisation boundaries governing unilateral and reciprocal relationships.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-059`, following Parts 1–2's coverage of relationship foundations, canonical representation, structural components, Source and Target semantics. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 7–10 and REM-05 requirements `REM-05-065` through `REM-05-096`.

It defines normative requirements governing:

- Relationship Type identification and schema definition;
- schema declaration of direction, reciprocity, approval, visibility, expiration, authority, evidence and revocation semantics;
- directed, reciprocal, mutually interpreted and authority-bearing relationships;
- unilateral relationship authorisation and presentation;
- reciprocal relationship independent authorisation;
- linked reciprocal records and reciprocal references;
- independent record and repository authority between participants.

Section 11 and later relationship status and lifecycle semantics are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-059

### Title

Relationship Type Identification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every relationship record **MUST** identify a Relationship Type that defines the semantic meaning of the connection.

### Rationale

A portable relationship cannot be interpreted consistently if its semantic type is only implicit in an originating application's behaviour or presentation.

### Source

- REM-05-065
- `design-notes/05-relationship-model.md`, Section 7

### Related Invariants

- CI-08
- CI-12

---

## REL-REL-060

### Title

Relationship Type Schema Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Each Relationship Type **MUST** be defined by an identifiable relationship schema.

### Rationale

Schema-defined semantics allow compatible implementations to validate and interpret a Relationship Type independently of the application that created or displayed it.

### Source

- REM-05-066
- `design-notes/05-relationship-model.md`, Section 7

### Related Invariants

- CI-12

---

## REL-REL-061

### Title

Schema Direction Specification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship schema **SHOULD** specify the direction semantics of its Relationship Type.

### Rationale

Direction affects authorisation, reciprocity, validation and presentation and should therefore be interpretable from the schema rather than inferred from application behaviour.

### Source

- REM-05-067
- `design-notes/05-relationship-model.md`, Section 7

### Related Invariants

- AI-08

---

## REL-REL-062

### Title

Schema Reciprocity Specification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship schema **SHOULD** specify whether independent reciprocal authorisation is required.

### Rationale

Explicit reciprocity semantics prevent a unilateral declaration from being interpreted as mutual consent.

### Source

- REM-05-068
- `design-notes/05-relationship-model.md`, Section 7

### Related Invariants

- AI-08

---

## REL-REL-063

### Title

Schema Approval Specification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship schema **SHOULD** specify whether approval by the Target or another authority is required before the relationship becomes active.

### Rationale

Approval is a distinct lifecycle condition from reciprocity and must be expressible for relationships requiring acceptance, verification or another authorising act.

### Source

- REM-05-069
- `design-notes/05-relationship-model.md`, Section 7

### Related Invariants

- AI-08
- AI-09

---

## REL-REL-064

### Title

Schema Public-Visibility Specification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship schema **SHOULD** specify whether conforming relationships may be publicly visible.

### Rationale

Public visibility must be constrained by protocol-understandable relationship semantics rather than left entirely to application presentation.

### Source

- REM-05-070
- `design-notes/05-relationship-model.md`, Section 7

### Related Invariants

- AI-07

---

## REL-REL-065

### Title

Schema Expiration Specification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship schema **SHOULD** specify whether conforming relationships may expire.

### Rationale

Schemas for time-bound relationships need to make expiration an interoperable lifecycle property rather than an application-local assumption.

### Source

- REM-05-071
- `design-notes/05-relationship-model.md`, Section 7

### Related Invariants

- AI-09

---

## REL-REL-066

### Title

Schema Authority-Conveyance Specification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship schema **SHOULD** specify whether its Relationship Type conveys any authority.

### Rationale

Authority must not be inferred from ordinary social or organisational labels. The schema should make any authority-bearing semantics explicit.

### Source

- REM-05-072
- `design-notes/05-relationship-model.md`, Section 7

### Related Invariants

- CI-06

---

## REL-REL-067

### Title

Schema Evidence Requirement Specification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship schema **SHOULD** specify whether evidence or credentials are required to establish or validate the relationship.

### Rationale

Higher-assurance relationships may require evidence beyond self-declaration, and compatible implementations need to know when such evidence is required.

### Source

- REM-05-073
- `design-notes/05-relationship-model.md`, Section 7

### Related Invariants

- CI-06
- CI-10

---

## REL-REL-068

### Title

Schema Revocation Specification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship schema **SHOULD** specify how a conforming relationship may be revoked or ended.

### Rationale

Portable lifecycle semantics require implementations to understand how a relationship ceases to be operational and which authority may produce that change.

### Source

- REM-05-074
- `design-notes/05-relationship-model.md`, Section 7

### Related Invariants

- AI-09

---

## REL-REL-069

### Title

Relationship Direction Support

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support explicit representation or schema-defined interpretation of relationship direction.

### Rationale

Directed, reciprocal and mutually interpreted relationships have different authorisation and presentation consequences and therefore require protocol-understandable direction semantics.

### Source

- REM-05-075
- `design-notes/05-relationship-model.md`, Section 8

### Related Invariants

- AI-08

---

## REL-REL-070

### Title

Directed Relationship Semantics

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

A directed relationship **MUST** represent a declaration made by one Source concerning a Target.

### Rationale

Direction identifies who makes the declaration and prevents the Target from being treated as a co-author merely because it is named by the relationship.

### Source

- REM-05-076
- `design-notes/05-relationship-model.md`, Section 8

### Related Invariants

- CI-08

---

## REL-REL-071

### Title

Directed Relationship Independence from Matching Declarations

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement

A directed relationship **MUST NOT** require a matching declaration from the Target unless the applicable schema separately requires approval or reciprocity.

### Rationale

Directed relationships such as follows and blocks must be capable of representing one identity's independently authorised declaration without manufacturing a reciprocal dependency.

### Source

- REM-05-077
- `design-notes/05-relationship-model.md`, Section 8

### Related Invariants

- AI-08

---

## REL-REL-072

### Title

Reciprocal Relationship Independent Confirmation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A reciprocal relationship **MUST** be based on separate confirmation by each participating identity whose agreement is represented.

### Rationale

Reciprocity represents mutual agreement and therefore cannot be established through one participant's authority alone.

### Source

- REM-05-078
- `design-notes/05-relationship-model.md`, Section 8

### Related Invariants

- CI-02
- AI-08

---

## REL-REL-073

### Title

Mutual Presentation of Matching Directed Declarations

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** present two compatible matching directed declarations as one mutual relationship.

### Rationale

Applications may provide a convenient mutual view without converting the underlying independently authorised declarations into a single jointly controlled record.

### Source

- REM-05-079
- `design-notes/05-relationship-model.md`, Section 8

### Related Invariants

- AI-07
- AI-08

---

## REL-REL-074

### Title

Independent Authority Beneath Mutual Presentation

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Where matching directed declarations are presented as a mutual relationship, the underlying records **SHOULD** continue to identify each identity's independent authorisation.

### Rationale

A derived mutual view must not obscure which participant authorised each side or prevent implementations from evaluating each declaration independently.

### Source

- REM-05-080
- `design-notes/05-relationship-model.md`, Section 8

### Related Invariants

- CI-02
- AI-08

---

## REL-REL-075

### Title

Authority-Bearing Relationship Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Relationship Model **MAY** support Relationship Types that convey limited authority.

### Rationale

Some relationships may represent constrained authority such as representation or administration, but authority-bearing semantics are not inherent in every relationship.

### Source

- REM-05-081
- `design-notes/05-relationship-model.md`, Section 8

### Related Invariants

- CI-06

---

## REL-REL-076

### Title

Authority-Bearing Relationship Scope

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Any authority conveyed by a relationship **MUST** be limited to the scope defined by the applicable schema, relationship record and supporting authorisation.

### Rationale

The existence of an authority-bearing relationship cannot safely imply unrestricted identity, repository or administrative authority.

### Source

- REM-05-082
- `design-notes/05-relationship-model.md`, Section 8

### Related Invariants

- CI-06

---

## REL-REL-077

### Title

Authority-Bearing Relationship Validation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Authority-bearing relationships **MUST** undergo stricter validation than ordinary social relationship declarations.

### Rationale

Relationships capable of conveying operational authority create greater security consequences than ordinary social declarations and therefore require correspondingly stronger assurance.

### Source

- REM-05-083
- `design-notes/05-relationship-model.md`, Section 8

### Related Invariants

- CI-06
- CI-10

---

## REL-REL-078

### Title

Unilateral Relationship Source Authorisation

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

A unilateral relationship **MUST** require authorisation from its Source identity and **MUST NOT** require Target approval for the Source's declaration to exist unless the governing schema explicitly adds an approval condition.

### Rationale

Unilateral relationships represent the Source's independently authorised declaration. Target notification or separate Target rights must not be converted into an implicit consent requirement.

### Source

- REM-05-084
- REM-05-086
- `design-notes/05-relationship-model.md`, Section 9

### Related Invariants

- CI-02
- AI-08

---

## REL-REL-079

### Title

Unilateral Relationship Target Notification

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An implementation **MAY** notify the Target that a unilateral relationship declaration has been made, subject to applicable visibility and privacy rules.

### Rationale

Notification may be useful to an affected Target but does not transform the Source's unilateral declaration into a reciprocal or approved relationship.

### Source

- REM-05-085
- `design-notes/05-relationship-model.md`, Section 9

### Related Invariants

- AI-07

---

## REL-REL-080

### Title

No False Representation of Target Agreement

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application or provider **MUST NOT** present a unilateral relationship as though the Target authorised, accepted, confirmed or endorsed it.

### Rationale

Presentation must preserve the distinction between a Source's declaration and mutual consent.

### Source

- REM-05-087
- `design-notes/05-relationship-model.md`, Section 9

### Related Invariants

- AI-07
- AI-08

---

## REL-REL-081

### Title

Unilateral Judgement Does Not Imply Target Verification

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Source's unilateral judgement about a Target **MUST NOT** be interpreted as verification, acceptance or endorsement by that Target.

### Rationale

Trust, endorsement and similar unilateral assertions describe the Source's position and cannot manufacture a claim about the Target's own authority or agreement.

### Source

- REM-05-088
- `design-notes/05-relationship-model.md`, Section 9

### Related Invariants

- AI-08

---

## REL-REL-082

### Title

Reciprocal Relationship Participant Authorisation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A reciprocal relationship **MUST** require independent authorisation from every participating identity whose agreement is represented.

### Rationale

No participant may manufacture another participant's side of a reciprocal relationship.

### Source

- REM-05-089
- `design-notes/05-relationship-model.md`, Section 10

### Related Invariants

- CI-02
- AI-08

---

## REL-REL-083

### Title

Reciprocal Proposal and Acceptance Workflow

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The Relationship Model **SHOULD** support proposal and acceptance workflows for reciprocal Relationship Types that require staged confirmation.

### Rationale

Some reciprocal relationships require one participant to propose and another to accept before mutual state can be presented as active.

### Source

- REM-05-090
- `design-notes/05-relationship-model.md`, Section 10

### Related Invariants

- AI-09

---

## REL-REL-084

### Title

Linked Reciprocal Record Representation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A reciprocal relationship **MAY** be represented through separate linked relationship records controlled by the participating identities.

### Rationale

Linked records permit reciprocal semantics while preserving each participant's independent declaration and repository authority.

### Source

- REM-05-091
- `design-notes/05-relationship-model.md`, Section 10

### Related Invariants

- CI-02
- AI-08

---

## REL-REL-085

### Title

Reciprocal Record Source Identification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Each record participating in a reciprocal relationship **MUST** identify the identity authorising that record as its own Source.

### Rationale

Each side of a reciprocal relationship remains an independently attributable declaration even where applications present the records as a mutual connection.

### Source

- REM-05-092
- `design-notes/05-relationship-model.md`, Section 10

### Related Invariants

- CI-08
- AI-08

---

## REL-REL-086

### Title

Reciprocal Record Reference

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A reciprocal relationship record **MAY** include a stable reference to the corresponding record authorised by another participant.

### Rationale

A stable reciprocal reference permits independently controlled records to be associated without requiring shared ownership or a single canonical mutual record.

### Source

- REM-05-093
- `design-notes/05-relationship-model.md`, Section 10

### Related Invariants

- CI-05
- AI-08

---

## REL-REL-087

### Title

Reciprocal Reference Does Not Replace Authorisation Validation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A reciprocal-record reference **MUST NOT** be treated as a substitute for validating the independent authorisation and current state of the referenced record.

### Rationale

A reference identifies another record but cannot itself prove that the other participant authorised that record or that its current state still supports a mutual interpretation.

### Source

- REM-05-094
- `design-notes/05-relationship-model.md`, Section 10

### Related Invariants

- CI-06
- AI-08

---

## REL-REL-088

### Title

Independent Control of Reciprocal Declarations

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A participant in a reciprocal relationship **MUST NOT** be able to modify, revoke or otherwise control another participant's relationship declaration solely by controlling its own record.

### Rationale

Reciprocity does not merge participant authority. Each participant retains independent control over the declaration it authorised.

### Source

- REM-05-095
- `design-notes/05-relationship-model.md`, Section 10

### Related Invariants

- CI-02
- AI-08

---

## REL-REL-089

### Title

Independent Repository Authority for Reciprocal Records

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Each reciprocal relationship record **MUST** remain under the authority of the repository and identity that authorised that record.

### Rationale

Linking reciprocal records does not merge repository control or create shared ownership of either participant's declaration.

### Source

- REM-05-096
- `design-notes/05-relationship-model.md`, Section 10

### Related Invariants

- CI-02
- AI-01
- AI-08

---

# 4. Consolidation and Traceability Record

This part performs one genuine consolidation:

- `REM-05-084` and `REM-05-086` are consolidated into `REL-REL-078`. Both extract the same Section 9 authorisation boundary: a unilateral relationship requires the Source's authorisation while Target approval is not required for the Source's declaration to exist. The schema-qualified exception is retained.

No other REM-05 entries in the covered range are consolidated. In particular:

- Relationship Type identification and schema definition remain separate because a record identifying a type does not establish that the type has an independently interpretable schema.
- The eight schema-definition recommendations remain separate because each governs a distinct independently reviewable semantic dimension.
- General direction support remains separate from the semantics of directed, reciprocal, mutually interpreted and authority-bearing relationships.
- Independent reciprocal authorisation, linked-record representation, reciprocal references, reference validation, participant control and repository authority remain separate because each imposes a distinct protocol behaviour or authority boundary.

All REM-05 requirements from `REM-05-065` through `REM-05-096` are represented exactly once in the catalogue mapping, either independently or through the explicit consolidation above.

---

# 5. Editorial QA Record

## Scope verification

- Part 3 begins at `REM-05-065`, immediately after Part 2's final covered requirement `REM-05-064`.
- Coverage ends at `REM-05-096`, the end of source Section 10.
- Section 11 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 7–10.

## Numbering verification

- First catalogue requirement: `REL-REL-059`.
- Final catalogue requirement: `REL-REL-089`.
- Catalogue numbering continues directly from Part 2's `REL-REL-058`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- The single consolidated catalogue requirement retains both contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Section 7's schema guidance remains `SHOULD` rather than being promoted to mandatory schema requirements.
- Permitted behaviours and representations remain `MAY` where the verified extraction is permissive.
- Examples clarify semantics but do not create new relationship types, fields or mandatory serialisation syntax.

## Semantic-boundary verification

- Directed relationships remain distinguishable from reciprocal relationships.
- A derived mutual presentation does not replace the independently authorised underlying records.
- Authority-bearing relationships remain limited in scope and subject to stricter validation.
- Unilateral relationships remain Source-authorised and are not represented as Target consent.
- Reciprocal relationships preserve independent participant authorisation and independent record control.
- Reciprocal references do not become substitutes for validating the referenced declaration.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. The catalogue rules remain binding for later parts:

- `REM-05-291` through `REM-05-295` must remain outside ordinary normative catalogue treatment;
- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part establishes the schema and authorisation semantics necessary to distinguish different kinds of relationships without collapsing them into a single social-graph concept. Relationship Type meaning remains schema-defined; direction and reciprocity remain explicit; unilateral declarations remain independent of Target consent; and reciprocal relationships preserve separate authority for every participant.

The next catalogue part should begin with `REM-05-097` / source Section 11 and continue catalogue numbering from `REL-REL-090`.

<!-- Part 4 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 4 — Relationship Status, Lifecycle and Ownership

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing relationship status, lifecycle transitions and declarant control.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-090`, following Part 3's coverage of Relationship Type, direction, unilateral relationships and reciprocal relationships. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 11–13 and REM-05 requirements `REM-05-097` through `REM-05-131`.

It defines normative requirements governing:

- schema-governed relationship status;
- optional status states and activation patterns;
- evidence-dependent relationship validation;
- schema-defined lifecycle stages;
- proposal, acceptance and activation semantics;
- authorised relationship modification;
- suspension, termination, expiration and dispute semantics;
- verifiable relationship history;
- declarant control of relationship records;
- independent control of reciprocal declarations;
- protection against silent rewriting or deletion;
- self-revocation and historical-record control.

Section 14 relationship continuity and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-090

### Title

Schema-Governed Relationship Status

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A relationship schema **MUST** define or constrain the statuses permitted for records of that Relationship Type.

### Rationale

Relationship state is schema-dependent. A universal closed state machine would incorrectly impose lifecycle semantics on relationship types that do not require them.

### Source

- REM-05-097
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-091

### Title

Proposed Relationship Status

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** support a `proposed` status for a declaration that has been initiated but is not yet accepted or operational.

### Rationale

Proposal-based relationship types may need to distinguish an initiated declaration from an accepted or active relationship.

### Source

- REM-05-098
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-092

### Title

Pending Relationship Status

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** support a `pending` status where further approval, evidence or validation is required before activation.

### Rationale

Pending state permits a schema to represent incomplete authorisation or validation without falsely treating the relationship as active.

### Source

- REM-05-099
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-093

### Title

Active Relationship Status

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** support an `active` status to identify a relationship that is currently operational under that schema.

### Rationale

An explicit active state can distinguish operational relationships from proposed, pending, suspended or ended declarations without implying authority or reciprocity beyond the schema.

### Source

- REM-05-100
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-094

### Title

Declined Relationship Status

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** support a `declined` status where a required participant refuses a proposed or pending relationship.

### Rationale

A declined state records a workflow outcome without representing the relationship as active.

### Source

- REM-05-101
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-095

### Title

Ended Relationship Status

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** support an `ended` status for a relationship that was previously operational but has been terminated.

### Rationale

An ended state permits termination to be represented without necessarily erasing historical evidence of the prior relationship.

### Source

- REM-05-102
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-096

### Title

Revoked Relationship Status

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** support a `revoked` status where the authority underlying a declaration has been withdrawn.

### Rationale

Revocation must be distinguishable from ordinary termination where the schema treats withdrawal of authority as a separate lifecycle event.

### Source

- REM-05-103
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-097

### Title

Expired Relationship Status

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** support an `expired` status where the relationship ceases automatically at the end of a defined validity period.

### Rationale

Time-bound relationships require a state that can distinguish automatic expiry from manual termination or revocation.

### Source

- REM-05-104
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-098

### Title

Disputed Relationship Status

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** support a `disputed` status where a participant challenges an asserted or externally supported relationship.

### Rationale

Dispute state permits the challenge to be represented without itself deciding whether the original assertion is true or false.

### Source

- REM-05-105
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-099

### Title

Suspended Relationship Status

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** support a `suspended` status where the relationship temporarily stops producing effects without being permanently ended.

### Rationale

Suspension permits temporary interruption while retaining the distinction between current inactivity and permanent termination.

### Source

- REM-05-106
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-100

### Title

Direct Activation for Simple Relationships

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A schema for a simple unilateral relationship **MAY** permit creation directly in the active state without proposal or pending stages.

### Rationale

Simple relationships such as follows need not inherit approval-oriented lifecycle complexity where the governing schema does not require it.

### Source

- REM-05-107
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-101

### Title

Multi-Stage Collaboration Activation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A collaboration schema **MAY** require a staged transition from `proposed` to `pending` to `active`.

### Rationale

Reciprocal or approval-based relationships may require multiple lifecycle stages before becoming operational.

### Source

- REM-05-108
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- AI-09

---

## REL-REL-102

### Title

Credential-Based Relationship Validation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A schema for a verified employment or similarly evidence-dependent relationship **MAY** require an external credential rather than accepting an unsupported self-declaration.

### Rationale

Evidence-dependent relationship types must be able to distinguish an unsupported claim from a relationship whose required evidence has been supplied.

### Source

- REM-05-109
- `design-notes/05-relationship-model.md`, Section 11

### Related Invariants

- CI-10

---

## REL-REL-103

### Title

Schema-Defined Relationship Lifecycle

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** define a lifecycle containing one or more proposal, acceptance, activation, modification, suspension, termination, expiration and dispute stages.

### Rationale

The Relationship Model supplies lifecycle capabilities without requiring every Relationship Type to implement every stage.

### Source

- REM-05-110
- `design-notes/05-relationship-model.md`, Section 12

### Related Invariants

- AI-09

---

## REL-REL-104

### Title

Proposal-Stage Semantics

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

Where a proposal stage exists, it **MUST** represent one identity proposing a reciprocal or approval-based relationship.

### Rationale

Proposal must remain semantically distinct from acceptance or activation.

### Source

- REM-05-111
- `design-notes/05-relationship-model.md`, Section 12

### Related Invariants

- AI-08
- AI-09

---

## REL-REL-105

### Title

Acceptance-Stage Semantics

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

Where an acceptance stage exists, it **MUST** represent the Target independently authorising its side of the relationship.

### Rationale

Acceptance cannot be manufactured by the proposing identity because reciprocal authority remains independently controlled.

### Source

- REM-05-112
- `design-notes/05-relationship-model.md`, Section 12

### Related Invariants

- AI-08
- AI-09

---

## REL-REL-106

### Title

Activation-Stage Semantics

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

Where an activation stage exists, it **MUST** identify the point at which the relationship becomes operational under the applicable schema.

### Rationale

Implementations need a schema-defined boundary between pre-operational workflow state and a relationship whose defined effects are active.

### Source

- REM-05-113
- `design-notes/05-relationship-model.md`, Section 12

### Related Invariants

- AI-09

---

## REL-REL-107

### Title

Relationship Modification Support

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship lifecycle **MAY** support authorised modification of relationship context, visibility, role or conditions where permitted by the governing schema and authority model.

### Rationale

Section 12 defines modification as a lifecycle capability and identifies four forms of change. They share the same underlying permission: authorised schema-governed modification of an existing relationship declaration.

### Source

- REM-05-114
- REM-05-115
- REM-05-116
- REM-05-117
- REM-05-118
- `design-notes/05-relationship-model.md`, Section 12

### Related Invariants

- CI-06
- AI-09

---

## REL-REL-108

### Title

Suspension-Stage Semantics

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

Where suspension is supported, a suspended relationship **MUST** temporarily stop producing its schema-defined effects without being represented as permanently ended.

### Rationale

Suspension is temporary interruption, not termination, and the protocol representation must preserve that distinction.

### Source

- REM-05-119
- `design-notes/05-relationship-model.md`, Section 12

### Related Invariants

- AI-09

---

## REL-REL-109

### Title

Termination-Stage Semantics

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

Where termination is supported, the lifecycle **MUST** allow one or both authorised parties to end the relationship according to the schema's control rules.

### Rationale

Termination must respect the independent authority each participant holds over its own declaration rather than creating undeclared cross-party control.

### Source

- REM-05-120
- `design-notes/05-relationship-model.md`, Section 12

### Related Invariants

- CI-06
- AI-08
- AI-09

---

## REL-REL-110

### Title

Expiration-Stage Semantics

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

Where expiration is supported, the relationship **MUST** end automatically at the defined expiration time.

### Rationale

A defined expiry time must have operational meaning rather than functioning only as descriptive metadata.

### Source

- REM-05-121
- `design-notes/05-relationship-model.md`, Section 12

### Related Invariants

- AI-09

---

## REL-REL-111

### Title

Dispute-Stage Semantics

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

Where dispute handling is supported, the lifecycle **MUST** allow a party to challenge an externally issued or asserted relationship.

### Rationale

A dispute mechanism must preserve the distinction between the original assertion and the challenging party's response rather than allowing one to overwrite the other.

### Source

- REM-05-122
- `design-notes/05-relationship-model.md`, Section 12

### Related Invariants

- CI-10
- AI-09

---

## REL-REL-112

### Title

Verifiable Relationship History

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Where required by the relationship schema, relationship lifecycle history **SHOULD** remain verifiable.

### Rationale

Verifiable history permits later confirmation of lifecycle state, responsible authority and relevant supporting records where the schema requires historical evidence.

### Source

- REM-05-123
- `design-notes/05-relationship-model.md`, Section 12

### Related Invariants

- CI-10

---

## REL-REL-113

### Title

Declarant Control of Relationship Records

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Each Relay Identity **MUST** retain independent control over its own relationship declaration, including its record in a reciprocal or mutual relationship.

### Rationale

The relationship model distributes authority across the participating identities. Mutuality does not create a shared record that one participant can control on behalf of another.

### Source

- REM-05-124
- REM-05-125
- REM-05-126
- `design-notes/05-relationship-model.md`, Section 13

### Related Invariants

- CI-02
- AI-08

---

## REL-REL-114

### Title

No Silent Rewriting of Another Declaration

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A relationship participant **MUST NOT** silently rewrite another participant's independently controlled relationship declaration.

### Rationale

Independent authority over relationship declarations would be defeated if another participant could rewrite the authoritative record without valid authority.

### Source

- REM-05-127
- `design-notes/05-relationship-model.md`, Section 13

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-115

### Title

No Silent Deletion of Another Declaration

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A relationship participant **MUST NOT** silently delete another participant's independently controlled relationship declaration.

### Rationale

Ending one participant's involvement does not grant authority to erase the other participant's independently controlled declaration or history.

### Source

- REM-05-128
- `design-notes/05-relationship-model.md`, Section 13

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-116

### Title

Self-Revocation of Relationship Participation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A participant **MAY** revoke or end its own active participation in a relationship where permitted by the governing schema.

### Rationale

Participant autonomy requires an identity to be able to control its own declaration without acquiring authority over another participant's declaration.

### Source

- REM-05-129
- `design-notes/05-relationship-model.md`, Section 13

### Related Invariants

- CI-02
- AI-08

---

## REL-REL-117

### Title

Reciprocal State After Participant Exit

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A participant's relationship record **MAY** reflect that a reciprocal relationship is no longer active after another participant ends its side, while preserving attribution to the independently controlled declarations.

### Rationale

A remaining participant must be able to represent loss of reciprocity without pretending to control or rewrite the declaration that caused that loss.

### Source

- REM-05-130
- `design-notes/05-relationship-model.md`, Section 13

### Related Invariants

- AI-08
- AI-09

---

## REL-REL-118

### Title

Historical Relationship Record Control

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A participant **MUST** retain control over its own historical relationship record after a reciprocal relationship ceases to be active.

### Rationale

Termination of reciprocity must not transfer or erase either participant's control over its own historical declaration.

### Source

- REM-05-131
- `design-notes/05-relationship-model.md`, Section 13

### Related Invariants

- CI-02
- CI-10

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express the same independently testable protocol behaviour:

- `REM-05-114` through `REM-05-118` are consolidated into `REL-REL-107`. Section 12 defines modification as a single optional lifecycle capability whose listed forms are changes to context, visibility, role or conditions. The consolidated catalogue requirement preserves all four permitted modification dimensions and their schema/authority qualification without manufacturing four independent conformance obligations.
- `REM-05-124`, `REM-05-125` and `REM-05-126` are consolidated into `REL-REL-113`. The Section 13 Alice/Bob statements instantiate the same general rule already stated by the source: each identity controls its own declaration. Independent control in a reciprocal relationship is therefore preserved as one constitutional requirement with all contributing extraction identifiers retained.

No other REM-05 entries in the covered range are consolidated. Individual status states remain separate because support for one state does not imply support for another; lifecycle-stage semantics remain independently testable; rewriting and deletion remain distinct prohibited operations; and self-revocation, reciprocal-state reflection and historical-record control govern different behaviours.

All REM-05 requirements from `REM-05-097` through `REM-05-131` are represented exactly once in the catalogue mapping, either independently or through the two explicit consolidations above.

---

# 5. Editorial QA Record

## Scope verification

- Part 4 begins at `REM-05-097`, immediately after Part 3's final covered requirement `REM-05-096`.
- Coverage ends at `REM-05-131`, the end of source Section 13.
- Section 14 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 11–13.

## Numbering verification

- First catalogue requirement: `REL-REL-090`.
- Final catalogue requirement: `REL-REL-118`.
- Catalogue numbering continues directly from Part 3's `REL-REL-089`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Optional source examples remain `MAY` capabilities rather than mandatory universal states.
- `SHOULD` history verifiability has not been promoted to `MUST`.
- Illustrative Alice/Bob ownership wording is generalised only to the rule explicitly stated by Section 13 and does not create additional authority semantics.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. The catalogue rules remain binding for later parts:

- `REM-05-291` through `REM-05-295` must remain outside ordinary normative catalogue treatment;
- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part establishes the schema-governed state and lifecycle framework for Relationship records while preserving independent declarant control. It deliberately avoids turning the source's example status list into a mandatory universal state machine and preserves the distinction between lifecycle coordination and cross-party record authority.

The next catalogue part should begin with `REM-05-132` / source Section 14 and continue catalogue numbering from `REL-REL-119`.

<!-- Part 5 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 5 — Relationship Continuity and Follows

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing operational relationship portability and the semantics and limitations of follow relationships.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-119`, following Part 4's coverage of relationship status, lifecycle and ownership. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 14–15 and REM-05 requirements `REM-05-132` through `REM-05-151`.

It defines normative requirements governing:

- stable identity and Record URI continuity;
- compatible schema understanding;
- source and Target continuity across provider migration;
- discovery of current repositories;
- application replacement without relationship recreation;
- follow direction and public-activity semantics;
- follow use as a receipt, discovery and prioritisation signal;
- limitations on access, messaging, endorsement, friendship, authority and reciprocity;
- use of follow records as one feed-construction input.

Section 16 subscriptions and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-119

### Title

Stable Relay Identity for Relationship Portability

**Level:** Constitutional

**Normative Keyword:** **REQUIRES**

### Statement

Operational relationship portability **REQUIRES** each participating Relay Identity to retain a stable Relay Identifier.

### Rationale

Relationships cannot remain portable if participant identity changes merely because an application or provider changes. Stable Relay Identifiers anchor the relationship independently of mutable handles or provider-local usernames.

### Source

- REM-05-132
- `design-notes/05-relationship-model.md`, Section 14

### Related Invariants

- CI-01
- CI-05

---

## REL-REL-120

### Title

Stable Relationship Record URI

**Level:** Constitutional

**Normative Keyword:** **REQUIRES**

### Statement

Operational relationship portability **REQUIRES** the relevant relationship records to preserve stable Record URIs.

### Rationale

The logical declaration must remain addressable across application replacement and repository migration rather than becoming a new relationship solely because infrastructure changed.

### Source

- REM-05-133
- `design-notes/05-relationship-model.md`, Section 14

### Related Invariants

- CI-03
- CI-08

---

## REL-REL-121

### Title

Compatible Relationship Schema Understanding

**Level:** Architectural

**Normative Keyword:** **REQUIRES**

### Statement

Operational relationship portability **REQUIRES** compatible applications to understand the applicable relationship schema sufficiently to interpret the connection.

### Rationale

Stable identifiers alone do not provide semantic interoperability. A compatible application must understand enough of the governing schema to interpret the relationship it is reading.

### Source

- REM-05-134
- `design-notes/05-relationship-model.md`, Section 14

### Related Invariants

- CI-12

---

## REL-REL-122

### Title

Provider Migration Preserves Relationship Source

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Changing Relay Provider **MUST NOT** alter the Source identity of a relationship declaration solely because the provider changed.

### Rationale

Provider migration is an infrastructure event. It must not change who made the relationship declaration.

### Source

- REM-05-135
- REM-05-139
- `design-notes/05-relationship-model.md`, Section 14

### Related Invariants

- CI-01
- CI-03

---

## REL-REL-123

### Title

Provider Migration Preserves Relationship Target

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Changing Relay Provider **MUST NOT** alter the Target identity or Target reference of a relationship declaration solely because the provider changed.

### Rationale

Migration of repository infrastructure must not silently become a semantic change to the object of the relationship.

### Source

- REM-05-136
- REM-05-140
- `design-notes/05-relationship-model.md`, Section 14

### Related Invariants

- CI-03
- CI-05

---

## REL-REL-124

### Title

Current Repository Discovery for Portable Relationships

**Level:** Architectural

**Normative Keyword:** **REQUIRES**

### Statement

Operational relationship portability **REQUIRES** applications to be able to discover the current repositories associated with the identities or records involved.

### Rationale

Stable identifiers remain operational after migration only if compatible applications can resolve them to the repositories that currently hold the relevant authoritative records.

### Source

- REM-05-137
- `design-notes/05-relationship-model.md`, Section 14

### Related Invariants

- CI-03
- CI-05

---

## REL-REL-125

### Title

Application Replacement Without Relationship Recreation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Replacing one compatible application with another **MUST NOT** require recreation of the underlying relationship record solely because the application changed.

### Rationale

Relationship state belongs to the participating identities and repositories rather than to the application that happens to present or operate on it.

### Source

- REM-05-138
- `design-notes/05-relationship-model.md`, Section 14

### Related Invariants

- CI-04
- AI-07

---

## REL-REL-126

### Title

Follow as Directed Declaration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A follow relationship **MUST** be represented as a directed declaration from a Source to a Target.

### Rationale

A follow is unilateral: its existence depends on the Source declaration and does not require a matching declaration by the Target.

### Source

- REM-05-141
- `design-notes/05-relationship-model.md`, Section 15

### Related Invariants

- AI-08

---

## REL-REL-127

### Title

Follow as Public-Activity Interest Signal

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A follow **MAY** indicate that the Source wishes to receive, discover or prioritise public activity from the Target.

### Rationale

Section 15 defines these three purposes as aspects of the same follow declaration. The relationship supplies an interest signal without prescribing guaranteed delivery, discovery or a universal ranking algorithm.

### Source

- REM-05-142
- REM-05-143
- REM-05-144
- `design-notes/05-relationship-model.md`, Section 15

### Related Invariants

- AI-07

---

## REL-REL-128

### Title

Follow Does Not Grant Restricted-Record Access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A follow relationship **MUST NOT** be interpreted as granting access to restricted records.

### Rationale

Following is an interest relationship, not an access-control grant. Restricted access requires a separate valid visibility, audience or permission basis.

### Source

- REM-05-145
- `design-notes/05-relationship-model.md`, Section 15

### Related Invariants

- CI-06
- AI-07

---

## REL-REL-129

### Title

Follow Does Not Grant Messaging Rights

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A follow relationship **MUST NOT** be interpreted as granting messaging rights.

### Rationale

Communication eligibility is a separate capability and cannot be inferred solely from a unilateral follow declaration.

### Source

- REM-05-146
- `design-notes/05-relationship-model.md`, Section 15

### Related Invariants

- CI-06

---

## REL-REL-130

### Title

Follow Does Not Imply Endorsement

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement

A follow relationship **MUST NOT** be represented as an endorsement by the Source of the Target.

### Rationale

Interest in another identity's public activity does not establish approval, verification or endorsement of that identity.

### Source

- REM-05-147
- `design-notes/05-relationship-model.md`, Section 15

### Related Invariants

- CI-12

---

## REL-REL-131

### Title

Follow Does Not Imply Friendship

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement

A follow relationship **MUST NOT** be represented as friendship.

### Rationale

Friendship is a distinct relationship meaning and may require reciprocity or other schema-defined conditions that a unilateral follow does not satisfy.

### Source

- REM-05-148
- `design-notes/05-relationship-model.md`, Section 15

### Related Invariants

- CI-12
- AI-08

---

## REL-REL-132

### Title

Follow Does Not Convey Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A follow relationship **MUST NOT** be interpreted as conveying authority over the Target, the Target's repository or the Target's records.

### Rationale

Authority-bearing relationships require explicit semantics and stricter validation. A follow alone cannot create technical authority.

### Source

- REM-05-149
- `design-notes/05-relationship-model.md`, Section 15

### Related Invariants

- CI-06

---

## REL-REL-133

### Title

Follow Does Not Imply Reciprocity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A follow by one identity **MUST NOT** be interpreted as a reciprocal follow by the Target.

### Rationale

A reciprocal follow exists only where the Target independently creates or authorises its own follow declaration.

### Source

- REM-05-150
- `design-notes/05-relationship-model.md`, Section 15

### Related Invariants

- AI-08

---

## REL-REL-134

### Title

Follow Records as Feed Input

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** use follow records as one input when constructing feeds.

### Rationale

Follow state can inform application behaviour without making Relay responsible for one mandatory feed or ranking algorithm.

### Source

- REM-05-151
- `design-notes/05-relationship-model.md`, Section 15

### Related Invariants

- AI-07

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express the same independently testable protocol behaviour:

- `REM-05-135` and `REM-05-139` are consolidated into `REL-REL-122`. Both express the same Section 14 requirement that Relay Provider migration must not alter the relationship Source.
- `REM-05-136` and `REM-05-140` are consolidated into `REL-REL-123`. Both express the same Section 14 requirement that Relay Provider migration must not alter the relationship Target.
- `REM-05-142`, `REM-05-143` and `REM-05-144` are consolidated into `REL-REL-127`. The source defines receipt, discovery and prioritisation as three purposes of one follow declaration. The consolidated requirement preserves all three permitted uses without treating them as three independently required capabilities.

No other REM-05 entries in the covered range are consolidated. Stable identity, Record URI, schema understanding and repository discovery are distinct portability conditions; application replacement is distinct from provider migration; and each follow limitation remains separate because access, messaging, endorsement, friendship, authority and reciprocity are independently meaningful semantic boundaries.

All REM-05 requirements from `REM-05-132` through `REM-05-151` are represented exactly once in the catalogue mapping, either independently or through the three explicit consolidations above.

---

# 5. Editorial QA Record

## Scope verification

- Part 5 begins at `REM-05-132`, immediately after Part 4's final covered requirement `REM-05-131`.
- Coverage ends at `REM-05-151`, the end of source Section 15.
- Section 16 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 14–15.

## Numbering verification

- First catalogue requirement: `REL-REL-119`.
- Final catalogue requirement: `REL-REL-134`.
- Catalogue numbering continues directly from Part 4's `REL-REL-118`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- The Section 14 portability conditions remain independent except where the source repeats the same Source/Target migration rule.
- The Section 15 public-activity purposes remain `MAY` semantics rather than guaranteed delivery or algorithmic requirements.
- Follow limitations retain their individual `MUST NOT` boundaries.
- No application feed algorithm has been inferred or prescribed.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. The catalogue rules remain binding for later parts:

- `REM-05-291` through `REM-05-295` must remain outside ordinary normative catalogue treatment;
- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part establishes the operational continuity conditions that make relationships portable across applications and Relay Providers, then applies the model to the first concrete relationship type: follow. Follow remains a unilateral interest signal and is deliberately prevented from silently acquiring access, messaging, endorsement, friendship, authority or reciprocal semantics.

The next catalogue part should begin with `REM-05-152` / source Section 16 and continue catalogue numbering from `REL-REL-135`.

<!-- Part 6 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 6 — Subscriptions, Followers and Derived Audiences

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing subscriptions and the representation, indexing and presentation of follower-derived audiences.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-135`, following Part 5's coverage of relationship continuity and follow semantics. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 16–17 and REM-05 requirements `REM-05-152` through `REM-05-173`.

It defines normative requirements governing:

- subscription direction and activity-delivery scope;
- subscription specificity relative to follows;
- subscription filtering and delivery preferences;
- Target autonomy over requested delivery methods;
- portable follower representation;
- follower counts as derived rather than canonical graph state;
- distributed follower relationship records;
- optional follower indexes;
- coverage, visibility, blocking, availability, revocation and freshness dependencies of derived counts;
- truthful presentation of derived follower and audience counts.

Section 18 private relationships and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-135

### Title

Subscription as Directed Activity-Delivery Relationship

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A subscription **MUST** be represented as a directed relationship from a Source to a Target and **MUST** identify or permit identification of the category of activity whose delivery is requested.

### Rationale

Direction and defined activity scope together distinguish a subscription from an undifferentiated or reciprocal relationship. Both properties are contained in the source definition of a subscription.

### Source

- REM-05-152
- REM-05-153
- `design-notes/05-relationship-model.md`, Section 16

### Related Invariants

- AI-08
- CI-12

---

## REL-REL-136

### Title

Subscription Specificity Relative to Follow

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A subscription **MAY** apply narrower activity, content or delivery criteria than a follow relationship.

### Rationale

Subscriptions can express a more specific request than a general follow and therefore must not be assumed to be semantically interchangeable with follows.

### Source

- REM-05-154
- `design-notes/05-relationship-model.md`, Section 16

### Related Invariants

- CI-12

---

## REL-REL-137

### Title

Subscription Activity Filters

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A subscription **MAY** restrict requested delivery by one or more specified record collections, topics or event types.

### Rationale

Collections, topics and event types are the source-defined content and activity filters through which a subscription can narrow the requested delivery scope.

### Source

- REM-05-155
- REM-05-156
- REM-05-157
- `design-notes/05-relationship-model.md`, Section 16

### Related Invariants

- CI-12

---

## REL-REL-138

### Title

Subscription Delivery Preferences

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A subscription **MAY** declare a requested delivery method, delivery frequency, one or more language preferences, and requested priority.

### Rationale

These values describe subscriber delivery preferences rather than independent relationship types or guarantees that the Target will satisfy each preference.

### Source

- REM-05-158
- REM-05-159
- REM-05-160
- REM-05-161
- `design-notes/05-relationship-model.md`, Section 16

### Related Invariants

- AI-07

---

## REL-REL-139

### Title

Subscription Delivery Non-Guarantee

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A subscription request **MUST NOT** be interpreted as obligating the Target to provide every requested delivery method.

### Rationale

The subscription expresses the Source's request. It does not override the Target's supported delivery capabilities or autonomy.

### Source

- REM-05-162
- `design-notes/05-relationship-model.md`, Section 16

### Related Invariants

- CI-06

---

## REL-REL-140

### Title

Followers Not Reduced to Provider Counter

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

A compliant relationship implementation **SHOULD NOT** represent a person's followers solely as a provider-maintained numeric counter.

### Rationale

A provider counter cannot substitute for the portable relationship records that constitute the underlying follower graph.

### Source

- REM-05-163
- `design-notes/05-relationship-model.md`, Section 17

### Related Invariants

- CI-03
- CI-04

---

## REL-REL-141

### Title

Follower Count as Derived Data

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A follower count **MUST** be treated as a derived value rather than as the canonical relationship data itself.

### Rationale

The canonical graph consists of relationship declarations. Counts are computed views over those records and may vary with visibility, indexing and availability.

### Source

- REM-05-164
- `design-notes/05-relationship-model.md`, Section 17

### Related Invariants

- CI-08

---

## REL-REL-142

### Title

Distributed Follower Graph

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The follower graph **MUST** be understood as relationship records distributed across the repositories of follower identities.

### Rationale

Incoming follower state is not canonically owned by the followed identity or by a central provider. Each follower's declaration remains part of the distributed relationship graph.

### Source

- REM-05-165
- `design-notes/05-relationship-model.md`, Section 17

### Related Invariants

- CI-02
- CI-08

---

## REL-REL-143

### Title

Derived Follower Index

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A service **MAY** build an index or derived count of known active follower relationships, provided that the index is not treated as a replacement for the authoritative distributed relationship records.

### Rationale

Indexes are useful discovery and presentation services but remain derived views over independently authoritative relationship declarations.

### Source

- REM-05-166
- `design-notes/05-relationship-model.md`, Section 17

### Related Invariants

- CI-08

---

## REL-REL-144

### Title

Derived Follower Count Coverage Dependencies

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

A derived follower count **MUST** account for or appropriately disclose the effects of indexed-repository coverage, relationship visibility, applicable block rules, unavailable identities, revoked follow records and index freshness.

### Rationale

Section 17 identifies these six factors as dependencies of a derived follower count. They collectively determine whether the resulting count is current, visible and complete for a particular indexing context.

### Source

- REM-05-167
- REM-05-168
- REM-05-169
- REM-05-170
- REM-05-171
- REM-05-172
- `design-notes/05-relationship-model.md`, Section 17

### Related Invariants

- CI-05
- AI-07
- AI-09

---

## REL-REL-145

### Title

No False Precision or Completeness for Derived Audiences

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** present a derived follower or audience count as more precise or complete than the underlying indexed data permits.

### Rationale

Derived graph statistics can be incomplete or stale. Presentation must therefore reflect the actual evidential limits of the indexed data rather than imply canonical completeness.

### Source

- REM-05-173
- `design-notes/05-relationship-model.md`, Section 17

### Related Invariants

- CI-10

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express the same independently testable protocol behaviour or form one source-defined compound capability:

- `REM-05-152` and `REM-05-153` are consolidated into `REL-REL-135`. Both derive from the single Section 16 definition of a subscription as a directed relationship requesting delivery of a defined category of activity.
- `REM-05-155` through `REM-05-157` are consolidated into `REL-REL-137`. Collections, topics and event types are the three source-defined activity/content filtering dimensions of one optional subscription-filter capability.
- `REM-05-158` through `REM-05-161` are consolidated into `REL-REL-138`. Delivery method, frequency, language and priority are source-listed delivery preferences and do not create four distinct relationship semantics.
- `REM-05-167` through `REM-05-172` are consolidated into `REL-REL-144`. Section 17 presents indexed repositories, relationship visibility, block rules, unavailable identities, revoked records and index freshness as six dependencies of the same derived follower count. The consolidated requirement preserves every dependency and the mandatory treatment established by the verified extraction.

No other REM-05 entries in the covered range are consolidated. Subscription specificity and Target delivery autonomy are distinct behaviours; provider-counter avoidance, derived-data status, distributed graph structure and optional indexing define separate architectural properties; and truthful presentation of derived counts remains an independently testable application obligation.

All REM-05 requirements from `REM-05-152` through `REM-05-173` are represented exactly once in the catalogue mapping, either independently or through the four explicit consolidations above.

---

# 5. Editorial QA Record

## Scope verification

- Part 6 begins at `REM-05-152`, immediately after Part 5's final covered requirement `REM-05-151`.
- Coverage ends at `REM-05-173`, the end of source Section 17.
- Section 18 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 16–17.

## Numbering verification

- First catalogue requirement: `REL-REL-135`.
- Final catalogue requirement: `REL-REL-145`.
- Catalogue numbering continues directly from Part 5's `REL-REL-134`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Subscription filter and preference capabilities remain `MAY` rather than mandatory universal fields.
- The Target delivery non-guarantee remains a distinct `MUST NOT` semantic boundary.
- Follower counts remain derived data rather than canonical graph state.
- All six source-defined count dependencies remain visible after consolidation.
- The prohibition on false precision or completeness remains independently testable.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. The catalogue rules remain binding for later parts:

- `REM-05-291` through `REM-05-295` must remain outside ordinary normative catalogue treatment;
- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part distinguishes a subscription's requested delivery scope from any obligation on the Target to satisfy that request, then establishes follower audiences as derived views over a distributed graph of relationship records. Provider-maintained counters and indexes may assist presentation and discovery, but neither replaces the canonical relationship declarations from which follower state is derived.

The next catalogue part should begin with `REM-05-174` / source Section 18 and continue catalogue numbering from `REL-REL-146`.

<!-- Part 7 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 7 — Private Relationships and Visibility

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing private relationships, relationship visibility and selective disclosure.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-146`, following Part 6's coverage of subscriptions, followers and derived audiences. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 18–19 and REM-05 requirements `REM-05-174` through `REM-05-199`.

It defines normative requirements governing:

- support for non-public relationships;
- representative private relationship categories;
- protection of private relationship Targets and semantics;
- optional private-relationship protection mechanisms;
- the initial v0.1 private-graph implementation scope;
- public, unlisted, restricted and private visibility;
- independent visibility control for relationship existence, type, Target, context, dates and evidence;
- selective disclosure of high-level relationship information while withholding sensitive details;
- schema support for selective disclosure.

Section 20 relationship context and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-146

### Title

Support for Non-Public Relationships

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Relationship Model **SHOULD** support relationships that are not publicly visible.

### Rationale

Portability of relationship state must not depend on making sensitive graph information public. The model therefore needs a path for relationships whose existence or details are restricted.

### Source

- REM-05-174
- `design-notes/05-relationship-model.md`, Section 18

### Related Invariants

- CI-06
- CI-09

---

## REL-REL-147

### Title

Private Relationship Categories

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

The Relationship Model **MAY** represent friendship, family connection, private collaboration, trusted-contact, client, medical, legal and sensitive-group-membership relationships as private relationships.

### Rationale

Section 18 provides these categories as illustrative examples of relationships whose existence or meaning may itself be sensitive. The list demonstrates the breadth of the privacy requirement without making any individual schema mandatory.

### Source

- REM-05-175
- REM-05-176
- REM-05-177
- REM-05-178
- REM-05-179
- REM-05-180
- `design-notes/05-relationship-model.md`, Section 18

### Related Invariants

- CI-09

---

## REL-REL-148

### Title

Private Relationship Target Confidentiality

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

A private relationship record **SHOULD NOT** expose its Target identity to an unauthorised observer.

### Rationale

The identity of the Target can itself disclose sensitive graph information even when other relationship fields remain concealed.

### Source

- REM-05-181
- `design-notes/05-relationship-model.md`, Section 18

### Related Invariants

- CI-06
- CI-09

---

## REL-REL-149

### Title

Private Relationship Semantic Confidentiality

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

A private relationship record **SHOULD NOT** expose the semantic meaning or Relationship Type to an unauthorised observer.

### Rationale

Knowing the meaning of a private relationship may disclose sensitive information even if the Target identity is hidden. Target confidentiality and semantic confidentiality are therefore independently relevant protections.

### Source

- REM-05-182
- `design-notes/05-relationship-model.md`, Section 18

### Related Invariants

- CI-06
- CI-09

---

## REL-REL-150

### Title

Private Relationship Protection Mechanisms

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An implementation **MAY** protect private relationships through restricted record access, encrypted relationship records, opaque audience identifiers, separately stored private relationship repositories, or a compatible combination of those mechanisms.

### Rationale

Section 18 identifies these as possible implementation approaches rather than prescribing one mandatory privacy architecture. Consolidating them preserves implementation flexibility while retaining every source-defined option.

### Source

- REM-05-183
- REM-05-184
- REM-05-185
- REM-05-186
- `design-notes/05-relationship-model.md`, Section 18

### Related Invariants

- CI-06
- CI-09

---

## REL-REL-151

### Title

Initial v0.1 Private-Graph Scope

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

Relay v0.1 **MAY** initially implement private relationships using restricted relationship records while deferring advanced private-graph protections to a later version.

### Rationale

The source explicitly permits staged implementation. Deferral of advanced graph privacy does not relax the access rules protecting relationship records that are already classified as restricted.

### Source

- REM-05-187
- `design-notes/05-relationship-model.md`, Section 18

### Related Invariants

- CI-06
- CI-09

---

## REL-REL-152

### Title

Relationship Visibility Classes

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Relationship Model **MAY** support `public`, `unlisted`, `restricted` and `private` relationship visibility classes.

### Rationale

Section 19 defines four visibility values that permit relationship disclosure to range from public access through progressively narrower forms of discovery and confidentiality.

### Source

- REM-05-188
- REM-05-189
- REM-05-190
- REM-05-191
- `design-notes/05-relationship-model.md`, Section 19

### Related Invariants

- CI-06
- CI-09

---

## REL-REL-153

### Title

Field-Level Relationship Visibility

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Relationship Model **MAY** control disclosure independently for the existence of a relationship, its Relationship Type, Target identity, context, dates and associated evidence.

### Rationale

Relationship privacy is not necessarily record-wide. Section 19 explicitly permits different visibility treatment for individual semantic and evidentiary dimensions of the same relationship.

### Source

- REM-05-192
- REM-05-193
- REM-05-194
- REM-05-195
- REM-05-196
- REM-05-197
- `design-notes/05-relationship-model.md`, Section 19

### Related Invariants

- CI-06
- CI-09

---

## REL-REL-154

### Title

High-Level Relationship Disclosure Withheld Internal Detail

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

The Relationship Model **SHOULD** permit a relationship to disclose a public high-level statement while withholding more sensitive internal details.

### Rationale

The source example distinguishes public membership from internal role or membership-number disclosure. The requirement generalises that selective-disclosure behaviour without making the example's organisation schema mandatory.

### Source

- REM-05-198
- `design-notes/05-relationship-model.md`, Section 19

### Related Invariants

- CI-06
- CI-09

---

## REL-REL-155

### Title

Schema Support for Selective Disclosure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship schema **SHOULD** support selective disclosure where its fields have materially different visibility requirements.

### Rationale

Selective disclosure must be expressible at the relationship-schema level where required rather than existing only as an application presentation convention.

### Source

- REM-05-199
- `design-notes/05-relationship-model.md`, Section 19

### Related Invariants

- CI-06
- CI-09

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express a single source-defined capability or illustrative category set:

- `REM-05-175` through `REM-05-180` are consolidated into `REL-REL-147`. Section 18 presents friendship, family connection, private collaboration, trusted contact, client/medical/legal relationships and sensitive-group membership as examples of private relationships. They remain optional illustrative categories rather than six independent schema obligations.
- `REM-05-183` through `REM-05-186` are consolidated into `REL-REL-150`. Restricted record access, encryption, opaque audience identifiers and separate private repositories are four possible implementations of one private-relationship protection capability. None is promoted into a mandatory mechanism.
- `REM-05-188` through `REM-05-191` are consolidated into `REL-REL-152`. Public, unlisted, restricted and private are the four source-listed visibility classes of one optional relationship-visibility model.
- `REM-05-192` through `REM-05-197` are consolidated into `REL-REL-153`. Existence, type, Target identity, context, dates and evidence are six fields or dimensions to which the same independent-visibility capability may apply.

No other REM-05 entries in the covered range are consolidated. The general requirement to support non-public relationships, Target confidentiality, semantic confidentiality, v0.1 implementation scope, high-level selective disclosure and schema-level selective-disclosure support each express independently meaningful protocol behaviour.

All REM-05 requirements from `REM-05-174` through `REM-05-199` are represented exactly once in the catalogue mapping, either independently or through the four explicit consolidations above.

---

# 5. Editorial QA Record

## Scope verification

- Part 7 begins at `REM-05-174`, immediately after Part 6's final covered requirement `REM-05-173`.
- Coverage ends at `REM-05-199`, the end of source Section 19.
- Section 20 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 18–19.

## Numbering verification

- First catalogue requirement: `REL-REL-146`.
- Final catalogue requirement: `REL-REL-155`.
- Catalogue numbering continues directly from Part 6's `REL-REL-145`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Source examples of private relationship categories remain `MAY` examples rather than mandatory schemas.
- Possible privacy implementations remain optional and no single privacy architecture is silently selected.
- Target and semantic confidentiality remain separate `SHOULD NOT` protections because either dimension can independently leak sensitive relationship information.
- Visibility classes and field-level visibility are kept distinct: one defines available visibility states, while the other defines what relationship dimensions may be controlled independently.
- Section 19's `SHOULD` selective-disclosure requirements have not been promoted to `MUST`.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. The catalogue rules remain binding for later parts:

- `REM-05-291` through `REM-05-295` must remain outside ordinary normative catalogue treatment;
- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part establishes that relationship portability does not require public graph disclosure. It separates the privacy of a relationship's Target and meaning, leaves implementation mechanisms flexible, and defines visibility as capable of applying selectively to different relationship dimensions. The source's illustrative private relationship categories and possible privacy mechanisms remain examples and options rather than silently becoming universal schema requirements.

The next catalogue part should begin with `REM-05-200` / source Section 20 and continue catalogue numbering from `REL-REL-156`.

<!-- Part 8 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 8 — Relationship Context and Validity Period

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing contextual relationship scope and relationship validity periods.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-156`, following Part 7's coverage of private relationships and visibility. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 20–21 and REM-05 requirements `REM-05-200` through `REM-05-218`.

It defines normative requirements governing:

- contextual relationship scope;
- representative project, organisation, content, temporal and community contexts;
- stable Record URI references for Relay Record contexts;
- context-specific roles;
- multiple contextual relationships between the same identities;
- prevention of global inference from context-specific relationships;
- relationship start, end, expiration, renewal and effective-time semantics;
- machine-readable validity bounds;
- historical verifiability after expiration;
- termination of current authority and access effects after expiration.

Section 22 relationship evidence and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-156

### Title

Contextual Relationship Scope

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A relationship **MAY** be scoped to a defined context.

### Rationale

Context permits a relationship to express meaning within a bounded project, organisation, topic, time period, community or other domain rather than being interpreted as universally applicable.

### Source

- REM-05-200
- `design-notes/05-relationship-model.md`, Section 20

### Related Invariants

- CI-12

---

## REL-REL-157

### Title

Representative Relationship Contexts

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A contextual relationship **MAY** identify a project record, organisation, content category or topic, temporal scope, or specific community or group as its context.

### Rationale

Section 20 presents these as examples of the same contextual-scoping capability. They illustrate the model's ability to bind relationship meaning to different domains without establishing a closed context vocabulary.

### Source

- REM-05-201
- REM-05-202
- REM-05-203
- REM-05-204
- REM-05-205
- `design-notes/05-relationship-model.md`, Section 20

### Related Invariants

- CI-12

---

## REL-REL-158

### Title

Stable Record Reference for Relationship Context

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Where a relationship context is a Relay Record, the relationship **MAY** identify that context using the record's stable Record URI.

### Rationale

A stable Record URI permits the contextual relationship to remain meaningful and portable independently of temporary application or provider URLs.

### Source

- REM-05-206
- `design-notes/05-relationship-model.md`, Section 20

### Related Invariants

- CI-03
- CI-08

---

## REL-REL-159

### Title

Context-Specific Relationship Role

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A contextual relationship **MAY** identify the role held by the Source or Target within that context.

### Rationale

Context and role together can express a narrower relationship meaning, such as a particular role on a specific project, without asserting that role outside the identified context.

### Source

- REM-05-207
- `design-notes/05-relationship-model.md`, Section 20

### Related Invariants

- CI-12

---

## REL-REL-160

### Title

Multiple Contextual Relationships Between Identical Participants

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** permit the same two identities to hold multiple distinct relationships in different contexts.

### Rationale

Source and Target identity alone do not uniquely determine relationship meaning. The same participants may collaborate, subscribe, hold roles or otherwise relate differently across distinct contexts.

### Source

- REM-05-208
- `design-notes/05-relationship-model.md`, Section 20

### Related Invariants

- CI-12

---

## REL-REL-161

### Title

No Global Inference From Context-Specific Relationship

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

An application **SHOULD NOT** infer a global relationship from a relationship that is explicitly limited to a particular context.

### Rationale

Context is a semantic boundary. Treating a context-specific declaration as globally applicable would broaden its meaning beyond the Source's actual declaration.

### Source

- REM-05-209
- `design-notes/05-relationship-model.md`, Section 20

### Related Invariants

- CI-12

---

## REL-REL-162

### Title

Relationship Validity Start

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema or record **MAY** define the time from which the relationship begins.

### Rationale

A relationship's effective start may differ from record creation time, including where a declaration records an earlier relationship or becomes operative at a future time.

### Source

- REM-05-210
- `design-notes/05-relationship-model.md`, Section 21

### Related Invariants

- AI-09

---

## REL-REL-163

### Title

Relationship Validity End

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema or record **MAY** define the time at which the relationship ends.

### Rationale

An explicit end time permits current and historical relationship state to be distinguished without requiring deletion of the underlying record.

### Source

- REM-05-211
- `design-notes/05-relationship-model.md`, Section 21

### Related Invariants

- AI-09

---

## REL-REL-164

### Title

Relationship Expiration

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship **MAY** include an expiration condition or expiration time.

### Rationale

Expiration permits a relationship's current effects to cease automatically according to schema-defined temporal semantics while preserving historical state where appropriate.

### Source

- REM-05-212
- `design-notes/05-relationship-model.md`, Section 21

### Related Invariants

- AI-09

---

## REL-REL-165

### Title

Relationship Renewal

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** define whether and how an expiring or expired relationship can be renewed.

### Rationale

Different relationship types may require different renewal semantics, including fresh approval, evidence or issuance. Renewal therefore remains schema-governed rather than universal.

### Source

- REM-05-213
- `design-notes/05-relationship-model.md`, Section 21

### Related Invariants

- AI-09

---

## REL-REL-166

### Title

Relationship Effective Time

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship **MAY** declare the date or time at which its declared effects become effective.

### Rationale

Effective time can be semantically distinct from record creation, start of evidence or other lifecycle timestamps, particularly for formally dated relationships.

### Source

- REM-05-214
- `design-notes/05-relationship-model.md`, Section 21

### Related Invariants

- AI-09

---

## REL-REL-167

### Title

Machine-Readable Relationship Validity Bounds

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Where a relationship declares validity bounds, those bounds **SHOULD** be represented in a machine-readable form.

### Rationale

Machine-readable temporal bounds permit interoperable evaluation of relationship currency and expiration without depending on application-specific interpretation of human-readable dates.

### Source

- REM-05-215
- `design-notes/05-relationship-model.md`, Section 21

### Related Invariants

- CI-12
- AI-09

---

## REL-REL-168

### Title

Historical Verifiability After Relationship Expiration

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An expired relationship **MAY** remain historically verifiable after it ceases to be current.

### Rationale

Expiration governs current effect, not necessarily historical truth or provenance. Retaining verifiability permits past relationships to be demonstrated without treating them as presently active.

### Source

- REM-05-216
- `design-notes/05-relationship-model.md`, Section 21

### Related Invariants

- CI-10
- AI-09

---

## REL-REL-169

### Title

Expired Relationship Does Not Preserve Current Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An expired relationship **MUST NOT** continue to produce current authority solely on the basis of its former active state.

### Rationale

Historical verifiability must not silently reactivate authority that the validity period has ended. New authority requires a valid renewed, replacement or otherwise current basis.

### Source

- REM-05-217
- `design-notes/05-relationship-model.md`, Section 21

### Related Invariants

- CI-06
- AI-09

---

## REL-REL-170

### Title

Expired Relationship Does Not Preserve Current Access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An expired relationship **MUST NOT** continue to grant current access solely because it remains historically verifiable.

### Rationale

Historical evidence and current access authority are separate concerns. Preserving proof that a relationship once existed must not extend access beyond its valid period.

### Source

- REM-05-218
- `design-notes/05-relationship-model.md`, Section 21

### Related Invariants

- CI-06
- AI-09

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express a single source-defined capability or illustrative category set:

- `REM-05-201` through `REM-05-205` are consolidated into `REL-REL-157`. Project, organisation, content/topic, temporal and community/group contexts are the source's illustrative examples of one contextual-scoping capability. The consolidation preserves every extracted context class without turning the examples into a closed or mandatory context vocabulary.

No other REM-05 entries in the covered range are consolidated. General contextual support, stable context-record references, context-specific roles, participant cardinality and inference limits are independently meaningful behaviours. Start time, end time, expiration, renewal and effective time remain separate temporal capabilities because supporting one does not imply supporting another. Historical verifiability, current authority and current access remain separate because expiration may preserve historical evidence while terminating distinct operational effects.

All REM-05 requirements from `REM-05-200` through `REM-05-218` are represented exactly once in the catalogue mapping, either independently or through the explicit consolidation above.

---

# 5. Editorial QA Record

## Scope verification

- Part 8 begins at `REM-05-200`, immediately after Part 7's final covered requirement `REM-05-199`.
- Coverage ends at `REM-05-218`, the end of source Section 21.
- Section 22 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 20–21.

## Numbering verification

- First catalogue requirement: `REL-REL-156`.
- Final catalogue requirement: `REL-REL-170`.
- Catalogue numbering continues directly from Part 7's `REL-REL-155`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- The consolidated requirement retains all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Source context examples remain `MAY` capabilities rather than mandatory schemas or a closed context vocabulary.
- Multiple relationships between identical participants remains a distinct `MUST` cardinality requirement.
- The prohibition on global inference remains `SHOULD NOT` and has not been promoted to `MUST NOT`.
- Optional validity dimensions remain separate `MAY` capabilities.
- Machine-readable validity bounds remain `SHOULD` rather than `MUST`.
- Historical verifiability remains compatible with mandatory termination of expired authority and access effects.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. The catalogue rules remain binding for later parts:

- `REM-05-291` through `REM-05-295` must remain outside ordinary normative catalogue treatment;
- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part establishes context as an explicit semantic boundary rather than an application-local label, allowing the same identities to hold distinct relationships in different domains without those declarations being silently broadened into global relationships. It then separates temporal validity from historical verifiability: an expired relationship may remain provable, but that historical record cannot by itself preserve current authority or access.

The next catalogue part should begin with `REM-05-219` / source Section 22 and continue catalogue numbering from `REL-REL-171`.

<!-- Part 9 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 9 — Relationship Evidence and Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing relationship evidence, evidentiary status and the distinction between claimed and independently verified relationships.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-171`, following Part 8's coverage of relationship context and validity periods. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 22–23 and REM-05 requirements `REM-05-219` through `REM-05-250`.

It defines normative requirements governing:

- self-declared relationships;
- evidence-required relationship types;
- representative relationship categories for which schemas may require evidence;
- supported evidence forms;
- relationship evidentiary-status declaration and vocabulary;
- distinction between claimed and independently verified relationships;
- coexistence of claim and verification records;
- preservation of different evidentiary weight;
- prevention of false verification labels;
- verification provenance, method, date, scope, expiration and revocation status.

Section 24 authority-bearing relationships and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-171

### Title

Self-Declared Relationship Support

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support relationships declared solely by the Source identity where the applicable schema permits self-declaration.

### Rationale

Not every relationship requires third-party evidence. Relay must preserve the ability of an identity to make a valid relationship claim without falsely elevating that claim into independent verification.

### Source

- REM-05-219
- `design-notes/05-relationship-model.md`, Section 22

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-172

### Title

Evidence-Required Relationship Support

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support relationship types whose validity or status depends on evidence.

### Rationale

Some relationship meanings cannot be established solely through self-assertion. The schema must therefore be able to make evidence material to validity or evidentiary status.

### Source

- REM-05-220
- `design-notes/05-relationship-model.md`, Section 22

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-173

### Title

Schema-Required Evidence for Representative Relationship Types

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** require evidence for employment, professional-membership, legal-representation, guardianship, company-directorship, ownership or academic-affiliation relationships.

### Rationale

Section 22 presents these categories as examples of relationships that may require evidence. They illustrate schema-level evidentiary requirements without establishing a closed vocabulary or requiring evidence for every instance of every listed relationship type.

### Source

- REM-05-221
- REM-05-222
- REM-05-223
- REM-05-224
- REM-05-225
- REM-05-226
- REM-05-227
- `design-notes/05-relationship-model.md`, Section 22

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-174

### Title

Supported Relationship Evidence Forms

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A relationship **MAY** reference or rely on a Verifiable Credential, independently authorised reciprocal relationship record, relevant organisation-issued assertion, recognised registry reference, legal document or schema-permitted application-specific attestation as evidence.

### Rationale

Section 22 lists these as possible evidence forms rather than mandating one universal verification mechanism. Their evidentiary meaning remains dependent on issuer, provenance, validity, scope and the applicable relationship schema.

### Source

- REM-05-228
- REM-05-229
- REM-05-230
- REM-05-231
- REM-05-232
- REM-05-233
- `design-notes/05-relationship-model.md`, Section 22

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-175

### Title

Relationship Evidentiary-Status Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship record **SHOULD** declare the evidentiary status of the relationship.

### Rationale

Explicit evidentiary status permits applications to distinguish assertion, reciprocal confirmation, issuer attestation, credential backing, external verification and dispute rather than presenting all relationship records as equally substantiated.

### Source

- REM-05-234
- `design-notes/05-relationship-model.md`, Section 22

### Related Invariants

- CI-10

---

## REL-REL-176

### Title

Relationship Evidentiary-Status Vocabulary

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The relationship evidence-status model **SHOULD** support `self-declared`, `reciprocally confirmed`, `issuer-attested`, `credential-backed`, `externally verified` and `disputed` classifications.

### Rationale

These source-defined classifications express materially different evidentiary conditions. Preserving them enables applications to communicate the basis and state of a relationship claim without collapsing distinct evidence states into a single verified/unverified flag.

### Source

- REM-05-235
- REM-05-236
- REM-05-237
- REM-05-238
- REM-05-239
- REM-05-240
- `design-notes/05-relationship-model.md`, Section 22

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-177

### Title

Claimed and Verified Relationship Distinction

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay implementations **MUST** distinguish a relationship claimed by a party from a relationship supported by independent verification or issuer evidence.

### Rationale

A self-assertion and an independently substantiated relationship may express similar surface semantics while carrying materially different evidentiary meaning. Relay must preserve that distinction in the relationship model.

### Source

- REM-05-241
- `design-notes/05-relationship-model.md`, Section 23

### Related Invariants

- CI-10

---

## REL-REL-178

### Title

Coexistence of Relationship Claim and Verification Records

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A self-declared relationship record and a separately verified or credential-backed relationship record **MAY** coexist.

### Rationale

Independent evidence need not overwrite the original claim. Preserving both records permits their separate provenance, ownership and lifecycle to remain visible.

### Source

- REM-05-242
- `design-notes/05-relationship-model.md`, Section 23

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-179

### Title

Preservation of Different Evidentiary Weight

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** treat self-declared and independently verified relationship records as carrying different evidentiary weight.

### Rationale

Relay does not prescribe one universal ranking among all evidence sources, but an application cannot erase the meaningful distinction between an unsupported claim and independent verification.

### Source

- REM-05-243
- `design-notes/05-relationship-model.md`, Section 23

### Related Invariants

- CI-10

---

## REL-REL-180

### Title

No False Verification Label for Self-Declared Relationships

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

An application **SHOULD NOT** describe a self-declared relationship as verified.

### Rationale

A self-declared relationship may be a legitimate record, but presenting it as verified would misrepresent its evidentiary basis.

### Source

- REM-05-244
- `design-notes/05-relationship-model.md`, Section 23

### Related Invariants

- CI-10

---

## REL-REL-181

### Title

Relationship Verification Metadata

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relationship verification metadata **SHOULD** identify the verifier, verification method, verification date, verification scope, applicable expiration and revocation status.

### Rationale

These source-defined dimensions establish who performed verification, how and when it occurred, what was actually verified, and whether the evidentiary basis remains current. Together they provide the provenance and lifecycle context needed to interpret a verification claim.

### Source

- REM-05-245
- REM-05-246
- REM-05-247
- REM-05-248
- REM-05-249
- REM-05-250
- `design-notes/05-relationship-model.md`, Section 23

### Related Invariants

- CI-10
- AI-09

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express one source-defined category set, evidence-form set, vocabulary or metadata structure:

- `REM-05-221` through `REM-05-227` are consolidated into `REL-REL-173`. Employment, professional membership, legal representation, guardianship, company directorship, ownership and academic affiliation are Section 22 examples of relationship types for which a schema may require evidence. They remain optional examples rather than seven mandatory evidence rules.
- `REM-05-228` through `REM-05-233` are consolidated into `REL-REL-174`. Verifiable Credentials, reciprocal signed relationships, organisation-issued assertions, registry references, legal documents and application-specific attestations are the source-listed forms of one optional relationship-evidence capability.
- `REM-05-235` through `REM-05-240` are consolidated into `REL-REL-176`. The six values form the source-defined evidentiary-status vocabulary and share the same `SHOULD` strength.
- `REM-05-245` through `REM-05-250` are consolidated into `REL-REL-181`. Verifier, method, date, scope, expiration and revocation status are six fields of the same verification-metadata recommendation and retain the source's `SHOULD` strength.

No other REM-05 entries in the covered range are consolidated. Support for self-declared and evidence-required relationship types remains separate because neither capability implies the other. Evidence-status declaration remains distinct from the vocabulary it can use. Claimed-versus-verified distinction, record coexistence, different evidentiary weight and false verification labelling each impose independently meaningful requirements.

All REM-05 requirements from `REM-05-219` through `REM-05-250` are represented exactly once in the catalogue mapping, either independently or through the four explicit consolidations above.

---

# 5. Editorial QA Record

## Scope verification

- Part 9 begins at `REM-05-219`, immediately after Part 8's final covered requirement `REM-05-218`.
- Coverage ends at `REM-05-250`, the end of source Section 23.
- Section 24 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 22–23.

## Numbering verification

- First catalogue requirement: `REL-REL-171`.
- Final catalogue requirement: `REL-REL-181`.
- Catalogue numbering continues directly from Part 8's `REL-REL-170`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Evidence-requiring relationship examples remain `MAY` schema capabilities rather than mandatory universal evidence rules.
- Evidence forms remain `MAY` options rather than a prescribed universal verification architecture.
- Evidentiary-status declaration and vocabulary retain `SHOULD` strength.
- Claimed-versus-verified distinction and different evidentiary weight retain their independent `MUST` obligations.
- Coexistence of claim and verification records remains `MAY`.
- The source's prohibition on describing a self-declared relationship as verified remains `SHOULD NOT` and has not been promoted to `MUST NOT`.
- Verification metadata retains `SHOULD` strength across all six source-defined dimensions.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. The catalogue rules remain binding for later parts:

- `REM-05-291` through `REM-05-295` must remain outside ordinary normative catalogue treatment;
- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part preserves a central evidence boundary in the Relationship Model: Relay may record a person's own claim without treating that claim as independently verified. Evidence forms and evidence-status classifications remain extensible and schema-sensitive, while applications must preserve the material evidentiary difference between self-declaration and independent verification. Verification itself is accompanied by provenance and lifecycle metadata so that a verified label does not become an unqualified or permanent assertion.

The next catalogue part should begin with `REM-05-251` / source Section 24 and continue catalogue numbering from `REL-REL-182`.

<!-- Part 10 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 10 — Authority-Bearing Relationships and Groups

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing authority-bearing relationships and the foundational Relay Group model.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-182`, following Part 9's coverage of relationship evidence and verification. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 24–25 and REM-05 requirements `REM-05-251` through `REM-05-278`.

It defines normative requirements governing:

- support for authority-bearing relationships;
- representative authority-bearing relationship types;
- explicit authority capabilities, scope, duration, approval, revocation, evidence and re-delegation rules;
- prevention of implicit broad authority from generic relationship labels;
- Relay Group definition and permitted relationship, access and communication uses;
- alternative group representations;
- semantic distinction among personal lists, mutually recognised groups, formal organisations and application-generated audience segments.

Section 26 personal groups and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-182

### Title

Authority-Bearing Relationship Support

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relationship Model **MUST** support relationship types that convey explicitly defined authority to a Source or Target.

### Rationale

Relay relationships are not limited to descriptive or social connections. Some relationships carry operational authority and therefore require explicit, independently interpretable authority semantics.

### Source

- REM-05-251
- `design-notes/05-relationship-model.md`, Section 24

### Related Invariants

- CI-06
- CI-12

---

## REL-REL-183

### Title

Representative Authority-Bearing Relationship Types

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** represent administrator, legal-representative, guardian, application-operator, delegated-publisher or repository-custodian relationships that convey defined authority.

### Rationale

Section 24 presents these as representative authority-bearing relationship types. They demonstrate the breadth of the model without creating a closed vocabulary or implying identical capabilities for different roles.

### Source

- REM-05-252
- REM-05-253
- REM-05-254
- REM-05-255
- REM-05-256
- REM-05-257
- `design-notes/05-relationship-model.md`, Section 24

### Related Invariants

- CI-06
- CI-12

---

## REL-REL-184

### Title

Explicit Authority Capabilities

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An authority-bearing relationship **MUST** specify the exact capabilities it conveys.

### Rationale

A role label cannot safely substitute for an explicit capability set. Authority must be sufficiently defined for implementations to determine what actions are actually permitted.

### Source

- REM-05-258
- `design-notes/05-relationship-model.md`, Section 24

### Related Invariants

- CI-06

---

## REL-REL-185

### Title

Explicit Authority Scope

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An authority-bearing relationship **MUST** specify the scope within which its capabilities apply.

### Rationale

Authority must be bounded to the organisation, repository, collection, record, context or other defined domain in which the capabilities are valid.

### Source

- REM-05-259
- `design-notes/05-relationship-model.md`, Section 24

### Related Invariants

- CI-06

---

## REL-REL-186

### Title

Explicit Authority Duration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An authority-bearing relationship **MUST** specify its duration or continuing-validity condition.

### Rationale

Authority must have an interpretable lifecycle. Even where duration is indefinite, implementations need a defined basis for determining whether the authority remains current.

### Source

- REM-05-260
- `design-notes/05-relationship-model.md`, Section 24

### Related Invariants

- CI-06
- AI-09

---

## REL-REL-187

### Title

Explicit Authority Approval Requirements

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An authority-bearing relationship **MUST** specify the approvals required for its creation, activation or continuation.

### Rationale

Authority cannot safely arise from ambiguous or assumed consent. The relationship must identify the approval conditions under which its authority becomes or remains valid.

### Source

- REM-05-261
- `design-notes/05-relationship-model.md`, Section 24

### Related Invariants

- CI-06

---

## REL-REL-188

### Title

Explicit Authority Revocation Mechanism

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An authority-bearing relationship **MUST** specify how the conveyed authority can be revoked.

### Rationale

Authority must not become irrevocable merely because a relationship record exists. Its lifecycle needs a defined revocation path that implementations can evaluate and enforce.

### Source

- REM-05-262
- `design-notes/05-relationship-model.md`, Section 24

### Related Invariants

- CI-06
- AI-09

---

## REL-REL-189

### Title

Explicit Authority Evidence

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An authority-bearing relationship **MUST** specify or reference the evidence supporting the authority.

### Rationale

Because authority-bearing relationships can enable consequential actions, their authority must have an explicit evidentiary basis rather than relying solely on an asserted role label.

### Source

- REM-05-263
- `design-notes/05-relationship-model.md`, Section 24

### Related Invariants

- CI-06
- CI-10

---

## REL-REL-190

### Title

Explicit Authority Re-Delegation Rule

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An authority-bearing relationship **MUST** specify whether the granted authority may be delegated onward.

### Rationale

Re-delegation materially changes the reach of an authority grant. The relationship must therefore make re-delegation permission explicit rather than allowing silence to be interpreted as permission.

### Source

- REM-05-264
- `design-notes/05-relationship-model.md`, Section 24

### Related Invariants

- CI-06

---

## REL-REL-191

### Title

No Implicit Broad Authority From Generic Relationship Labels

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A generic relationship label **MUST NOT**, by itself, confer authority beyond the explicit capabilities and scope defined by the relationship record and applicable schema.

### Rationale

Labels such as `administrator` can carry different meanings in different systems. Relay must not convert a broad semantic label into unspecified privilege.

### Source

- REM-05-265
- `design-notes/05-relationship-model.md`, Section 24

### Related Invariants

- CI-06
- CI-12

---

## REL-REL-192

### Title

Relay Group Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Group **MUST** represent a defined set of identities used for one or more relationship, access or communication purposes.

### Rationale

The group abstraction provides a portable way to address identity sets without requiring every set to be a formal organisation or mutually recognised social entity.

### Source

- REM-05-266
- `design-notes/05-relationship-model.md`, Section 25

### Related Invariants

- CI-12

---

## REL-REL-193

### Title

Relay Group Functional Uses

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Where the applicable schema permits it, a Relay Group **MAY** be used as a relationship context, Source, Target or organisational set; as an access audience or access-control set; or as a participant or audience set for communication.

### Rationale

Section 25 defines groups as identity sets usable across relationship, access and communication functions. These uses are optional and do not themselves establish one universal group semantic or messaging service.

### Source

- REM-05-267
- REM-05-268
- REM-05-269
- `design-notes/05-relationship-model.md`, Section 25

### Related Invariants

- CI-06
- CI-12

---

## REL-REL-194

### Title

Relay Group Representation Options

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Group **MAY** be represented by a dedicated group record, membership relationship records, a group-controlled Relay Identity, a private access list, or a compatible combination of these representations.

### Rationale

Section 25 intentionally permits multiple group representations. Different group semantics and governance models may require different combinations of group metadata, membership provenance, identity control and private access state.

### Source

- REM-05-270
- REM-05-271
- REM-05-272
- REM-05-273
- `design-notes/05-relationship-model.md`, Section 25

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-REL-195

### Title

Material Group-Type Distinction

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Group model **MUST** distinguish materially different group types rather than treating all identity sets as semantically equivalent.

### Rationale

A private list, mutually recognised group, formal organisation and application-generated audience can contain similar identity sets while carrying fundamentally different ownership, consent and governance semantics.

### Source

- REM-05-274
- `design-notes/05-relationship-model.md`, Section 25

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-196

### Title

Personal Organisational List Distinction

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relay Group model **MUST** distinguish a personal organisational list controlled by one identity from other group types.

### Rationale

Membership in a personal list can be unilateral and private. It therefore must not be treated as evidence that listed identities recognised or joined a mutual group.

### Source

- REM-05-275
- `design-notes/05-relationship-model.md`, Section 25

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-197

### Title

Mutually Recognised Group Distinction

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relay Group model **MUST** distinguish a group whose participating identities mutually recognise the group or their membership.

### Rationale

Mutual recognition carries consent and authorisation semantics that are absent from unilateral personal lists and derived application audiences.

### Source

- REM-05-276
- `design-notes/05-relationship-model.md`, Section 25

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-198

### Title

Formal Organisation Distinction

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Relay Group model **MUST** distinguish a formal organisation from an informal or personal grouping.

### Rationale

Formal organisations may possess their own identity, governance, authority and evidence requirements and therefore cannot safely be collapsed into generic group semantics.

### Source

- REM-05-277
- `design-notes/05-relationship-model.md`, Section 25

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-199

### Title

Application-Generated Audience Segment Distinction

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Group model **MUST** distinguish an application-generated audience segment from a user-controlled or mutually recognised group.

### Rationale

An application-derived segment reflects application processing, not necessarily member knowledge, consent or group recognition. Keeping that distinction explicit prevents derived audiences from being misrepresented as voluntarily constituted groups.

### Source

- REM-05-278
- `design-notes/05-relationship-model.md`, Section 25

### Related Invariants

- CI-10
- CI-12

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express one source-defined example set, functional capability set or representation set:

- `REM-05-252` through `REM-05-257` are consolidated into `REL-REL-183`. Administrator, legal representative, guardian, application operator, delegated publisher and repository custodian are Section 24 examples of authority-bearing relationship types. They remain optional schema capabilities rather than six mandatory relationship schemas.
- `REM-05-267` through `REM-05-269` are consolidated into `REL-REL-193`. Relationship, access and communication are the three source-defined functional uses of a Relay Group and share optional semantics.
- `REM-05-270` through `REM-05-273` are consolidated into `REL-REL-194`. Group record, membership relationship records, group-controlled Relay Identity and private access list are the four source-listed representation options for one Relay Group abstraction.

No other REM-05 entries in the covered range are consolidated. Exact capabilities, scope, duration, approvals, revocation, evidence and re-delegation remain separate mandatory authority constraints because each is independently necessary and testable. The generic-label prohibition remains distinct from those positive specification requirements. The overall group-type distinction and each required concrete distinction remain separate so that implementations cannot satisfy the taxonomy requirement while omitting one of the source-mandated semantic boundaries.

All REM-05 requirements from `REM-05-251` through `REM-05-278` are represented exactly once in the catalogue mapping, either independently or through the three explicit consolidations above.

---

# 5. Editorial QA Record

## Scope verification

- Part 10 begins at `REM-05-251`, immediately after Part 9's final covered requirement `REM-05-250`.
- Coverage ends at `REM-05-278`, the end of source Section 25.
- Section 26 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 24–25.

## Numbering verification

- First catalogue requirement: `REL-REL-182`.
- Final catalogue requirement: `REL-REL-199`.
- Catalogue numbering continues directly from Part 9's `REL-REL-181`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Authority-bearing relationship examples remain `MAY` schema capabilities rather than mandatory universal relationship types.
- All seven source-mandated authority dimensions remain separate `MUST` requirements.
- Generic role labels remain prohibited from silently conveying unspecified broad authority.
- Relay Group functional uses and representations remain `MAY` options.
- The group model's taxonomy requirement and all four source-defined group distinctions retain `MUST` strength.
- Application-generated audiences remain explicitly distinguishable from user-controlled or mutually recognised groups.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. The catalogue rules remain binding for later parts:

- `REM-05-291` through `REM-05-295` must remain outside ordinary normative catalogue treatment;
- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part establishes that authority in Relay must be explicit rather than inferred from role labels: capabilities, scope, duration, approvals, revocation, evidence and re-delegation are independently specified dimensions of an authority-bearing relationship. It then establishes Relay Groups as a flexible identity-set abstraction while preserving the semantic differences among unilateral personal lists, mutually recognised groups, formal organisations and application-generated audiences.

The next catalogue part should begin with `REM-05-279` / source Section 26 and continue catalogue numbering from `REL-REL-200`.

<!-- Part 11 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 11 — Personal Groups, Formal Groups and Membership

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing personal groups, formal groups and membership semantics.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-200`, following Part 10's coverage of authority-bearing relationships and foundational group semantics. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 26–28 and REM-05 entries `REM-05-279` through `REM-05-320`.

It defines normative requirements governing:

- single-identity control and optional privacy of personal groups;
- private personal-group membership and consent boundaries;
- permitted personal-group uses;
- formal-group identity and governance;
- optional formal-membership admission conditions;
- independently verifiable formal membership;
- membership modes and lifecycle states;
- membership-schema issuer, consent, visibility, role, authority, expiration and removal definitions;
- independent repository authority between organisations and members.

`REM-05-291` through `REM-05-295` are retained in this part's traceability record as explicit non-normative model examples. They do not receive `REL-REL` catalogue identifiers and do not create normative protocol requirements.

Section 29 relationship requests and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-200

### Title

Single-Identity Control of Personal Groups

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A personal group **MUST** be controlled by one Relay Identity.

### Rationale

A personal group is a unilateral organisational construct. Its control semantics distinguish it from mutually recognised or jointly governed groups.

### Source

- REM-05-279
- `design-notes/05-relationship-model.md`, Section 26

### Related Invariants

- CI-02
- CI-12

---

## REL-REL-201

### Title

Private Personal Groups

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A personal group **MAY** be private.

### Rationale

Personal organisation must not require disclosure of the group itself or its membership to participants or external observers.

### Source

- REM-05-280
- `design-notes/05-relationship-model.md`, Section 26

### Related Invariants

- CI-06
- CI-09

---

## REL-REL-202

### Title

Controller-Only Personal-Group Membership Visibility

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** support a personal group whose membership is visible only to the controlling identity.

### Rationale

The source explicitly permits membership knowledge to remain solely with the group controller. Inclusion therefore cannot depend on disclosure to the included identity or third parties.

### Source

- REM-05-281
- `design-notes/05-relationship-model.md`, Section 26

### Related Invariants

- CI-06
- CI-09

---

## REL-REL-203

### Title

Personal-Group Inclusion Does Not Imply Member Acceptance

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Adding an identity to a personal group **MUST NOT** be interpreted as acceptance by that identity of the group membership or associated relationship label.

### Rationale

Personal-group inclusion is an action by the controller, not an independently authorised declaration by the included identity.

### Source

- REM-05-282
- `design-notes/05-relationship-model.md`, Section 26

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-204

### Title

No Public Acceptance Claim From Personal-Group Inclusion

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** present inclusion in a personal group as a publicly accepted relationship label unless the included identity has independently authorised that representation.

### Rationale

A controller's private organisational label must not be transformed into a public claim about another identity's consent or relationship status.

### Source

- REM-05-283
- `design-notes/05-relationship-model.md`, Section 26

### Related Invariants

- CI-09
- CI-10

---

## REL-REL-205

### Title

Personal-Group Functional Uses

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A personal group **MAY** be used for visibility, feed filtering, access, notifications and organisational purposes.

### Rationale

Section 26 defines these as permitted uses of the same unilateral personal-group construct. Using a group for one of these purposes does not itself alter its privacy or consent semantics.

### Source

- REM-05-284
- REM-05-285
- REM-05-286
- REM-05-287
- REM-05-288
- `design-notes/05-relationship-model.md`, Section 26

### Related Invariants

- CI-06
- CI-12

---

## REL-REL-206

### Title

Formal-Group Relay Identity

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A formal group **MAY** be represented by and operate through its own Relay Identity.

### Rationale

A distinct Relay Identity allows a formal group to act as a protocol participant where its governance model requires independent group identity, without requiring every formal group to use that representation.

### Source

- REM-05-289
- `design-notes/05-relationship-model.md`, Section 27

### Related Invariants

- CI-02
- CI-12

---

## REL-REL-207

### Title

Formal-Group Governance Rules

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A formal group **MAY** define governance rules applicable to its membership, authority and operation.

### Rationale

Formal groups may require explicit governance for admission, approval and multi-party decisions rather than relying on the unilateral control semantics of personal groups.

### Source

- REM-05-290
- `design-notes/05-relationship-model.md`, Section 27

### Related Invariants

- CI-06
- CI-12

---

## REL-REL-208

### Title

Formal-Group Membership Admission Conditions

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A formal-group membership schema **MAY** require invitation, prospective-member acceptance, authorised-administrator approval, a valid credential, payment, multi-party authorisation, or a compatible combination of these conditions before membership becomes active.

### Rationale

Section 27 lists these as alternative or combinable admission conditions. Consolidation preserves the optional character of each condition while keeping admission policy schema-governed.

### Source

- REM-05-296
- REM-05-297
- REM-05-298
- REM-05-299
- REM-05-300
- REM-05-301
- `design-notes/05-relationship-model.md`, Section 27

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-REL-209

### Title

Independently Verifiable Formal-Group Membership

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Formal-group membership **SHOULD** be represented through independently verifiable relationship records.

### Rationale

Formal membership should remain resolvable and verifiable independently of a provider-maintained list or application-only database.

### Source

- REM-05-302
- `design-notes/05-relationship-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10

---

## REL-REL-210

### Title

Membership Modes and Lifecycle States

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A membership schema **MAY** support `open`, `requested`, `invited`, `approved`, `credential-based`, `paid`, `temporary`, `revoked` and `expired` membership modes or lifecycle states as applicable to the schema.

### Rationale

Section 28 defines these as optional membership states or modes. They describe different admission, evidence, commercial and lifecycle conditions and do not require every membership schema to implement every value.

### Source

- REM-05-303
- REM-05-304
- REM-05-305
- REM-05-306
- REM-05-307
- REM-05-308
- REM-05-309
- REM-05-310
- REM-05-311
- `design-notes/05-relationship-model.md`, Section 28

### Related Invariants

- CI-10
- CI-12
- AI-09

---

## REL-REL-211

### Title

Membership Issuer Definition

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A membership schema **SHOULD** define which identity or authority may issue membership.

### Rationale

Explicit issuer rules prevent unauthorised parties from creating records that appear to establish valid formal membership.

### Source

- REM-05-312
- `design-notes/05-relationship-model.md`, Section 28

### Related Invariants

- CI-06
- CI-10

---

## REL-REL-212

### Title

Membership Acceptance Requirement Definition

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A membership schema **SHOULD** define whether acceptance by the prospective member is required.

### Rationale

This distinguishes unilateral membership issuance from membership whose validity depends on the member's independent consent.

### Source

- REM-05-313
- `design-notes/05-relationship-model.md`, Section 28

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-213

### Title

Membership Visibility Definition

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A membership schema **SHOULD** define whether membership may or must be public.

### Rationale

Membership can itself be sensitive. Its visibility therefore needs schema-level semantics rather than an application silently assuming public disclosure.

### Source

- REM-05-314
- `design-notes/05-relationship-model.md`, Section 28

### Related Invariants

- CI-09
- CI-12

---

## REL-REL-214

### Title

Membership Role Definition

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A membership schema **SHOULD** define the roles that may be assigned within the membership relationship.

### Rationale

Role semantics must be explicit and must not be treated as automatically conveying unspecified authority.

### Source

- REM-05-315
- `design-notes/05-relationship-model.md`, Section 28

### Related Invariants

- CI-06
- CI-12

---

## REL-REL-215

### Title

Membership Authority Definition

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A membership schema **SHOULD** define whether and what authority a membership relationship conveys.

### Rationale

The fact of membership must not be used as an implicit source of broad authority. Any authority arising from membership needs explicit schema semantics.

### Source

- REM-05-316
- `design-notes/05-relationship-model.md`, Section 28

### Related Invariants

- CI-06
- CI-12

---

## REL-REL-216

### Title

Membership Expiration Definition

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A membership schema **SHOULD** define applicable expiration behaviour.

### Rationale

Membership validity may be time-bound, renewable or condition-dependent. Explicit expiration semantics allow implementations to distinguish current membership from historical membership.

### Source

- REM-05-317
- `design-notes/05-relationship-model.md`, Section 28

### Related Invariants

- CI-12
- AI-09

---

## REL-REL-217

### Title

Membership Removal Rules

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A membership schema **SHOULD** define the rules under which membership may be removed or ended.

### Rationale

Termination semantics must identify the relevant authority and lifecycle rules rather than allowing either participant to silently rewrite the other's records.

### Source

- REM-05-318
- `design-notes/05-relationship-model.md`, Section 28

### Related Invariants

- CI-02
- CI-06
- AI-09

---

## REL-REL-218

### Title

Organisation Cannot Rewrite Member Repository

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An organisation **MUST NOT** rewrite a member's personal repository merely by virtue of the membership relationship.

### Rationale

The organisation controls its own declarations and authorised resources, not the member's independently controlled repository history.

### Source

- REM-05-319
- `design-notes/05-relationship-model.md`, Section 28

### Related Invariants

- CI-02
- CI-08

---

## REL-REL-219

### Title

Member Cannot Rewrite Organisation Membership Record

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A member **MUST NOT** rewrite the organisation's membership record merely by virtue of being its subject or participant.

### Rationale

Independent repository authority applies in both directions. A member may control the member's own declaration but does not thereby gain control over the organisation's record.

### Source

- REM-05-320
- `design-notes/05-relationship-model.md`, Section 28

### Related Invariants

- CI-02
- CI-08

---

# 4. Non-Normative Source Entries

The following REM-05 entries fall within this part's source range but were explicitly remediated by `REM-05R-01` and verified by `REM-05R-02` as non-normative model examples. They are retained here solely for complete traceability and **do not** receive `REL-REL` catalogue identifiers:

| REM identifier | Source example | Catalogue treatment |
|---|---|---|
| REM-05-291 | Organisation | Non-normative model example; no catalogue requirement created |
| REM-05-292 | Association | Non-normative model example; no catalogue requirement created |
| REM-05-293 | Project team | Non-normative model example; no catalogue requirement created |
| REM-05-294 | Community | Non-normative model example; no catalogue requirement created |
| REM-05-295 | Cooperative | Non-normative model example; no catalogue requirement created |

These examples illustrate possible formal-group forms in Section 27. Their presence in the source does not impose a protocol obligation to support any named group type.

---

# 5. Consolidation and Traceability Record

This part consolidates only requirements that express one source-defined functional set, admission-condition set or membership-state vocabulary:

- `REM-05-284` through `REM-05-288` are consolidated into `REL-REL-205`. Visibility, feed filtering, access, notifications and organisation are the five source-listed permitted uses of one personal-group construct and share `MAY` strength.
- `REM-05-296` through `REM-05-301` are consolidated into `REL-REL-208`. Invitation, acceptance, administrator approval, credential, payment and multi-party authorisation are the six source-listed optional conditions for formal membership and share `MAY` strength.
- `REM-05-303` through `REM-05-311` are consolidated into `REL-REL-210`. The nine source-listed membership modes or lifecycle states form one optional membership vocabulary and share `MAY` strength.

`REM-05-291` through `REM-05-295` are explicitly accounted for in Section 4 without normative catalogue creation.

No other REM-05 entries in the covered range are consolidated. Personal-group control, privacy, controller-only visibility, consent semantics and public-presentation integrity remain independently meaningful. Formal-group identity, governance and independent verifiability remain separate. The seven membership-schema definition recommendations remain separate because issuer, acceptance, visibility, role, authority, expiration and removal are independently meaningful and testable dimensions. The two repository-authority prohibitions remain separate because they constrain opposite directions of control.

Every REM-05 identifier from `REM-05-279` through `REM-05-320` is therefore accounted for exactly once: either by an ordinary normative catalogue requirement or, for `REM-05-291` through `REM-05-295`, by explicit non-normative traceability treatment.

---

# 6. Editorial QA Record

## Scope verification

- Part 11 begins at `REM-05-279`, immediately after Part 10's final covered requirement `REM-05-278`.
- Coverage ends at `REM-05-320`, the end of source Section 28.
- Section 29 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 26–28.

## Numbering verification

- First catalogue requirement: `REL-REL-200`.
- Final catalogue requirement: `REL-REL-219`.
- Catalogue numbering continues directly from Part 10's `REL-REL-199`.
- Catalogue identifiers in this part are continuous and unique.
- No catalogue-number gaps were introduced for `REM-05-291` through `REM-05-295`; those entries are non-normative and intentionally receive no `REL-REL` identifiers.

## Traceability verification

- Every REM-05 identifier in the covered range is explicitly accounted for.
- Consolidated requirements retain all contributing REM-05 identifiers.
- `REM-05-291` through `REM-05-295` remain non-normative and are not converted into ordinary catalogue requirements.
- Normative strength is preserved from the verified extraction.
- Personal-group uses remain `MAY` rather than becoming mandatory features.
- Formal-group admission conditions remain optional `MAY` conditions.
- Formal membership's independent-verifiability recommendation remains `SHOULD` rather than `MUST`.
- Membership modes and lifecycle states remain optional `MAY` capabilities.
- All seven membership-schema definition requirements retain `SHOULD` strength.
- Both repository-authority boundaries retain `MUST NOT` strength.

## Status-boundary verification

This part directly encounters the first special remediation range identified by `REM-05R-02`:

- `REM-05-291` through `REM-05-295` are correctly retained only as non-normative model examples and excluded from ordinary normative catalogue numbering.

The remaining special treatments continue to bind later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part preserves the constitutional distinction between unilateral personal organisation and formal membership. A personal group may be private even from the identities it contains, and inclusion cannot be converted into a claim of consent. Formal groups may instead establish governance and admission conditions, with membership preferably represented through independently verifiable relationship records. Membership semantics remain schema-defined, while organisation and member retain independent control of their respective repositories and declarations.

The next catalogue part should begin with `REM-05-321` / source Section 29 and continue catalogue numbering from `REL-REL-220`.

<!-- Part 12 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 12 — Relationship Requests and Acceptance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing consent-based relationship requests, target responses, acceptance records and schema-defined relationship activation.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-220`, following Part 11's coverage of personal groups, formal groups and membership. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 29–30 and REM-05 requirements `REM-05-321` through `REM-05-342`.

It defines normative requirements governing:

- request-based initiation of consent-requiring relationships;
- relationship-request identity, type, context, role, expiration, visibility and evidence content;
- target acceptance, decline, ignore, counter-proposal and future-request blocking options;
- the non-active status of a request before activation;
- independently authorised acceptance records;
- request-to-acceptance traceability;
- schema-defined activation conditions;
- mutual-friendship dual-record activation;
- organisation-membership approval, acceptance and credential conditions.

Section 31 relationship termination and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-220

### Title

Request-Based Initiation for Consent-Requiring Relationships

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A relationship requiring consent **MUST** begin with a request record or protocol message.

### Rationale

Consent must be preceded by an identifiable proposal rather than inferred from unilateral relationship creation. The request establishes the object to which the target may respond without itself establishing the relationship.

### Source

- REM-05-321
- `design-notes/05-relationship-model.md`, Section 29

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-221

### Title

Relationship Request Participant Identification

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A relationship request **SHOULD** identify both the requesting identity and the target identity.

### Rationale

A consent request must be attributable to its proposer and addressed to the identity whose consent is sought. Both dimensions are parts of the same request-participant structure and share the source's recommended strength.

### Source

- REM-05-322
- REM-05-323
- `design-notes/05-relationship-model.md`, Section 29

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-222

### Title

Relationship Request Type

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A relationship request **SHOULD** identify the proposed relationship type.

### Rationale

The target must be able to determine the relationship semantics being proposed before deciding whether to accept them.

### Source

- REM-05-324
- `design-notes/05-relationship-model.md`, Section 29

### Related Invariants

- CI-12

---

## REL-REL-223

### Title

Relationship Request Context

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A relationship request **SHOULD** identify the context in which the proposed relationship would apply.

### Rationale

Where relationship meaning is context-specific, the target's consent must relate to that bounded context rather than being silently broadened into a global relationship.

### Source

- REM-05-325
- `design-notes/05-relationship-model.md`, Section 29

### Related Invariants

- CI-12

---

## REL-REL-224

### Title

Relationship Request Role

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A relationship request **SHOULD** identify any role being requested.

### Rationale

A proposed role is part of the relationship semantics to which the target may consent and must remain distinguishable from any separate authority that role may convey.

### Source

- REM-05-326
- `design-notes/05-relationship-model.md`, Section 29

### Related Invariants

- CI-06
- CI-12

---

## REL-REL-225

### Title

Relationship Request Expiration

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A relationship request **SHOULD** identify its expiration or the proposed relationship's relevant expiration condition.

### Rationale

Temporal bounds prevent stale proposals from remaining indefinitely actionable and allow the target to understand any time limitation attached to the proposed relationship.

### Source

- REM-05-327
- `design-notes/05-relationship-model.md`, Section 29

### Related Invariants

- AI-09

---

## REL-REL-226

### Title

Relationship Request Visibility Proposal

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A relationship request **SHOULD** identify the proposed visibility of the resulting relationship.

### Rationale

Consent to a relationship type must not silently become consent to an undisclosed public or otherwise broader visibility state.

### Source

- REM-05-328
- `design-notes/05-relationship-model.md`, Section 29

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-227

### Title

Relationship Request Supporting Evidence

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A relationship request **SHOULD** include or reference supporting evidence where relevant.

### Rationale

Evidence may be required by the applicable relationship schema or may provide information necessary for the target to evaluate the proposal.

### Source

- REM-05-329
- `design-notes/05-relationship-model.md`, Section 29

### Related Invariants

- CI-10

---

## REL-REL-228

### Title

Relationship Request Response Options

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

The target of a relationship request **MAY** accept, decline or ignore the request; issue a counter-proposal; or block future relationship requests from the requesting identity or for the applicable request category.

### Rationale

Section 29 defines these as alternative response options available to the target. They express one target-control capability while preserving non-response, rejection, negotiation and future-request control as distinct outcomes rather than forms of consent.

### Source

- REM-05-330
- REM-05-331
- REM-05-332
- REM-05-333
- REM-05-334
- `design-notes/05-relationship-model.md`, Section 29

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-229

### Title

Relationship Request Is Not Active Reciprocal Relationship

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A relationship request **MUST NOT** be treated or presented as an active reciprocal relationship.

### Rationale

A request records the requester's proposal but does not establish the target's independent declaration or approval. Treating the request as active would manufacture reciprocal consent.

### Source

- REM-05-335
- `design-notes/05-relationship-model.md`, Section 29

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-230

### Title

Independent Acceptance Record

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Acceptance of a consent-based relationship **SHOULD** create an independently authorised record in the accepting identity's repository.

### Rationale

The accepting identity's record establishes that identity's own declaration. Keeping it independently authorised prevents the requester from controlling or rewriting the target's consent record.

### Source

- REM-05-336
- `design-notes/05-relationship-model.md`, Section 30

### Related Invariants

- CI-02
- CI-08
- CI-10

---

## REL-REL-231

### Title

Acceptance-to-Proposal Reference

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An acceptance record **MAY** reference the original relationship proposal.

### Rationale

A reference preserves lifecycle traceability between proposal and acceptance while leaving the two records independently authorised and controlled.

### Source

- REM-05-337
- `design-notes/05-relationship-model.md`, Section 30

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-232

### Title

Schema-Governed Relationship Activation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A consent-based relationship **MUST** become active only after all activation conditions defined by its schema have been satisfied.

### Rationale

Acceptance alone may not be sufficient where a relationship schema also requires matching records, credentials, organisational approvals or other conditions. Activation therefore follows the schema rather than a generic acceptance event.

### Source

- REM-05-338
- `design-notes/05-relationship-model.md`, Section 30

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-233

### Title

Mutual-Friendship Dual-Record Activation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A mutual-friendship schema **MAY** require two independently authorised active relationship records before the friendship is considered active.

### Rationale

A mutual friendship may require an active declaration from each participant. Each identity retains control of its own record rather than relying on one party's record to manufacture reciprocity.

### Source

- REM-05-339
- `design-notes/05-relationship-model.md`, Section 30

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-234

### Title

Organisation-Membership Activation Conditions

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An organisation-membership schema **MAY** require organisation approval, prospective-member acceptance, a valid membership credential, or an applicable combination of those conditions before membership becomes active.

### Rationale

Section 30 presents these as possible organisation-membership activation conditions. They remain schema-selected options rather than universal requirements, while the general rule that all selected activation conditions must be satisfied remains mandatory under `REL-REL-232`.

### Source

- REM-05-340
- REM-05-341
- REM-05-342
- `design-notes/05-relationship-model.md`, Section 30

### Related Invariants

- CI-02
- CI-10
- CI-12

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express one source-defined structural pair or option set:

- `REM-05-322` and `REM-05-323` are consolidated into `REL-REL-221`. Requesting identity and target identity are the two participant identifiers of the same request structure and share the source's `SHOULD` strength.
- `REM-05-330` through `REM-05-334` are consolidated into `REL-REL-228`. Accept, decline, ignore, counter-propose and block future requests are the source-defined target response options and share `MAY` strength. The consolidation does not imply semantic equivalence among the outcomes.
- `REM-05-340` through `REM-05-342` are consolidated into `REL-REL-234`. Organisation approval, member acceptance and valid membership credential are the source-listed optional activation conditions for organisation membership.

No other REM-05 entries in the covered range are consolidated. Relationship type, context, requested role, expiration, visibility and supporting evidence remain separate request fields because each communicates independently meaningful information. The request's non-active status remains separate from response options. Acceptance-record creation, proposal linkage, schema-governed activation and mutual-friendship dual-record semantics remain independently meaningful lifecycle requirements.

All REM-05 requirements from `REM-05-321` through `REM-05-342` are represented exactly once in the catalogue mapping, either independently or through the three explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 12 begins at `REM-05-321`, immediately after Part 11's final covered requirement `REM-05-320`.
- Coverage ends at `REM-05-342`, the end of source Section 30.
- Section 31 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 29–30.

## Numbering verification

- First catalogue requirement: `REL-REL-220`.
- Final catalogue requirement: `REL-REL-234`.
- Catalogue numbering continues directly from Part 11's `REL-REL-219`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Request-based initiation remains `MUST` for consent-requiring relationships.
- Request content fields retain `SHOULD` strength.
- Target response options retain `MAY` strength and are not interpreted as equivalent consent outcomes.
- A request remains explicitly non-active under `MUST NOT` semantics.
- Independent acceptance-record creation retains `SHOULD` strength.
- Proposal referencing remains `MAY`.
- Schema-defined activation remains `MUST`.
- Mutual-friendship and organisation-membership activation examples remain `MAY` schema options.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part preserves consent as an independently authorised lifecycle rather than a side effect of one party's declaration. A request establishes a proposal, not a reciprocal relationship; the target controls its response; acceptance should produce the accepting identity's own record; and active relationship state remains contingent on the applicable schema's activation conditions. This structure permits simple consent flows while also supporting relationships that require reciprocal records, organisational approval or credential evidence.

The next catalogue part should begin with `REM-05-343` / source Section 31 and continue catalogue numbering from `REL-REL-235`.

<!-- Part 13 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 13 — Relationship Termination, Revocation and Disputes

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing relationship termination, revocation of authority-bearing relationships and disputes concerning relationship assertions.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-235`, following Part 12's coverage of relationship requests and acceptance. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 31–33 and REM-05 requirements `REM-05-343` through `REM-05-371`.

It defines normative requirements governing:

- source-controlled relationship termination;
- termination effects for unilateral and reciprocal relationships;
- historical relationship retention and integrity;
- revocation of authority-bearing relationships;
- revocation identification, provenance, timing, reason, capability scope and prior-action treatment;
- rejection of new actions after authority revocation;
- historical proof of previously valid authority;
- relationship disputes and separately attributable counterclaims;
- non-destructive dispute representation;
- dispute presentation;
- the boundary between protocol evidence and legal truth;
- preservation of claim and counterclaim attribution.

Section 34 blocks and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-235

### Title

Source-Controlled Relationship Termination

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A source identity **MUST** be able to terminate a relationship declaration that it controls.

### Rationale

Relationship portability and independent authority require the Source to retain lifecycle control over its own declaration without gaining authority over another identity's records.

### Source

- REM-05-343
- `design-notes/05-relationship-model.md`, Section 31

### Related Invariants

- CI-02
- AI-09

---

## REL-REL-236

### Title

Unilateral Relationship Termination Effect

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

For a unilateral relationship, termination by the Source **SHOULD** make that relationship inactive immediately unless the governing schema specifies a different valid transition.

### Rationale

A unilateral declaration depends on the Source's continuing authorisation. Its withdrawal should therefore normally end the active state without requiring consent from the Target.

### Source

- REM-05-344
- `design-notes/05-relationship-model.md`, Section 31

### Related Invariants

- CI-02
- AI-09

---

## REL-REL-237

### Title

Reciprocal Withdrawal Deactivates Mutual State

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

When one participant withdraws from a reciprocal relationship, the shared or derived mutual state **SHOULD** become inactive.

### Rationale

A mutual state depends on the continuing participation of both parties. Withdrawal ends that operational reciprocity without rewriting either participant's independently controlled history.

### Source

- REM-05-345
- `design-notes/05-relationship-model.md`, Section 31

### Related Invariants

- CI-02
- CI-10
- AI-09

---

## REL-REL-238

### Title

Historical Relationship Retention

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A participant **MAY** retain a historical record of a terminated relationship where the governing schema and applicable visibility rules permit that retention and disclosure.

### Rationale

Termination need not erase legitimate history, but historical continuity remains bounded by the relationship schema and visibility controls. Retention does not reactivate the relationship.

### Source

- REM-05-346
- REM-05-347
- REM-05-348
- `design-notes/05-relationship-model.md`, Section 31

### Related Invariants

- CI-10
- AI-09

---

## REL-REL-239

### Title

Termination Cannot Falsify Another Party's History

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Termination **MUST NOT** allow one party to alter, erase, misrepresent or otherwise falsify another party's historical relationship record.

### Rationale

Each participant remains authoritative over its own declaration and history. Ending a relationship cannot confer retrospective control over another party's independently maintained record.

### Source

- REM-05-349
- `design-notes/05-relationship-model.md`, Section 31

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-240

### Title

Authority-Bearing Relationship Revocation Support

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay implementations **MUST** support revocation for authority-bearing relationships.

### Rationale

Authority-bearing relationships can enable consequential actions. A protocol that permits authority grants without a revocation mechanism would allow obsolete or withdrawn authority to remain operational.

### Source

- REM-05-350
- `design-notes/05-relationship-model.md`, Section 32

### Related Invariants

- CI-06
- AI-09

---

## REL-REL-241

### Title

Relationship Revocation Metadata

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship revocation **SHOULD** identify the affected relationship record, revoking authority, effective time, reason where appropriate, affected capabilities, and whether actions validly completed before the effective revocation time remain valid.

### Rationale

These source-defined dimensions together establish what is revoked, who authorised the revocation, when it takes effect, why it occurred where appropriate, which powers cease, and how prior valid actions are treated. Keeping them explicit supports auditability and partial revocation without assuming retroactive invalidation.

### Source

- REM-05-351
- REM-05-352
- REM-05-353
- REM-05-354
- REM-05-355
- REM-05-356
- `design-notes/05-relationship-model.md`, Section 32

### Related Invariants

- CI-06
- CI-10
- AI-09

---

## REL-REL-242

### Title

Rejection of New Actions After Authority Revocation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

After an authority-bearing relationship has been revoked, all new actions that depend on the revoked authority **MUST** be rejected from the revocation's effective time.

### Rationale

Revocation must have operational effect. Continuing to accept new actions under revoked authority would make the revocation record informational rather than enforceable.

### Source

- REM-05-357
- `design-notes/05-relationship-model.md`, Section 32

### Related Invariants

- CI-06
- AI-09

---

## REL-REL-243

### Title

Historical Proof of Revoked Authority

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

The system **MAY** retain verifiable historical evidence that an authority-bearing relationship was valid during an earlier period, provided the retained proof preserves sufficient temporal context to distinguish that earlier valid period from the current revoked state.

### Rationale

Revocation ends current authority but need not erase evidence that the authority previously existed. Temporal context is necessary to prevent historical proof from being mistaken for a current grant.

### Source

- REM-05-358
- REM-05-359
- `design-notes/05-relationship-model.md`, Section 32

### Related Invariants

- CI-06
- CI-10
- AI-09

---

## REL-REL-244

### Title

Relationship Dispute Capability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Identity **MUST** be able to issue a dispute against a relationship assertion concerning that identity or its controlled interests.

### Rationale

Relay preserves attributable claims rather than treating every assertion as uncontested truth. An affected identity therefore needs an independently attributable mechanism for recording disagreement.

### Source

- REM-05-360
- `design-notes/05-relationship-model.md`, Section 33

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-245

### Title

Separate Dispute Representation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A relationship dispute **SHOULD** be represented as a separate record or separately attributable protocol object rather than by modifying the original assertion.

### Rationale

Separate representation preserves the provenance and integrity of both the original claim and the counterclaim, allowing each to be evaluated independently.

### Source

- REM-05-361
- `design-notes/05-relationship-model.md`, Section 33

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-246

### Title

Non-Destructive Relationship Disputes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Creating a relationship dispute **MUST NOT** automatically delete, rewrite or alter the original relationship assertion.

### Rationale

A counterclaim does not grant its issuer authority over the original claimant's record. Both claims must remain independently attributable unless a separately authorised process changes the original record.

### Source

- REM-05-362
- REM-05-363
- `design-notes/05-relationship-model.md`, Section 33

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-247

### Title

Relationship Dispute Presentation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

When presenting a relationship dispute, an application **MAY** display the disputed assertion, its issuer, permitted supporting evidence, the attributable dispute and the current verification status.

### Rationale

Section 33 defines these as optional presentation elements that together can communicate the claim, provenance, evidence, counterclaim and current evidentiary state. Display remains subject to visibility, access and safety constraints.

### Source

- REM-05-364
- REM-05-365
- REM-05-366
- REM-05-367
- REM-05-368
- `design-notes/05-relationship-model.md`, Section 33

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-248

### Title

No Automatic Protocol Determination of Legal Truth

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The Relay protocol **MUST NOT** treat the existence of an assertion, dispute or protocol-level verification result as automatic determination of legal truth.

### Rationale

Protocol records preserve claims, evidence and verification states but cannot substitute automatically for competent legal processes or authorities where legal truth is contested.

### Source

- REM-05-369
- `design-notes/05-relationship-model.md`, Section 33

### Related Invariants

- CI-10

---

## REL-REL-249

### Title

Attributable Claims and Counterclaims

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay **MUST** preserve attribution for both relationship claims and relationship counterclaims or disputes.

### Rationale

The protocol's role in a dispute is to preserve who asserted what, including disagreement, rather than silently merging claims or determining which party is legally correct.

### Source

- REM-05-370
- REM-05-371
- `design-notes/05-relationship-model.md`, Section 33

### Related Invariants

- CI-02
- CI-10

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express one source-defined permission subject to source-defined constraints, one metadata structure, or inseparable paired integrity semantics:

- `REM-05-346` through `REM-05-348` are consolidated into `REL-REL-238`. Historical retention is the source's `MAY` capability, while schema and visibility compliance are mandatory conditions on exercising that permission. The catalogue statement preserves both constraints rather than treating them as independent permissions.
- `REM-05-351` through `REM-05-356` are consolidated into `REL-REL-241`. Relationship record, revoking authority, effective time, reason where appropriate, affected capabilities and prior-action treatment are the six source-defined fields of one revocation-metadata recommendation and share `SHOULD` strength.
- `REM-05-358` and `REM-05-359` are consolidated into `REL-REL-243`. Historical proof is the source's `MAY` capability; preserving temporal context is a mandatory condition necessary to distinguish historical authority from current revoked state.
- `REM-05-362` and `REM-05-363` are consolidated into `REL-REL-246`. Deletion and alteration are the two source-prohibited destructive effects of creating a dispute and share `MUST NOT` strength.
- `REM-05-364` through `REM-05-368` are consolidated into `REL-REL-247`. Assertion, issuer, evidence, dispute and current verification status are the five source-defined optional dispute-presentation elements and share `MAY` strength.
- `REM-05-370` and `REM-05-371` are consolidated into `REL-REL-249`. Claims and counterclaims are the paired attributable records explicitly preserved by the source and share `MUST` strength.

No other REM-05 entries in the covered range are consolidated. Source-controlled termination, unilateral termination effects, reciprocal withdrawal, historical-integrity protection, revocation support, post-revocation enforcement, dispute capability, separate dispute representation and the legal-truth boundary remain independently meaningful and testable requirements.

All REM-05 requirements from `REM-05-343` through `REM-05-371` are represented exactly once in the catalogue mapping, either independently or through the six explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 13 begins at `REM-05-343`, immediately after Part 12's final covered requirement `REM-05-342`.
- Coverage ends at `REM-05-371`, the end of source Section 33.
- Section 34 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 31–33.

## Numbering verification

- First catalogue requirement: `REL-REL-235`.
- Final catalogue requirement: `REL-REL-249`.
- Catalogue numbering continues directly from Part 12's `REL-REL-234`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Source-controlled termination remains `MUST` capability.
- Unilateral termination and reciprocal withdrawal retain `SHOULD` strength.
- Historical retention remains optional while preserving mandatory schema, visibility and temporal-integrity constraints.
- Authority-bearing relationship revocation remains mandatory.
- Revocation metadata retains `SHOULD` strength.
- New actions based on revoked authority remain mandatory rejections.
- Dispute capability and attribution preservation remain mandatory.
- Separate dispute representation remains `SHOULD`.
- Dispute creation remains prohibited from deleting or altering the original assertion.
- Dispute presentation remains optional.
- Relay remains prohibited from treating protocol records as automatic determinations of legal truth.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part preserves independent control across the end of a relationship as carefully as at its creation. A Source can terminate its own declaration without rewriting another party's history; revocation must make withdrawn authority operationally unusable while permitting properly contextualised historical proof; and disputes remain separately attributable counterclaims rather than destructive edits to the original assertion. Relay consequently preserves evidence and disagreement without automatically converting protocol state into a determination of legal truth.

The next catalogue part should begin with `REM-05-372` / source Section 34 and continue catalogue numbering from `REL-REL-250`.

<!-- Part 14 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 14 — Blocks and Mutes

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing blocks and mutes as distinct user-controlled relationship and preference mechanisms.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-250`, following Part 13's coverage of termination, revocation and disputes. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 34–35 and REM-05 requirements `REM-05-372` through `REM-05-399`.

It defines normative requirements governing:

- block representation and enforcement;
- block effects on visibility, interaction, relationships, event delivery and discovery;
- block privacy and notification treatment;
- the distinction between blocking, protocol-level deletion and provider suspension;
- mute representation and interaction semantics;
- mute targets and scope;
- mute privacy;
- application-level and repository-level mute storage;
- mute portability and reasonable user expectations of continuity.

Section 36 trust relationships and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-250

### Title

Block Relationship Representation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A block **MUST** be represented as a private or restricted relationship declaration by a Source identity against a Target identity.

### Rationale

A block is controlled by the blocking identity and expresses an interaction restriction rather than a reciprocal relationship requiring Target approval.

### Source

- REM-05-372
- `design-notes/05-relationship-model.md`, Section 34

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-251

### Title

Block Interaction Enforcement

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

Applications and providers processing a valid block **MUST** apply it as an instruction to prevent or reduce interaction with the Target according to applicable policy and capability.

### Rationale

A block must have operational effect. Its precise consequences may vary by application or provider, but processing a valid block cannot ignore its interaction-control semantics.

### Source

- REM-05-373
- `design-notes/05-relationship-model.md`, Section 34

### Related Invariants

- CI-10

---

## REL-REL-252

### Title

Block Interaction and Visibility Effects

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A block **MAY** prevent, suppress, filter or reduce applicable content visibility, replies, mentions, follows, messages, relationship requests, event delivery and discovery involving the blocked identity.

### Rationale

Section 34 identifies these as representative effects through which applications and providers may implement the block's interaction-control purpose. They are optional effects rather than a mandatory closed bundle, allowing policy and capability to determine the precise enforcement surface.

### Source

- REM-05-374
- REM-05-375
- REM-05-376
- REM-05-377
- REM-05-378
- REM-05-379
- REM-05-380
- REM-05-381
- `design-notes/05-relationship-model.md`, Section 34

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-253

### Title

Block Privacy by Default

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A block relationship **SHOULD** be private or otherwise restricted from unauthorised disclosure by default.

### Rationale

Block state can itself be sensitive. Default restriction reduces unnecessary disclosure, retaliation and safety risks while allowing explicit policy to govern exceptional cases.

### Source

- REM-05-382
- `design-notes/05-relationship-model.md`, Section 34

### Related Invariants

- CI-10

---

## REL-REL-254

### Title

No Presumed Block Notification

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement

A blocked Target **MUST NOT** be assumed to require notification merely because a block exists.

### Rationale

The source expressly permits blocks to remain undisclosed to their targets. Treating notification as inherent would undermine the privacy and safety properties of blocking.

### Source

- REM-05-383
- `design-notes/05-relationship-model.md`, Section 34

### Related Invariants

- CI-10

---

## REL-REL-255

### Title

Policy-Required Block Notification

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application, provider or governing policy **MAY** require or perform notification of a blocked Target where such notification is explicitly applicable.

### Rationale

Although block notification is not presumed, Section 34 allows application or policy requirements to create an exception. Such notification should arise from an explicit applicable rule rather than from the block relationship itself.

### Source

- REM-05-384
- REM-05-385
- `design-notes/05-relationship-model.md`, Section 34

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-256

### Title

Block Is Not Protocol-Level Deletion

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A block **MUST NOT** be interpreted as protocol-level deletion of the blocked identity, its records or its relationships.

### Rationale

Blocking changes interaction and visibility behaviour; it does not erase canonical state. Deletion is a separate lifecycle operation with different authority and effects.

### Source

- REM-05-386
- `design-notes/05-relationship-model.md`, Section 34

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-257

### Title

Block Is Not Provider Suspension

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A block **MUST NOT** be interpreted as suspension of the blocked identity by a Relay Provider.

### Rationale

Provider suspension is an administrative or security action exercised under separate authority. A user's block cannot manufacture provider-level enforcement status.

### Source

- REM-05-387
- `design-notes/05-relationship-model.md`, Section 34

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-258

### Title

Mute Preference Representation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A mute **MUST** be represented as a preference that reduces visibility or notifications without necessarily preventing interaction.

### Rationale

A mute is semantically distinct from a block. Its defining function is filtering what the user sees or is notified about, not necessarily prohibiting interaction with the muted target.

### Source

- REM-05-388
- `design-notes/05-relationship-model.md`, Section 35

### Related Invariants

- CI-10

---

## REL-REL-259

### Title

Mute Does Not Imply Interaction Prevention

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A mute **MUST NOT** automatically be interpreted as preventing all interaction with the muted Target.

### Rationale

Replies, messages or relationship requests may remain possible while visibility or notifications are reduced. Treating a mute as a block would collapse two distinct user controls.

### Source

- REM-05-389
- `design-notes/05-relationship-model.md`, Section 35

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-260

### Title

Mute Target Scope

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A mute **MAY** target a Relay Identity, record collection, topic, specific Relay Record or defined relationship type.

### Rationale

Section 35 defines these as optional scopes of the same filtering preference. Supporting multiple target classes allows users to suppress unwanted visibility or notifications without unnecessarily muting broader entities or relationships.

### Source

- REM-05-390
- REM-05-391
- REM-05-392
- REM-05-393
- REM-05-394
- `design-notes/05-relationship-model.md`, Section 35

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-261

### Title

Mute Privacy by Default

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A mute **SHOULD** be private by default.

### Rationale

A mute normally expresses the user's private visibility or notification preference. The muted party ordinarily has no operational need to know that the preference exists.

### Source

- REM-05-395
- `design-notes/05-relationship-model.md`, Section 35

### Related Invariants

- CI-10

---

## REL-REL-262

### Title

Mute Storage Scope

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A mute **MAY** be maintained as an application-level preference or as a repository-level preference.

### Rationale

Section 35 permits both local and repository-backed mute state. Application storage can suit deliberately local preferences, while repository storage can support continuity across compatible applications.

### Source

- REM-05-396
- REM-05-397
- `design-notes/05-relationship-model.md`, Section 35

### Related Invariants

- CI-03
- CI-10

---

## REL-REL-263

### Title

Mute Portability

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A mute **MAY** be portable across compatible applications where the user reasonably expects the preference to survive an application change.

### Rationale

Portability can preserve user-controlled filtering across application replacement, but it is not universally required because some mutes may intentionally be application-local.

### Source

- REM-05-398
- `design-notes/05-relationship-model.md`, Section 35

### Related Invariants

- CI-03
- CI-10

---

## REL-REL-264

### Title

Mute Portability and Reasonable User Expectation

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

An implementation deciding whether to persist or migrate a mute **SHOULD** consider the user's reasonable expectation of continuity across application changes.

### Rationale

Portability should neither silently discard filtering that users reasonably expect to survive nor unexpectedly export a preference that users reasonably understand to be local.

### Source

- REM-05-399
- `design-notes/05-relationship-model.md`, Section 35

### Related Invariants

- CI-03
- CI-10

---

# 4. Consolidation and Traceability Record

This part consolidates only source requirements that form one explicit option set or one shared implementation choice:

- `REM-05-374` through `REM-05-381` are consolidated into `REL-REL-252`. Content visibility, replies, mentions, follows, messages, relationship requests, event delivery and discovery are the eight source-defined optional effects of a block and share `MAY` strength.
- `REM-05-384` and `REM-05-385` are consolidated into `REL-REL-255`. Application and provider/governing-policy notification are the source-defined policy exceptions to the rule that block notification is not presumed and share `MAY` strength.
- `REM-05-390` through `REM-05-394` are consolidated into `REL-REL-260`. Identity, collection, topic, record and relationship type are the five source-defined optional mute target scopes and share `MAY` strength.
- `REM-05-396` and `REM-05-397` are consolidated into `REL-REL-262`. Application-level and repository-level storage are the two source-defined implementation locations for mute preferences and share `MAY` strength.

No other REM-05 entries in the covered range are consolidated. Block representation, enforcement, privacy, notification presumption, deletion and suspension boundaries remain independently meaningful requirements. Mute representation, interaction semantics, privacy, portability and portability-expectation treatment likewise remain independently testable.

All REM-05 requirements from `REM-05-372` through `REM-05-399` are represented exactly once in the catalogue mapping, either independently or through the four explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 14 begins at `REM-05-372`, immediately after Part 13's final covered requirement `REM-05-371`.
- Coverage ends at `REM-05-399`, the end of source Section 35 and REM-05 Part 7.
- Section 36 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 34–35.

## Numbering verification

- First catalogue requirement: `REL-REL-250`.
- Final catalogue requirement: `REL-REL-264`.
- Catalogue numbering continues directly from Part 13's `REL-REL-249`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Block representation and enforcement remain mandatory.
- Block effects remain optional and are not converted into a mandatory closed bundle.
- Block privacy retains `SHOULD` strength.
- Block notification is not presumed, while explicit application or policy notification remains optional.
- Blocks remain distinct from protocol-level deletion and provider suspension under `MUST NOT` semantics.
- Mute representation remains mandatory while automatic interaction prevention remains prohibited.
- Mute target classes remain optional.
- Mute privacy retains `SHOULD` strength.
- Application-level and repository-level storage remain optional implementation choices.
- Portability remains optional and its user-expectation criterion retains `SHOULD` strength.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part keeps blocks and mutes semantically distinct while preserving both as user-controlled safety and preference mechanisms. A block is a private or restricted relationship declaration with enforceable interaction-control semantics, but it does not delete protocol state or suspend an identity at provider level. A mute is a visibility or notification preference that need not prevent interaction and may remain local or become portable according to the user's reasonable expectation of continuity. Neither mechanism silently acquires broader authority than the source model grants it.

The next catalogue part should begin with `REM-05-400` / source Section 36 and continue catalogue numbering from `REL-REL-265`.

<!-- Part 15 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 15 — Trust, Endorsements and Derived Reputation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing scoped trust relationships, endorsements and reputation as a derived rather than canonical relationship layer.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-265`, following Part 14's coverage of blocks and mutes. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 36–38 and REM-05 requirements `REM-05-400` through `REM-05-438`.

It defines normative requirements governing:

- attributable and purpose-scoped trust declarations;
- trust targets and category limitations;
- prohibition on inferring universal trust from narrow trust;
- endorsement semantics and supported subjects;
- endorsement attribution, context, time, visibility and evidence metadata;
- endorser control and anti-fabrication requirements;
- the absence of a protocol-defined universal reputation score in Relay v0.1;
- permissible inputs to contextual reputation derivation;
- methodological plurality among reputation services;
- reputation-result provenance, context, freshness and limitations;
- separation of derived reputation results from canonical relationship records.

Section 39 relationship privacy risks and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-265

### Title

Scoped Attributable Trust Relationship

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay trust relationship **MUST** represent an attributable choice by the Source identity to rely on a Target for a defined purpose, and every such trust relationship **MUST** define the scope within which that reliance applies.

### Rationale

Trust in Relay is a source-controlled declaration of reliance, not an objective or universal property of the Target. Purpose and scope are therefore integral to the relationship's meaning rather than optional descriptive metadata.

### Source

- REM-05-400
- REM-05-404
- `design-notes/05-relationship-model.md`, Section 36

### Related Invariants

- CI-02
- CI-12

---

## REL-REL-266

### Title

Trust Target Types

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A trust relationship **MUST** be capable of targeting a Relay Identity, a service or an organisation for a defined reliance, recommendation, moderation, verification or other scoped purpose.

### Rationale

Section 36 demonstrates trust across identity, service and organisational targets. These target forms share the same scoped-trust semantics and must remain addressable without converting trust in one function into general trust in the Target.

### Source

- REM-05-401
- REM-05-402
- REM-05-403
- `design-notes/05-relationship-model.md`, Section 36

### Related Invariants

- CI-02
- CI-12

---

## REL-REL-267

### Title

Trust Purpose Identification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A trust relationship's context **MUST** be capable of identifying the purpose for which trust is granted.

### Rationale

Purpose supplies the primary semantic boundary for a trust declaration and prevents reliance for one function from being silently interpreted as reliance for another.

### Source

- REM-05-405
- `design-notes/05-relationship-model.md`, Section 36

### Related Invariants

- CI-12

---

## REL-REL-268

### Title

Trust Category Limitation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A trust relationship **MUST** support further limitation by categories relevant to its declared purpose.

### Rationale

Category scoping allows a Source to rely on the same Target for some judgements or functions but not others, preserving granular control within the broader purpose.

### Source

- REM-05-406
- `design-notes/05-relationship-model.md`, Section 36

### Related Invariants

- CI-12

---

## REL-REL-269

### Title

No Universal Trust Inference From Scoped Trust

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application or derived service **MUST NOT** infer or present a general universal trust score from a trust relationship limited to a particular purpose, category or context.

### Rationale

A narrow declaration of reliance cannot legitimately be transformed into a broad reputation or trust judgement that the Source did not make.

### Source

- REM-05-407
- `design-notes/05-relationship-model.md`, Section 36

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-270

### Title

Directed Attributable Endorsement

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay endorsement **MUST** be represented as a directed assertion by an endorsing identity expressing support for a defined Target or subject.

### Rationale

An endorsement is attributable to the endorser and communicates that identity's support. It does not become an assertion authored or controlled by the endorsed Target.

### Source

- REM-05-408
- `design-notes/05-relationship-model.md`, Section 37

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-271

### Title

Endorsement Target and Subject Support

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An endorsement **MUST** be capable of expressing support for a person represented by a Relay Identity, a specific Relay Record, a defined skill or a defined claim.

### Rationale

Section 37 defines person, record, skill and claim as supported endorsement subjects. Treating them as one target-and-subject capability preserves their shared mandatory support requirement while allowing schemas to distinguish their representation.

### Source

- REM-05-409
- REM-05-410
- REM-05-411
- REM-05-412
- `design-notes/05-relationship-model.md`, Section 37

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-272

### Title

Endorsement Structural Metadata

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

An endorsement **SHOULD** identify the endorser, Target, subject, relevant context, issue date or time, visibility or access classification, and whether supporting evidence is included or referenced.

### Rationale

These source-defined dimensions establish attribution, semantic scope, temporal context, disclosure treatment and evidentiary status. Together they make an endorsement independently interpretable without broadening its meaning beyond what the endorser asserted.

### Source

- REM-05-413
- REM-05-414
- REM-05-415
- REM-05-416
- REM-05-417
- REM-05-418
- REM-05-419
- `design-notes/05-relationship-model.md`, Section 37

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-273

### Title

Specific Endorsement Subject Context

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An endorsement's context **MUST** be capable of identifying a specific subject such as a skill or professional domain.

### Rationale

Specific subject context prevents a narrow endorsement from being interpreted as broad or unconditional support for the Target.

### Source

- REM-05-420
- `design-notes/05-relationship-model.md`, Section 37

### Related Invariants

- CI-12

---

## REL-REL-274

### Title

Endorser Control of Endorsement

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The endorsing identity **MUST** retain control over its endorsement declaration.

### Rationale

The endorsement expresses the endorser's assertion and therefore remains under the endorser's independent authority throughout its lifecycle.

### Source

- REM-05-421
- `design-notes/05-relationship-model.md`, Section 37

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-275

### Title

Target Cannot Rewrite or Fabricate Endorsement

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The Target of an endorsement **MUST NOT** be permitted to rewrite the endorser's endorsement record or create an endorsement falsely attributed to another identity.

### Rationale

Both rewriting and fabrication would transfer authorship or control away from the actual endorser and destroy the endorsement's attributable integrity.

### Source

- REM-05-422
- REM-05-423
- `design-notes/05-relationship-model.md`, Section 37

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-276

### Title

No Universal Reputation Score in Relay v0.1

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay v0.1 **SHOULD NOT** define or mandate a universal reputation score applicable across identities, applications or contexts.

### Rationale

Reputation is contextual and method-dependent. Establishing one protocol-level universal score would collapse differing purposes, inputs and application judgements into an apparently canonical assessment.

### Source

- REM-05-424
- `design-notes/05-relationship-model.md`, Section 38

### Related Invariants

- CI-12

---

## REL-REL-277

### Title

Contextual Reputation Inputs

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A reputation application or service **MAY** derive a contextual reputation result from relationship records, credentials, endorsements, attributable activity, moderation labels, application-specific behaviour and attributable community participation.

### Rationale

Section 38 identifies these as permissible reputation inputs rather than a mandatory or exhaustive formula. Each service may select inputs appropriate to its declared context while preserving the provenance and limitations of the resulting derivation.

### Source

- REM-05-425
- REM-05-426
- REM-05-427
- REM-05-428
- REM-05-429
- REM-05-430
- REM-05-431
- `design-notes/05-relationship-model.md`, Section 38

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-278

### Title

Reputation Methodological Plurality

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** permit different applications or services to calculate reputation using different methodologies and inputs.

### Rationale

A derived reputation result belongs to the service that computes it, not to the protocol as a canonical assessment. Methodological plurality preserves application autonomy and contextual interpretation.

### Source

- REM-05-432
- `design-notes/05-relationship-model.md`, Section 38

### Related Invariants

- CI-12

---

## REL-REL-279

### Title

Derived Reputation Result Provenance and Limitations

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every derived reputation result **MUST** identify the application or service that produced it, the source inputs or input categories used, the relevant interpretive context, the calculation or last-update time, and material limitations affecting its coverage, accuracy or interpretation.

### Rationale

These source-defined dimensions make a derived result attributable and interpretable. They allow consumers to distinguish who calculated the result, what informed it, where it applies, how current it is and what uncertainty or incompleteness constrains its use.

### Source

- REM-05-433
- REM-05-434
- REM-05-435
- REM-05-436
- REM-05-437
- `design-notes/05-relationship-model.md`, Section 38

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-280

### Title

Separation of Reputation Result From Source Relationships

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A derived reputation result **MUST** remain a separate object or view from the underlying relationship records used to calculate it.

### Rationale

Derived reputation must not overwrite, replace or become the canonical owner of source relationships. The underlying records retain their own provenance, authority and lifecycle independently of any score or derived assessment.

### Source

- REM-05-438
- `design-notes/05-relationship-model.md`, Section 38

### Related Invariants

- CI-02
- CI-10

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that form a single source-defined semantic unit, supported target set, metadata structure or option set:

- `REM-05-400` and `REM-05-404` are consolidated into `REL-REL-265`. Attributable reliance for a defined purpose and mandatory scoping are inseparable defining semantics of a Relay trust relationship and share `MUST` strength.
- `REM-05-401` through `REM-05-403` are consolidated into `REL-REL-266`. Identity, service and organisation are the three source-demonstrated mandatory trust target capabilities and share `MUST` strength.
- `REM-05-409` through `REM-05-412` are consolidated into `REL-REL-271`. Person, record, skill and claim are the source-defined endorsement target or subject forms and share mandatory support strength.
- `REM-05-413` through `REM-05-419` are consolidated into `REL-REL-272`. Endorser, Target, subject, context, date, visibility and evidence inclusion are the seven source-defined endorsement metadata recommendations and share `SHOULD` strength.
- `REM-05-422` and `REM-05-423` are consolidated into `REL-REL-275`. Rewriting and fabrication are the paired source prohibitions protecting endorsement attribution and share `MUST NOT` strength.
- `REM-05-425` through `REM-05-431` are consolidated into `REL-REL-277`. Relationships, credentials, endorsements, activity, moderation labels, application-specific behaviour and community participation are the seven source-defined optional reputation inputs and share `MAY` strength.
- `REM-05-433` through `REM-05-437` are consolidated into `REL-REL-279`. Producing service, source inputs, context, calculation time and limitations are the five mandatory provenance and interpretation dimensions for a derived reputation result and share `MUST` strength.

No other REM-05 entries in the covered range are consolidated. Trust purpose identification, category limitation and universal-trust inference remain independently meaningful requirements. Endorsement definition, specific subject context and endorser control remain separate. The Relay v0.1 universal-reputation boundary, methodological plurality and separation of derived results from source relationships likewise remain independently testable.

All REM-05 requirements from `REM-05-400` through `REM-05-438` are represented exactly once in the catalogue mapping, either independently or through the seven explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 15 begins at `REM-05-400`, immediately after Part 14's final covered requirement `REM-05-399`.
- Coverage ends at `REM-05-438`, the end of source Section 38.
- Section 39 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 36–38.

## Numbering verification

- First catalogue requirement: `REL-REL-265`.
- Final catalogue requirement: `REL-REL-280`.
- Catalogue numbering continues directly from Part 14's `REL-REL-264`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Trust remains an attributable, mandatory and explicitly scoped declaration.
- Identity, service and organisation trust-target support remains mandatory.
- Purpose and category limitation remain mandatory capabilities.
- Universal trust inference from narrow trust remains prohibited.
- Endorsements remain directed attributable assertions with mandatory support for the source-defined target and subject forms.
- Endorsement metadata retains `SHOULD` strength.
- Endorser control remains mandatory and Target rewriting or fabrication remains prohibited.
- The Relay v0.1 universal reputation score boundary retains `SHOULD NOT` strength.
- Reputation inputs remain optional rather than becoming a mandatory formula.
- Methodological plurality remains mandatory protocol behaviour.
- Reputation-result provenance and limitation fields remain mandatory.
- Derived reputation remains separate from canonical source relationships.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part keeps trust, endorsement and reputation at deliberately different semantic layers. Trust is an attributable and tightly scoped choice by one identity to rely on a Target. An endorsement is an independently controlled directed assertion of support. Reputation is a service-produced derivation that may consume those and other inputs but does not become canonical protocol truth or take ownership of the underlying records. The catalogue therefore preserves context, attribution and methodological plurality while preventing narrow trust or source records from being silently transformed into universal assessments.

The next catalogue part should begin with `REM-05-439` / source Section 39 and continue catalogue numbering from `REL-REL-281`.

<!-- Part 16 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 16 — Relationship Privacy and Discovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing privacy risks in portable relationship graphs and the mechanisms through which applications may discover relationship records without changing canonical ownership.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-281`, following Part 15's coverage of trust relationships, endorsements and reputation as a derived layer. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 39–40 and REM-05 requirements `REM-05-439` through `REM-05-457`.

It defines normative requirements governing:

- treatment of portable relationship graphs as privacy-sensitive datasets;
- sensitive association and attribute inference risks;
- non-public relationship defaults;
- encryption support for private relationships;
- visibility enforcement by relationship indexes;
- application data minimisation;
- preservation of access classifications during export;
- protection against private-group membership inference;
- the limits of decentralisation as a privacy property;
- relationship discovery through repositories, indexes, reciprocal records, events and public graph services;
- repository obligations concerning reverse lookup;
- reverse discovery through separate indexers; and
- preservation of canonical ownership regardless of discovery path.

Section 41 reverse relationships and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-281

### Title

Portable Relationship Graph Privacy Sensitivity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay implementations **MUST** treat portable relationship graphs as potentially sensitive datasets requiring explicit privacy protections, including protection against disclosure or inference of sensitive personal associations and attributes.

### Rationale

Portability increases user control but also enables aggregation and correlation across contexts. Relationship data may reveal sensitive information even where the endpoint records themselves do not directly disclose it.

### Source

- REM-05-439
- REM-05-440
- `design-notes/05-relationship-model.md`, Section 39

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-282

### Title

No Universal Public Relationship Default

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay implementations **MUST NOT** apply public visibility as the universal default for all relationship records.

### Rationale

Relationship sensitivity varies by type, context and participant intent. A universal public default would expose associations that the source model expressly treats as potentially sensitive.

### Source

- REM-05-441
- `design-notes/05-relationship-model.md`, Section 39

### Related Invariants

- CI-10

---

## REL-REL-283

### Title

Private Relationship Encryption Support

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Private relationship records **SHOULD** support encryption appropriate to their confidentiality requirements while preserving authorised resolution and lifecycle management.

### Rationale

Private graph data can reveal sensitive associations and therefore benefits from confidentiality protection beyond access metadata alone.

### Source

- REM-05-442
- `design-notes/05-relationship-model.md`, Section 39

### Related Invariants

- CI-10

---

## REL-REL-284

### Title

Relationship Index Visibility Enforcement

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Relationship indexes **SHOULD** preserve and enforce the visibility and access classifications of the relationship records they observe.

### Rationale

Indexing provides a discovery or derived-view function; it does not create authority to broaden the audience of indexed relationship data.

### Source

- REM-05-443
- `design-notes/05-relationship-model.md`, Section 39

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-285

### Title

Relationship Access Data Minimisation

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** request the narrowest relationship access required for their declared functionality.

### Rationale

A portable graph can expose broad social and contextual information. Least-access requests reduce unnecessary disclosure and limit aggregation risk.

### Source

- REM-05-444
- `design-notes/05-relationship-model.md`, Section 39

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-286

### Title

Relationship Export Access-Classification Preservation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An export containing relationship records **MUST** preserve each record's visibility and access-classification metadata.

### Rationale

Portability must not silently convert restricted or private graph data into public data. Access semantics remain relevant when records move between compatible systems.

### Source

- REM-05-445
- `design-notes/05-relationship-model.md`, Section 39

### Related Invariants

- CI-03
- CI-10

---

## REL-REL-287

### Title

Private Group Membership Inference Protection

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Implementations **SHOULD** prevent private group membership from being inferred through exposed counts, metadata, identifiers, event patterns or related graph information.

### Rationale

Private membership can be disclosed indirectly even when member identities are never explicitly listed. Counts and metadata therefore require the same inference-risk analysis as direct relationship records.

### Source

- REM-05-446
- REM-05-447
- `design-notes/05-relationship-model.md`, Section 39

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-288

### Title

No Privacy Assumption From Decentralisation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay privacy design **MUST NOT** assume that decentralisation or portability alone protects relationship data from surveillance, aggregation or inference.

### Rationale

A decentralised graph can become more invasive than a centralised one when privacy protections are weak. Privacy therefore requires explicit controls across records, indexes, applications, exports and event mechanisms.

### Source

- REM-05-448
- `design-notes/05-relationship-model.md`, Section 39

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-289

### Title

Relationship Discovery Paths

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** discover relationship information, subject to applicable visibility, permission and authorisation rules, through source repositories, authorised relationship indexes, reciprocal records, authorised event subscriptions and public graph services.

### Rationale

Section 40 defines multiple legitimate discovery paths for a distributed relationship graph. These mechanisms provide different access or synchronisation routes without changing the authority of the underlying declarations.

### Source

- REM-05-449
- REM-05-450
- REM-05-451
- REM-05-452
- REM-05-453
- `design-notes/05-relationship-model.md`, Section 40

### Related Invariants

- CI-02
- CI-10
- CI-12

---

## REL-REL-290

### Title

No Repository Requirement for Global Reverse Lookup

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Repository **MUST NOT** be considered non-compliant merely because it does not provide a global reverse-relationship lookup service or enumerate every external identity whose separately controlled repository contains a relationship directed at one of its identities.

### Rationale

Canonical relationship declarations are distributed across source repositories. Requiring a target repository to maintain ecosystem-wide reverse indexes would collapse the distinction between canonical storage and derived graph services.

### Source

- REM-05-454
- REM-05-455
- `design-notes/05-relationship-model.md`, Section 40

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-291

### Title

Separate Reverse-Discovery Indexers

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A separate indexer **MAY** provide global or reverse relationship-discovery services that individual repositories are not required to provide.

### Rationale

Reverse discovery is a derived ecosystem capability rather than an obligation of every canonical repository. Separating the roles allows specialised indexes without transferring ownership of relationship records.

### Source

- REM-05-456
- `design-notes/05-relationship-model.md`, Section 40

### Related Invariants

- CI-02
- CI-03
- CI-10

---

## REL-REL-292

### Title

Discovery Does Not Alter Canonical Ownership

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The mechanism through which an application discovers a relationship **MUST NOT** alter which repository or identity is the canonical source of the underlying relationship declaration.

### Rationale

Repositories, indexes, reciprocal references, event subscriptions and graph services are access or derived-view mechanisms. Discovery through them cannot transfer authorship or canonical authority away from the Source identity's declaration.

### Source

- REM-05-457
- `design-notes/05-relationship-model.md`, Section 40

### Related Invariants

- CI-02
- CI-03

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express one source-defined privacy risk or one coherent option set:

- `REM-05-439` and `REM-05-440` are consolidated into `REL-REL-281`. The general requirement to treat portable graphs as privacy-sensitive and the requirement to account for sensitive-association inference express the same source-defined privacy-risk premise and share `MUST` strength.
- `REM-05-446` and `REM-05-447` are consolidated into `REL-REL-287`. Counts and metadata are the two source-defined indirect channels through which private group membership should not leak and share `SHOULD` strength.
- `REM-05-449` through `REM-05-453` are consolidated into `REL-REL-289`. Source repositories, authorised relationship indexes, reciprocal records, event subscriptions and public graph services are the five source-defined optional relationship-discovery paths and share `MAY` strength.
- `REM-05-454` and `REM-05-455` are consolidated into `REL-REL-290`. The general absence of a global reverse-lookup obligation and the follower-enumeration example express the same repository-scope boundary and share the verified extraction's `MUST NOT` treatment.

No other REM-05 entries in the covered range are consolidated. Public-default prohibition, encryption support, index visibility enforcement, access minimisation, export classification preservation, decentralisation/privacy separation, separate-indexer capability and canonical-ownership preservation remain independently meaningful and testable requirements.

All REM-05 requirements from `REM-05-439` through `REM-05-457` are represented exactly once in the catalogue mapping, either independently or through the four explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 16 begins at `REM-05-439`, immediately after Part 15's final covered requirement `REM-05-438`.
- Coverage ends at `REM-05-457`, the end of source Section 40 and REM-05 Part 8.
- Section 41 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 39–40.

## Numbering verification

- First catalogue requirement: `REL-REL-281`.
- Final catalogue requirement: `REL-REL-292`.
- Catalogue numbering continues directly from Part 15's `REL-REL-280`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Portable graph privacy sensitivity remains mandatory.
- Universal public visibility remains prohibited.
- Encryption, index visibility enforcement and application data minimisation retain `SHOULD` strength.
- Export access-classification preservation remains mandatory.
- Private-group inference protection retains `SHOULD` strength.
- Decentralisation is not treated as an inherent privacy guarantee.
- All five source discovery paths remain optional.
- Repositories are not required to provide ecosystem-wide reverse lookup or follower enumeration.
- Separate indexers remain optional providers of reverse discovery.
- Discovery mechanisms cannot change canonical ownership.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part preserves the central tension of a portable relationship graph: portability increases user control while also increasing the possibility of aggregation, correlation and inference. Privacy therefore remains an explicit protocol concern rather than an assumed consequence of decentralisation. At the same time, relationship discovery is deliberately plural: repositories, indexes, reciprocal references, events and graph services can expose authorised views, but none of those discovery mechanisms acquires canonical ownership merely by making a relationship easier to find.

The next catalogue part should begin with `REM-05-458` / source Section 41 and continue catalogue numbering from `REL-REL-293`.

<!-- Part 17 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 17 — Reverse Relationships, Indexes and Event Delivery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing reverse relationship views, relationship-index capabilities and limitations, and event delivery for relationship lifecycle changes.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-293`, following Part 16's coverage of relationship privacy and discovery. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 41–43 and REM-05 requirements `REM-05-458` through `REM-05-488`.

It defines normative requirements governing:

- reverse relationships as derived index views;
- distributed canonical ownership of reverse-query records;
- reverse-index aggregation and provenance metadata;
- reverse-index visibility, deletion and ownership boundaries;
- optional relationship-index graph services;
- incomplete index coverage and absence-of-evidence limitations;
- transparency concerning derived index results;
- optional relationship lifecycle events; and
- visibility, permission and private-block constraints on event delivery.

Section 44 relationship imports and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-293

### Title

Reverse Relationships as Derived Views

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay implementation **MUST** treat a reverse relationship view as a derived index result rather than as an independently authoritative relationship declaration.

### Rationale

A reverse query aggregates declarations that remain canonically distributed across their respective Source repositories. The derived view does not create a new relationship owned by the Target or index.

### Source

- REM-05-458
- `design-notes/05-relationship-model.md`, Section 41

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-294

### Title

Reverse Relationship Query Capability

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship index **MAY** expose reverse queries that identify relationship records whose targets match a specified identity, record or entity.

### Rationale

Reverse lookup is an optional derived-service capability rather than an obligation of the Target repository.

### Source

- REM-05-459
- `design-notes/05-relationship-model.md`, Section 41

### Related Invariants

- CI-03

---

## REL-REL-295

### Title

Distributed Canonical Ownership of Reverse-Query Records

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

For a reverse relationship result, the canonical relationship records **MUST** remain the records controlled by their respective Source repositories.

### Rationale

Aggregation by a reverse index does not relocate or transfer ownership of the declarations it discovers.

### Source

- REM-05-460
- `design-notes/05-relationship-model.md`, Section 41

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-296

### Title

Reverse Relationship Aggregation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A reverse index **MAY** collect relationship records that it is authorised to discover and expose an aggregated result derived from those records.

### Rationale

Aggregation enables ecosystem-wide reverse discovery while retaining the distinction between a derived service and canonical record storage.

### Source

- REM-05-461
- `design-notes/05-relationship-model.md`, Section 41

### Related Invariants

- CI-03
- CI-10

---

## REL-REL-297

### Title

Reverse Index Provenance and Freshness Metadata

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A reverse relationship index **SHOULD** preserve, for each indexed relationship result, the source Record URI, observed record version and retrieval or last-refresh time.

### Rationale

These source-defined metadata elements allow consumers to trace a derived result back to its canonical record, identify the version observed by the index and assess result freshness.

### Source

- REM-05-462
- REM-05-463
- REM-05-464
- `design-notes/05-relationship-model.md`, Section 41

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-298

### Title

Reverse Index Visibility Preservation

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A reverse relationship index **SHOULD** preserve and enforce the visibility status applicable to each indexed relationship record.

### Rationale

Indexing cannot convert restricted or private relationship information into public graph data.

### Source

- REM-05-465
- `design-notes/05-relationship-model.md`, Section 41

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-299

### Title

Reverse Index Deletion Updates

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A reverse relationship index **SHOULD** process and retain sufficient deletion-update state to stop presenting relationship records that are no longer validly available.

### Rationale

Derived graph services require deletion propagation to avoid presenting stale relationships as current. Any permitted historical retention remains distinct from current-state presentation.

### Source

- REM-05-466
- `design-notes/05-relationship-model.md`, Section 41

### Related Invariants

- CI-03
- AI-09

---

## REL-REL-300

### Title

Reverse Index Is Not Canonical Owner

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A reverse relationship index **MUST NOT** represent itself as the canonical owner or authoritative origin of the relationship records it indexes.

### Rationale

The Source identity's repository remains authoritative for the Source identity's declaration regardless of where a derived reverse result is exposed.

### Source

- REM-05-467
- `design-notes/05-relationship-model.md`, Section 41

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-301

### Title

Relationship Index Derived Capabilities

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship index **MAY**, within its authorised and discoverable coverage, provide follower counts, mutual-connection views, organisation-membership lookup, professional graph search, purpose-scoped trust paths and community discovery.

### Rationale

Section 42 defines these as optional derived graph services. Each remains subject to the visibility, evidentiary, contextual and authority semantics of the underlying relationship records.

### Source

- REM-05-468
- REM-05-469
- REM-05-470
- REM-05-471
- REM-05-472
- REM-05-473
- `design-notes/05-relationship-model.md`, Section 42

### Related Invariants

- CI-03
- CI-10
- CI-12

---

## REL-REL-302

### Title

Relationship Index Incomplete-Coverage Assumption

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relationship-index results **MUST** be designed and presented on the assumption that index coverage may be incomplete.

### Rationale

Repositories, private records, access restrictions, indexing delays and service scope can all prevent an index from observing the complete graph.

### Source

- REM-05-474
- `design-notes/05-relationship-model.md`, Section 42

### Related Invariants

- CI-03
- CI-10

---

## REL-REL-303

### Title

Index Absence Does Not Prove Relationship Nonexistence

**Level:** Behavioural

**Normative Keyword:** **SHOULD NOT**

### Statement

An application **SHOULD NOT** represent the absence of a relationship from a particular index as proof that no such relationship exists.

### Rationale

An absent index result establishes only that the selected index has no qualifying record within its current coverage and state.

### Source

- REM-05-475
- `design-notes/05-relationship-model.md`, Section 42

### Related Invariants

- CI-03
- CI-10

---

## REL-REL-304

### Title

Derived Index Result Transparency

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

An application presenting relationship-index results **SHOULD** identify that the result is derived and, where material, disclose the index or service that produced it.

### Rationale

Consumers should be able to distinguish an index response from a canonical repository assertion, particularly where coverage or freshness limitations affect interpretation.

### Source

- REM-05-476
- `design-notes/05-relationship-model.md`, Sections 41–42

### Related Invariants

- CI-03
- CI-10

---

## REL-REL-305

### Title

Relationship Lifecycle Event Generation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A Relay implementation **MAY** generate relationship lifecycle events, including `follow-created`, `follow-ended`, `relationship-requested`, `relationship-accepted`, `relationship-revoked`, `membership-expired`, `block-created` and `credential-revoked`, when the corresponding underlying state change validly occurs.

### Rationale

Section 43 defines event generation as optional and supplies representative lifecycle event types. Events communicate changes for notification, enforcement or synchronisation but do not independently establish canonical relationship state.

### Source

- REM-05-477
- REM-05-478
- REM-05-479
- REM-05-480
- REM-05-481
- REM-05-482
- REM-05-483
- REM-05-484
- REM-05-485
- `design-notes/05-relationship-model.md`, Section 43

### Related Invariants

- CI-02
- CI-10
- AI-09

---

## REL-REL-306

### Title

Relationship Event Visibility Enforcement

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relationship event delivery **MUST** enforce the visibility rules applicable to the underlying relationship and event data.

### Rationale

Event delivery is another disclosure surface for relationship information. It cannot expose existence, type, Target, context, evidence or other protected information beyond the applicable visibility rules.

### Source

- REM-05-486
- `design-notes/05-relationship-model.md`, Section 43

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-307

### Title

Relationship Event Permission Enforcement

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A relationship event **MUST NOT** be delivered to an application, index or subscriber that lacks the permission or public-access basis required to receive it.

### Rationale

Subscription to an event mechanism does not itself confer access to protected relationship data.

### Source

- REM-05-487
- `design-notes/05-relationship-model.md`, Section 43

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-308

### Title

No Public Broadcast of Private Block Events

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A private block event **MUST NOT** be broadcast or otherwise disclosed to a public relationship indexer.

### Rationale

Block relationships are normally privacy-sensitive safety controls. Broadcasting their lifecycle events to public graph services would disclose information that the underlying relationship is not authorised to reveal.

### Source

- REM-05-488
- `design-notes/05-relationship-model.md`, Section 43

### Related Invariants

- CI-10
- CI-12

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that form one source-defined metadata structure, capability set or lifecycle-event vocabulary:

- `REM-05-462` through `REM-05-464` are consolidated into `REL-REL-297`. Source Record URI, observed version and retrieval time are the three source-defined provenance/freshness metadata fields and share `SHOULD` strength.
- `REM-05-468` through `REM-05-473` are consolidated into `REL-REL-301`. Follower counts, mutual connections, organisation-membership lookup, professional graph search, trust paths and community discovery are the six source-defined optional relationship-index capabilities and share `MAY` strength.
- `REM-05-477` through `REM-05-485` are consolidated into `REL-REL-305`. The general event-generation permission and eight named lifecycle events form the source-defined optional event capability and retain `MAY` strength. Consolidation does not imply that the events have identical trigger semantics.

No other REM-05 entries in the covered range are consolidated. Reverse-view derivation, reverse-query capability, canonical ownership, aggregation, visibility, deletion handling, index ownership boundary, incomplete-coverage treatment, absence inference, derived-result transparency and the three event-delivery controls remain independently meaningful and testable requirements.

All REM-05 requirements from `REM-05-458` through `REM-05-488` are represented exactly once in the catalogue mapping, either independently or through the three explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 17 begins at `REM-05-458`, immediately after Part 16's final covered requirement `REM-05-457`.
- Coverage ends at `REM-05-488`, the end of source Section 43.
- Section 44 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 41–43.

## Numbering verification

- First catalogue requirement: `REL-REL-293`.
- Final catalogue requirement: `REL-REL-308`.
- Catalogue numbering continues directly from Part 16's `REL-REL-292`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Reverse relationships remain derived rather than independently authoritative.
- Canonical records remain distributed across their Source repositories.
- Reverse querying and aggregation remain optional index capabilities.
- Reverse-index provenance/freshness metadata, visibility and deletion handling retain `SHOULD` strength.
- Reverse indexes remain prohibited from claiming canonical ownership.
- Relationship-index graph capabilities remain optional.
- Incomplete coverage remains a mandatory design and presentation assumption.
- Absence from one index remains insufficient evidence of relationship nonexistence.
- Derived-result transparency retains `SHOULD` strength.
- Event generation and the named event types remain optional.
- Event visibility enforcement remains mandatory.
- Delivery without permission and public broadcast of private block events remain prohibited.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part preserves the derived nature of ecosystem-wide graph views. Reverse relationships and relationship-index services can aggregate useful views across distributed declarations, but their results remain coverage-limited and cannot acquire canonical ownership through aggregation. Event delivery follows the same authority boundary: lifecycle events may improve synchronisation and responsiveness, but they cannot disclose relationship information beyond the visibility and permission basis of the underlying state.

The next catalogue part should begin with `REM-05-489` / source Section 44 and continue catalogue numbering from `REL-REL-309`.

<!-- Part 18 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 18 — Relationship Imports and Legacy External Targets

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing import of relationship data from external platforms and temporary use of legacy external identifiers as relationship targets.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-309`, following Part 17's coverage of reverse relationships, indexes and event delivery. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 44–45 and REM-05 requirements `REM-05-489` through `REM-05-505`.

It defines normative requirements governing:

- optional import of external relationship data;
- mandatory provenance for imported relationships;
- import method, source-service and timestamp provenance;
- verification boundaries for imported usernames and external identifiers;
- verified matching and user-confirmed matching workflows;
- unresolved external references and later verified upgrades;
- temporary external relationship targets;
- explicit typing, service namespace and identifier preservation for external targets;
- portability limitations of external targets; and
- preservation of import provenance when an external target is upgraded to a verified Relay Identity.

Section 46 relationship duplication and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-309

### Title

External Relationship Import Capability

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A Relay implementation **MAY** allow a user to import relationship data from an external platform.

### Rationale

Import provides a migration path from legacy services into user-controlled Relay relationship state without making the external platform authoritative for Relay records.

### Source

- REM-05-489
- `design-notes/05-relationship-model.md`, Section 44

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-310

### Title

Imported Relationship Provenance

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Every imported relationship **MUST** include machine-readable provenance identifying that it originated through an import process, the external source service where known, and the time at which the import occurred.

### Rationale

Imported relationship data must remain distinguishable from relationships established natively through Relay authorisation. Method, source and import time provide the minimum source-defined provenance needed to interpret and audit that distinction.

### Source

- REM-05-490
- REM-05-491
- REM-05-492
- REM-05-493
- `design-notes/05-relationship-model.md`, Section 44

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-311

### Title

No Automatic Relay Identity Verification From Imported Identifier

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

An importer **SHOULD NOT** treat an imported username, handle or external identifier as a verified match to a Relay Identity without an appropriate verification basis.

### Rationale

An external identifier establishes a reference within another service's namespace; it does not by itself establish control of, or equivalence to, a Relay Identity.

### Source

- REM-05-494
- `design-notes/05-relationship-model.md`, Section 44

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-312

### Title

Verified External Account Matching

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An importer **MAY** link an external relationship target to a Relay Identity when the external account has been validly verified as belonging to that Relay Identity.

### Rationale

Verified matching permits an imported reference to become resolvable through Relay while retaining a defensible basis for the identity association.

### Source

- REM-05-495
- `design-notes/05-relationship-model.md`, Section 44

### Related Invariants

- CI-02

---

## REL-REL-313

### Title

User Confirmation of Proposed Import Matches

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An importer **MAY** ask the importing user to confirm proposed matches between external identifiers and Relay Identities.

### Rationale

User confirmation can assist migration and matching workflows, but it remains attributable to the importing user and does not automatically become independent verification by the proposed Target identity.

### Source

- REM-05-496
- `design-notes/05-relationship-model.md`, Section 44

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-314

### Title

Unresolved External Import References

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An importer **MAY** retain an unresolved external relationship reference when no verified Relay Identity match is available, provided the reference remains explicitly represented as external or unresolved.

### Rationale

Import continuity should not depend on immediate identity resolution. Explicit unresolved status prevents the retained reference from being misrepresented as a verified Relay target.

### Source

- REM-05-497
- `design-notes/05-relationship-model.md`, Section 44

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-315

### Title

Later Upgrade of Imported External References

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An importer **MAY** later link or upgrade an unresolved external relationship reference when a verified Relay Identity match becomes available.

### Rationale

A migration bridge can become more portable as identity resolution improves. The upgrade changes target resolution, not the historical fact that the relationship originated through import.

### Source

- REM-05-498
- `design-notes/05-relationship-model.md`, Section 44

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-316

### Title

Temporary External Relationship Targets

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship record **MAY** temporarily identify its Target using an external identifier when no verified Relay Target is available.

### Rationale

Temporary external targets provide a compatibility bridge for imported or legacy relationship data while making clear that the reference has not yet achieved stable Relay identity resolution.

### Source

- REM-05-499
- `design-notes/05-relationship-model.md`, Section 45

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-317

### Title

External Target Reference Structure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A legacy external relationship Target **MUST** be explicitly typed as external, identify the external service or namespace in which the reference is meaningful, and preserve the external identifier used by that service.

### Rationale

Type, namespace and identifier together form the minimum source-defined structure needed to prevent an external reference from being confused with a Relay Identifier or resolved in the wrong external namespace.

### Source

- REM-05-500
- REM-05-501
- REM-05-502
- `design-notes/05-relationship-model.md`, Section 45

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-318

### Title

External Target Portability Limitation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Implementations **MUST** treat external relationship Targets as less portable and less reliably resolvable than stable Relay Targets.

### Rationale

External identifiers remain dependent on another service's namespace, availability and account lifecycle. They therefore cannot provide the same portability or independent resolution guarantees as stable Relay identifiers.

### Source

- REM-05-503
- `design-notes/05-relationship-model.md`, Section 45

### Related Invariants

- CI-03

---

## REL-REL-319

### Title

Verified Relay Identity Upgrade for External Targets

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

If an external account later verifies a Relay Identity, the relationship record **MAY** be updated or linked to reference that verified Relay Identity.

### Rationale

Verified identity linkage permits a transitional external reference to become a stable Relay-resolvable Target without requiring the imported relationship to remain permanently tied to the legacy service.

### Source

- REM-05-504
- `design-notes/05-relationship-model.md`, Section 45

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-320

### Title

Import Provenance Preservation Through Identity Upgrade

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Updating or linking an external relationship Target to a verified Relay Identity **MUST NOT** remove or obscure the relationship's original import provenance.

### Rationale

Improved target resolution does not rewrite the origin of the relationship data. Consumers must remain able to distinguish a relationship that originated through external import from one established natively through Relay.

### Source

- REM-05-505
- `design-notes/05-relationship-model.md`, Section 45

### Related Invariants

- CI-02
- CI-10

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that form one source-defined provenance structure or one external-reference structure:

- `REM-05-490` through `REM-05-493` are consolidated into `REL-REL-310`. The general provenance requirement, import method, source service where known and import timestamp are the source-defined provenance structure for imported relationships and retain `MUST` strength.
- `REM-05-500` through `REM-05-502` are consolidated into `REL-REL-317`. Explicit external type, external service/namespace and external identifier are the three source-defined fields of one legacy external Target structure and retain `MUST` strength.

No other REM-05 entries in the covered range are consolidated. Import capability, verification boundary, verified matching, user confirmation, unresolved-reference retention, later upgrade, temporary external targeting, portability limitation, verified identity upgrade and provenance preservation remain independently meaningful and testable requirements.

All REM-05 requirements from `REM-05-489` through `REM-05-505` are represented exactly once in the catalogue mapping, either independently or through the two explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 18 begins at `REM-05-489`, immediately after Part 17's final covered requirement `REM-05-488`.
- Coverage ends at `REM-05-505`, the end of source Section 45 and REM-05 Part 9.
- Section 46 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 44–45.

## Numbering verification

- First catalogue requirement: `REL-REL-309`.
- Final catalogue requirement: `REL-REL-320`.
- Catalogue numbering continues directly from Part 17's `REL-REL-308`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- External relationship import remains optional.
- Imported relationship provenance remains mandatory.
- Source service remains mandatory where known, preserving the extraction's condition.
- Imported usernames and external identifiers are not automatically elevated to verified Relay identities.
- Verified external-account matching, user confirmation, unresolved-reference retention and later upgrade remain optional workflows.
- Temporary external relationship Targets remain optional transitional references.
- External Target type, namespace and identifier remain mandatory structural fields.
- External Targets remain explicitly less portable than stable Relay Targets.
- Verified Relay Identity upgrade remains optional.
- Identity upgrade remains prohibited from removing or obscuring original import provenance.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part provides a controlled bridge from legacy platform relationships into Relay without pretending that imported identifiers already possess Relay-native verification or portability. Import provenance remains visible throughout the lifecycle; unresolved external references remain explicitly external; and later verified identity resolution improves portability without rewriting the historical origin of the relationship. The resulting model supports migration while preserving provenance and identity-verification boundaries.

The next catalogue part should begin with `REM-05-506` / source Section 46 and continue catalogue numbering from `REL-REL-321`.

<!-- Part 19 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 19 — Relationship Duplication, Uniqueness and Application Metadata

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing duplicate relationship creation across applications, schema-defined relationship uniqueness, coexistence of distinct relationship types and contexts, and separation of application-specific metadata from canonical relationship state.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-321`, following Part 18's coverage of relationship imports and legacy external targets. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 46–48 and REM-05 requirements `REM-05-506` through `REM-05-523`.

It defines catalogue treatment governing:

- the descriptive possibility that equivalent relationships may be created through multiple applications;
- repository prevention of accidental duplicate active relationships;
- source, target and context dimensions in duplicate detection;
- application independence of portable relationship state;
- schema-defined uniqueness constraints;
- representative follow and membership uniqueness rules;
- repository enforcement of declared uniqueness constraints;
- coexistence of different relationship types and contexts;
- local application relationship metadata;
- portable user-owned relationship metadata; and
- protection of canonical relationship records from application-interface rewrites.

Section 49 algorithmic use of relationships and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-321

### Title

Equivalent Relationship Creation Across Applications

**Level:** Descriptive

**Normative Keyword:** **MAY**

### Statement

Multiple applications **MAY** attempt to create semantically equivalent relationship records for the same Source, Target and context.

### Rationale

This records the interoperability condition that motivates duplicate-handling requirements. It does not independently impose a mandatory repository obligation or require duplicate creation to be accepted.

### Source

- REM-05-506
- `design-notes/05-relationship-model.md`, Section 46

### Related Invariants

- CI-03

---

## REL-REL-322

### Title

Accidental Active Relationship Duplicate Prevention

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A Relay repository **SHOULD** prevent accidental duplicate active relationship records when the governing schema defines a single active relationship for a given Source, Target and context.

### Rationale

Portable relationships should not multiply merely because different compatible applications interact with the same user-controlled relationship state. Enforcement remains conditional on the schema defining the applicable uniqueness semantics.

### Source

- REM-05-507
- `design-notes/05-relationship-model.md`, Section 46

### Related Invariants

- CI-03

---

## REL-REL-323

### Title

Duplicate Detection Across Source, Target and Context

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Where a relationship schema defines uniqueness by Source, Target and context, duplicate detection **SHOULD** evaluate all of those dimensions rather than treating Target identity alone as sufficient.

### Rationale

The same identities may legitimately participate in different relationship types or contextual relationships. Duplicate detection must therefore respect the dimensions actually declared by the governing schema.

### Source

- REM-05-508
- `design-notes/05-relationship-model.md`, Section 46

### Related Invariants

- CI-03

---

## REL-REL-324

### Title

No Client-Specific Duplicate Active Relationship Requirement

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

A user **SHOULD NOT** be required to create a separate active relationship record solely because the same relationship is accessed or managed through a different compatible application.

### Rationale

The relationship is portable user-controlled state rather than state belonging to the client through which it is created or used.

### Source

- REM-05-509
- `design-notes/05-relationship-model.md`, Section 46

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-325

### Title

Separation of Application-Specific Relationship Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An implementation **MAY** store application-specific metadata separately from the canonical relationship record.

### Rationale

Local presentation and behavioural preferences can remain application-specific without duplicating or altering portable relationship semantics.

### Source

- REM-05-510
- `design-notes/05-relationship-model.md`, Section 46

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-326

### Title

Schema-Defined Relationship Uniqueness

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** define explicit uniqueness constraints governing how many active records of that relationship type may coexist for specified identity and context dimensions.

### Rationale

Different relationship types require different multiplicity rules. Expressing uniqueness at schema level allows repositories to enforce those semantics consistently without imposing one universal relationship cardinality rule.

### Source

- REM-05-511
- `design-notes/05-relationship-model.md`, Section 47

### Related Invariants

- CI-03

---

## REL-REL-327

### Title

Representative Relationship Uniqueness Rules

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A relationship schema **MAY** define type-appropriate uniqueness rules, including a single active follow from a given Source to a given Target or membership uniqueness across organisation, member and role.

### Rationale

The source provides follow and membership as representative examples of schema-defined uniqueness. They illustrate that the dimensions forming a uniqueness key can vary with relationship semantics and do not establish a closed vocabulary of permitted uniqueness rules.

### Source

- REM-05-512
- REM-05-513
- `design-notes/05-relationship-model.md`, Section 47

### Related Invariants

- CI-03

---

## REL-REL-328

### Title

Repository Enforcement of Schema Uniqueness

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

A Relay repository **SHOULD** enforce the uniqueness constraints declared by the governing relationship schema when accepting creation or activation of relationship records.

### Rationale

Schema-level uniqueness has operational value only when repositories apply it to relationship lifecycle operations that could otherwise create conflicting active records.

### Source

- REM-05-514
- `design-notes/05-relationship-model.md`, Section 47

### Related Invariants

- CI-03

---

## REL-REL-329

### Title

Coexistence of Different Relationship Types

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Different relationship types **MAY** coexist between the same identities where the governing schemas permit them.

### Rationale

Two identities can have more than one legitimate semantic relationship. Uniqueness within one relationship type must not silently collapse distinct relationship meanings into a single record.

### Source

- REM-05-515
- `design-notes/05-relationship-model.md`, Section 47

### Related Invariants

- CI-03

---

## REL-REL-330

### Title

Coexistence of Different Relationship Contexts

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Relationships in different contexts **MAY** coexist where the governing schema treats those contexts as independently valid.

### Rationale

A relationship scoped to one project, organisation, community or other context is not necessarily equivalent to a relationship involving the same identities in another context.

### Source

- REM-05-516
- `design-notes/05-relationship-model.md`, Section 47

### Related Invariants

- CI-03

---

## REL-REL-331

### Title

Local Application Relationship Metadata

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** maintain local relationship metadata including custom labels, feed priority, display grouping, notification settings and private notes, subject to applicable privacy and access controls.

### Rationale

The source identifies these values as examples of application-local state rather than canonical relationship semantics. Consolidating them preserves that shared role without requiring every application to implement every metadata category.

### Source

- REM-05-517
- REM-05-518
- REM-05-519
- REM-05-520
- REM-05-521
- `design-notes/05-relationship-model.md`, Section 48

### Related Invariants

- CI-02
- CI-10

---

## REL-REL-332

### Title

Portable User-Owned Relationship Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relationship metadata intended to remain portable across compatible applications **MAY** be represented in a separate record controlled by the user.

### Rationale

Separating portable preference or metadata state from the core relationship permits user-controlled metadata to travel across applications without changing the relationship's canonical protocol meaning.

### Source

- REM-05-522
- `design-notes/05-relationship-model.md`, Section 48

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-333

### Title

No Application-Interface Rewrite of Core Relationship

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

An application **SHOULD NOT** rewrite the canonical relationship record merely to satisfy application-specific interface, presentation or local-state requirements.

### Rationale

Application-specific behaviour belongs at the application or metadata layer unless it changes the protocol-level meaning of the relationship. This protects portable canonical state from client-specific coupling.

### Source

- REM-05-523
- `design-notes/05-relationship-model.md`, Section 48

### Related Invariants

- CI-02
- CI-03

---

# 4. Consolidation and Traceability Record

This part performs two bounded consolidations:

- `REM-05-512` and `REM-05-513` are consolidated into `REL-REL-327`. The follow and membership rules are the two source-defined examples of schema-specific uniqueness and both retain `MAY` strength. The catalogue statement preserves them as representative examples rather than a closed uniqueness vocabulary.
- `REM-05-517` through `REM-05-521` are consolidated into `REL-REL-331`. Custom labels, feed priority, display grouping, notification settings and private notes are the five source-defined examples of application-local relationship metadata and all retain `MAY` strength.

No other REM-05 entries in the covered range are consolidated. In particular:

- `REM-05-506` remains separately represented as a descriptive `MAY` condition and is not transformed into a repository obligation;
- `REM-05-507` and `REM-05-508` remain separate `SHOULD` requirements because duplicate prevention and the dimensions evaluated by duplicate detection are independently testable;
- `REM-05-509` retains `SHOULD NOT` strength;
- `REM-05-510` remains separate from `REM-05-522` because application-specific metadata separation and portable user-owned metadata are different storage concerns;
- `REM-05-511` remains separate from its examples and enforcement requirement; and
- `REM-05-515` and `REM-05-516` remain separate `MAY` requirements because coexistence by relationship type and coexistence by context are distinct semantic dimensions.

All REM-05 requirements from `REM-05-506` through `REM-05-523` are represented exactly once in the catalogue mapping, either independently or through the two explicit consolidations above.

No explicitly non-normative REM entries from the remediation-exclusion ranges occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 19 begins at `REM-05-506`, immediately after Part 18's final covered requirement `REM-05-505`.
- Coverage ends at `REM-05-523`, the end of source Section 48.
- Section 49 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 46–48.
- The remediated REM-05 Part 10 extraction was used for catalogue treatment.

## Numbering verification

- First catalogue requirement: `REL-REL-321`.
- Final catalogue requirement: `REL-REL-333`.
- Catalogue numbering continues directly from Part 18's `REL-REL-320`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- `REM-05-506` remains a descriptive `MAY` condition.
- `REM-05-508` retains `SHOULD` strength.
- `REM-05-509` retains `SHOULD NOT` strength.
- `REM-05-515` and `REM-05-516` each retain `MAY` strength and remain distinct.
- Duplicate prevention remains conditional on governing schema uniqueness semantics.
- Application changes do not become a reason to require duplicate portable relationships.
- Schema-defined uniqueness remains optional, while repository enforcement of declared constraints retains `SHOULD` strength.
- Application-local metadata remains optional and separate from protocol-level relationship semantics.
- Portable relationship metadata remains optionally representable as separate user-controlled state.
- Application-interface needs remain insufficient reason to rewrite canonical relationship state.

## Status-boundary verification

The special remediation-exclusion statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part preserves the distinction between portable relationship semantics and application-specific use of those relationships. Schema-defined uniqueness can prevent accidental duplicate portable state without collapsing legitimately distinct relationship types or contexts. Application-specific metadata can remain local, while metadata intended to travel can be user-controlled in separate portable records. The core relationship therefore remains stable across compatible clients rather than being rewritten around individual interface requirements.

The next catalogue part should begin with `REM-05-524` / source Section 49 and continue catalogue numbering from `REL-REL-334`.

<!-- Part 20 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 20 — Algorithmic Use and Relationship-Based Access

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing application use of relationship records as algorithmic inputs and explicit relationship-based access rules.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-334`, following Part 19's coverage of relationship duplication, uniqueness and application-specific metadata. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 49–50 and REM-05 requirements `REM-05-524` through `REM-05-542`.

It defines normative requirements governing:

- optional use of authorised relationship records in feeds, recommendations, search ranking, access decisions and contextual trust calculations;
- separation of portable relationship semantics from application-specific algorithmic interpretation;
- optional follow-based feed, ranking and notification behaviours;
- client-level and subscription-level control of algorithmic effects;
- optional relationship-based access rules;
- qualifying relationship type, reciprocity and context;
- dynamic relationship-eligibility evaluation;
- access consequences of relationship termination, revocation or expiration; and
- revocation of future dynamically evaluated access when a qualifying relationship ends.

Section 51 relationship-based permissions and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-334

### Title

Authorised Relationship Records as Algorithmic Inputs

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** use authorised relationship records as inputs to feed construction or ranking, recommendation systems, search ranking, access decisions governed by applicable relationship-based access rules, and contextual trust calculations.

### Rationale

Relationship data can inform multiple application behaviours without prescribing any single algorithm. Authorisation remains necessary because relationship records may be private or context-restricted, and access decisions remain subject to explicit access-policy semantics.

### Source

- REM-05-524
- REM-05-525
- REM-05-526
- REM-05-527
- REM-05-528
- `design-notes/05-relationship-model.md`, Section 49

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-335

### Title

No Mandatory Algorithmic Interpretation of Relationships

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay relationship record **MUST NOT** be interpreted as prescribing a single mandatory feed, recommendation, ranking, access or trust algorithm.

### Rationale

The relationship model defines portable relationship meaning, not a universal application algorithm. Compatible applications may make different authorised use of the same relationship state.

### Source

- REM-05-529
- `design-notes/05-relationship-model.md`, Section 49

### Related Invariants

- CI-02
- CI-12

---

## REL-REL-336

### Title

Optional Follow Algorithm Interpretations

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** interpret a follow relationship as an input to show all eligible posts from the followed identity, prioritise eligible posts, include eligible activity in a selected feed, or permit notifications subject to applicable user preferences.

### Rationale

The source provides these as examples of legitimate client-level interpretations of a portable follow relationship. They are optional behaviours rather than protocol-defined consequences of following.

### Source

- REM-05-530
- REM-05-531
- REM-05-532
- REM-05-533
- `design-notes/05-relationship-model.md`, Section 49

### Related Invariants

- CI-12

---

## REL-REL-337

### Title

Client or Subscription Control of Algorithmic Effects

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The specific algorithmic effects assigned to a relationship **MUST** remain client-level or subscription-level choices unless a separate protocol rule explicitly defines an effect.

### Rationale

Portable relationship semantics and application-specific algorithmic behaviour are separate layers. Preserving that separation prevents one application's ranking or notification model from becoming an unintended protocol requirement.

### Source

- REM-05-534
- `design-notes/05-relationship-model.md`, Section 49

### Related Invariants

- CI-02
- CI-12

---

## REL-REL-338

### Title

Relationship-Based Access Rule Capability

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A Relay record **MAY** define an access rule whose eligibility depends on the existence of an active qualifying relationship.

### Rationale

Relationship state can provide a useful explicit audience criterion while remaining distinct from broad authority inherent in the social meaning of the relationship.

### Source

- REM-05-535
- `design-notes/05-relationship-model.md`, Section 50

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-339

### Title

Collaborator Relationship-Based Audience

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A relationship-based access rule **MAY** define current collaborators as an eligible audience, provided the rule defines what constitutes a qualifying current collaborator.

### Rationale

“Current collaborators” is a source-defined example of a relationship-derived audience, not an independently self-defining protocol category.

### Source

- REM-05-536
- `design-notes/05-relationship-model.md`, Section 50

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-340

### Title

Qualifying Relationship Type for Access

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A relationship-based access rule **MUST** identify the relationship type that qualifies a requester for access.

### Rationale

The mere existence of some relationship between identities is insufficient to establish access. Eligibility must be tied to an explicitly identified relationship type.

### Source

- REM-05-537
- `design-notes/05-relationship-model.md`, Section 50

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-341

### Title

Relationship Reciprocity Requirement for Access

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A relationship-based access rule **MUST** specify whether the qualifying relationship must be reciprocal or whether a unilateral relationship is sufficient.

### Rationale

Reciprocal and unilateral relationships express different states of agreement. Access policy must not leave that distinction implicit.

### Source

- REM-05-538
- `design-notes/05-relationship-model.md`, Section 50

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-342

### Title

Relationship Context for Access

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A relationship-based access rule **MUST** identify the applicable relationship context where context is relevant to determining eligibility.

### Rationale

A relationship valid in one project, organisation, role or other context must not silently confer access in an unrelated context.

### Source

- REM-05-539
- `design-notes/05-relationship-model.md`, Section 50

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-343

### Title

Dynamic Relationship Eligibility Evaluation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A relationship-based access rule **MUST** specify whether relationship eligibility is evaluated dynamically at the time access is requested or exercised.

### Rationale

Dynamic and non-dynamic access models have materially different lifecycle consequences. The policy must state which model applies rather than leaving consumers to infer it.

### Source

- REM-05-540
- `design-notes/05-relationship-model.md`, Section 50

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-344

### Title

Relationship Termination Effect on Access

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A relationship-based access rule **MUST** define the effect that termination, revocation or expiration of the qualifying relationship has on access.

### Rationale

Access policy must remain determinate across relationship lifecycle changes. Otherwise an ended relationship could leave ambiguous residual authority.

### Source

- REM-05-541
- `design-notes/05-relationship-model.md`, Section 50

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-345

### Title

Future Access Revocation for Ended Dynamic Relationships

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Where relationship-based access is dynamically evaluated, ending the qualifying relationship **SHOULD** revoke future access dependent on that relationship.

### Rationale

A dynamically evaluated rule derives current eligibility from current relationship state. Once the qualifying relationship ends, future access should normally cease. This does not by itself require retroactive deletion of data already lawfully obtained or invalidate actions already validly completed.

### Source

- REM-05-542
- `design-notes/05-relationship-model.md`, Section 50

### Related Invariants

- CI-10
- CI-12

---

# 4. Consolidation and Traceability Record

This part consolidates only source requirements that form one explicit option set:

- `REM-05-524` through `REM-05-528` are consolidated into `REL-REL-334`. Feeds, recommendations, search ranking, access decisions and contextual trust calculations are the five source-defined optional algorithmic uses of authorised relationship records and share `MAY` strength.
- `REM-05-530` through `REM-05-533` are consolidated into `REL-REL-336`. Showing all eligible posts, prioritising posts, selected-feed inclusion and notification eligibility are the four source-defined optional interpretations of a follow relationship and share `MAY` strength.

No other REM-05 entries in the covered range are consolidated. The prohibition on a single prescribed algorithm, client/subscription control, relationship-based access capability, collaborator audience example, qualifying type, reciprocity, context, dynamic evaluation, lifecycle consequences and dynamic future-access revocation remain independently meaningful and testable requirements.

All REM-05 requirements from `REM-05-524` through `REM-05-542` are represented exactly once in the catalogue mapping, either independently or through the two explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 20 begins at `REM-05-524`, immediately after Part 19's final covered requirement `REM-05-523`.
- Coverage ends at `REM-05-542`, the end of source Section 50 and REM-05 Part 10.
- Section 51 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 49–50.

## Numbering verification

- First catalogue requirement: `REL-REL-334`.
- Final catalogue requirement: `REL-REL-345`.
- Catalogue numbering continues directly from Part 19's `REL-REL-333`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Algorithmic uses of authorised relationship records remain optional.
- Relationships remain prohibited from prescribing a single mandatory algorithmic interpretation.
- Follow-based feed, ranking and notification interpretations remain optional examples.
- Specific algorithmic effects remain client-level or subscription-level choices unless separately defined by protocol rule.
- Relationship-based access remains optional and policy-driven.
- Qualifying relationship type, reciprocity, applicable context, dynamic-evaluation treatment and relationship-ending consequences remain mandatory policy declarations.
- Dynamic relationship termination retains `SHOULD` strength for revocation of future dependent access.
- REM-05 Part 10's remediated treatment remains intact; no requirement in this part re-strengthens the remediated semantics of Sections 46–48.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part preserves a clear separation between portable relationship meaning and application behaviour. Relationships may be used as authorised inputs to algorithms, but they do not dictate a universal feed, ranking, recommendation, trust or access interpretation. Where relationships are used for access, the authority comes from an explicit access rule whose qualifying type, reciprocity, context and lifecycle semantics are defined, rather than from social meaning alone.

The next catalogue part should begin with `REM-05-543` / source Section 51 and continue catalogue numbering from `REL-REL-346`.

<!-- Part 21 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 21 — Relationship Authority, Provider Migration and Application Replacement

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing separation of relationship meaning from technical authority, continuity across Relay Provider migration, and preservation of relationship state across application replacement.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-346`, following Part 20's coverage of algorithmic use and relationship-based access. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 51–53 and REM-05 requirements `REM-05-543` through `REM-05-563`.

It defines normative requirements governing:

- separation of social or organisational relationship meaning from technical authority;
- explicit declaration of relationship-derived authority;
- continuity of Relay Identifiers and relationship Record URIs across provider migration;
- post-migration identity and repository resolution;
- preservation of follows, memberships and collaborations across provider migration;
- provider migration as a relationship-portability conformance test;
- authorised relationship access by replacement applications;
- continuity and preservation of supported and unsupported relationship types;
- application-specific relationship views;
- application-independent relationship ownership; and
- non-deletion and non-mutation of unsupported relationship records.

Section 54 relationship schema governance and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-346

### Title

No Implicit Technical Authority From Relationship Existence

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay implementation **MUST NOT** treat the existence or social or organisational meaning of a relationship as automatically granting broad application, repository or other technical authority to either participant.

### Rationale

Relationships describe or establish interpersonal, organisational or contextual state. Technical capabilities require their own explicit authority basis and cannot safely be inferred from social meaning alone.

### Source

- REM-05-543
- REM-05-544
- `design-notes/05-relationship-model.md`, Section 51

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-347

### Title

Explicit Declaration of Relationship-Derived Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Any technical authority associated with a relationship **MUST** be explicitly declared in an authority-bearing relationship or an applicable Permission Grant.

### Rationale

Explicit authority makes technical capability attributable and inspectable rather than an implicit consequence of relationship labels.

### Source

- REM-05-545
- `design-notes/05-relationship-model.md`, Section 51

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-348

### Title

Separation of Social Meaning and Technical Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay implementations **MUST** maintain a semantic distinction between the social or organisational meaning of a relationship and any technical authority granted to a participant.

### Rationale

Applications may use relationship state as contextual information, but authority remains a distinct protocol concept requiring explicit authorisation.

### Source

- REM-05-546
- `design-notes/05-relationship-model.md`, Section 51

### Related Invariants

- CI-10
- CI-12

---

## REL-REL-349

### Title

Relay Identifier Continuity Across Provider Migration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When either the Source or Target identity of a relationship moves to a different Relay Provider, that identity's Relay Identifier **MUST** remain unchanged.

### Rationale

Provider location is not part of persistent Relay identity. Relationship portability depends on stable participant identifiers across infrastructure changes.

### Source

- REM-05-547
- REM-05-548
- `design-notes/05-relationship-model.md`, Section 52

### Related Invariants

- CI-01
- CI-03

---

## REL-REL-350

### Title

Relationship Record URI Continuity Across Provider Migration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A relationship Record URI **MUST** remain unchanged when its Source or Target moves Relay Provider.

### Rationale

A provider move changes hosting or resolution location, not the persistent identity of the relationship record.

### Source

- REM-05-549
- `design-notes/05-relationship-model.md`, Section 52

### Related Invariants

- CI-03

---

## REL-REL-351

### Title

Post-Migration Identity Resolution

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

After a Relay Identity changes provider, its Identity Document **MUST** resolve the identity to the new provider location according to the Identity Model.

### Rationale

Stable identity requires a mutable resolution layer capable of directing compatible applications to the identity's current provider.

### Source

- REM-05-550
- `design-notes/05-relationship-model.md`, Section 52

### Related Invariants

- CI-01
- CI-03

---

## REL-REL-352

### Title

Application Resolution After Provider Migration

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

Compatible applications **MUST** resolve the current repository location after a provider migration rather than continuing to depend on the former provider location.

### Rationale

Stable identifiers provide portability only if applications resolve them dynamically enough to follow legitimate provider changes.

### Source

- REM-05-551
- `design-notes/05-relationship-model.md`, Section 52

### Related Invariants

- CI-01
- CI-03

---

## REL-REL-353

### Title

No Relationship Recreation Solely for Provider Migration

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A provider migration **MUST NOT** require an existing follow, membership or collaboration relationship to be recreated solely because the Source or Target changed provider.

### Rationale

These source-defined examples test whether relationship identity is genuinely portable rather than coupled to a hosting provider.

### Source

- REM-05-552
- REM-05-553
- REM-05-554
- `design-notes/05-relationship-model.md`, Section 52

### Related Invariants

- CI-01
- CI-03

---

## REL-REL-354

### Title

Operational Relationship Continuity Across Provider Migration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A conforming Relationship Model implementation **MUST** preserve operational relationship continuity across Relay Provider migration.

### Rationale

The source identifies this as the key portability test for the Relationship Model: stable identity and record references must permit compatible applications to continue using relationships without reconstruction.

### Source

- REM-05-555
- `design-notes/05-relationship-model.md`, Section 52

### Related Invariants

- CI-01
- CI-03

---

## REL-REL-355

### Title

Authorised Relationship Reading by Replacement Applications

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement

When a user changes compatible applications, the replacement application **MUST** be able to read relationship records for which it has the necessary authorisation and schema support.

### Rationale

Application portability requires relationship data to remain available independently of the application that previously presented or used it.

### Source

- REM-05-556
- `design-notes/05-relationship-model.md`, Section 53

### Related Invariants

- CI-03
- CI-10

---

## REL-REL-356

### Title

Supported Relationship Continuity After Application Replacement

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement

Relationship types supported by a replacement application **SHOULD** continue operating without requiring the user to recreate the underlying relationships.

### Rationale

A compatible application should consume existing portable relationship state rather than treating application replacement as relationship re-creation.

### Source

- REM-05-557
- `design-notes/05-relationship-model.md`, Section 53

### Related Invariants

- CI-03

---

## REL-REL-357

### Title

Preservation of Unsupported Relationship Types

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A relationship type unsupported by a replacement application **MUST** remain preserved in its authoritative repository rather than being removed because the replacement application does not understand or display it.

### Rationale

Application capability must not determine the continued existence of canonical portable relationship state.

### Source

- REM-05-558
- `design-notes/05-relationship-model.md`, Section 53

### Related Invariants

- CI-03

---

## REL-REL-358

### Title

Application-Specific Relationship Views

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

Compatible applications **MAY** present, organise or interpret authorised relationship records through different application-specific views, provided they do not silently alter canonical relationship semantics.

### Rationale

Application replacement preserves portable data and semantics without requiring identical interfaces or presentation models.

### Source

- REM-05-559
- `design-notes/05-relationship-model.md`, Section 53

### Related Invariants

- CI-03
- CI-12

---

## REL-REL-359

### Title

Application Replacement Does Not Transfer Relationship Ownership

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Changing applications **MUST NOT** transfer ownership or canonical authority over a relationship to either the former or replacement application.

### Rationale

Applications are clients of user-controlled relationship state, not canonical owners of that state.

### Source

- REM-05-560
- `design-notes/05-relationship-model.md`, Section 53

### Related Invariants

- CI-02
- CI-03

---

## REL-REL-360

### Title

Optional Non-Display of Unsupported Relationship Types

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement

A replacement client **MAY** choose not to display relationship types that it does not support.

### Rationale

Clients are not required to implement presentation for every extensible relationship schema. Non-display remains distinct from deletion, invalidation or mutation.

### Source

- REM-05-561
- `design-notes/05-relationship-model.md`, Section 53

### Related Invariants

- CI-03

---

## REL-REL-361

### Title

No Deletion or Silent Alteration of Unsupported Relationships

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A replacement client **MUST NOT** delete or silently alter a relationship record merely because the client does not support or understand its relationship type.

### Rationale

Unknown-schema preservation is necessary for forward compatibility and user ownership. A client's lack of support cannot become authority to destroy or rewrite canonical relationship state.

### Source

- REM-05-562
- REM-05-563
- `design-notes/05-relationship-model.md`, Section 53

### Related Invariants

- CI-03

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that express the same source-defined rule across parallel participants, relationship examples or paired prohibited actions:

- `REM-05-543` and `REM-05-544` are consolidated into `REL-REL-346`. The colleague/repository-editing case is the source's concrete example of the broader prohibition on automatically deriving technical authority from relationship existence and shares `MUST NOT` strength.
- `REM-05-547` and `REM-05-548` are consolidated into `REL-REL-349`. They apply the same provider-migration identifier-continuity rule independently to Source and Target and share `MUST` strength.
- `REM-05-552` through `REM-05-554` are consolidated into `REL-REL-353`. Follow, membership and collaboration are the three source-defined relationship examples that must not require recreation solely because of provider migration and share `MUST NOT` strength.
- `REM-05-562` and `REM-05-563` are consolidated into `REL-REL-361`. Deletion and silent alteration are the paired source-defined prohibited treatments of unsupported relationship records and share `MUST NOT` strength.

No other REM-05 entries in the covered range are consolidated. Explicit authority declaration and semantic separation remain distinct; provider identifier continuity, record identity, resolution and operational continuity remain independently testable; and replacement-application reading, supported continuity, unsupported preservation, view autonomy, ownership independence and optional non-display remain separate requirements.

All REM-05 requirements from `REM-05-543` through `REM-05-563` are represented exactly once in the catalogue mapping, either independently or through the four explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 21 begins at `REM-05-543`, immediately after Part 20's final covered requirement `REM-05-542`.
- Coverage ends at `REM-05-563`, the end of source Section 53.
- Section 54 and later requirements are excluded from this part.
- The authoritative source was checked directly for Sections 51–53.

## Numbering verification

- First catalogue requirement: `REL-REL-346`.
- Final catalogue requirement: `REL-REL-361`.
- Catalogue numbering continues directly from Part 20's `REL-REL-345`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- Relationship existence and social meaning remain prohibited from automatically granting broad technical authority.
- Relationship-derived technical authority remains explicitly declared through an authority-bearing relationship or Permission Grant.
- Source and Target Relay Identifiers and relationship Record URIs remain stable across provider migration.
- Identity Documents and applications remain responsible for resolving the new provider/repository location.
- Provider migration does not require recreation of follows, memberships or collaborations.
- Operational relationship continuity remains a conformance requirement for provider migration.
- Replacement applications retain authorised access to supported relationship records.
- Supported relationship continuity retains `SHOULD` strength.
- Unsupported relationship types remain preserved.
- Application-specific views and optional non-display remain permitted.
- Application replacement cannot transfer relationship ownership.
- Unsupported relationships cannot be deleted or silently altered merely because a replacement client does not support them.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part reinforces two core portability boundaries. First, social or organisational relationships do not themselves confer technical authority: authority must remain explicit and separately inspectable. Second, neither provider migration nor application replacement may break or appropriate canonical relationship state. Stable identifiers, dynamic resolution, unknown-schema preservation and application-independent ownership together allow relationships to survive changes in infrastructure and client software without reconstruction or silent mutation.

The next catalogue part should begin with `REM-05-564` / source Section 54 and continue catalogue numbering from `REL-REL-362`.

<!-- Part 22 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 22 — Relationship Schema Governance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the protocol requirements governing the Relay core relationship schema set, third-party relationship-schema extensibility, and the minimum semantic declarations required of custom relationship schemas.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-362`, following Part 21's coverage of relationship-based permissions, provider migration and application replacement. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Section 54 and REM-05 requirements `REM-05-564` through `REM-05-579`.

It defines normative requirements governing:

- governance of a limited Relay core relationship schema set;
- candidate core schemas for follow, subscribe, block, mute, member, collaborator, trust and endorse relationships;
- third-party definition of additional relationship schemas; and
- mandatory semantic, directional, consent, authority, lifecycle and privacy declarations for custom relationship schemas.

Section 55 required v0.1 relationship operations and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-362

### Title

Limited Core Relationship Schema Set

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** define and govern a limited set of core relationship schemas for commonly interoperable relationship types.

### Rationale

A bounded core vocabulary supports cross-application interoperability without requiring every possible relationship type to become part of the Relay core. The model therefore favours a limited governed foundation combined with extensibility.

### Source

- REM-05-564
- `design-notes/05-relationship-model.md`, Section 54

### Related Invariants

- CI-02
- CI-12

---

## REL-REL-363

### Title

Candidate Core Relationship Schemas

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** define the following schemas as members of its core relationship schema set:

- `com.relay.relationship.follow.v1`;
- `com.relay.relationship.subscribe.v1`;
- `com.relay.relationship.block.v1`;
- `com.relay.relationship.mute.v1`;
- `com.relay.relationship.member.v1`;
- `com.relay.relationship.collaborator.v1`;
- `com.relay.relationship.trust.v1`; and
- `com.relay.relationship.endorse.v1`.

### Rationale

The source identifies these eight schemas as possible members of the core set rather than as mandatory v0.1 schema commitments. Consolidating them preserves their common optional status while retaining each candidate schema explicitly.

### Source

- REM-05-565
- REM-05-566
- REM-05-567
- REM-05-568
- REM-05-569
- REM-05-570
- REM-05-571
- REM-05-572
- `design-notes/05-relationship-model.md`, Section 54

### Related Invariants

- CI-02
- CI-12

---

## REL-REL-364

### Title

Third-Party Relationship Schema Extensibility

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Third parties **MAY** define relationship schemas beyond the Relay core relationship schema set.

### Rationale

The Relationship Model is intentionally extensible. A limited core must not become a closed vocabulary that prevents communities, applications or domains from defining additional portable relationship semantics.

### Source

- REM-05-573
- `design-notes/05-relationship-model.md`, Section 54

### Related Invariants

- CI-02
- CI-12

---

## REL-REL-365

### Title

Custom Relationship Schema Semantic Contract

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A custom relationship schema **MUST** clearly define:

- the semantics of the relationship it represents;
- its direction semantics;
- any consent, acceptance or approval requirements governing creation and activation;
- whether the relationship conveys technical authority and, where applicable, the implications of that authority;
- the lifecycle applicable to the relationship; and
- the privacy expectations applicable to the relationship and its associated data.

### Rationale

Custom schemas remain interoperable only when their essential behavioural meaning is explicit. These six source-defined dimensions establish the minimum semantic contract needed for compatible implementations to distinguish relationship meaning, consent, authority, lifecycle and privacy rather than inferring them from schema names or application convention.

### Source

- REM-05-574
- REM-05-575
- REM-05-576
- REM-05-577
- REM-05-578
- REM-05-579
- `design-notes/05-relationship-model.md`, Section 54

### Related Invariants

- CI-02
- CI-10
- CI-12

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that form one source-defined option set or one source-defined schema contract:

- `REM-05-565` through `REM-05-572` are consolidated into `REL-REL-363`. The eight named schemas are presented together by the source as possible core schemas and all retain `MAY` strength. Consolidation does not make any individual candidate mandatory or imply that adoption of one requires adoption of the others.
- `REM-05-574` through `REM-05-579` are consolidated into `REL-REL-365`. Semantics, direction, consent requirements, authority implications, lifecycle and privacy expectations are the six mandatory elements of one custom relationship-schema semantic contract and all retain `MUST` strength.

No other REM-05 entries in the covered range are consolidated. The recommendation to maintain a limited core schema set and the permission for third parties to define additional schemas remain independently meaningful governance requirements.

All REM-05 requirements from `REM-05-564` through `REM-05-579` are represented exactly once in the catalogue mapping, either independently or through the two explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 22 begins at `REM-05-564`, immediately after Part 21's final covered requirement `REM-05-563`.
- Coverage ends at `REM-05-579`, the end of source Section 54.
- Section 55 and later requirements are excluded from this part.
- The authoritative source was checked directly for Section 54.

## Numbering verification

- First catalogue requirement: `REL-REL-362`.
- Final catalogue requirement: `REL-REL-365`.
- Catalogue numbering continues directly from Part 21's `REL-REL-361`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Normative strength is preserved from the verified extraction.
- The limited core schema set retains `SHOULD` strength.
- Each of the eight named candidate core schemas retains `MAY` strength and is not promoted into a mandatory core commitment.
- Third-party schema definition remains permitted.
- All six source-defined custom-schema declarations retain `MUST` strength.
- Schema extensibility does not weaken the requirement for explicit semantics, direction, consent, authority, lifecycle and privacy expectations.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part preserves the Relationship Model's intended balance between interoperability and extensibility. Relay may govern a deliberately limited core vocabulary, but the listed core schemas remain candidates rather than mandatory commitments, and third parties remain free to define additional relationship types. That extensibility is constrained by a clear semantic contract: custom schemas must state what the relationship means, how it is directed and consented to, whether it carries authority, how it changes over time, and what privacy expectations apply.

The next catalogue part should begin with `REM-05-580` / source Section 55 and continue catalogue numbering from `REL-REL-366`.

<!-- Part 23 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 23 — Required v0.1 Relationship Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the operation-level conformance requirements for a Relay v0.1 relationship implementation and the explicit scope allowance for advanced encrypted relationship-graph operations in the first reference implementation.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-366`, following Part 22's coverage of relationship schema governance. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Section 55 and REM-05 requirements `REM-05-580` through `REM-05-600`.

It defines v0.1 support requirements for unilateral relationship creation; authorised reading and listing; metadata updates; relationship ending, deletion and tombstoning; relationship requests and responses; reciprocal-record linking; authority verification; visibility, context and expiration changes; revocation; block and mute creation; external relationship import; preservation of unknown schemas; and target identity resolution.

It also preserves the source allowance for the first reference implementation to defer advanced encrypted relationship-graph operations without weakening privacy or access-control obligations applicable to supported relationship data.

Section 56 relationship invariants and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-366
### Title
Unilateral Relationship Creation
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support creation of a unilateral relationship.
### Rationale
Unilateral relationships are a foundational relationship form and are explicitly included in the required v0.1 operation set.
### Source
- REM-05-580
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02

---

## REL-REL-367
### Title
Authorised Relationship Reading
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support reading an authorised relationship record.
### Rationale
Portable relationship state must be retrievable by authorised consumers if it is to survive application replacement and support interoperable use.
### Source
- REM-05-581
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-03
- CI-10

---

## REL-REL-368
### Title
Relationship Listing by Type
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support listing authorised relationship records by relationship type.
### Rationale
Type-based listing enables clients to reconstruct usable relationship views without requiring application ownership of the underlying graph.
### Source
- REM-05-582
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-03
- CI-10

---

## REL-REL-369
### Title
Relationship Metadata Update
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support updating relationship metadata where the acting identity has authority to modify that metadata.
### Rationale
Relationship records require controlled evolution while preserving the authority boundary of the identity that owns or controls the affected data.
### Source
- REM-05-583
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02
- CI-10

---

## REL-REL-370
### Title
Relationship Ending
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support ending a relationship declaration in accordance with the relationship schema and the acting identity's authority.
### Rationale
Relationship lifecycle semantics require an interoperable mechanism for an authorised identity to end its relationship declaration without rewriting another participant's independently controlled state.
### Source
- REM-05-584
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02
- CI-10

---

## REL-REL-371
### Title
Relationship Deletion or Tombstoning
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support deleting or tombstoning a relationship record in accordance with applicable record, history and relationship rules.
### Rationale
Deletion and tombstoning are required lifecycle operations, but their availability does not grant one participant authority to delete or falsify another identity's independently controlled relationship record or historical state.
### Source
- REM-05-585
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02
- CI-10

---

## REL-REL-372
### Title
Relationship Request Creation
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support creating a relationship request for consent- or approval-based relationships.
### Rationale
Relationships requiring Target consent or approval need a portable request operation rather than unilateral activation.
### Source
- REM-05-586
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02
- CI-10

---

## REL-REL-373
### Title
Relationship Request Acceptance
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support acceptance of a relationship request by an identity authorised to accept it.
### Rationale
Consent-based relationship activation requires an explicit authorised acceptance path.
### Source
- REM-05-587
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02
- CI-10

---

## REL-REL-374
### Title
Relationship Request Decline
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support declining a relationship request by an identity authorised to respond to it.
### Rationale
A consent workflow must support refusal as well as acceptance and must not treat non-acceptance as implied consent.
### Source
- REM-05-588
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02
- CI-10

---

## REL-REL-375
### Title
Reciprocal Relationship Record Linking
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support linking independently authorised reciprocal relationship records where the governing relationship schema uses reciprocal records.
### Rationale
Reciprocity must be representable without collapsing independently authorised declarations into a single jointly owned record.
### Source
- REM-05-589
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02

---

## REL-REL-376
### Title
Relationship Authority Verification
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support verification of authority asserted by an authority-bearing relationship.
### Rationale
Where a relationship explicitly conveys technical authority, relying systems need a defined operation for determining whether that authority is valid and current.
### Source
- REM-05-590
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-10
- CI-12

---

## REL-REL-377
### Title
Relationship Visibility Change
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support changing relationship visibility where the acting identity is authorised to control that visibility.
### Rationale
Privacy state must be controllable through interoperable relationship operations while respecting ownership and authority boundaries.
### Source
- REM-05-591
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-10

---

## REL-REL-378
### Title
Relationship Context Addition
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support adding context to a relationship where permitted by the relationship schema and the acting identity's authority.
### Rationale
Context is part of relationship meaning for scoped relationships and must be modifiable only within the governing schema and authority rules.
### Source
- REM-05-592
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02
- CI-10

---

## REL-REL-379
### Title
Relationship Expiration Setting
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support setting an expiration for relationship records whose schema permits or requires expiration.
### Rationale
Time-bounded relationships require an interoperable way to represent the end of their validity period.
### Source
- REM-05-593
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02

---

## REL-REL-380
### Title
Authority-Bearing Relationship Revocation
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support revocation of an authority-bearing relationship by an appropriately authorised revoking authority.
### Rationale
Explicit technical authority must be revocable through a defined operation so that ended authority does not remain operational merely because an earlier relationship record exists.
### Source
- REM-05-594
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-10
- CI-12

---

## REL-REL-381
### Title
Block Creation
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support creation of a block relationship.
### Rationale
Blocking is an explicit required interaction-control operation in the v0.1 relationship model.
### Source
- REM-05-595
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-10

---

## REL-REL-382
### Title
Mute Creation
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support creation of a mute relationship or preference consistent with the Relationship Model.
### Rationale
Muting is an explicit required user-controlled filtering operation and remains semantically distinct from blocking, deletion or identity suspension.
### Source
- REM-05-596
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-10

---

## REL-REL-383
### Title
External Relationship Import
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support importing an external relationship while preserving the provenance and verification distinctions required by the Relationship Model.
### Rationale
Import is part of the required v0.1 operation set, but migration convenience must not erase external provenance or misrepresent imported identifiers as verified Relay identities.
### Source
- REM-05-597
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02
- CI-10

---

## REL-REL-384
### Title
Unknown Relationship Schema Preservation
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** preserve relationship records using schemas it does not understand rather than deleting or silently rewriting them solely because the schema is unknown.
### Rationale
Forward compatibility requires clients and providers to preserve valid relationship data they cannot interpret so that application replacement does not destroy extensible protocol state.
### Source
- REM-05-598
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-02
- CI-03

---

## REL-REL-385
### Title
Relationship Target Identity Resolution
**Level:** Conformance
**Normative Keyword:** **MUST**
### Statement
A compliant Relay v0.1 relationship implementation **MUST** support resolution of a relationship target identity sufficiently to locate and interpret the current target where the target is represented by a resolvable Relay Identity.
### Rationale
Stable relationship references depend on resolution of Relay identities independently of application or provider changes.
### Source
- REM-05-599
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-03

---

## REL-REL-386
### Title
Advanced Encrypted Graph Operation Deferral
**Level:** Implementation
**Normative Keyword:** **MAY**
### Statement
The first Relay reference implementation **MAY** defer advanced encrypted relationship-graph operations beyond its initial implementation scope.
### Rationale
The source explicitly permits advanced encrypted graph functionality to remain outside the first reference implementation. This is an implementation-scope allowance only and does not remove privacy, visibility, authorisation or access-control requirements applying to relationship data that v0.1 does support.
### Source
- REM-05-600
- `design-notes/05-relationship-model.md`, Section 55
### Related Invariants
- CI-10

---

# 4. Consolidation and Traceability Record

No REM-05 requirements are consolidated in this part.

Section 55 explicitly enumerates the operations that a compliant v0.1 implementation must support. The verified REM extraction deliberately represents every listed required operation as a separate `MUST` requirement. Preserving that separation keeps each conformance capability independently identifiable and testable and avoids allowing support for one operation to imply support for another.

`REM-05-600` is separately represented as `REL-REL-386` because it is not a required v0.1 operation. It preserves the source's `MAY` allowance for advanced encrypted graph operations to remain outside the first reference implementation.

All REM-05 requirements from `REM-05-580` through `REM-05-600` are represented exactly once. No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 23 begins at `REM-05-580`, immediately after Part 22's final covered requirement `REM-05-579`.
- Coverage ends at `REM-05-600`, the end of source Section 55 and REM-05 Part 11.
- Section 56 and later requirements are excluded from this part.
- The authoritative source was checked directly for Section 55.

## Numbering verification

- First catalogue requirement: `REL-REL-366`.
- Final catalogue requirement: `REL-REL-386`.
- Catalogue numbering continues directly from Part 22's `REL-REL-365`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps one-to-one to a catalogue requirement.
- Every operation explicitly listed by Section 55 as required for a compliant v0.1 implementation retains `MUST` strength.
- Authority conditions added by the verified extraction are preserved for metadata updates, relationship ending, request responses, visibility changes, context changes and revocation.
- Deletion/tombstoning does not imply authority to delete or falsify another identity's independently controlled relationship state.
- Reciprocal-record linking preserves independent participant authorisation.
- External import preserves provenance and verification distinctions.
- Unknown relationship schemas must be preserved rather than deleted or silently rewritten solely because they are unknown.
- Target identity resolution is limited to targets represented by resolvable Relay Identities.
- Advanced encrypted graph-operation deferral retains `MAY` strength and does not weaken applicable privacy or access-control requirements.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers. The remaining catalogue rules remain binding for later parts:

- `REM-05-636` through `REM-05-645` must remain unresolved and non-normative;
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status;
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

This part converts the source's v0.1 operation list into an explicit conformance surface without collapsing independently testable capabilities. A compliant implementation must support the complete listed operation set, while each operation remains constrained by the ownership, authorisation, privacy, provenance and lifecycle rules established elsewhere in the Relationship Model. The only scope deferral in this section concerns advanced encrypted graph operations in the first reference implementation; it is not a general exemption from relationship privacy or access-control requirements.

The next catalogue part should begin with `REM-05-601` / source Section 56 and continue catalogue numbering from `REL-REL-387`.

<!-- Part 24 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 24 — Relationship Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the canonical catalogue requirements derived from the Relationship Model's explicit invariant set.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-387`, following Part 23's coverage of required v0.1 relationship operations. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

Section 56 states that these rules “must always remain true.” They therefore represent mandatory protocol constraints rather than optional implementation guidance.

---

# 2. Scope

This part covers source Section 56 and REM-05 requirements `REM-05-601` through `REM-05-616`.

It defines invariant requirements governing:

- canonical authority over relationship declarations;
- application-independent source and target identity continuity;
- provider-independent relationship continuity;
- unilateral and reciprocal consent semantics;
- independent control of relationship records;
- separation of relationship labels from technical authority;
- privacy preservation during graph indexing;
- non-canonical status of derived follower counts;
- application non-ownership of introduced relationships;
- protection of historical relationships from handle reassignment;
- distinction between self-declaration and external verification;
- historical integrity after relationship termination; and
- separation of blocks and mutes from protocol-level deletion or identity suspension.

Section 57 compliance-scenario requirements and later requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-REL-387

### Title

Authorising Identity Authority Over Relationship Declarations

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A relationship declaration **MUST** remain under the canonical authority of the identity that authorised that declaration.

### Rationale

A relationship declaration is an act of the authorising identity. Participation by another identity, application, provider or index does not transfer canonical authority over that declaration.

### Source

- REM-05-601
- `design-notes/05-relationship-model.md`, Section 56, Invariant 1

### Related Invariants

- CI-02
- CI-04

---

## REL-REL-388

### Title

Relationship Identifier Continuity Across Application Change

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Changing applications **MUST NOT** change either the source Relay Identifier or the target Relay Identifier referenced by an existing relationship.

### Rationale

Applications are replaceable clients of portable relationship state. Application replacement must not change the identities participating in an existing relationship.

### Source

- REM-05-602
- REM-05-603
- `design-notes/05-relationship-model.md`, Section 56, Invariant 2

### Related Invariants

- CI-04
- CI-05

---

## REL-REL-389

### Title

Relationship Continuity Across Provider Change

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Changing Relay Provider **MUST NOT** require an existing relationship to be recreated solely because of the provider change.

### Rationale

Provider replaceability requires relationship state to remain attached to persistent Relay identity and canonical records rather than to a particular hosting provider.

### Source

- REM-05-604
- `design-notes/05-relationship-model.md`, Section 56, Invariant 3

### Related Invariants

- CI-03
- CI-05

---

## REL-REL-390

### Title

No Mutual-Consent Representation for Unilateral Relationships

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A unilateral relationship **MUST NOT** be represented, displayed or interpreted as evidence of mutual consent.

### Rationale

A unilateral declaration proves only the authorising identity's action. Presenting it as mutual would attribute consent to an identity that has not independently authorised that state.

### Source

- REM-05-605
- `design-notes/05-relationship-model.md`, Section 56, Invariant 4

### Related Invariants

- CI-02
- CI-06
- AI-08

---

## REL-REL-391

### Title

Independent Authority for Reciprocal Relationships

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A reciprocal relationship **MUST** require independently authorised participation from each identity whose declaration is necessary to establish reciprocity.

### Rationale

Reciprocity cannot be created by one participant acting for another. Each required declaration must originate from the authority of the identity to which it belongs.

### Source

- REM-05-606
- `design-notes/05-relationship-model.md`, Section 56, Invariant 5

### Related Invariants

- CI-02
- CI-06
- AI-08

---

## REL-REL-392

### Title

No Cross-Identity Relationship Record Rewriting

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

One identity **MUST NOT** be permitted to rewrite a relationship record canonically controlled by another identity.

### Rationale

Independent record authority is necessary to preserve consent, provenance and historical integrity across unilateral and reciprocal relationship models.

### Source

- REM-05-607
- `design-notes/05-relationship-model.md`, Section 56, Invariant 6

### Related Invariants

- CI-02
- CI-07
- CI-10

---

## REL-REL-393

### Title

No Undeclared Technical Authority From Relationship Labels

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A relationship label **MUST NOT** be interpreted as granting technical authority unless that authority is explicitly defined by the applicable authority-bearing relationship or Permission Grant.

### Rationale

Social, organisational or descriptive relationship meaning is distinct from technical authority. Authority must remain explicit and bounded rather than inferred from labels such as member, collaborator, follower or friend.

### Source

- REM-05-608
- `design-notes/05-relationship-model.md`, Section 56, Invariant 7

### Related Invariants

- CI-06
- CI-11

---

## REL-REL-394

### Title

Private Relationship Preservation During Graph Indexing

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Indexing or graph processing by an application **MUST NOT** cause a private relationship to become publicly discoverable solely because the relationship was indexed.

### Rationale

Derived indexes must preserve the visibility constraints of their source relationship data. Indexing does not create new publication authority.

### Source

- REM-05-609
- `design-notes/05-relationship-model.md`, Section 56, Invariant 8

### Related Invariants

- CI-06
- AI-07

---

## REL-REL-395

### Title

Derived Follower Count Is Not Canonical Relationship State

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A derived follower count **MUST NOT** be treated as the canonical relationship graph or as a substitute for the underlying canonical relationship records.

### Rationale

Follower counts are derived views that may be incomplete, stale or index-specific. Canonical relationship authority remains in the underlying authorised relationship records.

### Source

- REM-05-610
- `design-notes/05-relationship-model.md`, Section 56, Invariant 9

### Related Invariants

- CI-07
- AI-01

---

## REL-REL-396

### Title

No Application Ownership From Relationship Introduction

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** acquire ownership or canonical authority over a relationship merely because the relationship was initiated, discovered or introduced through that application.

### Rationale

Applications facilitate relationship interactions but do not thereby become owners of the resulting user-authorised relationship state.

### Source

- REM-05-611
- `design-notes/05-relationship-model.md`, Section 56, Invariant 10

### Related Invariants

- CI-02
- CI-04

---

## REL-REL-397

### Title

Historical Relationship Protection From Handle Reassignment

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Reassignment or reuse of a released handle **MUST NOT** redirect historical relationship references from the original identity to a new identity.

### Rationale

Historical relationships must remain bound to persistent identity rather than mutable human-readable handles. Otherwise handle reuse could silently rewrite the identity to which historical relationship state refers.

### Source

- REM-05-612
- `design-notes/05-relationship-model.md`, Section 56, Invariant 11

### Related Invariants

- CI-01
- CI-05
- CI-10

---

## REL-REL-398

### Title

No External-Verification Claim for Unverified Self-Declared Relationships

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A self-declared relationship **MUST NOT** be represented as externally verified unless independent verification satisfying the applicable verification model has actually occurred.

### Rationale

Self-declaration and external verification carry different evidentiary meaning. The protocol must preserve that distinction so consumers can evaluate relationship claims accurately.

### Source

- REM-05-613
- `design-notes/05-relationship-model.md`, Section 56, Invariant 12

### Related Invariants

- CI-08
- CI-10

---

## REL-REL-399

### Title

Historical Integrity After Relationship Termination

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Ending a relationship **MUST NOT** permit its historical existence to be falsely represented as never having occurred where the protocol retains historical evidence of that relationship.

### Rationale

Termination changes current relationship state; it does not authorise falsification of historical state. This distinction preserves provenance and auditability without requiring every terminated relationship to remain publicly visible.

### Source

- REM-05-614
- `design-notes/05-relationship-model.md`, Section 56, Invariant 13

### Related Invariants

- CI-10
- AI-09

---

## REL-REL-400

### Title

Blocks and Mutes Do Not Delete or Suspend Identities

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A block or mute **MUST NOT** be interpreted as protocol-level deletion or suspension of the affected identity.

### Rationale

Blocks and mutes control interaction, visibility or client behaviour between particular participants. They do not change the protocol-level existence or standing of the affected Relay Identity.

### Source

- REM-05-615
- REM-05-616
- `design-notes/05-relationship-model.md`, Section 56, Invariant 14

### Related Invariants

- CI-01
- CI-06

---

# 4. Consolidation and Traceability Record

This part consolidates only requirements that are direct decompositions of a single source invariant and retain identical normative force:

- `REM-05-602` and `REM-05-603` are consolidated into `REL-REL-388`. Both derive from Section 56, Invariant 2 and jointly preserve the source and target Relay Identifier across application replacement.
- `REM-05-615` and `REM-05-616` are consolidated into `REL-REL-400`. Both derive from Section 56, Invariant 14 and jointly establish that blocks and mutes are not protocol-level identity deletion or suspension.

No other REM-05 entries in the covered range are consolidated. Each remaining invariant expresses an independently meaningful constitutional constraint and remains separately testable.

All REM-05 requirements from `REM-05-601` through `REM-05-616` are represented exactly once in the catalogue mapping, either independently or through the two explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 24 begins at `REM-05-601`, immediately after Part 23's final covered requirement `REM-05-600`.
- Coverage ends at `REM-05-616`, the end of source Section 56.
- Section 57 and later requirements are excluded from this part.
- The authoritative source was checked directly for all fourteen Section 56 invariants.

## Numbering verification

- First catalogue requirement: `REL-REL-387`.
- Final catalogue requirement: `REL-REL-400`.
- Catalogue numbering continues directly from Part 23's `REL-REL-386`.
- Catalogue identifiers in this part are continuous and unique.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- All Section 56 requirements retain mandatory invariant strength.
- Application and provider replacement remain unable to rewrite relationship identity or require relationship recreation.
- Unilateral relationship state remains distinct from mutual consent.
- Reciprocal relationship state continues to require independently authorised participation.
- Cross-identity rewriting remains prohibited.
- Relationship labels remain unable to imply undeclared technical authority.
- Private relationship visibility remains protected from index-derived publication.
- Derived follower counts remain non-canonical.
- Application introduction does not create relationship ownership.
- Handle reuse cannot redirect historical relationship references.
- Self-declaration remains distinct from external verification.
- Relationship termination cannot authorise historical falsification.
- Blocks and mutes remain interaction controls rather than protocol-level deletion or identity suspension.

## Status-boundary verification

The special remediation statuses identified by `REM-05R-02` do not occur within this part's range. Previously encountered `REM-05-291` through `REM-05-295` remain explicitly non-normative and generated no catalogue identifiers.

The remaining catalogue rules are now immediately relevant to upcoming parts:

- Section 57 / `REM-05-617` onward is a compliance scenario whose entries retain overall `SHOULD` / `SHOULD NOT` scenario strength rather than being silently promoted to invariant-level `MUST` requirements.
- `REM-05-636` through `REM-05-645` must remain unresolved and explicitly non-normative.
- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status.
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

Section 56 is a natural standalone catalogue boundary because it restates the Relationship Model's core guarantees as explicit invariants. These requirements act as constitutional checks on the more detailed behaviours defined earlier in the catalogue: application and provider replaceability, independent authority, privacy, canonical ownership, persistent identity and historical integrity must continue to hold regardless of implementation detail.

The next catalogue part should begin with `REM-05-617` / source Section 57 and continue catalogue numbering from `REL-REL-401`.

<!-- Part 25 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 25 — Basic Relationship Compliance Scenario

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the canonical catalogue requirements derived from the Relationship Model's basic compliance scenario.

It continues the canonical Relationship Requirements Catalogue from `REL-REL-401`, following Part 24's coverage of the Relationship Model's mandatory invariants. This part is generated from the completed and verified REM-05 extraction series. The authoritative design source remains `design-notes/05-relationship-model.md`.

Section 57 defines an implementation test with overall `SHOULD` strength. Accordingly, the requirements in this part preserve scenario-level `SHOULD` and `SHOULD NOT` strength and do not silently promote scenario behaviours to `MUST` or `MUST NOT` merely because equivalent mandatory principles are independently established elsewhere in the model.

---

# 2. Scope

This part covers source Section 57 and REM-05 requirements `REM-05-617` through `REM-05-635`.

It defines recommended compliance behaviours governing:

- the overall basic Relationship compliance scenario;
- source-controlled follow creation;
- stable Relay Identifier targeting;
- permission-aware application replacement;
- preservation of existing follows across application replacement;
- relationship continuity across provider migration;
- cross-application reciprocal collaboration;
- independently authorised reciprocal records;
- application non-ownership of collaboration state;
- participant-controlled relationship termination;
- reciprocal activation state following termination;
- protection against cross-participant record falsification;
- private-block enforcement and confidentiality; and
- demonstration of application and provider independence.

Section 58 open design questions and later requirements are intentionally deferred to subsequent catalogue treatment.

---

# 3. Requirements

---

## REL-REL-401

### Title

Basic Relationship Compliance Scenario

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A basic Relay Relationship implementation **SHOULD** demonstrate the application replacement, provider migration, reciprocal collaboration, termination and private-block behaviours described by the Section 57 compliance scenario.

### Rationale

The scenario provides an integrated interoperability test of the Relationship Model's core portability, authority, lifecycle and privacy properties without converting the scenario itself into an additional mandatory conformance layer.

### Source

- REM-05-617
- `design-notes/05-relationship-model.md`, Section 57

### Related Invariants

- CI-02
- CI-03
- CI-04
- CI-05
- CI-06

---

## REL-REL-402

### Title

Source-Controlled Follow Creation in Basic Compliance

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

In the basic compliance scenario, a follow created on behalf of a source identity **SHOULD** be stored as that source identity's relationship record rather than as an application-owned record.

### Rationale

The initial follow demonstrates that the application facilitates creation while canonical relationship state belongs with the authorising identity.

### Source

- REM-05-618
- `design-notes/05-relationship-model.md`, Section 57, Initial follow

### Related Invariants

- CI-02
- CI-04

---

## REL-REL-403

### Title

Stable Relay Identifier Targeting in Basic Compliance

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

In the basic compliance scenario, a follow record **SHOULD** identify the followed identity using its stable Relay Identifier.

### Rationale

Stable identity targeting is necessary for the relationship to survive application replacement, provider migration and mutable human-readable identifiers.

### Source

- REM-05-619
- `design-notes/05-relationship-model.md`, Section 57, Initial follow

### Related Invariants

- CI-01
- CI-05

---

## REL-REL-404

### Title

Permission Before Replacement-Application Relationship Access

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A replacement application **SHOULD** obtain appropriate permission before reading the user's existing follow records.

### Rationale

Application portability does not imply unrestricted access. Replacement applications remain subject to the user's permission boundary before consuming portable relationship state.

### Source

- REM-05-620
- `design-notes/05-relationship-model.md`, Section 57, Application replacement

### Related Invariants

- CI-06
- CI-11

---

## REL-REL-405

### Title

Existing Follow Continuity Across Application Replacement

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A compatible replacement application **SHOULD** be able to present an existing supported follow relationship without requiring the user to recreate that follow.

### Rationale

The scenario demonstrates application-independent relationship continuity: replacing a client should not require reconstructing user-owned relationship state.

### Source

- REM-05-621
- `design-notes/05-relationship-model.md`, Section 57, Application replacement

### Related Invariants

- CI-04
- CI-05

---

## REL-REL-406

### Title

Follow Continuity Across Provider Migration

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

In the basic provider-migration compliance scenario:

- the existing follow Record URI **SHOULD** remain unchanged;
- the target Relay Identifier **SHOULD** remain unchanged; and
- a compatible application **SHOULD** resolve the source identity's new repository location and continue using the existing relationship record.

### Rationale

These behaviours collectively test whether relationship identity and usability survive provider replacement without recreation or rebinding to the former provider.

### Source

- REM-05-622
- REM-05-623
- REM-05-624
- `design-notes/05-relationship-model.md`, Section 57, Provider migration

### Related Invariants

- CI-03
- CI-05

---

## REL-REL-407

### Title

Cross-Application Reciprocal Collaboration

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A reciprocal relationship workflow **SHOULD** permit a relationship proposal created through one compatible application to be accepted through another compatible application.

### Rationale

Reciprocal relationship coordination must be capable of crossing application boundaries if the relationship is genuinely protocol-level rather than application-owned.

### Source

- REM-05-625
- `design-notes/05-relationship-model.md`, Section 57, Reciprocal collaboration

### Related Invariants

- CI-04
- CI-05

---

## REL-REL-408

### Title

Independent Reciprocal Collaboration Records

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The basic reciprocal-collaboration scenario **SHOULD** result in independently authorised relationship records for each participant, linked according to the reciprocal relationship schema.

### Rationale

The scenario tests reciprocal state without collapsing participant authority into a single shared application-owned declaration.

### Source

- REM-05-626
- `design-notes/05-relationship-model.md`, Section 57, Reciprocal collaboration

### Related Invariants

- CI-02
- CI-06

---

## REL-REL-409

### Title

Application Non-Ownership of Cross-Application Collaboration

**Level:** Compliance

**Normative Keyword:** **SHOULD NOT**

### Statement

In the basic compliance scenario, participating applications **SHOULD NOT** acquire canonical ownership of the collaboration merely by facilitating proposal or acceptance.

### Rationale

Cross-application collaboration demonstrates that applications coordinate user-authorised state without becoming its canonical owner. The corresponding mandatory principle is independently established by Section 56, Invariant 10.

### Source

- REM-05-627
- `design-notes/05-relationship-model.md`, Section 57, Reciprocal collaboration

### Related Invariants

- CI-02
- CI-04

---

## REL-REL-410

### Title

Participant-Controlled Collaboration Termination

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

In the basic compliance scenario, a participant **SHOULD** be able to end its own authorised side of a collaboration in accordance with the relationship schema.

### Rationale

Independent authority over reciprocal records includes the ability for a participant to terminate its own declaration without requiring another participant or application to rewrite that record.

### Source

- REM-05-628
- `design-notes/05-relationship-model.md`, Section 57, Relationship termination

### Related Invariants

- CI-02
- CI-06

---

## REL-REL-411

### Title

Mutual Inactivity Following Required-Side Termination

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

In the basic compliance scenario, where mutual activation requires both participants' active declarations, termination of one required declaration **SHOULD** cause the mutual relationship to cease being represented as active.

### Rationale

A reciprocal relationship cannot continue to be represented as mutually active when one of the independently required declarations has ended.

### Source

- REM-05-629
- `design-notes/05-relationship-model.md`, Section 57, Relationship termination

### Related Invariants

- CI-06
- CI-10

---

## REL-REL-412

### Title

No Cross-Participant Falsification of Terminated Relationship State

**Level:** Compliance

**Normative Keyword:** **SHOULD NOT**

### Statement

In the basic compliance scenario, a participant **SHOULD NOT** be able to rewrite another participant's terminated relationship record to falsely represent that declaration as active.

### Rationale

The scenario tests independent record authority and historical integrity. The corresponding mandatory prohibition is independently established by Section 56, Invariant 6.

### Source

- REM-05-630
- `design-notes/05-relationship-model.md`, Section 57, Relationship termination

### Related Invariants

- CI-07
- CI-10

---

## REL-REL-413

### Title

Private Block Enforcement by Authorised Applications

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

In the basic compliance scenario, a private block **SHOULD** be enforceable by applications authorised to access and apply the blocking identity's block state.

### Rationale

A private block must be practically useful to authorised applications while remaining subject to the blocking identity's access-control boundary.

### Source

- REM-05-631
- `design-notes/05-relationship-model.md`, Section 57, Private block

### Related Invariants

- CI-06
- CI-11

---

## REL-REL-414

### Title

Private Block Confidentiality in Basic Compliance

**Level:** Compliance

**Normative Keyword:** **SHOULD NOT**

### Statement

In the basic compliance scenario, a private block **SHOULD NOT** be exposed publicly or disclose its private block record to the blocked identity merely as a consequence of protocol representation or enforcement.

### Rationale

Enforcement of private block state must not itself defeat the privacy classification of that state. The two source prohibitions share the same confidentiality boundary while addressing public and target-specific disclosure.

### Source

- REM-05-632
- REM-05-633
- `design-notes/05-relationship-model.md`, Section 57, Private block

### Related Invariants

- CI-06
- AI-07

---

## REL-REL-415

### Title

Basic Relationship Independence From Applications and Providers

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A basic compliant implementation **SHOULD** demonstrate that the tested relationships are bound neither to a single application nor to a single Relay Provider.

### Rationale

Application and provider independence is the culminating objective of the Section 57 scenario. The preceding steps are successful as a Relay compliance demonstration only when relationship continuity does not depend on either replaceable intermediary.

### Source

- REM-05-634
- REM-05-635
- `design-notes/05-relationship-model.md`, Section 57

### Related Invariants

- CI-03
- CI-04
- CI-05

---

# 4. Consolidation and Traceability Record

This part consolidates only scenario requirements that form one source-defined behavioural test or one shared confidentiality/objective statement:

- `REM-05-622` through `REM-05-624` are consolidated into `REL-REL-406`. Together they define the Section 57 provider-migration test: preserve the Record URI, preserve the target identifier, resolve the migrated repository and continue using the relationship.
- `REM-05-632` and `REM-05-633` are consolidated into `REL-REL-414`. Both derive from the same private-block sentence and jointly preserve confidentiality against public exposure and disclosure to the blocked identity.
- `REM-05-634` and `REM-05-635` are consolidated into `REL-REL-415`. Together they state the culminating basic Relay Relationship objective that relationships not be bound to one application or one provider.

No other REM-05 entries in the covered range are consolidated. In particular, the separate stages of the reciprocal-collaboration and termination scenario remain independently testable.

All REM-05 requirements from `REM-05-617` through `REM-05-635` are represented exactly once in the catalogue mapping, either independently or through the three explicit consolidations above.

No non-normative REM entries occur within this part's covered range.

---

# 5. Editorial QA Record

## Scope verification

- Part 25 begins at `REM-05-617`, immediately after Part 24's final covered requirement `REM-05-616`.
- Coverage ends at `REM-05-635`, the end of source Section 57.
- Section 58 open design questions are excluded from ordinary normative catalogue treatment in this part.
- The authoritative source was checked directly for the complete Section 57 scenario.

## Numbering verification

- First catalogue requirement: `REL-REL-401`.
- Final catalogue requirement: `REL-REL-415`.
- Catalogue numbering continues directly from Part 24's `REL-REL-400`.
- Catalogue identifiers in this part are continuous and unique.

## Normative-strength verification

- `REM-05-617` retains `SHOULD` strength for the overall scenario.
- Positive scenario behaviours retain `SHOULD` strength.
- `REM-05-627`, `REM-05-630`, `REM-05-632` and `REM-05-633` retain `SHOULD NOT` strength.
- No scenario requirement has been promoted to `MUST` or `MUST NOT` because a corresponding invariant or substantive requirement exists elsewhere.
- References to stronger independent principles appear only in rationale or related-invariant context and do not alter Section 57's normative force.

## Traceability verification

- Every covered REM-05 identifier maps to a catalogue requirement.
- Consolidated requirements retain all contributing REM-05 identifiers.
- Follow creation remains source-controlled in the scenario.
- Follow targets remain stable Relay Identifiers.
- Replacement applications remain permission-bound.
- Existing relationships remain reusable across application replacement.
- Provider migration tests Record URI continuity, target-identifier continuity and repository re-resolution.
- Reciprocal collaboration remains cross-application and independently authorised.
- Applications remain non-owners of facilitated collaboration state at scenario strength.
- Participants retain scenario-level ability to terminate their own declarations.
- Mutual active state responds to termination of a required declaration.
- Cross-participant falsification remains prohibited at scenario strength.
- Private blocks remain enforceable by authorised applications without becoming public or disclosed to the blocked identity merely through enforcement.
- The scenario culminates in application and provider independence.

## Status-boundary verification

No explicitly non-normative REM entries occur within `REM-05-617` through `REM-05-635`.

The next source section is Section 58, whose `REM-05-636` through `REM-05-645` entries are explicitly **non-normative Open Design Issues**. They must be accounted for in catalogue traceability without generating ordinary `REL-REL` normative requirements and must not be silently resolved.

The subsequent special-status rules remain unchanged:

- `REM-05-646` through `REM-05-671` must retain explicit **PROVISIONAL v0.1** status wherever they enter catalogue treatment.
- `REM-05-673` must remain a non-normative model-boundary note.

---

# Editorial Review Notes

Section 57 is retained as a standalone compliance-oriented catalogue part because its normative function differs from the mandatory invariants in Part 24. It describes a recommended integrated test of Relay relationship portability, independent authority, lifecycle and privacy rather than redefining those underlying constitutional guarantees.

The next catalogue part should begin with `REM-05-636` / source Section 58. Because `REM-05-636` through `REM-05-645` are explicitly non-normative Open Design Issues, the next part must account for them without assigning ordinary `REL-REL` identifiers, and should determine whether the bounded part should continue into the explicitly **PROVISIONAL v0.1** Section 59 requirements beginning at `REM-05-646`. The next normative catalogue identifier remains `REL-REL-416`.

<!-- Part 26 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 26 — Open Design Issues and Provisional v0.1 Decisions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft

---

# 1. Purpose

This part records the Relationship Model's unresolved Section 58 design questions without converting them into normative requirements, and defines the canonical catalogue treatment of the explicitly provisional working decisions in Section 59.

It continues the Relationship Requirements Catalogue after Part 25. The next available normative catalogue identifier is `REL-REL-416`.

The status boundary in this part is essential:

- Section 58 is **non-normative** and remains unresolved;
- Section 59 is an explicit **PROVISIONAL v0.1** working baseline, not a set of final immutable protocol commitments.

The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Sections 58–59 and REM-05 entries `REM-05-636` through `REM-05-671`.

It accounts for:

- ten unresolved Open Design Issues, which generate no ordinary normative `REL-REL` identifiers; and
- the provisional v0.1 working assumptions governing relationship representation, canonical storage, reciprocity, stable identity references, portability, indexing, visibility, access control, authority semantics, evidentiary state, derived values, block/mute privacy, migration compatibility and deferred encrypted-graph work.

Section 60 is intentionally deferred to the final Relationship catalogue part because it contains both the model's final normative core principle (`REM-05-672`) and a non-normative hand-off (`REM-05-673`).

---

# 3. Non-Normative Open Design Issue Accounting

The following REM-05 entries are retained for complete traceability but **do not generate `REL-REL` catalogue requirements**. No design choice is made, preferred or implied by their inclusion here.

| REM-05 | Open Design Issue | Catalogue Treatment |
|---|---|---|
| REM-05-636 | Efficient public reverse indexing without an indispensable global graph owner | Non-normative; unresolved; no `REL-REL` identifier |
| REM-05-637 | Reciprocal activation mechanism | Non-normative; unresolved; no `REL-REL` identifier |
| REM-05-638 | Portable private graph secrecy from providers and indexers | Non-normative; unresolved; no `REL-REL` identifier |
| REM-05-639 | Efficient dynamic-audience evaluation and prompt revocation | Non-normative; unresolved; no `REL-REL` identifier |
| REM-05-640 | Relationship-request transport mechanism | Non-normative; unresolved; no `REL-REL` identifier |
| REM-05-641 | Boundary between authority relationships, Permission Grants and credentials | Non-normative; unresolved; no `REL-REL` identifier |
| REM-05-642 | Trusted-contact and guardian lifecycle during identity recovery | Non-normative; unresolved; no `REL-REL` identifier |
| REM-05-643 | Representation of historically reciprocal but currently one-sided relationships | Non-normative; unresolved; no `REL-REL` identifier |
| REM-05-644 | Evidence threshold for matching imported external accounts to Relay Identities | Non-normative; unresolved; no `REL-REL` identifier |
| REM-05-645 | Interoperability treatment of similarly labelled but semantically different schemas | Non-normative; unresolved; no `REL-REL` identifier |

These questions remain available for later authoritative design resolution. Their catalogue accounting must not be interpreted as resolution, recommendation or normative guidance.

---

# 4. PROVISIONAL v0.1 Requirements

Every requirement in this section is explicitly **PROVISIONAL v0.1**. The normative keyword records the strength of the current v0.1 working assumption; it does not remove the provisional status established by Section 59.

---

## REL-REL-416

### Title

PROVISIONAL v0.1 — Relationship Representation as Relay Records

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** relationships **MUST** be represented as Relay Records under the current v0.1 working baseline.

### Rationale

Using the common Relay Record abstraction gives relationship state portable identity, versioning and repository semantics while the v0.1 representation remains subject to later confirmation.

### Source

- REM-05-646
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-05
- CI-07

---

## REL-REL-417

### Title

PROVISIONAL v0.1 — Declaring Identity Canonical Relationship Storage

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** the declaring identity's repository **MUST** store that identity's canonical relationship declaration under the current working baseline.

### Rationale

The working model locates canonical declaration state with the identity that authorised it rather than with an application or counterparty.

### Source

- REM-05-647
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-02
- CI-04

---

## REL-REL-418

### Title

PROVISIONAL v0.1 — Distinct Unilateral and Reciprocal Relationship Models

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** unilateral and reciprocal relationships **MUST** remain distinct relationship models under the current working baseline.

### Rationale

The distinction preserves the different consent and activation semantics of one-sided declarations and mutually authorised relationships.

### Source

- REM-05-648
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-02
- CI-06

---

## REL-REL-419

### Title

PROVISIONAL v0.1 — Independently Authorised Linked Reciprocal Records

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** reciprocal relationships **MUST** use independently authorised linked relationship records under the current working baseline.

### Rationale

The provisional mechanism preserves independent participant authority while permitting applications to derive reciprocal state from linked declarations.

### Source

- REM-05-649
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-02
- CI-06

---

## REL-REL-420

### Title

PROVISIONAL v0.1 — Stable Relay Identifier Relationship References

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** stable Relay Identifiers **MUST** identify relationship sources and Relay relationship targets under the current working baseline, subject to the Relationship Model's explicit allowance for external target references.

### Rationale

Stable identity references allow relationships to survive application and provider changes without binding canonical relationship identity to mutable handles or application-local identifiers.

### Source

- REM-05-650
- REM-05-651
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-01
- CI-05

---

## REL-REL-421

### Title

PROVISIONAL v0.1 — Follow Portability Across Applications and Providers

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** follow relationships **MUST** survive compatible application changes and Relay Provider changes under the current working baseline.

### Rationale

Follow portability demonstrates that a user-owned relationship persists independently of both the application that presents it and the provider that hosts its canonical record.

### Source

- REM-05-652
- REM-05-653
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-03
- CI-04
- CI-05

---

## REL-REL-422

### Title

PROVISIONAL v0.1 — Subscription Portability Across Applications and Providers

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** subscription relationships **MUST** survive compatible application changes and Relay Provider changes under the current working baseline.

### Rationale

Subscription state is provisionally treated as portable relationship state rather than as a subscription list owned by a particular client or hosting provider.

### Source

- REM-05-654
- REM-05-655
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-03
- CI-04
- CI-05

---

## REL-REL-423

### Title

PROVISIONAL v0.1 — Optional Indexes for Public Reverse Graph Queries

**Level:** Provisional v0.1

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** public reverse graph querying **MAY** be provided by optional indexes rather than by a mandatory global reverse-query capability of every repository under the current working baseline.

### Rationale

The working baseline permits derived indexing without requiring a universal global graph owner. The detailed distributed-index architecture remains unresolved by Section 58.1.

### Source

- REM-05-656
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-07
- AI-01

---

## REL-REL-424

### Title

PROVISIONAL v0.1 — Relationship Visibility Classifications

**Level:** Provisional v0.1

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** relationship visibility **MAY** use the following classifications under the current working baseline:

- `public`;
- `unlisted`;
- `restricted`; and
- `private`.

### Rationale

The provisional visibility vocabulary provides interoperable privacy classifications while leaving room for later specification refinement.

### Source

- REM-05-657
- REM-05-658
- REM-05-659
- REM-05-660
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-06
- AI-07

---

## REL-REL-425

### Title

PROVISIONAL v0.1 — Explicit Access Controls for Private Relationships

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** private relationships **MUST** require explicit access controls under the current working baseline.

### Rationale

A private classification is meaningful only if access to the protected relationship state is explicitly bounded rather than inferred from repository possession or application participation.

### Source

- REM-05-661
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-06
- CI-11

---

## REL-REL-426

### Title

PROVISIONAL v0.1 — Exact Capabilities for Authority-Bearing Relationships

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** an authority-bearing relationship **MUST** define the exact technical capabilities it grants under the current working baseline.

### Rationale

Explicit capability definition prevents social or descriptive relationship labels from being interpreted as unbounded technical authority. The precise boundary between relationship-based authority, Permission Grants and credentials remains an open design issue under Section 58.6.

### Source

- REM-05-662
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-06
- CI-11

---

## REL-REL-427

### Title

PROVISIONAL v0.1 — Distinguishable Relationship Evidentiary States

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** self-declared, reciprocally confirmed and externally verified relationships **MUST** remain distinguishable as different evidentiary states under the current working baseline.

### Rationale

Different forms of relationship evidence support different claims. Preserving their distinction prevents self-declaration or reciprocal confirmation from being silently represented as independent external verification.

### Source

- REM-05-663
- REM-05-664
- REM-05-665
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-08
- CI-10

---

## REL-REL-428

### Title

PROVISIONAL v0.1 — Follower Counts and Reputation as Derived Values

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** follower counts and reputation results **MUST** be treated as derived values rather than canonical relationship declarations under the current working baseline.

### Rationale

Counts and reputation are computed views over relationship evidence and may vary by index, coverage, freshness or algorithm. They therefore remain distinct from canonical user-authorised relationship declarations.

### Source

- REM-05-666
- REM-05-667
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-07
- AI-01

---

## REL-REL-429

### Title

PROVISIONAL v0.1 — Blocks and Mutes Normally Private

**Level:** Provisional v0.1

**Normative Keyword:** **SHOULD**

### Statement

**PROVISIONAL v0.1:** blocks and mutes **SHOULD** normally be private under the current working baseline.

### Rationale

Blocks and mutes commonly encode sensitive interaction preferences. The provisional baseline therefore treats privacy as the normal case without asserting that every schema or policy context must make them universally private.

### Source

- REM-05-668
- REM-05-669
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-06
- AI-07

---

## REL-REL-430

### Title

PROVISIONAL v0.1 — Unknown Relationship Schema Migration Preservation

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** unknown relationship schemas **MUST** survive migration under the current working baseline.

### Rationale

Migration must preserve relationship records even when the receiving implementation does not understand their schema semantics. Otherwise provider portability would depend on every provider recognising every present and future relationship schema.

### Source

- REM-05-670
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-03
- CI-09

---

## REL-REL-431

### Title

PROVISIONAL v0.1 — Deferral of Advanced End-to-End Encrypted Graph Privacy

**Level:** Provisional v0.1

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** advanced end-to-end encrypted graph-privacy mechanisms **MAY** be deferred beyond the first reference implementation.

### Rationale

The provisional implementation scope allows advanced encrypted-graph mechanisms to follow the first reference implementation. This deferral does not remove privacy, visibility or access-control requirements applicable to relationship data the implementation supports, and it does not resolve the private-graph architecture question in Section 58.3.

### Source

- REM-05-671
- `design-notes/05-relationship-model.md`, Section 59

### Related Invariants

- CI-06
- AI-07

---

# 5. Consolidation and Traceability Record

## Section 58 — non-normative accounting

`REM-05-636` through `REM-05-645` are all explicitly accounted for in Section 3 of this catalogue part. None generates an ordinary `REL-REL` identifier. No open design question has been answered, preferred, narrowed or strengthened by this catalogue treatment.

## Section 59 — provisional consolidations

The following consolidations preserve single source propositions or tightly coupled provisional decisions without losing traceability:

- `REM-05-650` + `REM-05-651` → `REL-REL-420`: stable Relay Identifiers as relationship source and Relay-target references.
- `REM-05-652` + `REM-05-653` → `REL-REL-421`: follow portability across application and provider changes.
- `REM-05-654` + `REM-05-655` → `REL-REL-422`: subscription portability across application and provider changes.
- `REM-05-657` through `REM-05-660` → `REL-REL-424`: the four provisional visibility classifications from one source proposition.
- `REM-05-663` through `REM-05-665` → `REL-REL-427`: the three evidentiary states that Section 59 requires to remain distinguishable.
- `REM-05-666` + `REM-05-667` → `REL-REL-428`: follower counts and reputation as derived values.
- `REM-05-668` + `REM-05-669` → `REL-REL-429`: blocks and mutes as normally private.

All other Section 59 entries remain independently represented.

Every REM-05 identifier from `REM-05-636` through `REM-05-671` is therefore accounted for exactly once: either as a non-normative Open Design Issue with no catalogue identifier, or as a contributor to an explicitly **PROVISIONAL v0.1** catalogue requirement.

---

# 6. Editorial QA Record

## Scope verification

- Part 26 begins at `REM-05-636`, immediately after Part 25's final covered requirement `REM-05-635`.
- It covers all of Section 58 and all of Section 59 through `REM-05-671`.
- Section 60 is excluded and remains for the final Relationship catalogue part.
- The authoritative source was checked directly for all ten Section 58 questions and all fifteen Section 59 provisional source propositions.

## Numbering verification

- No `REL-REL` identifiers are consumed by `REM-05-636` through `REM-05-645`.
- The first catalogue requirement created in this part is `REL-REL-416`, derived from `REM-05-646`.
- The final catalogue requirement created in this part is `REL-REL-431`, derived from `REM-05-671`.
- Catalogue numbering is continuous from Part 25's `REL-REL-415`.

## Status-boundary verification

- Section 58 remains explicitly non-normative and unresolved.
- No Section 58 alternative has been selected or transformed into a requirement.
- Every Section 59 catalogue requirement visibly carries **PROVISIONAL v0.1** in its title and statement.
- Provisional status is not flattened into final protocol status by the assigned normative keyword.
- `MUST`, `SHOULD` and `MAY` describe the strength of the current working baseline only.
- `REM-05-671` retains explicit `MAY` deferral semantics.
- The provisional decisions concerning optional indexes, authority-bearing relationships and encrypted graph privacy do not silently resolve the related Section 58 questions.

## Traceability verification

- `REM-05-636` through `REM-05-645`: all accounted for without catalogue requirement creation.
- `REM-05-646` through `REM-05-671`: all represented in `REL-REL-416` through `REL-REL-431`.
- All consolidations retain every contributing REM identifier.
- No REM identifier in the covered range is omitted or multiply assigned.

## Remaining Relationship boundary

Two REM-05 entries remain after this part:

- `REM-05-672` — normative Core Relationship Principle;
- `REM-05-673` — explicitly non-normative Migration and Portability Model hand-off.

The next catalogue part must create the next normative identifier, `REL-REL-432`, for `REM-05-672`, explicitly account for `REM-05-673` without creating a normative catalogue requirement, and then perform final REM-05 Relationship Catalogue coverage and numbering closure.

---

# Editorial Review Notes

Sections 58 and 59 are intentionally treated together because they expose the boundary between unresolved architecture and the temporary choices required to make a v0.1 implementation possible. Section 58 preserves questions that remain open; Section 59 records the working assumptions Relay can use while those broader questions await authoritative resolution.

This treatment prevents two opposite editorial errors: converting open questions into invented protocol law, and allowing provisional implementation choices to masquerade as permanent architectural commitments.

The next catalogue part should begin with `REM-05-672` / source Section 60, continue normative catalogue numbering from `REL-REL-432`, account for `REM-05-673` non-normatively, and close the EA-05-05 Relationship Requirements Catalogue with a full end-to-end traceability check.

<!-- Part 27 -->

# EA-05-05 — Relationship Requirements Catalogue

## Part 27 — Core Relationship Principle and Catalogue Closure

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Relationship  
**Status:** Founder Review Draft — Catalogue Complete

---

# 1. Purpose

This final part completes the canonical Relationship Requirements Catalogue derived from REM-05.

It converts the Relationship Model's concluding core principle into the final canonical Relationship requirement, explicitly accounts for the model's non-normative hand-off to the Migration and Portability Model, and records end-to-end closure of the 27-part EA-05-05 catalogue.

The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 2. Scope

This part covers source Section 60 and the final REM-05 entries:

- `REM-05-672` — normative Core Relationship Principle;
- `REM-05-673` — non-normative Migration and Portability Model hand-off.

It continues normative catalogue numbering from `REL-REL-432` and closes REM-05 coverage at `REM-05-673`.

---

# 3. Requirements

---

## REL-REL-432

### Title

Relationships Exist Between Persistent Identities Rather Than Applications

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Relationship Model **MUST** treat a relationship as existing between persistent identities rather than as an object owned by or inherently contained within the application that introduced, created, displayed or facilitated that relationship.

### Rationale

This is the Relationship Model's concluding core principle and summarises the portability objective expressed throughout the model. Applications may facilitate creation, presentation and authorised use of relationship records, but application participation does not make the application the canonical owner of the relationship. Anchoring relationship state to persistent identities is what permits that state to survive application replacement and remain part of the user's portable Relay graph.

### Source

- REM-05-672
- `design-notes/05-relationship-model.md`, Section 60

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-04
- CI-05

---

# 4. Non-Normative Model-Boundary Accounting

## REM-05-673 — Migration and Portability Model hand-off

`REM-05-673` is explicitly a **non-normative model-boundary note**.

Section 60 identifies the Relay Migration and Portability Model as the next core object and describes its subject matter as movement of identities, repositories, records, blobs, grants and relationships between providers without breaking continuity.

### Catalogue treatment

- `REM-05-673` generates **no `REL-REL` identifier**.
- It creates **no normative Relationship Model requirement**.
- It does **not** import Migration and Portability requirements into EA-05-05.
- Requirements governing provider migration beyond those already normatively defined by the Relationship Model must be derived from the Migration and Portability Model's own authoritative design source.

This treatment preserves the source-model boundary while retaining complete REM-05 traceability.

---

# 5. Final Consolidation and Traceability Record

No consolidation is performed in Part 27.

- `REM-05-672` maps one-to-one to `REL-REL-432`.
- `REM-05-673` is explicitly accounted for as non-normative and produces no catalogue identifier.

The complete REM-05 extraction range `REM-05-001` through `REM-05-673` is now accounted for across EA-05-05 Parts 1–27.

## Special-status REM accounting

The final catalogue preserves the verified remediation boundaries:

| REM range | Status | Catalogue treatment |
|---|---|---|
| `REM-05-291`–`REM-05-295` | Non-normative model examples | Explicitly accounted for in Part 11; no `REL-REL` identifiers |
| `REM-05-636`–`REM-05-645` | Non-normative Open Design Issues | Explicitly accounted for in Part 26; unresolved; no `REL-REL` identifiers |
| `REM-05-646`–`REM-05-671` | **PROVISIONAL v0.1** | Represented in Part 26 as `REL-REL-416`–`REL-REL-431`, with provisional status visibly preserved |
| `REM-05-673` | Non-normative model-boundary note | Explicitly accounted for in Part 27; no `REL-REL` identifier |

No entry in a non-normative range has been converted into an ordinary normative catalogue requirement.

---

# 6. End-to-End Catalogue Closure QA

## 6.1 REM coverage closure

The catalogue begins at `REM-05-001` in Part 1 and ends at `REM-05-673` in Part 27.

The part boundaries form a continuous source sequence:

- Parts 1–4: `REM-05-001`–`REM-05-131`;
- Parts 5–8: `REM-05-132`–`REM-05-218`;
- Parts 9–12: `REM-05-219`–`REM-05-342`;
- Parts 13–16: `REM-05-343`–`REM-05-457`;
- Parts 17–20: `REM-05-458`–`REM-05-542`;
- Parts 21–23: `REM-05-543`–`REM-05-600`;
- Parts 24–25: `REM-05-601`–`REM-05-635`;
- Part 26: `REM-05-636`–`REM-05-671`;
- Part 27: `REM-05-672`–`REM-05-673`.

No REM range is left between catalogue parts. Non-normative entries remain part of coverage accounting even though they do not consume `REL-REL` identifiers.

## 6.2 Catalogue numbering closure

The first canonical Relationship requirement is `REL-REL-001` in Part 1.

The final canonical Relationship requirement is `REL-REL-432` in Part 27.

Across the 27 parts, catalogue numbering proceeds continuously from `REL-REL-001` through `REL-REL-432`. The deliberate absence of catalogue identifiers for non-normative REM entries does not create gaps in `REL-REL` numbering because those entries consume no catalogue identifier.

**Final canonical Relationship requirement count: 432.**

## 6.3 Non-normative closure

All explicitly non-normative REM entries identified by the verified remediation review are accounted for without ordinary normative catalogue creation:

- five model examples: `REM-05-291`–`REM-05-295`;
- ten Open Design Issues: `REM-05-636`–`REM-05-645`;
- one model-boundary hand-off: `REM-05-673`.

**Total explicitly non-normative REM entries excluded from normative catalogue creation: 16.**

The Section 58 Open Design Issues remain unresolved. Catalogue generation has not selected among candidate architectures or silently transformed an open question into a protocol decision.

## 6.4 PROVISIONAL v0.1 closure

All 26 provisional extraction entries `REM-05-646` through `REM-05-671` are represented in Part 26.

They consolidate into 16 catalogue requirements, `REL-REL-416` through `REL-REL-431`.

Every such catalogue requirement remains visibly marked **PROVISIONAL v0.1**. Its normative keyword expresses the strength of the current working baseline only and does not convert the provisional decision into a final immutable protocol commitment.

## 6.5 Remediation-strength preservation

The catalogue preserves the verified REM-05 remediation decisions, including:

- `REM-05-291`–`REM-05-295` as non-normative examples;
- `REM-05-506` as descriptive `MAY` treatment;
- `REM-05-508` at `SHOULD` strength;
- `REM-05-509` at `SHOULD NOT` strength;
- `REM-05-515` and `REM-05-516` at `MAY` strength;
- Section 57 compliance-scenario requirements at scenario-level `SHOULD` / `SHOULD NOT` strength rather than invariant-level promotion;
- `REM-05-636`–`REM-05-645` as unresolved non-normative Open Design Issues;
- `REM-05-646`–`REM-05-671` as explicitly **PROVISIONAL v0.1**;
- `REM-05-673` as a non-normative model-boundary note.

No closure treatment silently strengthens these remediated statuses.

## 6.6 Consolidation integrity

Consolidations throughout EA-05-05 are bounded to source entries that form one source-defined semantic unit, option set, metadata structure, example vocabulary or directly equivalent requirement.

Each catalogue part retains all contributing REM identifiers in its Source and consolidation records. Requirements concerning the same broad topic were not consolidated merely for topical similarity where they remained independently meaningful or testable.

## 6.7 Cross-part continuity

The 27-part catalogue preserves sequential continuity in both dimensions:

- source traceability: `REM-05-001` → `REM-05-673`;
- canonical numbering: `REL-REL-001` → `REL-REL-432`.

Part 27 therefore closes the REM-05 Relationship Requirements Catalogue without requiring modification of the verified extraction, extraction-review, remediation-verification or earlier catalogue-part documents.

### Closure result

**PASS — EA-05-05 Relationship Requirements Catalogue generation is complete for REM-05.**

The catalogue contains 432 canonical Relationship requirements, explicitly accounts for every REM-05 entry through `REM-05-673`, preserves all identified non-normative and provisional boundaries, and is ready for the appropriate post-catalogue editorial step.

---

# Editorial Review Notes

The final source principle states the architectural objective that the preceding catalogue makes concrete: a Relay relationship belongs to the persistent identity layer, not to the application that happens to introduce or display it.

EA-05-05 should now be treated as catalogue-complete for REM-05. The next editorial task should not create another Relationship catalogue part. It should perform post-catalogue housekeeping and programme-state reconciliation, including updating the authoritative editorial index to reflect completion of REM-05 extraction, review, remediation verification and all 27 EA-05-05 catalogue parts before the programme proceeds to the next unfinished catalogue or cross-catalogue phase.
