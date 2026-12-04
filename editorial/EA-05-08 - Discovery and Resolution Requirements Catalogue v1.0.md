# EA-05-08 — Discovery and Resolution Requirements Catalogue v1.0

**Relay Protocol Editorial Programme**

**Editorial Programme:** EA-05 — Normative Requirements Audit

**Subsystem:** Discovery and Resolution

**Document Status:** Canonical v1.0

**Specification Type:** Normative Requirements Catalogue

---

## Abstract

This document is the canonical Discovery and Resolution Requirements Catalogue for the Relay Protocol. It assembles the reviewed requirements in EA-05-08 Parts 1–23 and preserves bidirectional traceability to REM-08 and the authoritative Discovery and Resolution Model.

The fourteen unresolved or deferred items remain explicitly open and generate no normative identifiers. Sixteen non-modal Section 88 provisional assumptions remain unnumbered. The sole explicit modal Section 88 decision remains visibly marked provisional and retains its source-defined `MAY` strength.

## Catalogue statistics

| Measure | Value |
|---|---:|
| Source sections | 89 |
| REM entries accounted for | 536 |
| Catalogue parts | 23 |
| Normative requirements | 244 |
| Requirement range | REL-RES-001 through REL-RES-244 |
| Non-normative entries excluded | 80 |
| Open or deferred items carried forward | 14 |
| Non-modal provisional assumptions carried forward | 16 |
| Visibly provisional catalogue requirements | 1 |

## Table of contents

1. Resolution Foundations, Continuity and Core Object Boundaries
2. Resolution Inputs, Routing and Successful Output Baseline
3. Resolution Trust Controls
4. Discovery and Resolution Semantics
5. Handles and Domain Verification
6. HTTPS and Provider-Issued Handle Verification
7. Multiple Handles and Durable Application References
8. Handle Status, Verification Claims and Binding Evidence
9. Handle Reassignment, History, Collision and Dispute
10. Permanent-Identifier Resolution and Identity Document Continuity
11. Document Versions, Caching, Refresh and Stale Resolution
12. Resolver Evidence, Disagreement and Conflict State
13. Identity Forks, Recovery and Root Authority Rotation
14. Compromised Authority and Service Descriptors
15. Capabilities, Version Negotiation and Resolution Failures
16. Negative Caching, Privacy and Discovery Services
17. Discovery Evidence, Identity Display and Direct Sharing
18. Resolver Hints, Offline Presentation and Freshness
19. Resolver Security, Transparency and Bulk Resolution
20. Blocking, Moderation and Identity Lifecycle Resolution
21. Migration Resolution, Failover and Resolver Bootstrap
22. Resolver Registry, Interoperability and Resolution Invariants
23. Compliance Scenario, Open Questions and Provisional v0.1 Decisions

---

<!-- Part 1 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 1 — Resolution Foundations, Continuity and Core Object Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the constitutional foundation of Relay Discovery and Resolution.

It establishes resolution as the translation from a human-readable Handle or permanent Relay Identifier to current verifiable operational information, preserves reachability across Provider and Service change, prevents permanent resolution gatekeepers, and separates permanent identity from replaceable naming, documents and locations.

This catalogue part is generated from the completed, remediated and verified REM-08 extraction series. The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers source Sections 1–3 and verified REM-08 requirements `REM-08-001` through `REM-08-024`.

It defines normative requirements governing:

- translation to current verifiable operational information;
- resolution continuity across Provider, Handle, key and Service changes;
- recovery and function-specific Provider continuity;
- permanent-gatekeeper resistance;
- visible-name and current-Service determination;
- the bridge between persistent identity and replaceable infrastructure;
- separation of Identity, Handle, Identity Document and Service Location;
- permitted changes to replaceable resolution objects; and
- Relay Identifier stability.

Sections 4 and later are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-RES-001

### Title

Discovery and Resolution Translation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay Discovery and Resolution **MUST** translate a human-readable Handle or permanent Relay Identifier into the current, verifiable operational information required to interact with the Relay Identity.

### Rationale

Applications and users need a stable path from durable or human-readable references to the identity's current authorised operational state.

### Source

- REM-08-001
- `design-notes/08-discovery-and-resolution-model.md`, Section 1

### Related Invariants

- CI-01
- CI-03
- CI-08
- AI-01
- AI-04

---

## REL-RES-002

### Title

Resolution Continuity Across Operational Change

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Resolution **MUST** continue working when a Relay Identity:

1. changes Provider;
2. changes Handle;
3. rotates keys;
4. moves Services;
5. temporarily loses a Provider;
6. recovers from a compromised Service; or
7. uses different Providers for different functions.

### Rationale

Resolution is the continuity layer between permanent identity and replaceable operational infrastructure. None of the listed operational changes may make the identity permanently unreachable.

### Source

- REM-08-003
- REM-08-004
- REM-08-005
- REM-08-006
- REM-08-007
- REM-08-008
- REM-08-009
- `design-notes/08-discovery-and-resolution-model.md`, Section 1

### Related Invariants

- CI-01
- CI-03
- CI-12
- AI-04
- AI-06

---

## REL-RES-003

### Title

Permanent Resolution Gatekeeper Prohibition

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The resolution system **MUST NOT** make one Application or hosting Provider the permanent gatekeeper of a Relay Identity.

### Rationale

A permanent resolution gatekeeper could block Provider replacement, Application replacement, recovery or independent access to current identity state.

### Source

- REM-08-010
- `design-notes/08-discovery-and-resolution-model.md`, Section 1

### Related Invariants

- CI-03
- CI-11
- CI-12
- AI-04
- AI-06

---

## REL-RES-004

### Title

Persistent Identity and Current Service Determination

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Discovery and Resolution Model **MUST** enable determination of:

1. which persistent Relay Identity a visible name refers to; and
2. where that Relay Identity's current authorised Services are located.

### Rationale

Reliable resolution must bind a visible reference to the durable identity and then locate operational Services authorised for that identity.

### Source

- REM-08-011
- REM-08-012
- `design-notes/08-discovery-and-resolution-model.md`, Section 2

### Related Invariants

- CI-01
- CI-03
- AI-01
- AI-04

---

## REL-RES-005

### Title

Persistent Identity and Replaceable Infrastructure Bridge

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Discovery and Resolution Model **MUST** preserve the operational connection between persistent Relay Identity and replaceable infrastructure.

### Rationale

The connection allows current Services and Providers to change without breaking the identity, its incoming references or its operational reachability.

### Source

- REM-08-014
- `design-notes/08-discovery-and-resolution-model.md`, Section 2

### Related Invariants

- CI-01
- CI-03
- CI-12
- AI-04

---

## REL-RES-006

### Title

Core Resolution Object Separation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay **MUST** treat the following as separate, non-interchangeable concepts:

1. the **Relay Identity**, as the permanent protocol-level entity;
2. the **Handle**, as a human-readable name associated with the Relay Identity rather than the Identity itself;
3. the **Identity Document**, as the signed operational description of the Relay Identity; and
4. the **Service Location**, as a current endpoint where a Relay Service can be reached.

### Rationale

Conflating a permanent identity with its current name, document or endpoint would make ordinary updates and Provider replacement appear to create a new identity.

### Source

- REM-08-015
- REM-08-016
- REM-08-017
- REM-08-018
- REM-08-019
- `design-notes/08-discovery-and-resolution-model.md`, Section 3

### Related Invariants

- CI-01
- CI-03
- CI-05
- AI-01
- AI-04

---

## REL-RES-007

### Title

Replaceable Resolution Objects

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Without changing the underlying Relay Identity:

1. a Relay Handle **MAY** change;
2. a Service Location **MAY** change; and
3. an Identity Document **MAY** be updated while continuing to describe the same Relay Identity.

### Rationale

Handles, locations and operational descriptions are lifecycle-managed references or state, not the permanent identity.

### Source

- REM-08-021
- REM-08-022
- REM-08-023
- `design-notes/08-discovery-and-resolution-model.md`, Section 3

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-RES-008

### Title

Relay Identifier Stability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Identifier **MUST** remain stable when Handles, Service Locations or Identity Documents change.

### Rationale

Identifier stability preserves continuity for relationships, Records, permissions and references while replaceable resolution objects evolve.

### Source

- REM-08-024
- `design-notes/08-discovery-and-resolution-model.md`, Section 3

### Related Invariants

- CI-01
- CI-05
- AI-04

---

# 4. Non-Normative Material Accounting

## REM-08-002 — Illustrative Operational Information

The listed Identity Document, Provider, Repository, endpoint, version, key, Handle, status and capability outputs remain examples. They do not close the resolution-output vocabulary and generate no `REL-RES` identifier in this part.

## REM-08-013 — Resolution Failure Risk Analysis

The listed Provider coupling, broken references, identity confusion, inherited history, malicious redirection, unreachability and source-dependent migration outcomes remain non-normative risk analysis.

## REM-08-020 — Illustrative Core-Object Syntax

The example Relay Identifier, domain Handle and Provider Repository URL remain illustrative and do not standardise identifier, Handle or URL syntax.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-001 | REM-08-001 | Core translation definition retained one-to-one |
| REL-RES-002 | REM-08-003–009 | Seven mandatory continuity conditions combined as one complete operational-change set |
| REL-RES-003 | REM-08-010 | Permanent-gatekeeper prohibition retained one-to-one |
| REL-RES-004 | REM-08-011–012 | Persistent-identity and current-Service determinations retained as the model's paired purpose |
| REL-RES-005 | REM-08-014 | Persistent-identity/replaceable-infrastructure bridge retained one-to-one |
| REL-RES-006 | REM-08-015–019 | Core distinction and four source definitions consolidated without changing semantics |
| REL-RES-007 | REM-08-021–023 | Three replaceable-object permissions combined at shared `MAY` strength |
| REL-RES-008 | REM-08-024 | Relay Identifier stability retained one-to-one |

`REM-08-002`, `REM-08-013` and `REM-08-020` are explicitly accounted for as non-normative material. Every other identifier from `REM-08-001` through `REM-08-024` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 1–3 are covered.
- REM coverage begins at `REM-08-001` and ends at `REM-08-024`.
- No Section 4 input-routing requirement is included.
- All 24 REM identifiers are normatively represented or explicitly accounted for.

### Numbering verification

- First catalogue identifier: `REL-RES-001`.
- Final catalogue identifier in this part: `REL-RES-008`.
- The sequence is continuous and unique.

### Normative-strength verification

- Resolution translation, continuity, purpose, object separation and identifier stability remain `MUST`.
- Permanent-gatekeeper resistance remains `MUST NOT`.
- Handle, Service Location and Identity Document lifecycle changes remain `MAY`.

### Status verification

- The covered range contains no open design question or provisional v0.1 decision.
- Illustrative outputs, failure risks and syntax examples remain non-normative.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-08 identifiers and the authoritative design-note section.

---

# Editorial Review Notes

Part 1 establishes the subsystem's controlling boundary: permanent identity remains resolvable through current authorised operational information without becoming dependent on one Handle, Provider, Application, document or endpoint.

The Sections 1–3 boundary is coherent and ends before Section 4 introduces input-specific resolution sequences.

This part is ready for founder review and later assembly into the eventual `EA-05-08 — Discovery and Resolution Requirements Catalogue v1.0`.

---

<!-- Part 2 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 2 — Resolution Inputs, Routing and Successful Output Baseline

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines how Relay Identifiers, Handles, Record URIs, historical Service URLs and Application-local aliases lead to authoritative resolution, and establishes the recommended information baseline for successful Identity resolution.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers source Sections 4–5 and verified REM-08 requirements `REM-08-025` through `REM-08-045`.

It defines normative requirements governing:

- direct Relay Identifier resolution;
- Handle-to-identifier-to-document resolution order;
- Record URI resolution through the current Repository;
- signed migration responses from former Providers;
- Application-local aliases and their authority boundary; and
- the successful Identity-resolution output baseline.

Section 6 and later trust requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-RES-009

### Title

Direct Relay Identifier Resolution

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Identifier **SHOULD** resolve directly to its current valid Identity Document.

### Rationale

The permanent identifier should provide the shortest authoritative path to current operational identity state without depending on a Handle or former Provider.

### Source

- REM-08-026
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-010

### Title

Handle Resolution Sequence

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A human-readable Handle **MUST** first resolve to a Relay Identifier and then to the current valid Identity Document.

### Rationale

The sequence keeps the Handle a replaceable name while the Relay Identifier supplies durable identity continuity and the Identity Document supplies current authority.

### Source

- REM-08-027
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-011

### Title

Record URI Resolution Sequence

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

When resolving a Record URI, a resolver **MUST**:

1. extract the Relay Identifier;
2. resolve the Relay Identity's current Repository Service Location; and
3. request the Relay Record from that current Repository.

### Rationale

Resolving the identity before locating the Repository preserves Record URI continuity when the Provider or Repository endpoint changes.

### Source

- REM-08-028
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-01
- CI-05
- CI-08
- AI-04

---

## REL-RES-012

### Title

Historical Service Migration Response

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A former Provider **MAY** return a signed migration response that points from a historical Service URL to the current Identity Document or Service Location.

### Rationale

A signed migration response can help stale clients recover current routing while remaining subordinate to verification of identity authority.

### Source

- REM-08-029
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-RES-013

### Title

Application-Local Identity Alias

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** store a local alias for a Relay Identity.

### Rationale

Applications may offer local naming convenience without changing the protocol identity or requiring a globally standardised alias.

### Source

- REM-08-030
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-014

### Title

Application Alias Authority Boundary

**Level:** Application

**Normative Keyword:** **MUST / MUST NOT**

### Statement

An Application-specific alias **MUST** ultimately resolve to a Relay Identifier and **MUST NOT** become a separate Identity authority.

### Rationale

The alias can improve local usability but cannot fork identity continuity or displace the Relay Identifier's authority role.

### Source

- REM-08-031
- REM-08-032
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-01
- CI-11
- AI-01
- AI-06

---

## REL-RES-015

### Title

Successful Identity Resolution Output Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A successful Identity resolution **SHOULD** return or reference:

1. the Relay Identifier;
2. the current Identity Document;
3. the Identity Document version;
4. the Identity Document integrity hash;
5. the current valid keys;
6. the current Service Locations;
7. the verified Handles;
8. the supported protocol versions;
9. the resolution time;
10. migration or recovery status; and
11. verification evidence.

### Rationale

The baseline supplies durable identity, current authority, integrity, key, routing, naming, version, freshness, continuity and verification information while allowing transport-specific representations.

### Source

- REM-08-033
- REM-08-034
- REM-08-035
- REM-08-036
- REM-08-037
- REM-08-038
- REM-08-039
- REM-08-040
- REM-08-041
- REM-08-042
- REM-08-043
- `design-notes/08-discovery-and-resolution-model.md`, Section 5

### Related Invariants

- CI-01
- CI-03
- CI-08
- AI-01
- AI-04

---

# 4. Non-Normative and Provisional Material Accounting

## REM-08-025 — Illustrative Input Categories

The listed Relay Identifier, Handle, Record URI, historical Service URL and Application-specific alias remain example resolver inputs. The source does not require every resolver profile to expose every input form.

## REM-08-044 — Illustrative Resolution JSON

The example result object and its field names remain non-normative. They do not standardise a response schema.

## REM-08-045 — Provisional Transport Boundary

The exact Discovery and Resolution transport format remains provisional and unresolved. This catalogue part selects no transport, encoding, endpoint or response schema.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-009 | REM-08-026 | Direct identifier resolution retained one-to-one |
| REL-RES-010 | REM-08-027 | Mandatory Handle resolution order retained one-to-one |
| REL-RES-011 | REM-08-028 | Three-step Record URI sequence retained in source order |
| REL-RES-012 | REM-08-029 | Former-Provider migration response retained as permission |
| REL-RES-013 | REM-08-030 | Local-alias storage retained as permission |
| REL-RES-014 | REM-08-031–032 | Durable-reference requirement and authority prohibition combined without weakening either |
| REL-RES-015 | REM-08-033–043 | Eleven successful-resolution output items consolidated at shared `SHOULD` strength |

`REM-08-025` and `REM-08-044` are explicitly accounted for as non-normative material. `REM-08-045` remains explicitly provisional. Every other identifier from `REM-08-026` through `REM-08-043` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 4–5 are covered.
- REM coverage begins at `REM-08-025` and ends at `REM-08-045`.
- No Section 6 trust requirement is included.
- All 21 REM identifiers are represented or explicitly accounted for.

### Numbering verification

- Previous catalogue endpoint: `REL-RES-008`.
- Current range: `REL-RES-009` through `REL-RES-015`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Direct Relay Identifier resolution and the output baseline remain `SHOULD`.
- Handle and Record URI routing order remain `MUST`.
- Historical migration responses and local aliases remain `MAY`.
- Application aliases must resolve to Relay Identifiers and cannot become separate Identity authority.

### Status verification

- The exact transport format remains explicitly provisional and unresolved.
- Illustrative inputs and JSON remain non-normative.
- No transport or schema decision is introduced.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-08 identifiers and the authoritative design-note section.

---

# Editorial Review Notes

Part 2 completes the input-routing and output-baseline layer without selecting a transport representation.

The Sections 4–5 boundary is coherent and ends before Section 6 introduces trust assumptions and authority controls.

This part is ready for founder review and later assembly into the eventual `EA-05-08 — Discovery and Resolution Requirements Catalogue v1.0`.

---

<!-- Part 3 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 3 — Resolution Trust Controls

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the minimum trust boundary for accepting an Identity Document and its Service Locations during resolution.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers source Section 6 and verified REM-08 requirements `REM-08-046` through `REM-08-053`.

Section 7 and later Discovery semantics are intentionally deferred.

---

# 3. Requirements

---

## REL-RES-016

### Title

Unauthenticated Service Location Prohibition

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A resolver **MUST NOT** trust a Service Location merely because a server returned it.

### Rationale

Server possession or response delivery does not establish that an endpoint is authorised for the requested Relay Identity.

### Source

- REM-08-046
- `design-notes/08-discovery-and-resolution-model.md`, Section 6

### Related Invariants

- CI-03
- CI-08
- AI-01
- AI-06

---

## REL-RES-017

### Title

Identity Document and Service Verification Checks

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Before trusting resolved operational information, a resolver **SHOULD** verify that:

1. the Identity Document names the requested Relay Identifier;
2. the Identity Document is correctly signed;
3. the signing authority was valid;
4. the Identity Document supersedes the previous valid document;
5. the requested Handle is genuinely linked to the Relay Identity;
6. the Service Locations belong to the current Identity Document; and
7. the Identity Document is not known to be revoked or superseded.

### Rationale

The checks bind the response to the requested identity, valid authority, document continuity, verified naming, current Service authority and acceptable lifecycle status.

### Source

- REM-08-047
- REM-08-048
- REM-08-049
- REM-08-050
- REM-08-051
- REM-08-052
- REM-08-053
- `design-notes/08-discovery-and-resolution-model.md`, Section 6

### Related Invariants

- CI-01
- CI-03
- CI-08
- CI-10
- AI-01
- AI-02
- AI-06

---

# 4. Non-Normative Material Accounting

The covered range contains no independently extracted non-normative entry.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-016 | REM-08-046 | Server-response trust prohibition retained one-to-one |
| REL-RES-017 | REM-08-047–053 | Seven resolver checks consolidated at shared `SHOULD` strength |

Every identifier from `REM-08-046` through `REM-08-053` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Section 6 is covered.
- REM coverage begins at `REM-08-046` and ends at `REM-08-053`.
- No Section 7 requirement is included.

### Numbering verification

- Previous catalogue endpoint: `REL-RES-015`.
- Current range: `REL-RES-016` through `REL-RES-017`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Unauthenticated Service Location trust remains prohibited.
- All seven source trust checks remain recommendations rather than unconditional acceptance requirements.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-08 identifiers and Section 6.

---

# Editorial Review Notes

Part 3 establishes that resolution evidence is verified rather than trusted merely because it was returned by a server.

This part is ready for founder review and later assembly into the eventual `EA-05-08 — Discovery and Resolution Requirements Catalogue v1.0`.

---

<!-- Part 4 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 4 — Discovery and Resolution Semantics

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates candidate-finding Discovery from cryptographically established Resolution and protects identity authority from search ranking.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers source Section 7 and verified REM-08 requirements `REM-08-054` through `REM-08-060`.

Section 8 and later Handle requirements are intentionally deferred.

---

# 3. Requirements

---

## REL-RES-018

### Title

Discovery and Resolution Distinction

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** distinguish Discovery from Resolution.

### Rationale

Candidate information and search results have different assurance from cryptographically established current identity state.

### Source

- REM-08-054
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-019

### Title

Discovery Semantic Boundary

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Discovery **MUST** be treated as finding possible information about a Relay Identity and **MUST NOT** be represented as cryptographic Resolution.

### Rationale

Discovery can identify candidates but does not by itself establish which current operational identity state is valid.

### Source

- REM-08-055
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-08
- AI-01
- AI-10

---

## REL-RES-020

### Title

Resolution Semantic Boundary

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Resolution **MUST** be treated as cryptographically establishing the current operational Identity Document for a specific Relay Identifier or verified Handle.

### Rationale

Resolution converts a durable or verified reference into authenticated current operational state rather than merely returning a plausible search candidate.

### Source

- REM-08-057
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-01
- CI-08
- AI-01
- AI-02

---

## REL-RES-021

### Title

Multiple Discovery Candidates

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Discovery **MAY** return several possible Identity results.

### Rationale

Names and profile information are not necessarily unique, so candidate discovery may legitimately be ambiguous.

### Source

- REM-08-058
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-022

### Title

Resolution Result Determinacy

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Resolution **SHOULD** produce one verified Identity result or a clear failure.

### Rationale

Consumers need to distinguish authenticated current identity state from ambiguity, conflict or inability to resolve.

### Source

- REM-08-059
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-08
- CI-10
- AI-01

---

## REL-RES-023

### Title

Search Ranking Authority Prohibition

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Search ranking **MUST NOT** become or determine Identity authority.

### Rationale

Relevance, popularity or commercial placement cannot replace cryptographic identity evidence.

### Source

- REM-08-060
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-08
- CI-11
- AI-01
- AI-10

---

# 4. Non-Normative Material Accounting

## REM-08-056 — Illustrative Discovery Activities

Visible-name search, Handle discovery, public-profile location and possible-match identification remain non-normative examples. They do not limit Discovery methods or create additional catalogue requirements.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-018 | REM-08-054 | Discovery/Resolution distinction retained one-to-one |
| REL-RES-019 | REM-08-055 | Discovery definition and assurance boundary retained |
| REL-RES-020 | REM-08-057 | Cryptographic Resolution definition retained |
| REL-RES-021 | REM-08-058 | Multiple-candidate permission retained |
| REL-RES-022 | REM-08-059 | Verified-result-or-failure recommendation retained |
| REL-RES-023 | REM-08-060 | Search-ranking authority prohibition retained |

`REM-08-056` is explicitly accounted for as non-normative material. Every other identifier from `REM-08-054` through `REM-08-060` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Section 7 is covered.
- REM coverage begins at `REM-08-054` and ends at `REM-08-060`.
- No Section 8 Handle requirement is included.

### Numbering verification

- Previous catalogue endpoint: `REL-RES-017`.
- Current range: `REL-RES-018` through `REL-RES-023`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Relay's distinction remains `SHOULD`.
- Discovery and Resolution semantic definitions remain mandatory boundaries.
- Multiple Discovery results remain permitted.
- Resolution determinacy remains recommended.
- Search ranking remains prohibited from becoming Identity authority.

### Traceability verification

Every catalogue requirement cites its verified REM-08 source and Section 7.

---

# Editorial Review Notes

Part 4 prevents search and candidate discovery from being confused with cryptographically verified current identity state.

This part is ready for founder review and later assembly into the eventual `EA-05-08 — Discovery and Resolution Requirements Catalogue v1.0`.

---

<!-- Part 5 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 5 — Handles and Domain Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the human-readable Handle layer, its authority boundary, and the optional and recommended controls for domain-based Handle verification.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers source Sections 8–10 and verified REM-08 requirements `REM-08-061` through `REM-08-075`.

Section 11 and later HTTPS verification requirements are intentionally deferred.

---

# 3. Requirements

---

## REL-RES-024

### Title

Human-Readable Handle Purpose

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Handle **MUST** be treated as a human-readable usability layer for a Relay Identity.

### Rationale

Handles make identities usable by people while remaining distinct from the permanent protocol identifier.

### Source

- REM-08-061
- `design-notes/08-discovery-and-resolution-model.md`, Section 8

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-025

### Title

Handle Is Not the Permanent Identity Anchor

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Handle **MUST NOT** be treated as the permanent Identity anchor.

### Rationale

Handles can change or be reassigned; treating one as the permanent anchor would break continuity and transfer history incorrectly.

### Source

- REM-08-064
- `design-notes/08-discovery-and-resolution-model.md`, Section 8

### Related Invariants

- CI-01
- CI-05
- AI-01

---

## REL-RES-026

### Title

Handle-to-Identifier Resolution

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Handle **MUST** resolve to a Relay Identifier.

### Rationale

The Relay Identifier supplies the durable identity reference behind the replaceable human-readable Handle.

### Source

- REM-08-065
- `design-notes/08-discovery-and-resolution-model.md`, Section 8

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-027

### Title

Handle Possession Does Not Establish Identifier Authority

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Identifier **MUST NOT** derive its authority solely from continued possession of a Handle.

### Rationale

Loss, expiry, transfer or compromise of a Handle must not transfer or extinguish protocol-level identity authority.

### Source

- REM-08-066
- `design-notes/08-discovery-and-resolution-model.md`, Section 8

### Related Invariants

- CI-01
- CI-08
- CI-11
- AI-01
- AI-06

---

## REL-RES-028

### Title

Domain-Based Handle Verification

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A domain-based Handle **MAY** be verified through DNS or a well-known resource.

### Rationale

Domain-controlled publication can bind a human-readable domain Handle to a Relay Identity without making one Relay Provider the sole naming authority.

### Source

- REM-08-067
- `design-notes/08-discovery-and-resolution-model.md`, Section 9

### Related Invariants

- CI-01
- CI-03
- AI-01
- AI-04

---

## REL-RES-029

### Title

Optional DNS Handle Checks

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

When verifying a domain-based Handle through DNS, a resolver **MAY** verify that:

1. the DNS record is published under the expected domain;
2. the Relay Identifier declared in DNS matches the Identity Document; and
3. the Identity Document also lists the domain as a verified Handle.

### Rationale

The checks test correct publication location, identifier consistency and the identity-side claim while preserving the source's optional verification strength.

### Source

- REM-08-072
- REM-08-073
- REM-08-074
- `design-notes/08-discovery-and-resolution-model.md`, Section 10

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-030

### Title

Bidirectional Domain-Handle Verification

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Domain-based Handle verification **SHOULD** establish both that the domain points to the Relay Identity and that the Relay Identity claims the domain.

### Rationale

Bidirectional evidence reduces impersonation and prevents a one-sided domain or Identity Document claim from being treated as a complete binding.

### Source

- REM-08-075
- `design-notes/08-discovery-and-resolution-model.md`, Section 10

### Related Invariants

- CI-01
- CI-08
- AI-01
- AI-06

---

# 4. Non-Normative and Unresolved Material Accounting

## REM-08-062 — Illustrative Handle Forms

Domain-like, federated and Relay-domain forms remain non-normative examples.

## REM-08-063 — Open Handle Syntax

The final Relay Handle syntax remains unresolved. This catalogue part does not select a domain, federated, Relay-domain or other syntax.

## REM-08-068–071 — Domain and DNS Examples

The example domain Handle, candidate domain-verification methods, Provider-independence analysis and illustrative `_relay` TXT record remain non-normative. No DNS label, record schema, HTTPS resource or mandatory verification mechanism is selected.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-024 | REM-08-061 | Human-usability purpose retained |
| REL-RES-025 | REM-08-064 | Permanent-anchor prohibition retained |
| REL-RES-026 | REM-08-065 | Handle-to-identifier mapping retained |
| REL-RES-027 | REM-08-066 | Handle-possession authority boundary retained |
| REL-RES-028 | REM-08-067 | DNS or well-known verification permission retained |
| REL-RES-029 | REM-08-072–074 | Three optional DNS checks consolidated at shared `MAY` strength |
| REL-RES-030 | REM-08-075 | Bidirectional verification recommendation retained |

`REM-08-062` and `REM-08-068` through `REM-08-071` are accounted for as non-normative. `REM-08-063` remains an Open Question. Every other identifier from `REM-08-061` through `REM-08-075` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 8–10 are covered.
- REM coverage begins at `REM-08-061` and ends at `REM-08-075`.
- No Section 11 requirement is included.

### Numbering verification

- Previous catalogue endpoint: `REL-RES-023`.
- Current range: `REL-RES-024` through `REL-RES-030`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Handle purpose and Handle-to-identifier resolution remain mandatory.
- Permanent-anchor and sole-possession authority interpretations remain prohibited.
- Domain verification and the three DNS checks remain permissions.
- Bidirectional verification remains recommended.

### Status verification

- Final Handle syntax remains unresolved.
- Handle-form, method and DNS-record examples remain non-normative.
- No open syntax question is resolved editorially.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-08 identifiers and the authoritative source section.

---

# Editorial Review Notes

Part 5 preserves Handles as useful, verifiable human-readable references without allowing Handle possession, syntax or search visibility to replace Relay Identifier authority.

This part is ready for founder review and later assembly into the eventual `EA-05-08 — Discovery and Resolution Requirements Catalogue v1.0`.

---

<!-- Part 6 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 6 — HTTPS and Provider-Issued Handle Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines HTTPS-based Handle publication controls and the continuity rules for Provider-issued Handles.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 11–12 and verified requirements `REM-08-076` through `REM-08-089`.

Sections 13 and later are deferred.

---

# 3. Requirements

---

## REL-RES-031

### Title

HTTPS Identity Information Publication

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A domain **MAY** publish Relay Identity resolution information at a standard HTTPS location.

### Rationale

HTTPS publication provides a domain-controlled path for Handle verification while allowing the exact resource profile to remain provisional.

### Source

- REM-08-076
- `design-notes/08-discovery-and-resolution-model.md`, Section 11

### Related Invariants

- CI-01
- CI-03
- AI-01

---

## REL-RES-032

### Title

HTTPS Transport Security

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

HTTPS-based Handle verification **SHOULD** require valid transport security.

### Rationale

Domain publication cannot provide useful evidence if the transport channel is not authenticated and protected.

### Source

- REM-08-079
- `design-notes/08-discovery-and-resolution-model.md`, Section 11

### Related Invariants

- CI-08
- AI-01
- AI-06

---

## REL-RES-033

### Title

Additional Signed HTTPS Evidence

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

HTTPS-based Handle verification **SHOULD** be supported by additional signed Identity evidence where available.

### Rationale

Signed identity evidence adds defence in depth beyond control of the HTTPS publication channel.

### Source

- REM-08-080
- `design-notes/08-discovery-and-resolution-model.md`, Section 11

### Related Invariants

- CI-08
- AI-01
- AI-06

---

## REL-RES-034

### Title

Provider-Issued Handle

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY** issue a Provider-based Handle.

### Rationale

Provider-issued Handles can simplify onboarding while remaining less portable than independently controlled naming.

### Source

- REM-08-081
- `design-notes/08-discovery-and-resolution-model.md`, Section 12

### Related Invariants

- CI-01
- CI-03
- AI-01

---

## REL-RES-035

### Title

Provider-Handle Departure Outcomes

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

When a user leaves the issuing Provider, the Provider-based Handle **MAY**:

1. be retired;
2. redirect temporarily; or
3. be replaced when the user adopts another Handle.

### Rationale

The Handle lifecycle may vary after departure, but none of these outcomes changes the underlying Relay Identity.

### Source

- REM-08-085
- REM-08-086
- REM-08-087
- `design-notes/08-discovery-and-resolution-model.md`, Section 12

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-RES-036

### Title

Identifier Continuity After Provider-Handle Loss

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Identifier **MUST** remain unchanged when a user leaves the Provider that issued a Handle.

### Rationale

Provider departure changes a naming facility, not the permanent protocol identity.

### Source

- REM-08-088
- `design-notes/08-discovery-and-resolution-model.md`, Section 12

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-RES-037

### Title

Provider-Handle Loss Is Not Identity Loss

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** treat loss of a Provider-issued Handle as loss of the Relay Identity.

### Rationale

Conflating Handle loss with Identity loss would break relationships, Records and continuity during Provider replacement.

### Source

- REM-08-089
- `design-notes/08-discovery-and-resolution-model.md`, Section 12

### Related Invariants

- CI-01
- CI-05
- AI-01
- AI-04

---

# 4. Non-Normative and Provisional Material Accounting

- `REM-08-077`: the well-known URL and example document remain non-normative.
- `REM-08-078`: the exact HTTPS location and structure remain provisional and unresolved.
- `REM-08-082`–`084`: the Provider Handle example and onboarding/independence analysis remain non-normative.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-031 | REM-08-076 | HTTPS publication permission retained |
| REL-RES-032–033 | REM-08-079–080 | Transport and signed-evidence recommendations retained separately |
| REL-RES-034 | REM-08-081 | Provider-Handle permission retained |
| REL-RES-035 | REM-08-085–087 | Three departure outcomes consolidated at shared `MAY` strength |
| REL-RES-036–037 | REM-08-088–089 | Identifier continuity and Application prohibition retained separately |

All covered REM identifiers are represented or explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 11–12; `REM-08-076`–`089`.
- Numbering: `REL-RES-031`–`037`, continuous after `REL-RES-030`.
- HTTPS publication and Provider Handles remain permissions.
- HTTPS security controls remain recommendations.
- Provider departure cannot change the Relay Identifier or be treated as Identity loss.
- The HTTPS resource profile remains provisional.

---

# Editorial Review Notes

This part preserves convenient Provider and domain publication mechanisms without allowing either to become the permanent identity.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 7 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 7 — Multiple Handles and Durable Application References

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines multiple-Handle support, Handle-specific metadata and the durable reference Applications retain beneath changing display names.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Section 13 and verified requirements `REM-08-090` through `REM-08-099`.

Section 14 and later status requirements are deferred.

---

# 3. Requirements

---

## REL-RES-038

### Title

Multiple Handles per Relay Identity

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** have multiple Handles.

### Rationale

An identity may need different human-readable references for domains, Providers or contexts without creating separate protocol identities.

### Source

- REM-08-090
- `design-notes/08-discovery-and-resolution-model.md`, Section 13

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-039

### Title

Handle-Specific Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Each Handle **MAY** have its own:

1. verification method;
2. status;
3. issue time;
4. expiration;
5. intended context; and
6. priority.

### Rationale

Independent metadata allows each Handle to carry its own evidence, lifecycle and presentation semantics.

### Source

- REM-08-092
- REM-08-093
- REM-08-094
- REM-08-095
- REM-08-096
- REM-08-097
- `design-notes/08-discovery-and-resolution-model.md`, Section 13

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-040

### Title

Preferred Display Handle

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

One Handle **MAY** be designated as preferred for display.

### Rationale

A display preference helps Applications present one primary human-readable name without changing identifier authority.

### Source

- REM-08-098
- `design-notes/08-discovery-and-resolution-model.md`, Section 13

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-041

### Title

Durable Application Identity Reference

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** store the Relay Identifier as the durable reference when displaying or using Handles.

### Rationale

Storing the Relay Identifier preserves continuity when a preferred, expired, revoked or Provider-issued Handle changes.

### Source

- REM-08-099
- `design-notes/08-discovery-and-resolution-model.md`, Section 13

### Related Invariants

- CI-01
- CI-05
- AI-01
- AI-04

---

# 4. Non-Normative Material Accounting

## REM-08-091 — Illustrative Multiple-Handle Forms

Domain-based, Provider-issued and short-form Handles remain examples and do not establish a closed Handle-form vocabulary.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-038 | REM-08-090 | Multiple-Handle permission retained |
| REL-RES-039 | REM-08-092–097 | Six Handle-specific metadata permissions consolidated |
| REL-RES-040 | REM-08-098 | Preferred-display permission retained |
| REL-RES-041 | REM-08-099 | Durable-reference recommendation retained |

`REM-08-091` is explicitly accounted for as non-normative.

---

# 6. Editorial QA

- Coverage: Section 13; `REM-08-090`–`099`.
- Numbering: `REL-RES-038`–`041`, continuous after `REL-RES-037`.
- Multiple Handles, per-Handle metadata and preferred display remain permissions.
- Application storage of the Relay Identifier remains a recommendation.
- No example Handle form is standardised.

---

# Editorial Review Notes

This part permits flexible human-readable naming while keeping the Relay Identifier as the durable Application reference.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 8 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 8 — Handle Status, Verification Claims and Binding Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines precise Handle-verification claims and the evidence a valid Handle Binding should contain or prove.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 14–15 and verified requirements `REM-08-100` through `REM-08-113`.

Section 16 and later bidirectional-verification requirements are deferred.

---

# 3. Requirements

---

## REL-RES-042

### Title

Precise Handle Verification Badge

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

A displayed Handle-verification badge **SHOULD** identify the property or control that was verified.

### Rationale

A precise badge avoids converting proof of domain or Handle control into an unsupported claim about the person behind the identity.

### Source

- REM-08-101
- `design-notes/08-discovery-and-resolution-model.md`, Section 14

### Related Invariants

- CI-08
- AI-10

---

## REL-RES-043

### Title

Domain Control Is Not Legal-Identity Verification

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat verified domain control alone as automatic verification of legal Identity.

### Rationale

Control of a naming resource proves a scoped technical fact and does not establish the controller's legal identity.

### Source

- REM-08-103
- `design-notes/08-discovery-and-resolution-model.md`, Section 14

### Related Invariants

- CI-08
- AI-10

---

## REL-RES-044

### Title

Handle Binding Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Handle Binding **MUST** link a Handle to a Relay Identifier.

### Rationale

The binding connects a replaceable human-readable reference to the durable protocol identity.

### Source

- REM-08-104
- `design-notes/08-discovery-and-resolution-model.md`, Section 15

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-045

### Title

Handle Binding Evidence Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A valid Handle Binding **SHOULD** contain or prove:

1. the Handle;
2. the Relay Identifier;
3. the issue time;
4. the verification method;
5. the current status;
6. proof from the Handle authority; and
7. acknowledgement in the Identity Document.

### Rationale

The evidence baseline binds name, identity, time, method, lifecycle status and both sides of authority into a verifiable association.

### Source

- REM-08-105
- REM-08-106
- REM-08-107
- REM-08-108
- REM-08-109
- REM-08-111
- REM-08-112
- `design-notes/08-discovery-and-resolution-model.md`, Section 15

### Related Invariants

- CI-01
- CI-08
- AI-01
- AI-02

---

## REL-RES-046

### Title

Optional Handle Binding Expiration

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Handle Binding **MAY** contain or prove an expiration.

### Rationale

Some Handle authorities or naming profiles may support expiry while others may use different lifecycle controls.

### Source

- REM-08-110
- `design-notes/08-discovery-and-resolution-model.md`, Section 15

### Related Invariants

- CI-01
- CI-08
- AI-01

---

# 4. Non-Normative Material Accounting

- `REM-08-100`: asserted, pending, verified, expired, revoked, released, disputed and historical remain illustrative status values rather than a closed enumeration.
- `REM-08-102`: example badge wording remains non-normative.
- `REM-08-113`: the example Handle-Binding JSON and field names remain non-normative.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-042 | REM-08-101 | Badge precision recommendation retained |
| REL-RES-043 | REM-08-103 | Legal-Identity overclaim prohibition retained |
| REL-RES-044 | REM-08-104 | Handle Binding definition retained |
| REL-RES-045 | REM-08-105–109, 111–112 | Seven recommended evidence elements consolidated |
| REL-RES-046 | REM-08-110 | Optional expiration retained separately |

All other covered REM identifiers are explicitly accounted for as non-normative.

---

# 6. Editorial QA

- Coverage: Sections 14–15; `REM-08-100`–`113`.
- Numbering: `REL-RES-042`–`046`, continuous after `REL-RES-041`.
- Badge precision and core binding evidence remain recommendations.
- Domain control is not promoted into legal-Identity verification.
- Binding expiration remains optional.
- No status enumeration or JSON schema is standardised.

---

# Editorial Review Notes

This part makes Handle verification specific and evidence-based without overclaiming legal identity.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 9 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 9 — Handle Reassignment, History, Collision and Dispute

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines bidirectional Handle evidence, protects historical identity continuity during Handle reassignment, and establishes collision and dispute boundaries.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 16–20 and `REM-08-114` through `REM-08-144`. Section 21 and later permanent-identifier resolution requirements are deferred.

---

# 3. Requirements

---

## REL-RES-047

### Title
Bidirectional Handle Evidence

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** prefer bidirectional Handle verification containing evidence both that the Handle authority refers the Handle to the Relay Identity and that the Relay Identity claims the Handle.

### Rationale

Both directions reduce one-sided, stale or malicious Handle claims.

### Source
- REM-08-114
- REM-08-115
- REM-08-116
- `design-notes/08-discovery-and-resolution-model.md`, Section 16

### Related Invariants
- CI-01
- CI-08
- AI-01
- AI-06

---

## REL-RES-048

### Title
Handle Reassignment

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Handle **MAY** later be assigned to a different Relay Identity.

### Rationale

Handle reassignment is permitted but does not transfer protocol identity or history.

### Source
- REM-08-118
- `design-notes/08-discovery-and-resolution-model.md`, Section 17

### Related Invariants
- CI-01
- CI-05
- AI-01

---

## REL-RES-049

### Title
No Historical Transfer Through Handle Reassignment

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** transfer the former Relay Identity's Relationships, Records, credentials, historical reputation, messages or Permissions to a new Relay Identity merely because a Handle was reassigned.

### Rationale

A Handle is a replaceable reference and cannot carry another identity's history or authority to its next holder.

### Source
- REM-08-120
- REM-08-121
- REM-08-122
- REM-08-123
- REM-08-124
- REM-08-125
- `design-notes/08-discovery-and-resolution-model.md`, Section 17

### Related Invariants
- CI-01
- CI-05
- CI-08
- AI-01

---

## REL-RES-050

### Title
Historical Object Identifier Continuity

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

After Handle reassignment, historical objects **MUST** remain linked to the Relay Identifier of the Identity to which they originally belonged.

### Rationale

Stable identifier linkage preserves historical integrity independently of current Handle ownership.

### Source
- REM-08-126
- `design-notes/08-discovery-and-resolution-model.md`, Section 17

### Related Invariants
- CI-01
- CI-05
- AI-04

---

## REL-RES-051

### Title
Current Display Handle Change

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

A visible Handle **MAY** change in current displays following reassignment or another Handle lifecycle change.

### Rationale

Current presentation may follow current naming without rewriting historical identity references.

### Source
- REM-08-127
- `design-notes/08-discovery-and-resolution-model.md`, Section 17

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-052

### Title
Former-Handle History

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** retain a history of former Handles.

### Rationale

History can explain older references while remaining distinct from current authority.

### Source
- REM-08-128
- `design-notes/08-discovery-and-resolution-model.md`, Section 18

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-053

### Title
Historical Handle Authority Boundary

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A historical Handle **MUST NOT** continue to function as current Identity authority unless explicitly redirected.

### Rationale

Historical association alone does not establish current naming authority.

### Source
- REM-08-131
- `design-notes/08-discovery-and-resolution-model.md`, Section 18

### Related Invariants
- CI-01
- CI-08
- AI-06

---

## REL-RES-054

### Title
Handle Collision Definition

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

A Handle collision **MUST** be treated as the condition in which multiple Relay Identities claim the same Handle.

### Rationale

A defined collision state prevents silent selection of one conflicting claimant.

### Source
- REM-08-132
- `design-notes/08-discovery-and-resolution-model.md`, Section 19

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-055

### Title
Prohibited Collision Selection Bases

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

In a Handle collision, a resolver **MUST NOT** choose an Identity based only on search rank, Provider preference, the earliest cached result or visible profile similarity.

### Rationale

None of these signals establishes current Handle authority.

### Source
- REM-08-133
- REM-08-134
- REM-08-135
- REM-08-136
- `design-notes/08-discovery-and-resolution-model.md`, Section 19

### Related Invariants
- CI-08
- CI-10
- CI-11
- AI-06

---

## REL-RES-056

### Title
Current Collision Evidence

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

A resolver **SHOULD** require valid current Handle-Binding evidence when resolving a Handle collision.

### Rationale

Current authority evidence is the relevant basis for resolving conflicting claims.

### Source
- REM-08-137
- `design-notes/08-discovery-and-resolution-model.md`, Section 19

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-057

### Title
Disputed Handle Status

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A Handle **SHOULD** be marked disputed until resolution when conflicting valid-looking claims exist.

### Rationale

A visible dispute state avoids presenting uncertain authority as verified.

### Source
- REM-08-138
- `design-notes/08-discovery-and-resolution-model.md`, Section 19

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-058

### Title
Cryptographic Control Determination

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

The Discovery and Resolution Model **MUST** support determination of cryptographic control relevant to a Handle claim.

### Rationale

Technical control is the protocol-verifiable dimension of a Handle dispute.

### Source
- REM-08-140
- `design-notes/08-discovery-and-resolution-model.md`, Section 20

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-059

### Title
Legal Rights Verification Boundary

**Level:** Compliance  
**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** represent cryptographic Handle verification as necessarily settling all legal rights to a name.

### Rationale

Technical control and legal entitlement are distinct questions.

### Source
- REM-08-141
- `design-notes/08-discovery-and-resolution-model.md`, Section 20

### Related Invariants
- CI-08
- AI-10

---

## REL-RES-060

### Title
Handle Dispute Dimension Separation

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** distinguish technically verified control, Provider naming policy and legal ownership claims.

### Rationale

Separating these dimensions prevents one type of evidence or policy from being presented as another.

### Source
- REM-08-142
- REM-08-143
- REM-08-144
- `design-notes/08-discovery-and-resolution-model.md`, Section 20

### Related Invariants
- CI-08
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-08-117`, `119`, `129`, `130` and `139` remain non-normative security analysis, examples, history explanations and dispute causes.

---

# 5. Consolidation and Traceability Record

All normative REM identifiers in `REM-08-114`–`144` appear in the Source fields above. Shared-strength lists are consolidated without dropping any direction, protected object, collision basis or dispute dimension.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-08-114`–`144`.
- Numbering: `REL-RES-047`–`060`, continuous after `REL-RES-046`.
- Reassignment remains permitted but transfers no history.
- Collision resolution remains evidence-based.
- Cryptographic control remains distinct from legal rights.
- No dispute process or legal rule is invented.

---

# Editorial Review Notes

This part preserves Handle flexibility while preventing reassignment or collision from rewriting identity history or authority.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 10 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 10 — Permanent-Identifier Resolution and Identity Document Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines reliable Relay-Identifier resolution, Provider-independent Identity Document publication, linked document updates and authoritative current-document determination.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-08-145` through `REM-08-172`. Section 26 and later sequence-number requirements are deferred.

---

# 3. Requirements

---

## REL-RES-061

### Title
Relay-Identifier Resolution Priority

**Level:** Constitutional  
**Normative Keyword:** **SHOULD**

### Statement

A resolver **SHOULD** prioritise reliable Relay-Identifier resolution over Handle-only resolution.

### Rationale

The permanent identifier is the durable basis of identity continuity beneath replaceable Handles.

### Source
- REM-08-145
- `design-notes/08-discovery-and-resolution-model.md`, Section 21

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-062

### Title
Current Valid Identity Document Retrieval

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

A resolver **MUST** obtain the current valid Identity Document for the requested Relay Identifier.

### Rationale

Current authenticated operational state is required before Services or authority can be trusted.

### Source
- REM-08-146
- `design-notes/08-discovery-and-resolution-model.md`, Section 21

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-063

### Title
Provider-Change Resolution Continuity

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

Relay-Identifier resolution **MUST** remain operational when the current Provider changes.

### Rationale

Resolution cannot deliver Provider independence if changing Provider breaks the permanent identifier.

### Source
- REM-08-147
- `design-notes/08-discovery-and-resolution-model.md`, Section 21

### Related Invariants
- CI-01
- CI-03
- AI-04

---

## REL-RES-064

### Title
Active Provider Is Not Sole Publication Path

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

The current Relay Provider **MUST NOT** hold the only method of publishing a new Identity Document.

### Rationale

A sole Provider-controlled publication path would allow the Provider to block migration or recovery.

### Source
- REM-08-156
- `design-notes/08-discovery-and-resolution-model.md`, Section 23

### Related Invariants
- CI-03
- CI-11
- AI-04
- AI-06

---

## REL-RES-065

### Title
Provider-Independent Controller Authority Path

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** have at least one Identity Document publication authority path independent of the active Provider.

### Rationale

Independent authority preserves recovery and migration when the active Provider is unavailable, compromised or uncooperative.

### Source
- REM-08-157
- `design-notes/08-discovery-and-resolution-model.md`, Section 23

### Related Invariants
- CI-03
- CI-11
- AI-04
- AI-06

---

## REL-RES-066

### Title
Identity Document Predecessor Reference

**Level:** Architectural  
**Normative Keyword:** **SHOULD**

### Statement

Each Identity Document version **SHOULD** reference the previous Identity Document version.

### Rationale

Predecessor linkage supplies a verifiable continuity chain across operational updates.

### Source
- REM-08-159
- `design-notes/08-discovery-and-resolution-model.md`, Section 24

### Related Invariants
- CI-08
- CI-10
- AI-02

---

## REL-RES-067

### Title
Identity Document Update Information

**Level:** Architectural  
**Normative Keyword:** **SHOULD**

### Statement

A new Identity Document **SHOULD** include:

1. the Relay Identifier;
2. the document version;
3. the previous Identity Document hash;
4. updated keys;
5. updated Services;
6. the update time; and
7. the authorising signature.

### Rationale

These elements bind the update to the identity, sequence, predecessor, current operations, time and valid authority.

### Source
- REM-08-161
- REM-08-162
- REM-08-163
- REM-08-164
- REM-08-165
- REM-08-166
- REM-08-167
- `design-notes/08-discovery-and-resolution-model.md`, Section 24

### Related Invariants
- CI-01
- CI-08
- CI-10
- AI-02

---

## REL-RES-068

### Title
Multiple Identity Document Evaluation

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A resolver **MAY** encounter and evaluate several Identity Document versions for one Relay Identity.

### Rationale

Caching, replication, migration and recovery can expose multiple versions that require authority-aware comparison.

### Source
- REM-08-169
- `design-notes/08-discovery-and-resolution-model.md`, Section 25

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-069

### Title
Current Valid Document Determination

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

A resolver **MUST** determine which valid Identity Document is current.

### Rationale

Returning several versions without identifying current authority would not complete resolution.

### Source
- REM-08-170
- `design-notes/08-discovery-and-resolution-model.md`, Section 25

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-070

### Title
Version Number Alone Is Insufficient

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A resolver **MUST NOT** treat a higher Identity Document version number alone as sufficient evidence of current authority when the update was not validly authorised.

### Rationale

Version monotonicity cannot replace authority validation.

### Source
- REM-08-172
- `design-notes/08-discovery-and-resolution-model.md`, Section 25

### Related Invariants
- CI-08
- CI-10
- AI-06

---

# 4. Non-Normative and Provisional Material Accounting

- `REM-08-148`–`154`: architecture significance and six resolution architectures remain non-normative, unselected options.
- `REM-08-155`: hybrid resolution remains a provisional v0.1 direction, not a final topology.
- `REM-08-158`, `160`, `168` and `171`: publication paths, chain examples, continuity analysis and current-document criteria remain non-normative.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-145`–`172` appear in the Source fields above. Shared-strength update fields are consolidated without dropping any field. Architecture choices remain outside the normative catalogue.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-08-145`–`172`.
- Numbering: `REL-RES-061`–`070`, continuous after `REL-RES-060`.
- Current-document retrieval and Provider-change continuity remain mandatory.
- Provider-independent publication retains both prohibition and Controller requirement.
- Update linkage and fields remain recommendations.
- Hybrid architecture remains provisional and unselected.
- A higher version number cannot replace valid authority.

---

# Editorial Review Notes

This part establishes the Provider-independent path from permanent Relay Identifier to the current authorised Identity Document.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 11 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 11 — Document Versions, Caching, Refresh and Stale Resolution

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines signed document-version protection, optional expiry, cache metadata, refresh triggers and safe recovery from stale Provider resolution.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and verified requirements `REM-08-173` through `REM-08-207`.

Section 31 and later migration-notice requirements are deferred.

---

# 3. Requirements

---

## REL-RES-071

### Title
Monotonic Identity Document Version

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Identity Documents **MAY** use a monotonically increasing version number.

### Rationale

Increasing versions can assist ordering and stale-document detection without establishing authority by themselves.

### Source
- REM-08-173
- `design-notes/08-discovery-and-resolution-model.md`, Section 26

### Related Invariants
- CI-08
- CI-10
- AI-02

---

## REL-RES-072

### Title
Signed-Chain Version Protection

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Identity Document version numbers **MUST** be protected by the signed Identity Document chain.

### Rationale

The signed chain binds version progression to valid authority rather than accepting an unauthenticated counter.

### Source
- REM-08-176
- `design-notes/08-discovery-and-resolution-model.md`, Section 26

### Related Invariants
- CI-08
- CI-10
- AI-02
- AI-06

---

## REL-RES-073

### Title
Larger Version Cannot Override Authority

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

An attacker-controlled Identity Document **MUST NOT** override legitimate authority merely by presenting a larger version number.

### Rationale

Numeric precedence cannot replace valid signatures, authority and document-chain continuity.

### Source
- REM-08-177
- `design-notes/08-discovery-and-resolution-model.md`, Section 26

### Related Invariants
- CI-08
- CI-10
- AI-06

---

## REL-RES-074

### Title
Optional Document Expiration or Revalidation

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

An Identity Document **MAY** include an expiration or revalidation time.

### Rationale

Profiles may use lifecycle timing where appropriate while the final Relay v0.1 expiry model remains provisional.

### Source
- REM-08-178
- `design-notes/08-discovery-and-resolution-model.md`, Section 27

### Related Invariants
- CI-08
- AI-02

---

## REL-RES-075

### Title
Identity Document Caching

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Applications and resolvers **MAY** cache Identity Documents.

### Rationale

Caching improves performance but remains subject to freshness, status and verification controls.

### Source
- REM-08-183
- `design-notes/08-discovery-and-resolution-model.md`, Section 28

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-076

### Title
Resolution Cache Metadata

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A resolution cache **SHOULD** retain:

1. the Relay Identifier;
2. the Identity Document version;
3. the Identity Document hash;
4. the retrieval time;
5. the expiry or refresh time;
6. the verification status; and
7. the source resolver.

### Rationale

The metadata makes cached state attributable, freshness-aware and independently comparable with later resolution.

### Source
- REM-08-184
- REM-08-185
- REM-08-186
- REM-08-187
- REM-08-188
- REM-08-189
- REM-08-190
- `design-notes/08-discovery-and-resolution-model.md`, Section 28

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-077

### Title
Application Resolution Refresh Triggers

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

An Application **SHOULD** refresh resolution when:

1. its cache becomes stale;
2. a request fails;
3. migration is reported;
4. a signature key changes;
5. a high-authority action is about to occur;
6. a security event is received; or
7. the Identity Document advertises a new version.

### Rationale

These events indicate that cached routing or authority information may no longer be safe or current.

### Source
- REM-08-192
- REM-08-193
- REM-08-194
- REM-08-195
- REM-08-196
- REM-08-197
- REM-08-198
- `design-notes/08-discovery-and-resolution-model.md`, Section 29

### Related Invariants
- CI-08
- CI-10
- AI-01
- AI-06

---

## REL-RES-078

### Title
No Indefinite High-Risk Cache Reliance

**Level:** Security  
**Normative Keyword:** **SHOULD NOT**

### Statement

High-risk operations **SHOULD NOT** rely indefinitely on cached resolution information.

### Rationale

Authority, keys, Services or migration state may change while a cache remains locally available.

### Source
- REM-08-199
- `design-notes/08-discovery-and-resolution-model.md`, Section 29

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-079

### Title
Former Provider Signed Migration Notice

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A former Provider **MAY** return a signed migration notice to assist recovery from stale resolution.

### Rationale

The notice can trigger refresh but remains evidence to verify rather than independent destination authority.

### Source
- REM-08-201
- `design-notes/08-discovery-and-resolution-model.md`, Section 30

### Related Invariants
- CI-03
- CI-08
- AI-04

---

## REL-RES-080

### Title
Post-Migration-Notice Recovery Sequence

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

After receiving a signed migration notice, an Application **SHOULD**:

1. verify the notice;
2. refresh the Identity Document;
3. verify the new Provider against current authority;
4. update its resolution cache; and
5. resume interaction through the new Provider.

### Rationale

The sequence uses the notice as a refresh signal while deriving destination trust from current identity authority.

### Source
- REM-08-202
- REM-08-203
- REM-08-204
- REM-08-205
- REM-08-206
- `design-notes/08-discovery-and-resolution-model.md`, Section 30

### Related Invariants
- CI-03
- CI-08
- AI-01
- AI-04
- AI-06

---

## REL-RES-081

### Title
No Blind Resolution Redirect

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** follow a resolution redirect without verifying its authority and destination.

### Rationale

A stale or compromised Provider cannot be allowed to redirect an identity to an unauthorised destination.

### Source
- REM-08-207
- `design-notes/08-discovery-and-resolution-model.md`, Section 30

### Related Invariants
- CI-03
- CI-08
- AI-06

---

# 4. Non-Normative and Provisional Material Accounting

- `REM-08-174`, `175`, `179`–`181`, `191` and `200` remain version, expiry, cache and stale-Provider examples or analysis.
- `REM-08-182` remains a **Provisional v0.1 Direction** favouring non-expiring documents with revocation and update status while allowing optional refresh guidance. No final expiry model is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-173`–`207` appear in Source fields. The seven cache fields, seven refresh triggers and five recovery steps are consolidated only at their shared normative strengths.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-08-173`–`207`.
- Numbering: `REL-RES-071`–`081`, continuous after `REL-RES-070`.
- Version numbers remain optional but signed-chain protected.
- Expiration and caching remain permissions.
- Cache fields and refresh triggers remain recommendations.
- Migration notices remain evidence requiring verification.
- Redirects cannot be followed blindly.
- The v0.1 expiry preference remains provisional.

---

# Editorial Review Notes

This part permits performance-oriented caching while preserving current authority, freshness and safe migration recovery.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 12 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 12 — Resolver Evidence, Disagreement and Conflict State

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration-notice authority boundaries, independently verifiable Resolver output, evidence-based Resolver disagreement handling and permitted conflict responses.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-08-208` through `REM-08-236`. Section 36 and later Fork requirements are deferred.

---

# 3. Requirements

---

## REL-RES-082

### Title
Independent Verification After Migration Notice

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

An Application receiving a migration notice **MUST** verify the new Identity Document through an accepted authority path.

### Rationale

The former Provider's notice can trigger discovery but cannot establish destination authority by itself.

### Source
- REM-08-209
- `design-notes/08-discovery-and-resolution-model.md`, Section 31

### Related Invariants
- CI-03
- CI-08
- AI-04
- AI-06

---

## REL-RES-083

### Title
Former-Provider Notice Is Not Ultimate Authority

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** treat a former Provider's migration notice as ultimate Identity authority.

### Rationale

Treating the former Provider as final authority would preserve the very dependency migration is intended to remove.

### Source
- REM-08-210
- `design-notes/08-discovery-and-resolution-model.md`, Section 31

### Related Invariants
- CI-03
- CI-11
- AI-04
- AI-06

---

## REL-RES-084

### Title
Resolver Service Definition

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

A Resolver Service **MUST** accept a Relay Identifier or Handle and return verifiable resolution information for the input forms it supports.

### Rationale

A Resolver supplies verifiable operational information rather than an opaque assertion that clients must trust.

### Source
- REM-08-211
- `design-notes/08-discovery-and-resolution-model.md`, Section 32

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-085

### Title
Compatible Resolver Choice

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** be able to choose among compatible Resolver Services.

### Rationale

Resolver choice reduces permanent dependence on one Resolver operator.

### Source
- REM-08-213
- `design-notes/08-discovery-and-resolution-model.md`, Section 32

### Related Invariants
- CI-03
- CI-12
- AI-04

---

## REL-RES-086

### Title
No Required Blind Resolver Trust

**Level:** Security  
**Normative Keyword:** **SHOULD NOT**

### Statement

Applications **SHOULD NOT** be required to trust a Resolver Service blindly.

### Rationale

Resolver output should carry evidence that can be checked independently.

### Source
- REM-08-214
- `design-notes/08-discovery-and-resolution-model.md`, Section 33

### Related Invariants
- CI-08
- AI-01
- AI-06

---

## REL-RES-087

### Title
Resolver Verification Evidence Baseline

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A Resolver Service **SHOULD** return:

1. a signed Identity Document;
2. a verification chain;
3. Handle proof where applicable;
4. update or Checkpoint evidence; and
5. Resolver observation metadata.

### Rationale

The evidence permits clients to verify identity, authority, naming, update continuity and observation context independently.

### Source
- REM-08-215
- REM-08-216
- REM-08-217
- REM-08-218
- REM-08-219
- `design-notes/08-discovery-and-resolution-model.md`, Section 33

### Related Invariants
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-RES-088

### Title
Client Verification of Resolver Evidence

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

The Application or Relay SDK **SHOULD** verify Resolver-supplied cryptographic evidence itself.

### Rationale

Client verification reduces the Resolver from a trust authority to an evidence supplier.

### Source
- REM-08-220
- `design-notes/08-discovery-and-resolution-model.md`, Section 33

### Related Invariants
- CI-08
- AI-01
- AI-06

---

## REL-RES-089

### Title
Resolver Disagreement

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Two compatible Resolver Services **MAY** return different Identity Documents for the same Relay Identity.

### Rationale

Caching, network propagation, recovery, Forks or malicious behaviour can produce divergent observations.

### Source
- REM-08-221
- `design-notes/08-discovery-and-resolution-model.md`, Section 34

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-090

### Title
Resolver Disagreement Evidence Comparison

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

When Resolver Services disagree, the client **SHOULD** compare:

1. Identity Document versions;
2. document ancestry;
3. signatures;
4. Checkpoints;
5. transparency evidence; and
6. observation times.

### Rationale

The comparison exposes authority, history, observation and consistency evidence needed to diagnose divergence.

### Source
- REM-08-223
- REM-08-224
- REM-08-225
- REM-08-226
- REM-08-227
- REM-08-228
- `design-notes/08-discovery-and-resolution-model.md`, Section 34

### Related Invariants
- CI-08
- CI-10
- AI-01
- AI-06

---

## REL-RES-091

### Title
No Arbitrary Disagreement Resolution

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

Resolver disagreement **MUST NOT** be silently resolved through arbitrary preference.

### Rationale

Silent arbitrary selection can conceal stale, malicious or conflicting authority state.

### Source
- REM-08-229
- `design-notes/08-discovery-and-resolution-model.md`, Section 34

### Related Invariants
- CI-08
- CI-10
- AI-06

---

## REL-RES-092

### Title
Resolution Conflict Status

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** be marked as having a resolution conflict when conflicting current Identity Documents cannot be reconciled.

### Rationale

An explicit conflict state preserves visibility without pretending one document is authoritative.

### Source
- REM-08-230
- `design-notes/08-discovery-and-resolution-model.md`, Section 35

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-093

### Title
Permitted Resolution Conflict Responses

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

During an unresolved resolution conflict, an Application **MAY**:

1. allow cautious read-only access;
2. suspend high-authority operations;
3. display a warning;
4. request Controller intervention; or
5. consult additional Resolvers or Witnesses.

### Rationale

Applications may respond proportionately without imposing one mandatory conflict policy on every context.

### Source
- REM-08-232
- REM-08-233
- REM-08-234
- REM-08-235
- REM-08-236
- `design-notes/08-discovery-and-resolution-model.md`, Section 35

### Related Invariants
- CI-08
- CI-10
- AI-01
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-208`, `212`, `222` and `231` remain illustrative migration-notice structure, Resolver operators, disagreement causes and conflict labels. No operator, topology, label or response policy is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-208`–`236` appear in Source fields. Resolver outputs, disagreement comparisons and conflict responses are consolidated only at shared normative strengths.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-08-208`–`236`.
- Numbering: `REL-RES-082`–`093`, continuous after `REL-RES-081`.
- Migration notices remain evidence, not ultimate authority.
- Resolver output remains independently verifiable.
- Disagreement comparisons remain recommended and arbitrary silent selection prohibited.
- Conflict status and responses remain permissions.
- Non-normative labels and operator examples remain unstandardised.

---

# Editorial Review Notes

This part keeps Resolver disagreement visible and evidence-driven while allowing risk-sensitive conflict responses.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 13 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 13 — Identity Forks, Recovery and Root Authority Rotation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Identity Document Fork semantics, recovery after Provider disappearance, and Provider-independent Root Authority lifecycle controls.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-08-237` through `REM-08-264`. Section 41 and later compromised-Root requirements are deferred.

---

# 3. Requirements

---

## REL-RES-094

### Title
Identity Document Fork Definition

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

An Identity Document Fork **MUST** be treated as two valid-looking Identity Documents that reference the same prior Identity Document.

### Rationale

The definition exposes conflicting successors rather than silently treating one as canonical.

### Source
- REM-08-237
- `design-notes/08-discovery-and-resolution-model.md`, Section 36

### Related Invariants
- CI-08
- CI-10
- AI-06

---

## REL-RES-095

### Title
Fork-Resolution Document Evidence

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Identity-Fork resolution **SHOULD** produce a new Identity Document identifying:

1. the Fork point;
2. the accepted branch;
3. the rejected branch;
4. replacement keys;
5. the resolution reason; and
6. the effective time.

### Rationale

The evidence makes the chosen history, rejected history, authority change and timing explicit.

### Source
- REM-08-242
- REM-08-243
- REM-08-244
- REM-08-245
- REM-08-246
- REM-08-247
- `design-notes/08-discovery-and-resolution-model.md`, Section 37

### Related Invariants
- CI-08
- CI-10
- AI-02
- AI-06

---

## REL-RES-096

### Title
Replacement Publication After Provider Disappearance

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

If the active Provider disappears, the Controller **MUST** be able to publish a replacement Identity Document.

### Rationale

Provider disappearance cannot permanently strand the Relay Identity or its current Service routing.

### Source
- REM-08-248
- `design-notes/08-discovery-and-resolution-model.md`, Section 38

### Related Invariants
- CI-03
- CI-11
- AI-04
- AI-06

---

## REL-RES-097

### Title
Recovery Identity Document Update Capabilities

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A recovery Identity Document update **MAY**:

1. point to a new Provider;
2. revoke unavailable Provider keys;
3. replace Repository keys;
4. identify the last recoverable Repository Head;
5. mark data loss where applicable; and
6. supersede previous Service Locations.

### Rationale

The update may restore operational routing, authority and recoverable state while disclosing any continuity limitation.

### Source
- REM-08-249
- REM-08-250
- REM-08-251
- REM-08-252
- REM-08-253
- REM-08-254
- `design-notes/08-discovery-and-resolution-model.md`, Section 38

### Related Invariants
- CI-03
- CI-08
- AI-04
- AI-06

---

## REL-RES-098

### Title
Preconfigured Recovery Authority

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Recovery authority **MUST** be defined before Provider failure occurs.

### Rationale

Authority invented only after failure cannot provide a trustworthy recovery path.

### Source
- REM-08-255
- `design-notes/08-discovery-and-resolution-model.md`, Section 38

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-099

### Title
Root Authority

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Relay **MAY** define a Root Authority for high-authority Identity changes.

### Rationale

A Root Authority can anchor changes that must remain independent of ordinary Provider operation.

### Source
- REM-08-256
- `design-notes/08-discovery-and-resolution-model.md`, Section 39

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-100

### Title
Provider Is Not Sole Default Root Authority

**Level:** Constitutional  
**Normative Keyword:** **SHOULD NOT**

### Statement

The active Provider **SHOULD NOT** be the sole Root Authority by default.

### Rationale

Sole Provider Root Authority would undermine migration, recovery and Provider replacement.

### Source
- REM-08-258
- `design-notes/08-discovery-and-resolution-model.md`, Section 39

### Related Invariants
- CI-03
- CI-11
- AI-04
- AI-06

---

## REL-RES-101

### Title
Root Authority Rotation Preserves Identifier

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

A Relay Identity **MUST** be able to rotate Root Authority without changing its Relay Identifier.

### Rationale

Authority-key lifecycle changes must not replace the permanent identity.

### Source
- REM-08-259
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-01
- CI-08
- AI-06

---

## REL-RES-102

### Title
Root Rotation Authority

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Root Authority rotation **SHOULD** require either current Root Authority or valid recovery authority.

### Rationale

Rotation requires an authority path that was valid before the new Root takes effect.

### Source
- REM-08-260
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-103

### Title
Signed Root Rotation Update

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Root Authority rotation **SHOULD** require a signed Identity Document update.

### Rationale

The signed update binds the new authority to verifiable identity history.

### Source
- REM-08-261
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-08
- CI-10
- AI-02

---

## REL-RES-104

### Title
Old Root Authority Retirement

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Root Authority rotation **SHOULD** explicitly revoke or retire the old Root Authority key.

### Rationale

Explicit lifecycle state prevents the old key from remaining ambiguously authoritative.

### Source
- REM-08-262
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-105

### Title
Optional Root Rotation Transition

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Root Authority rotation **MAY** include a transition period.

### Rationale

A transition period can support controlled rollover without being mandatory for every profile.

### Source
- REM-08-263
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-106

### Title
Root Rotation Transparency Evidence

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Root Authority rotation **SHOULD** publish Witness or Checkpoint evidence where supported.

### Rationale

External evidence can improve detection and auditability of high-authority changes while retaining the source qualification.

### Source
- REM-08-264
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-08
- CI-10
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-238`–`241` and `REM-08-257` remain Fork diagrams, causes, risk analysis, resolution options and Root Authority form examples. No Fork authority, quorum, delay or Root form is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-237`–`264` appear in Source fields. Fork fields and recovery permissions are consolidated only at shared strengths; “where applicable” and “where supported” remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-08-237`–`264`.
- Numbering: `REL-RES-094`–`106`, continuous after `REL-RES-093`.
- Replacement publication and preconfigured recovery authority remain mandatory.
- Recovery actions and transition periods remain optional.
- Fork-resolution and Root-rotation controls remain recommendations.
- Root rotation preserves the Relay Identifier.
- No authority mechanism is selected from non-normative options.

---

# Editorial Review Notes

This part preserves recovery and high-authority key lifecycle without making the active Provider the permanent identity owner.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 14 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 14 — Compromised Authority and Service Descriptors

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resistance to instant compromised-session replacement and the discovery, extensibility, routing and canonical-write rules for Relay Service Descriptors.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-08-265` through `REM-08-290`. Section 46 and later capability requirements are deferred.

---

# 3. Requirements

---

## REL-RES-107

### Title
No Instant Full-State Replacement From One Session

**Level:** Security  
**Normative Keyword:** **SHOULD NOT**

### Statement

The resolution system **SHOULD NOT** allow an attacker with one compromised session to replace a Relay Identity's complete resolution state instantly.

### Rationale

High-impact authority replacement requires safeguards beyond possession of one compromised session.

### Source
- REM-08-266
- `design-notes/08-discovery-and-resolution-model.md`, Section 41

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-108

### Title
Service Descriptors

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

An Identity Document **MAY** contain one or more Service Descriptors.

### Rationale

Descriptors allow current operational Services to be discovered through the authoritative Identity Document.

### Source
- REM-08-267
- `design-notes/08-discovery-and-resolution-model.md`, Section 42

### Related Invariants
- CI-03
- AI-01

---

## REL-RES-109

### Title
Optional Service Descriptor Information

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Service Descriptor **MAY** include:

1. Service type;
2. endpoint;
3. supported protocol versions;
4. capabilities;
5. priority;
6. region;
7. encryption requirements;
8. status; and
9. expiration.

### Rationale

The information supports routing, negotiation, capability discovery, security and lifecycle decisions without making every field mandatory.

### Source
- REM-08-269
- REM-08-270
- REM-08-271
- REM-08-272
- REM-08-273
- REM-08-274
- REM-08-275
- REM-08-276
- REM-08-277
- `design-notes/08-discovery-and-resolution-model.md`, Section 42

### Related Invariants
- CI-03
- CI-08
- AI-01

---

## REL-RES-110

### Title
Extensible Service-Type Recognition

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

Relay v0.1 **MAY** recognise Identity, Repository, authorisation, event, Blob, migration, recovery, credential and public-profile Service types, and future Relay versions **MAY** add further Service types.

### Rationale

The baseline supports common operational roles without creating a permanently closed Service vocabulary.

### Source
- REM-08-278
- REM-08-279
- `design-notes/08-discovery-and-resolution-model.md`, Section 43

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-111

### Title
Unknown Service Descriptor Preservation

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** ignore unknown Service Descriptors for interpretation while preserving them.

### Rationale

Safe non-interpretation combined with preservation supports forward compatibility.

### Source
- REM-08-280
- `design-notes/08-discovery-and-resolution-model.md`, Section 43

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-112

### Title
Multiple Service Endpoints

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Relay Service **MAY** expose multiple endpoints.

### Rationale

A Service may need distinct or redundant operational endpoints without becoming multiple identities.

### Source
- REM-08-281
- `design-notes/08-discovery-and-resolution-model.md`, Section 44

### Related Invariants
- CI-03
- AI-01

---

## REL-RES-113

### Title
Multiple-Endpoint Routing Metadata

**Level:** Interoperability  
**Normative Keyword:** **MUST**

### Statement

A multiple-endpoint Service Descriptor **MUST** identify:

1. the authoritative endpoint;
2. read-only endpoints;
3. failover rules;
4. endpoint priority; and
5. health status where available.

### Rationale

Clients need explicit authority, mutability, failover and selection information to route safely.

### Source
- REM-08-283
- REM-08-284
- REM-08-285
- REM-08-286
- REM-08-287
- `design-notes/08-discovery-and-resolution-model.md`, Section 44

### Related Invariants
- CI-03
- CI-08
- AI-01
- AI-06

---

## REL-RES-114

### Title
Canonical Repository Write Service

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

The Identity Document **MUST** clearly identify which Service may accept canonical Repository writes.

### Rationale

Write authority must remain distinguishable from read-only, replica or backup Services.

### Source
- REM-08-288
- `design-notes/08-discovery-and-resolution-model.md`, Section 45

### Related Invariants
- CI-03
- CI-08
- AI-03

---

## REL-RES-115

### Title
Read-Only Mirror Is Not Canonical Writer

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A read-only Repository mirror **MUST NOT** be represented or treated as the canonical write Provider.

### Rationale

Replica availability cannot confer canonical mutation authority.

### Source
- REM-08-289
- `design-notes/08-discovery-and-resolution-model.md`, Section 45

### Related Invariants
- CI-03
- CI-08
- AI-03
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-265`, `268`, `282` and `290` remain compromised-Root recovery options, illustrative descriptor JSON, endpoint-role examples and an authority-label example. No recovery mechanism, schema, role vocabulary or literal label is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-265`–`290` appear in Source fields. Optional descriptor fields, Service types and mandatory endpoint metadata retain their respective shared strengths and qualifications.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-08-265`–`290`.
- Numbering: `REL-RES-107`–`115`, continuous after `REL-RES-106`.
- Compromised-session resistance remains recommended.
- Descriptor fields, Service types and multiple endpoints remain permissions.
- Unknown descriptors are ignored for interpretation but preserved.
- Endpoint authority metadata remains mandatory.
- Read-only mirrors cannot become canonical writers.

---

# Editorial Review Notes

This part makes Service discovery extensible while preserving explicit endpoint and Repository write authority.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 15 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 15 — Capabilities, Version Negotiation and Resolution Failures

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines capability authority boundaries, protocol-version negotiation and downgrade protection, and distinguishes Service availability from identity-resolution failure.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-08-291` through `REM-08-319`. Section 51 and later negative-caching requirements are deferred.

---

# 3. Requirements

---

## REL-RES-116

### Title
Signed Capability Document

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Service endpoint **MAY** publish a signed capability document.

### Rationale

Signed capability information can support negotiation while remaining subordinate to identity authority.

### Source
- REM-08-292
- `design-notes/08-discovery-and-resolution-model.md`, Section 46

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-117

### Title
Capability Authority Boundary

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A capability document or claim **MUST NOT** override authority assignments in the Identity Document.

### Rationale

Operational capability cannot confer identity or Service authority that the Identity Document does not grant.

### Source
- REM-08-293
- `design-notes/08-discovery-and-resolution-model.md`, Section 46

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-118

### Title
Different Supported Protocol Versions

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

An Application and Provider **MAY** support different Relay protocol versions.

### Rationale

Version negotiation must accommodate independently evolving implementations.

### Source
- REM-08-294
- `design-notes/08-discovery-and-resolution-model.md`, Section 47

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-119

### Title
Supported Version Discovery

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

Resolution **SHOULD** expose supported Relay protocol versions.

### Rationale

Version visibility allows clients and Providers to identify compatible semantics.

### Source
- REM-08-295
- `design-notes/08-discovery-and-resolution-model.md`, Section 47

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-120

### Title
Mutually Supported Version Selection

**Level:** Interoperability  
**Normative Keyword:** **MUST**

### Statement

The client **MUST** select a Relay protocol version supported by both the client and Provider.

### Rationale

Selecting an unsupported version would make the interpretation unreliable or incompatible.

### Source
- REM-08-297
- `design-notes/08-discovery-and-resolution-model.md`, Section 47

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-121

### Title
No Silent Incompatible Reinterpretation

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** silently reinterpret data using semantics incompatible with the selected Relay protocol version.

### Rationale

Silent semantic changes could corrupt interoperability or weaken security expectations.

### Source
- REM-08-298
- `design-notes/08-discovery-and-resolution-model.md`, Section 47

### Related Invariants
- CI-08
- CI-12
- AI-06
- AI-07

---

## REL-RES-122

### Title
Downgrade-Protection Metadata

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

For downgrade protection, the Identity Document or Service Descriptor **SHOULD** identify:

1. the minimum accepted protocol version;
2. deprecated versions;
3. the applicable transition period; and
4. the required security profile.

### Rationale

The metadata makes unsafe or obsolete negotiation outcomes detectable.

### Source
- REM-08-299
- REM-08-300
- REM-08-301
- REM-08-302
- `design-notes/08-discovery-and-resolution-model.md`, Section 48

### Related Invariants
- CI-08
- CI-12
- AI-06
- AI-07

---

## REL-RES-123

### Title
Unsafe Downgrade Rejection

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Clients **SHOULD** reject unsafe Relay protocol downgrades.

### Rationale

An attacker must not be able to force weaker semantics or security through version negotiation.

### Source
- REM-08-303
- `design-notes/08-discovery-and-resolution-model.md`, Section 48

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-124

### Title
Resolution With Unavailable Service

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Resolution **MAY** succeed while a resolved Service is unavailable.

### Rationale

Identity validity and current Service availability are separate conditions.

### Source
- REM-08-304
- `design-notes/08-discovery-and-resolution-model.md`, Section 49

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-125

### Title
Service Availability Condition Distinction

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A resolution result **SHOULD** distinguish successful identity resolution from Repository unavailability, authorisation-Service unavailability, Provider migration and Service suspension.

### Rationale

Applications need accurate status rather than treating all operational failures as identity failure.

### Source
- REM-08-305
- `design-notes/08-discovery-and-resolution-model.md`, Section 49

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-126

### Title
Service Unavailability Does Not Negate Identity

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A resolver or Application **MUST NOT** interpret Service unavailability as proof that the Relay Identity does not exist.

### Rationale

Temporary operational failure cannot erase permanent protocol identity.

### Source
- REM-08-307
- `design-notes/08-discovery-and-resolution-model.md`, Section 49

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-127

### Title
Correct Availability Condition Display

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** display the correct resolved availability condition.

### Rationale

Accurate presentation prevents users from confusing Service failure, migration or suspension with identity absence.

### Source
- REM-08-308
- `design-notes/08-discovery-and-resolution-model.md`, Section 49

### Related Invariants
- CI-01
- AI-10

---

## REL-RES-128

### Title
Resolution Failure Classification

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A resolver **SHOULD** distinguish:

1. unknown identity;
2. invalid identifier;
3. Handle not found;
4. Handle disputed;
5. invalid document signature;
6. stale document;
7. resolution conflict;
8. Service unavailable;
9. identity deactivated;
10. identity terminated; and
11. resolution restricted.

Each class **SHOULD** preserve the condition defined by its verified REM source.

### Rationale

Distinct failure classes allow clients to respond appropriately without collapsing validation, availability, lifecycle, conflict and restriction states.

### Source
- REM-08-309
- REM-08-310
- REM-08-311
- REM-08-312
- REM-08-313
- REM-08-314
- REM-08-315
- REM-08-316
- REM-08-317
- REM-08-318
- REM-08-319
- `design-notes/08-discovery-and-resolution-model.md`, Section 50

### Related Invariants
- CI-01
- CI-08
- CI-10
- AI-01
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-08-291`, `296` and `306` remain illustrative capability topics, version JSON and availability labels. No capability vocabulary, response schema or literal status vocabulary is standardised.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-291`–`319` appear in Source fields. Downgrade fields and failure classes are consolidated without dropping their source distinctions or qualifications.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-08-291`–`319`.
- Numbering: `REL-RES-116`–`128`, continuous after `REL-RES-115`.
- Capability claims cannot override Identity Document authority.
- Negotiated versions must be mutually supported and semantically compatible.
- Downgrade metadata and rejection remain recommendations.
- Service availability remains distinct from identity existence.
- All eleven failure classes remain represented.

---

# Editorial Review Notes

This part combines interoperable capability and version negotiation with accurate, non-destructive resolution failure semantics.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 16 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 16 — Negative Caching, Privacy and Discovery Services

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines negative-caching controls, privacy and pseudonymity boundaries for resolution, legal-identity credential separation, and Discovery Service search and verification requirements.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-08-320` through `REM-08-339`. Section 56 and later Discovery-result requirements are deferred.

---

# 3. Requirements

---

## REL-RES-129

### Title
Negative Caching of Resolution Failures

**Level:** Operational  
**Normative Keyword:** **MAY**

### Statement

Resolvers **MAY** cache resolution failures.

### Rationale

Negative caching can reduce repeated work while remaining subject to short-lifetime constraints.

### Source
- REM-08-320
- `design-notes/08-discovery-and-resolution-model.md`, Section 51

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-130

### Title
Short Negative-Cache Lifetimes

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Negative cache entries **MUST** use short lifetimes.

### Rationale

Short lifetimes limit persistence of obsolete failures after an identity, Handle or resolver condition changes.

### Source
- REM-08-322
- `design-notes/08-discovery-and-resolution-model.md`, Section 51

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-131

### Title
Qualified Alternate-Resolver Retry

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

High-authority clients **SHOULD** retry a failed resolution through another resolver when appropriate.

### Rationale

An alternate resolver can reduce dependence on a single failure result without imposing an unconditional retry requirement.

### Source
- REM-08-323
- `design-notes/08-discovery-and-resolution-model.md`, Section 51

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-132

### Title
Identity-Specific Resolution Privacy

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** have privacy requirements affecting resolution disclosure.

### Rationale

Resolution disclosure must accommodate identities whose public interoperability needs differ from their private Service information.

### Source
- REM-08-325
- `design-notes/08-discovery-and-resolution-model.md`, Section 52

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-133

### Title
Relay v0.1 Public-Resolution Minimisation

**Level:** Privacy  
**Normative Keyword:** **SHOULD**

### Statement

Relay v0.1 public resolution **SHOULD** expose only information required for public interoperability.

### Rationale

Data minimisation reduces unnecessary privacy exposure while retaining resolvability.

### Source
- REM-08-327
- `design-notes/08-discovery-and-resolution-model.md`, Section 52

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-134

### Title
No Legal-Name Resolution Requirement

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A Relay Identity **MUST NOT** be required to reveal a legal name as a condition of Relay resolution.

### Rationale

Relay resolution supports pseudonymous identity and does not make legal-name disclosure a prerequisite.

### Source
- REM-08-328
- `design-notes/08-discovery-and-resolution-model.md`, Section 53

### Related Invariants
- CI-01
- CI-04
- AI-05

---

## REL-RES-135

### Title
Pseudonymous Continuity Proof Boundary

**Level:** Constitutional  
**Normative Keyword:** **MUST / MUST NOT**

### Statement

Resolution of a pseudonymous Relay Identity **MUST** establish continuity of that pseudonymous identity and **MUST NOT**, by itself, be treated as proof of the real-world identity behind it.

### Rationale

The requirement preserves useful cryptographic continuity without overstating what resolution proves.

### Source
- REM-08-330
- `design-notes/08-discovery-and-resolution-model.md`, Section 53

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-136

### Title
Legal-Identity Credentials

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** hold credentials asserting legal identity.

### Rationale

Legal-identity assertions are permitted without making them intrinsic to resolution.

### Source
- REM-08-331
- `design-notes/08-discovery-and-resolution-model.md`, Section 54

### Related Invariants
- CI-01
- CI-04
- AI-05

---

## REL-RES-137

### Title
Legal-Credential Separation From Resolution

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

Credentials asserting legal identity **MUST** remain separate from Relay resolution.

### Rationale

Separation prevents basic resolvability from becoming an implicit disclosure or verification channel for sensitive legal identity.

### Source
- REM-08-332
- `design-notes/08-discovery-and-resolution-model.md`, Section 54

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-138

### Title
No Incidental Sensitive Legal-Identity Disclosure

**Level:** Privacy  
**Normative Keyword:** **SHOULD NOT**

### Statement

A resolver **SHOULD NOT** expose sensitive legal-identity information merely because an application can resolve the Relay Identifier.

### Rationale

Successful resolution alone does not authorise access to sensitive legal-identity data.

### Source
- REM-08-333
- `design-notes/08-discovery-and-resolution-model.md`, Section 54

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-139

### Title
Appropriate Credential Access for Legal Verification

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications requiring legal-identity verification **SHOULD** request access to the appropriate credential.

### Rationale

Credential access provides an explicit, scoped path for verification instead of overloading public resolution.

### Source
- REM-08-334
- `design-notes/08-discovery-and-resolution-model.md`, Section 54

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-140

### Title
Discovery Service Search

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Discovery Service **MAY** allow users to search by name, Handle, organisation, topic, credential or public-profile content.

### Rationale

The permitted fields support discovery without making any particular search schema mandatory.

### Source
- REM-08-335
- `design-notes/08-discovery-and-resolution-model.md`, Section 55

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-141

### Title
Relay Identifier in Discovery Results

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

Discovery Service search results **SHOULD** include the Relay Identifier.

### Rationale

Including the durable identifier enables subsequent authoritative resolution.

### Source
- REM-08-336
- `design-notes/08-discovery-and-resolution-model.md`, Section 55

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-142

### Title
Discovery Result Ranking

**Level:** Service  
**Normative Keyword:** **MAY**

### Statement

A Discovery Service **MAY** rank search results.

### Rationale

Ranking is an optional discovery aid rather than an identity-authority function.

### Source
- REM-08-337
- `design-notes/08-discovery-and-resolution-model.md`, Section 55

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-143

### Title
Ranking Is Not Identity Authority

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Discovery Service ranking **MUST NOT** be treated as establishing identity authority.

### Rationale

Search prominence cannot replace authoritative resolution and verification.

### Source
- REM-08-338
- `design-notes/08-discovery-and-resolution-model.md`, Section 55

### Related Invariants
- CI-03
- CI-08
- AI-01

---

## REL-RES-144

### Title
Selected Discovery Result Verification

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

A user **SHOULD** be able to verify a selected Discovery Service result through Relay resolution.

### Rationale

Verification connects non-authoritative discovery to authoritative identity evidence.

### Source
- REM-08-339
- `design-notes/08-discovery-and-resolution-model.md`, Section 55

### Related Invariants
- CI-03
- CI-08
- AI-01

---

# 4. Non-Normative Material Accounting

`REM-08-321`, `324`, `326` and `329` remain illustrative Handle-failure caching, privacy exposures, privacy-preserving approaches and pseudonymous-identity properties. No cache duration, privacy mechanism, pseudonymous profile shape or Discovery Service search schema is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-320`–`339` appear in Source fields. Pseudonymous continuity and its real-world proof limitation remain in one dual-keyword requirement; all other normative sources remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-08-320`–`339`.
- Numbering: `REL-RES-129`–`144`, continuous after `REL-RES-128`.
- Negative caching remains optional; short lifetimes remain mandatory.
- Alternate-resolver retry retains both “high-authority” and “when appropriate”.
- Public disclosure remains minimised as a Relay v0.1 recommendation.
- Legal-name disclosure is not required; voluntary, authorised credential disclosure is not prohibited.
- Legal-identity credentials remain separate from resolution.
- Discovery ranking remains optional and non-authoritative.
- All four non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part preserves resolution privacy and pseudonymity while connecting optional Discovery Services to durable, independently verifiable identity resolution.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 17 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 17 — Discovery Evidence, Identity Display and Direct Sharing

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Discovery-result durability and freshness, impersonation resistance, display-name and fingerprint boundaries, and direct identity-sharing requirements.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-08-340` through `REM-08-356`. Section 61 and later resolver-hint requirements are deferred.

---

# 3. Requirements

---

## REL-RES-145

### Title
Discovery Result

**Level:** Service  
**Normative Keyword:** **MAY**

### Statement

A Discovery Service **MAY** return a discovery result describing a Relay Identity.

### Rationale

Discovery results are permitted without making a particular result schema mandatory.

### Source
- REM-08-340
- `design-notes/08-discovery-and-resolution-model.md`, Section 56

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-146

### Title
Discovery Profile Freshness Qualification

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

Profile information in a discovery result **MAY** be stale or indexed rather than freshly resolved.

### Rationale

Clients must not mistake discovery-index content for current authoritative resolution.

### Source
- REM-08-342
- `design-notes/08-discovery-and-resolution-model.md`, Section 56

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-147

### Title
Durable Discovery Reference

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

A discovery result **MUST** use the Relay Identifier as the durable reference for subsequent resolution.

### Rationale

The Relay Identifier, rather than mutable profile information, anchors authoritative resolution.

### Source
- REM-08-343
- `design-notes/08-discovery-and-resolution-model.md`, Section 56

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-148

### Title
Discovery Impersonation Resistance

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Relay discovery interfaces **SHOULD** reduce impersonation by presenting appropriate identity evidence and risk indicators.

### Rationale

Discovery interfaces should help users assess identity evidence before selection and resolution.

### Source
- REM-08-344
- `design-notes/08-discovery-and-resolution-model.md`, Section 57

### Related Invariants
- CI-08
- AI-06
- AI-10

---

## REL-RES-149

### Title
Display Name Alone Is Insufficient Evidence

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A discovery interface or user **MUST NOT** treat a familiar display name alone as sufficient evidence of identity.

### Rationale

Display names are neither authoritative nor unique, and familiarity alone is vulnerable to impersonation.

### Source
- REM-08-346
- `design-notes/08-discovery-and-resolution-model.md`, Section 57

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-150

### Title
No Display-Name Uniqueness Requirement

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require display names to be unique.

### Rationale

Human-readable names are presentation attributes, not protocol-unique identifiers.

### Source
- REM-08-347
- `design-notes/08-discovery-and-resolution-model.md`, Section 58

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-151

### Title
Similar-Name Disambiguation

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** help users distinguish Relay Identities that have the same or similar display names.

### Rationale

Additional context reduces mistaken selection without imposing display-name uniqueness.

### Source
- REM-08-348
- `design-notes/08-discovery-and-resolution-model.md`, Section 58

### Related Invariants
- CI-08
- AI-10

---

## REL-RES-152

### Title
Relay Identifier Fingerprint Display

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

Applications **MAY** display a short fingerprint derived from the Relay Identifier.

### Rationale

A fingerprint can aid human disambiguation while leaving the Relay Identifier authoritative.

### Source
- REM-08-350
- `design-notes/08-discovery-and-resolution-model.md`, Section 59

### Related Invariants
- CI-02
- AI-10

---

## REL-RES-153

### Title
Fingerprint Display-Only Semantics

**Level:** Constitutional  
**Normative Keyword:** **MUST / MUST NOT**

### Statement

A Relay Identifier fingerprint **MUST** be treated only as a display aid and **MUST NOT** be treated as a separate identifier.

### Rationale

The abbreviated display must not create a competing identifier or authority surface.

### Source
- REM-08-352
- `design-notes/08-discovery-and-resolution-model.md`, Section 59

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-154

### Title
Direct Identity-Sharing Mechanisms

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** be shared through a QR code, NFC, deep link, contact card or signed invitation.

### Rationale

Multiple sharing mechanisms can convey an identity into the same resolution flow.

### Source
- REM-08-353
- `design-notes/08-discovery-and-resolution-model.md`, Section 60

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-155

### Title
Relay Identifier in Shared Artefacts

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A QR code, NFC payload, deep link, contact card or signed invitation used to share a Relay Identity **SHOULD** contain the Relay Identifier.

### Rationale

The durable identifier lets recipients resolve and verify the shared identity.

### Source
- REM-08-354
- `design-notes/08-discovery-and-resolution-model.md`, Section 60

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-156

### Title
Optional Shared-Artefact Metadata

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A shared Relay Identity artefact **MAY** include a current Handle, resolver hint, verification proof or intended action.

### Rationale

Optional context can improve usability while remaining subordinate to verified resolution.

### Source
- REM-08-355
- `design-notes/08-discovery-and-resolution-model.md`, Section 60

### Related Invariants
- CI-02
- CI-08
- AI-01

---

## REL-RES-157

### Title
Resolver-Hint Verification Boundary

**Level:** Security  
**Normative Keyword:** **MAY / MUST NOT**

### Statement

A resolver hint **MAY** be used to improve resolution performance but **MUST NOT** replace independent verification.

### Rationale

A routing optimisation cannot become an authority shortcut.

### Source
- REM-08-356
- `design-notes/08-discovery-and-resolution-model.md`, Section 60

### Related Invariants
- CI-03
- CI-08
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-341`, `345`, `349` and `351` remain illustrative Discovery-result fields, impersonation-resistance controls, name-disambiguation signals and fingerprint presentation. No result schema, control set, display treatment, fingerprint format or shared-artefact encoding is standardised.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-340`–`356` appear in Source fields. Fingerprint semantics and resolver-hint semantics retain their paired permissions and prohibitions; all other normative sources remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-08-340`–`356`.
- Numbering: `REL-RES-145`–`157`, continuous after `REL-RES-144`.
- Discovery profile information retains its stale-or-indexed qualification.
- The Relay Identifier remains the durable reference for subsequent resolution.
- The “alone” qualification remains explicit for familiar display-name evidence.
- Display names remain non-unique.
- Fingerprints remain display aids, not separate identifiers.
- Resolver hints remain performance aids and cannot replace independent verification.
- All four non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part keeps discovery and identity presentation useful without allowing profile data, names, fingerprints or resolver hints to displace authoritative Relay Identifier verification.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 18 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 18 — Resolver Hints, Offline Presentation and Freshness

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines non-authoritative resolver hints, offline identity presentation, resolution freshness, high-risk refresh controls and identity-event notification boundaries.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-08-357` through `REM-08-373`. Section 66 and later resolver-security requirements are deferred.

---

# 3. Requirements

---

## REL-RES-158

### Title
Non-Authoritative Resolver Hint

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Relay URI **MAY** contain a non-authoritative resolver hint.

### Rationale

A hint can improve routing without acquiring identity authority.

### Source
- REM-08-357
- `design-notes/08-discovery-and-resolution-model.md`, Section 61

### Related Invariants
- CI-03
- CI-08
- AI-01

---

## REL-RES-159

### Title
Hinted Resolver First

**Level:** Operational  
**Normative Keyword:** **MAY**

### Statement

A client **MAY** try the resolver identified by a resolver hint before other resolvers.

### Rationale

Trying the hinted resolver first is an optional performance optimisation.

### Source
- REM-08-359
- `design-notes/08-discovery-and-resolution-model.md`, Section 61

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-160

### Title
Hinted Identity Document Verification

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

A client using a resolver hint **MUST** still verify the returned Identity Document.

### Rationale

Hint-selected routing cannot bypass authoritative document verification.

### Source
- REM-08-360
- `design-notes/08-discovery-and-resolution-model.md`, Section 61

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-161

### Title
Offline Signed Identity Presentation

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A user **MAY** present a signed Relay identity package offline.

### Rationale

Offline presentation permits identity exchange when immediate network resolution is unavailable.

### Source
- REM-08-361
- `design-notes/08-discovery-and-resolution-model.md`, Section 62

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-162

### Title
Offline Package Verification

**Level:** Security  
**Normative Keyword:** **MAY**

### Statement

A receiving device **MAY** verify a signed identity package without immediate network access.

### Rationale

Signed evidence can be checked offline while remaining subject to later freshness controls.

### Source
- REM-08-363
- `design-notes/08-discovery-and-resolution-model.md`, Section 62

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-163

### Title
Later Online Refresh Before High-Risk Action

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

A receiving device **SHOULD** refresh an offline identity presentation online before a later high-risk action.

### Rationale

Later online resolution detects changes that an offline package cannot reveal.

### Source
- REM-08-364
- `design-notes/08-discovery-and-resolution-model.md`, Section 62

### Related Invariants
- CI-08
- CI-10
- AI-06

---

## REL-RES-164

### Title
Resolution Freshness Information

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A resolution result **SHOULD** include freshness information.

### Rationale

Freshness metadata helps clients decide when current evidence should be refreshed.

### Source
- REM-08-365
- `design-notes/08-discovery-and-resolution-model.md`, Section 63

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-165

### Title
Risk-Based Refresh Intervals

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

Applications **MAY** use different resolution-refresh intervals based on risk.

### Rationale

The required freshness can vary with the consequence of the intended action.

### Source
- REM-08-367
- `design-notes/08-discovery-and-resolution-model.md`, Section 63

### Related Invariants
- CI-08
- AI-06
- AI-10

---

## REL-RES-166

### Title
Fresh Trusted Resolution Before High-Risk Action

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Before a high-risk action, an application **SHOULD** perform fresh resolution through trusted sources.

### Rationale

High-consequence actions require current authoritative evidence rather than discovery or profile cache state.

### Source
- REM-08-369
- `design-notes/08-discovery-and-resolution-model.md`, Section 64

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-167

### Title
Cached Profile Insufficient for High-Risk Action

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** treat a cached profile result as sufficient resolution for a high-risk action.

### Rationale

Profile caches do not provide the freshness or authority required for high-risk decisions.

### Source
- REM-08-370
- `design-notes/08-discovery-and-resolution-model.md`, Section 64

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-168

### Title
Identity-Event Subscription

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

Applications **MAY** subscribe to Relay Identity events.

### Rationale

Subscriptions can improve responsiveness to identity changes.

### Source
- REM-08-371
- `design-notes/08-discovery-and-resolution-model.md`, Section 65

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-169

### Title
Event Notifications Do Not Replace Verification

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

Identity-event notifications **MUST NOT** replace fresh resolution and verification.

### Rationale

A notification is a prompt to refresh evidence, not authoritative evidence itself.

### Source
- REM-08-373
- `design-notes/08-discovery-and-resolution-model.md`, Section 65

### Related Invariants
- CI-03
- CI-08
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-358`, `362`, `366`, `368` and `372` remain illustrative resolver-hint URI syntax, offline-package contents, freshness fields, high-risk actions and event names. No URI parameter, package schema, freshness schema, exhaustive risk taxonomy or event vocabulary is standardised.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-357`–`373` appear in Source fields. Hint routing and verification, offline verification and later refresh, risk-based freshness, and notification limits remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-08-357`–`373`.
- Numbering: `REL-RES-158`–`169`, continuous after `REL-RES-157`.
- Resolver hints remain expressly non-authoritative.
- Hinted Identity Documents remain subject to verification.
- The “offline,” “later,” “before a later high-risk action” and “based on risk” qualifications remain explicit.
- Fresh trusted resolution remains recommended before high-risk action.
- Cached profile results remain insufficient for high-risk action.
- Event notifications cannot replace fresh resolution and verification.
- All five non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part permits routing and responsiveness optimisations while keeping every high-risk decision anchored in fresh, verified identity evidence.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 19 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 19 — Resolver Security, Transparency and Bulk Resolution

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resolver threat protections and operational transparency, resolver-response provenance, privacy-preserving transparency, portability-safe rate limiting, resolver diversity and bulk-resolution verification.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-08-374` through `REM-08-401`. Section 71 and later blocking requirements are deferred.

---

# 3. Requirements

---

## REL-RES-170

### Title
Resolver Threat Protection

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

A resolver **SHOULD** protect against:

1. forged documents;
2. cache poisoning;
3. replay of old documents;
4. downgrade attacks;
5. malicious redirects;
6. denial-of-service attacks;
7. inconsistent responses;
8. privacy leakage; and
9. Relay Identifier enumeration abuse.

### Rationale

The combined controls define the resolver security envelope without prescribing an implementation.

### Source
- REM-08-374
- REM-08-375
- REM-08-376
- REM-08-377
- REM-08-378
- REM-08-379
- REM-08-380
- REM-08-381
- REM-08-382
- `design-notes/08-discovery-and-resolution-model.md`, Section 66

### Related Invariants
- CI-08
- CI-09
- AI-06

---

## REL-RES-171

### Title
Resolver Operational Publication

**Level:** Service  
**Normative Keyword:** **SHOULD**

### Statement

A resolver **SHOULD** publish:

1. its supported resolution methods;
2. its caching policy;
3. its audit policy;
4. its signing keys;
5. an incident contact; and
6. its availability status.

### Rationale

Published operational information supports interoperability, authentication, accountability and incident response.

### Source
- REM-08-383
- REM-08-384
- REM-08-385
- REM-08-386
- REM-08-387
- REM-08-388
- `design-notes/08-discovery-and-resolution-model.md`, Section 66

### Related Invariants
- CI-08
- AI-01
- AI-06

---

## REL-RES-172

### Title
Signed Resolver Response

**Level:** Security  
**Normative Keyword:** **MAY**

### Statement

A resolver **MAY** sign its response.

### Rationale

A response signature can provide resolver provenance and accountability.

### Source
- REM-08-389
- `design-notes/08-discovery-and-resolution-model.md`, Section 67

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-173

### Title
Resolver-Signature Provenance

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

A valid resolver-response signature **MUST** establish which resolver provided the result.

### Rationale

The signature's proof semantics are limited to resolver provenance.

### Source
- REM-08-390
- `design-notes/08-discovery-and-resolution-model.md`, Section 67

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-174

### Title
Primary Verification of Enclosed Identity Evidence

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

An application **SHOULD** primarily verify the identity evidence enclosed in a resolver response.

### Rationale

Resolver provenance does not replace verification of the authoritative identity evidence.

### Source
- REM-08-391
- `design-notes/08-discovery-and-resolution-model.md`, Section 67

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-175

### Title
Independent-Resolver Transparency

**Level:** Service  
**Normative Keyword:** **MAY**

### Statement

An independent resolver **MAY** publish transparency information.

### Rationale

Independent observations can help detect conflicts and inconsistent resolver behaviour.

### Source
- REM-08-393
- `design-notes/08-discovery-and-resolution-model.md`, Section 68

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-176

### Title
Transparency Privacy Minimisation

**Level:** Privacy  
**Normative Keyword:** **SHOULD NOT**

### Statement

Resolver transparency information **SHOULD NOT** expose private identity details unnecessarily.

### Rationale

Transparency must not create avoidable privacy leakage.

### Source
- REM-08-395
- `design-notes/08-discovery-and-resolution-model.md`, Section 68

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-177

### Title
Public-Resolution Rate Limits

**Level:** Operational  
**Normative Keyword:** **MAY**

### Statement

Public resolution Services **MAY** impose rate limits to prevent abuse.

### Rationale

Rate limiting can protect public infrastructure when it remains compatible with portability.

### Source
- REM-08-396
- `design-notes/08-discovery-and-resolution-model.md`, Section 69

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-178

### Title
Portability-Safe Rate Limiting

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Resolution rate limiting **MUST NOT** make basic identity portability dependent on expensive proprietary access.

### Rationale

Abuse controls cannot become economic or proprietary lock-in.

### Source
- REM-08-397
- `design-notes/08-discovery-and-resolution-model.md`, Section 69

### Related Invariants
- CI-05
- CI-12
- AI-02

---

## REL-RES-179

### Title
Diverse Resolution Paths

**Level:** Ecosystem  
**Normative Keyword:** **SHOULD**

### Statement

The Relay ecosystem **SHOULD** permit local resolvers, multiple public resolvers, Provider-operated resolvers, cached verified documents and direct identity discovery.

### Rationale

Diverse paths reduce central dependency and preserve portable resolution.

### Source
- REM-08-398
- `design-notes/08-discovery-and-resolution-model.md`, Section 69

### Related Invariants
- CI-05
- CI-08
- AI-02

---

## REL-RES-180

### Title
Bulk-Resolution Operations

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A bulk-resolution interface **MAY** support multiple Relay Identifiers, document-version checks, changed-since queries, batched key updates or migration detection.

### Rationale

Bulk operations can serve indexers and large applications without defining a mandatory API shape.

### Source
- REM-08-400
- `design-notes/08-discovery-and-resolution-model.md`, Section 70

### Related Invariants
- CI-08
- CI-12
- AI-01

---

## REL-RES-181

### Title
Bulk Verification Equivalence

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Bulk-resolution interfaces **MUST** preserve the same verification guarantees as individual resolution.

### Rationale

Batching cannot weaken the authority or integrity checks applied to any identity.

### Source
- REM-08-401
- `design-notes/08-discovery-and-resolution-model.md`, Section 70

### Related Invariants
- CI-03
- CI-08
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-392`, `394` and `399` remain illustrative resolver-signature uses, transparency fields and bulk-resolution deployment context. No resolver implementation, signature-use policy, transparency schema, rate-limit value or bulk API shape is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-374`–`401` appear in Source fields. The nine resolver threats and six publication items are consolidated into complete enumerations; all other normative sources remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-08-374`–`401`.
- Numbering: `REL-RES-170`–`181`, continuous after `REL-RES-169`.
- All nine resolver threats remain represented.
- All six resolver publication items remain represented.
- Resolver provenance remains distinct from enclosed identity-evidence verification.
- The “independent” resolver scope and “unnecessarily” privacy qualification remain explicit.
- Rate limiting remains optional but cannot impose expensive proprietary dependency.
- Bulk resolution preserves individual verification guarantees.
- All three non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part combines operational resolver security with transparency and scaling controls while preserving privacy, portability and per-identity verification.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 20 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 20 — Blocking, Moderation and Identity Lifecycle Resolution

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates resolution from blocking and moderation, distinguishes identity validity from Repository suspension, and defines deactivation and termination resolution semantics.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-08-402` through `REM-08-419`. Section 76 and later migration-status requirements are deferred.

---

# 3. Requirements

---

## REL-RES-182

### Title
Resolution of a Blocked Identity

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

An application **MAY** resolve a Relay Identity even when the user has blocked that identity.

### Rationale

Blocking governs interaction and presentation rather than identity existence.

### Source
- REM-08-402
- `design-notes/08-discovery-and-resolution-model.md`, Section 71

### Related Invariants
- CI-01
- AI-10

---

## REL-RES-183

### Title
Resolution and Interaction-Permission Separation

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

Applications **MUST** treat Relay Identity resolution as distinct from interaction permission.

### Rationale

A valid identity can remain resolvable even when interaction is disallowed.

### Source
- REM-08-403
- `design-notes/08-discovery-and-resolution-model.md`, Section 71

### Related Invariants
- CI-01
- CI-03
- AI-10

---

## REL-RES-184

### Title
User-Block Effects

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

A user block **MAY** prevent identity display, event delivery, messages, relationship requests or Repository access.

### Rationale

Applications may enforce interaction controls without changing protocol identity.

### Source
- REM-08-404
- `design-notes/08-discovery-and-resolution-model.md`, Section 71

### Related Invariants
- CI-01
- CI-09
- AI-10

---

## REL-RES-185

### Title
Block Does Not Erase Identifier

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A user block **MUST NOT** be treated as erasing the target Relay Identifier from existence.

### Rationale

Local interaction policy cannot destroy a permanent protocol identifier.

### Source
- REM-08-405
- `design-notes/08-discovery-and-resolution-model.md`, Section 71

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-186

### Title
Application Moderation Refusal

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

An application **MAY** refuse to display or interact with a resolved Relay Identity under the application's moderation policy.

### Rationale

Application policy may control presentation and interaction after valid resolution.

### Source
- REM-08-406
- `design-notes/08-discovery-and-resolution-model.md`, Section 72

### Related Invariants
- CI-01
- AI-10

---

## REL-RES-187

### Title
Moderation and Cryptographic-Failure Distinction

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

An application **SHOULD** distinguish a valid Relay Identity blocked by application policy from an identity that could not be cryptographically resolved.

### Rationale

Users and systems need accurate policy and verification states.

### Source
- REM-08-407
- `design-notes/08-discovery-and-resolution-model.md`, Section 72

### Related Invariants
- CI-03
- CI-08
- AI-10

---

## REL-RES-188

### Title
Moderation Status Is Not Resolution Status

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** treat moderation status as resolution status.

### Rationale

Policy decisions cannot redefine the outcome of cryptographic identity resolution.

### Source
- REM-08-409
- `design-notes/08-discovery-and-resolution-model.md`, Section 72

### Related Invariants
- CI-03
- CI-08
- AI-10

---

## REL-RES-189

### Title
Repository Suspension With Valid Identity

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** suspend a Repository while the Relay Identity remains valid.

### Rationale

Repository availability and identity validity are separate state dimensions.

### Source
- REM-08-410
- `design-notes/08-discovery-and-resolution-model.md`, Section 73

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-190

### Title
Distinct Identity and Repository Suspension States

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

Resolution **MAY** return distinct identity and Repository suspension states.

### Rationale

Separate states prevent operational suspension from being mistaken for identity invalidity.

### Source
- REM-08-411
- `design-notes/08-discovery-and-resolution-model.md`, Section 73

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-191

### Title
Qualified Migration After Suspension

**Level:** Portability  
**Normative Keyword:** **MAY**

### Statement

Where permitted, the controller **MAY** migrate a suspended Repository to another Provider.

### Rationale

The qualified permission preserves migration as a possible remedy without overriding applicable constraints.

### Source
- REM-08-413
- `design-notes/08-discovery-and-resolution-model.md`, Section 73

### Related Invariants
- CI-05
- AI-02

---

## REL-RES-192

### Title
Final Deactivated Identity State

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A deactivated Relay Identity **MAY** publish a final Identity Document state.

### Rationale

A final state can preserve authoritative lifecycle information after deactivation.

### Source
- REM-08-414
- `design-notes/08-discovery-and-resolution-model.md`, Section 74

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-193

### Title
Deactivation-State Indicators

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A final deactivation state **MAY** indicate no active Repository Service, a read-only archival Service, no new application authorisations or optional reactivation authority.

### Rationale

Optional indicators can describe the remaining Services and authority after deactivation.

### Source
- REM-08-415
- `design-notes/08-discovery-and-resolution-model.md`, Section 74

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-194

### Title
Historical References After Deactivation

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

After identity deactivation, external references to the Relay Identifier **MUST** remain valid as historical references.

### Rationale

Deactivation cannot break durable references to the permanent identifier.

### Source
- REM-08-416
- `design-notes/08-discovery-and-resolution-model.md`, Section 74

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-195

### Title
Signed Terminal Resolution Status

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A terminated Relay Identity **SHOULD** resolve to a signed terminal status.

### Rationale

A signed terminal state provides verifiable final lifecycle information.

### Source
- REM-08-417
- `design-notes/08-discovery-and-resolution-model.md`, Section 75

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-196

### Title
Terminated Identifier Never Reassigned

**Level:** Constitutional  
**Normative Keyword:** **MUST NEVER**

### Statement

A terminated Relay Identifier **MUST NEVER** be reassigned.

### Rationale

Absolute non-reassignment preserves identity permanence and historical reference integrity.

### Source
- REM-08-419
- `design-notes/08-discovery-and-resolution-model.md`, Section 75

### Related Invariants
- CI-01
- CI-02
- AI-01

---

# 4. Non-Normative Material Accounting

`REM-08-408`, `412` and `418` remain illustrative moderation text, suspension-state JSON and terminal-status JSON. No block-policy effects, status vocabulary or lifecycle-result schema is standardised.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-402`–`419` appear in Source fields. Blocking, moderation, Repository suspension, deactivation and termination remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-08-402`–`419`.
- Numbering: `REL-RES-182`–`196`, continuous after `REL-RES-181`.
- Blocking and moderation remain distinct from resolution and identifier existence.
- Identity validity remains separate from Repository and moderation status.
- “Where permitted” remains explicit on migration after suspension.
- Deactivation preserves historical reference validity.
- Terminal status remains recommended.
- Identifier reassignment after termination remains absolutely prohibited.
- All three non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part preserves accurate identity resolution across local policy, Provider suspension and terminal lifecycle states without weakening identifier permanence.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 21 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 21 — Migration Resolution, Failover and Resolver Bootstrap

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration cutover resolution, failover authority, resolution without instant global consensus, and replaceable resolver bootstrap.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-08-420` through `REM-08-447`. Section 81 and later registry requirements are deferred.

---

# 3. Requirements

---

## REL-RES-197

### Title
Migration Status Exposure

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

During migration, the Identity Document or resolution result **MAY** expose migration status.

### Rationale

Status can help clients interpret a migration without standardising a fixed vocabulary.

### Source
- REM-08-420
- `design-notes/08-discovery-and-resolution-model.md`, Section 76

### Related Invariants
- CI-05
- AI-02

---

## REL-RES-198

### Title
Avoid High-Risk Long-Running Operations During Uncertain Cutover

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** avoid initiating high-risk, long-running operations during uncertain migration-cutover states.

### Rationale

Uncertain authority and routing during cutover can make long-running high-risk operations unsafe.

### Source
- REM-08-422
- `design-notes/08-discovery-and-resolution-model.md`, Section 76

### Related Invariants
- CI-05
- CI-08
- AI-02
- AI-06

---

## REL-RES-199

### Title
Policy-Governed Reads During Migration

**Level:** Portability  
**Normative Keyword:** **MAY**

### Statement

During migration, read operations **MAY** continue according to the applicable migration policy.

### Rationale

Read continuity remains a policy-qualified permission rather than an unconditional guarantee.

### Source
- REM-08-423
- `design-notes/08-discovery-and-resolution-model.md`, Section 76

### Related Invariants
- CI-05
- AI-02

---

## REL-RES-200

### Title
Source Authority Until Activation

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

During migration, the source Provider **MUST** remain authoritative until destination activation.

### Rationale

The activation boundary prevents ambiguous or premature transfer of authority.

### Source
- REM-08-424
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-03
- CI-05
- AI-02

---

## REL-RES-201

### Title
Destination Test Mode Before Activation

**Level:** Portability  
**Normative Keyword:** **MAY**

### Statement

During migration, the destination Provider **MAY** be available in test mode before activation.

### Rationale

Testing can establish readiness without granting canonical authority.

### Source
- REM-08-425
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-05
- AI-02

---

## REL-RES-202

### Title
Identity Document Migration Metadata

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

During migration, the Identity Document **MAY** include migration metadata.

### Rationale

Optional metadata can support safe client behaviour across cutover.

### Source
- REM-08-426
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-05
- CI-08
- AI-02

---

## REL-RES-203

### Title
Canonical Writes Before Activation

**Level:** Portability  
**Normative Keyword:** **MUST**

### Statement

Before destination activation, applications **MUST** continue using the source Provider for canonical writes.

### Rationale

Canonical writes remain with the currently authoritative Provider until cutover.

### Source
- REM-08-427
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-03
- CI-05
- AI-02

---

## REL-RES-204

### Title
Post-Activation Destination Routing

**Level:** Interoperability  
**Normative Keyword:** **MUST**

### Statement

After destination activation, the new Identity Document **MUST** point to the destination Provider.

### Rationale

The authoritative document must reflect the completed cutover.

### Source
- REM-08-428
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-03
- CI-05
- AI-02

---

## REL-RES-205

### Title
No Premature Destination Writes

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A resolver **MUST NOT** direct writes to the destination Provider before destination activation.

### Rationale

Premature routing would violate the migration authority boundary.

### Source
- REM-08-429
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-03
- CI-05
- AI-02
- AI-06

---

## REL-RES-206

### Title
Read-Only or Emergency Failover Service

**Level:** Resilience  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** define a read-only or emergency failover Service.

### Rationale

An explicitly defined failover can support continuity without automatic authority transfer.

### Source
- REM-08-430
- `design-notes/08-discovery-and-resolution-model.md`, Section 78

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-207

### Title
Failover Service Metadata

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

For a failover Service, the Identity Document **MUST** specify:

1. the Service role;
2. the activation condition;
3. whether the failover Service may accept writes;
4. how activation is authorised; and
5. the freshness of replicated state.

### Rationale

Complete metadata makes failover scope, authority and data freshness verifiable.

### Source
- REM-08-431
- REM-08-432
- REM-08-433
- REM-08-434
- REM-08-435
- `design-notes/08-discovery-and-resolution-model.md`, Section 78

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-208

### Title
No Unauthorised Automatic Canonical Failover

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A backup endpoint **MUST NOT** become canonical automatically without valid authority.

### Rationale

Availability mechanisms cannot create authority.

### Source
- REM-08-436
- `design-notes/08-discovery-and-resolution-model.md`, Section 78

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-209

### Title
No Instant Worldwide Resolver Consensus Requirement

**Level:** Architectural  
**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require every resolver worldwide to agree instantly.

### Rationale

Resolution is designed for verifiable distributed propagation rather than synchronous global consensus.

### Source
- REM-08-437
- `design-notes/08-discovery-and-resolution-model.md`, Section 79

### Related Invariants
- CI-08
- CI-12
- AI-01

---

## REL-RES-210

### Title
Resolution Guarantees Without Global Consensus

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Resolution without global consensus **MUST**:

1. use signed Identity Documents;
2. use verifiable Identity Document update chains;
3. make conflicting resolution state detectable;
4. be authority based; and
5. provide eventual propagation of valid updates.

### Rationale

These guarantees replace instant agreement with verifiable authority, conflict detection and convergence.

### Source
- REM-08-438
- REM-08-439
- REM-08-440
- REM-08-441
- REM-08-442
- `design-notes/08-discovery-and-resolution-model.md`, Section 79

### Related Invariants
- CI-03
- CI-08
- CI-12
- AI-06

---

## REL-RES-211

### Title
Temporary Stale Resolution Results

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Resolution **MAY** temporarily return stale results.

### Rationale

Temporary staleness is compatible with eventual propagation when conflicts and authority remain verifiable.

### Source
- REM-08-443
- `design-notes/08-discovery-and-resolution-model.md`, Section 79

### Related Invariants
- CI-08
- CI-12
- AI-01

---

## REL-RES-212

### Title
No Undetectable Arbitrary Reassignment

**Level:** Security  
**Normative Keyword:** **SHOULD NOT**

### Statement

Relay resolution **SHOULD NOT** permit undetectable arbitrary identity reassignment.

### Rationale

Temporary staleness must not conceal arbitrary changes in identity authority.

### Source
- REM-08-444
- `design-notes/08-discovery-and-resolution-model.md`, Section 79

### Related Invariants
- CI-01
- CI-08
- AI-06

---

## REL-RES-213

### Title
Practical Resolver Replacement

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

An application **SHOULD** allow resolver replacement where practical.

### Rationale

Replaceability reduces persistent dependency while retaining the source qualification.

### Source
- REM-08-446
- `design-notes/08-discovery-and-resolution-model.md`, Section 80

### Related Invariants
- CI-05
- CI-12
- AI-02

---

## REL-RES-214

### Title
No Permanently Mandatory Single Resolver

**Level:** Ecosystem  
**Normative Keyword:** **SHOULD**

### Statement

No single resolver **SHOULD** be permanently mandatory for Relay resolution.

### Rationale

Resolver diversity supports decentralisation and resilience.

### Source
- REM-08-447
- `design-notes/08-discovery-and-resolution-model.md`, Section 80

### Related Invariants
- CI-05
- CI-12
- AI-02

---

# 4. Non-Normative Material Accounting

`REM-08-421` and `445` remain illustrative migration-status labels and resolver-bootstrap methods. No migration-state vocabulary, failover implementation, global-consensus mechanism or bootstrap method is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-420`–`447` appear in Source fields. The five failover metadata requirements and five no-global-consensus guarantees are consolidated into complete enumerations; all migration authority transitions remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-08-420`–`447`.
- Numbering: `REL-RES-197`–`214`, continuous after `REL-RES-196`.
- “According to the applicable migration policy,” “before destination activation” and “where practical” remain explicit.
- Source authority and canonical-write routing remain fixed across activation.
- All five failover metadata items remain represented.
- Backup endpoints cannot become canonical without valid authority.
- All five distributed-resolution guarantees remain represented.
- Resolver bootstrap preserves replacement and diversity.
- Both non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part keeps migration, failover and distributed resolution operationally flexible while fixing their authority and verification boundaries.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 22 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 22 — Resolver Registry, Interoperability and Resolution Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resolver-registry authority boundaries, self-resolution and Provider-neutral interoperability, required-equivalent resolution operations, and the model's resolution invariants.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-08-448` through `REM-08-490`. Section 86 and later compliance scenarios are deferred.

---

# 3. Requirements

---

## REL-RES-215

### Title
Lightweight Resolver Registry

**Level:** Ecosystem  
**Normative Keyword:** **MAY**

### Statement

Relay **MAY** define a lightweight registry of resolver Services.

### Rationale

A directory can support resolver discovery without becoming identity authority.

### Source
- REM-08-448
- `design-notes/08-discovery-and-resolution-model.md`, Section 81

### Related Invariants
- CI-03
- CI-12
- AI-01

---

## REL-RES-216

### Title
Resolver Registry Fields

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A resolver registry **MAY** list a resolver endpoint, operator, supported protocol versions, public keys, jurisdiction, status and policy.

### Rationale

Optional operational metadata can support selection and verification without fixing a schema.

### Source
- REM-08-449
- `design-notes/08-discovery-and-resolution-model.md`, Section 81

### Related Invariants
- CI-08
- CI-12
- AI-01

---

## REL-RES-217

### Title
Registry Does Not Assign Identities

**Level:** Constitutional  
**Normative Keyword:** **SHOULD NOT**

### Statement

A resolver registry **SHOULD NOT** assign Relay Identities.

### Rationale

Directory operation must remain separate from identity creation authority.

### Source
- REM-08-450
- `design-notes/08-discovery-and-resolution-model.md`, Section 81

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-218

### Title
Registry Does Not Decide Document Validity

**Level:** Constitutional  
**Normative Keyword:** **SHOULD NOT**

### Statement

A resolver registry **SHOULD NOT** decide which Identity Document is valid.

### Rationale

Document validity derives from identity authority and verification, not directory listing.

### Source
- REM-08-451
- `design-notes/08-discovery-and-resolution-model.md`, Section 81

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-219

### Title
Registry Directory and Ownership Boundary

**Level:** Constitutional  
**Normative Keyword:** **MUST / MUST NOT**

### Statement

A resolver registry **MUST** operate as a directory of resolver Services and **MUST NOT** operate as a central identity owner.

### Rationale

The registry may aid discovery but cannot centralise identity ownership.

### Source
- REM-08-452
- `design-notes/08-discovery-and-resolution-model.md`, Section 81

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-220

### Title
Self-Published and Self-Resolved Identity Document

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A technically capable Relay Identity **MAY** publish and resolve its own Identity Document.

### Rationale

Self-resolution supports hosting independence.

### Source
- REM-08-453
- `design-notes/08-discovery-and-resolution-model.md`, Section 82

### Related Invariants
- CI-05
- CI-12
- AI-02

---

## REL-RES-221

### Title
Self-Hosting Protocol Equivalence

**Level:** Interoperability  
**Normative Keyword:** **MUST**

### Statement

Self-hosting **MUST** use the same Relay protocol rules as managed hosting.

### Rationale

Hosting choice cannot create a weaker or incompatible protocol profile.

### Source
- REM-08-454
- `design-notes/08-discovery-and-resolution-model.md`, Section 82

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-222

### Title
Self-Hosted Commercial Independence

**Level:** Portability  
**Normative Keyword:** **SHOULD**

### Statement

A self-hosted Relay Identity **SHOULD** remain resolvable through compatible resolvers without approval from a commercial Provider.

### Rationale

Compatible resolution should not depend on commercial permission.

### Source
- REM-08-455
- `design-notes/08-discovery-and-resolution-model.md`, Section 82

### Related Invariants
- CI-05
- CI-12
- AI-02

---

## REL-RES-223

### Title
Compatible Provider Resolution

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A compliant resolver **SHOULD** be able to resolve Relay Identities hosted by any compatible Relay Provider.

### Rationale

Provider neutrality is required for ecosystem interoperability.

### Source
- REM-08-456
- `design-notes/08-discovery-and-resolution-model.md`, Section 83

### Related Invariants
- CI-05
- CI-12
- AI-07

---

## REL-RES-224

### Title
No Provider-Application Resolution Restriction

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** restrict usable resolution results to its own applications.

### Rationale

Resolution cannot become a vertically integrated proprietary privilege.

### Source
- REM-08-457
- `design-notes/08-discovery-and-resolution-model.md`, Section 83

### Related Invariants
- CI-05
- CI-12
- AI-02

---

## REL-RES-225

### Title
Open Documented Resolution Formats

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

Resolution output **SHOULD** use open, documented formats.

### Rationale

Documented formats enable independent compatible implementations.

### Source
- REM-08-458
- `design-notes/08-discovery-and-resolution-model.md`, Section 83

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-226

### Title
Required-Equivalent Resolution Operations

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A compliant implementation **SHOULD** support operations equivalent to:

1. resolving a Relay Identifier;
2. resolving a Handle;
3. verifying a Handle binding;
4. reading the current Identity Document;
5. reading a specified Identity Document version;
6. verifying an Identity Document chain;
7. reading Service Descriptors;
8. reading protocol capabilities;
9. reporting migration status;
10. reporting identity status;
11. refreshing cached resolution;
12. detecting a stale Identity Document;
13. detecting an Identity Document fork;
14. reporting a resolution conflict;
15. resolving a Record URI to the Relay Identity's current Repository; and
16. retrieving a signed migration notice.

### Rationale

Behavioural coverage is required while the exact endpoint design remains deferred.

### Source
- REM-08-459
- REM-08-460
- REM-08-461
- REM-08-462
- REM-08-463
- REM-08-464
- REM-08-465
- REM-08-466
- REM-08-467
- REM-08-468
- REM-08-469
- REM-08-470
- REM-08-471
- REM-08-472
- REM-08-473
- REM-08-474
- `design-notes/08-discovery-and-resolution-model.md`, Section 84

### Related Invariants
- CI-08
- CI-12
- AI-07

---

## REL-RES-227

### Title
Handle Resolution Without Identifier Replacement

**Level:** Constitutional  
**Normative Keyword:** **MUST / MUST NOT**

### Statement

A Handle **MUST** resolve to a Relay Identifier and **MUST NOT** replace the Relay Identifier.

### Rationale

Handles are mutable resolution aids; the Relay Identifier remains the durable identity.

### Source
- REM-08-476
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 1

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-228

### Title
Handle Change Preserves Identifier

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Changing a Handle **MUST NOT** change the Relay Identifier.

### Rationale

Handle mutability cannot break identifier continuity.

### Source
- REM-08-477
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 2

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-229

### Title
Provider Change Preserves Identifier

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Changing a Provider **MUST NOT** change the Relay Identifier.

### Rationale

Provider portability depends on identity continuity.

### Source
- REM-08-478
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 3

### Related Invariants
- CI-01
- CI-05
- AI-02

---

## REL-RES-230

### Title
Service URL Is Not Permanent Identity

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A Service URL **MUST NOT** be treated as the permanent Relay Identity.

### Rationale

Service locations can change while protocol identity persists.

### Source
- REM-08-479
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 4

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-231

### Title
Released Handle Does Not Transfer History

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A released Handle **MUST NOT** transfer historical identity continuity to its next holder.

### Rationale

Handle reassignment cannot transfer the former identity's history.

### Source
- REM-08-480
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 5

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-232

### Title
Independent Replacement-Document Authority

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

The current Provider **MUST NOT** be the only authority capable of publishing a replacement Identity Document.

### Rationale

Identity recovery and portability cannot depend exclusively on the current Provider.

### Source
- REM-08-481
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 6

### Related Invariants
- CI-03
- CI-05
- AI-02

---

## REL-RES-233

### Title
Independently Verifiable Resolver Response

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

A resolver response **MUST** be independently verifiable.

### Rationale

Resolver trust cannot replace evidence verification.

### Source
- REM-08-482
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 7

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-234

### Title
Search Ranking Does Not Determine Authority

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Search ranking **MUST NOT** determine identity authority.

### Rationale

Discovery prominence cannot create identity authority.

### Source
- REM-08-483
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 8

### Related Invariants
- CI-03
- CI-08
- AI-01

---

## REL-RES-235

### Title
Read-Only Mirror Canonical-Writer Invariant

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A read-only mirror **MUST NOT** be presented as the canonical write Provider.

### Rationale

Replica availability cannot confer write authority.

### Source
- REM-08-484
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 9

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-236

### Title
Migration Redirect Authority Verification

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A migration redirect **MUST NOT** be followed without verifying identity authority.

### Rationale

Redirects cannot bypass migration authority checks.

### Source
- REM-08-485
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 10

### Related Invariants
- CI-03
- CI-05
- AI-02
- AI-06

---

## REL-RES-237

### Title
Detectable Current-Document Conflict

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Conflicting current Identity Documents **MUST** produce a detectable resolution conflict.

### Rationale

Conflicts cannot be silently accepted as a single authoritative state.

### Source
- REM-08-486
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 11

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-238

### Title
Repository Unavailability Does Not Negate Identity

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Temporary Repository unavailability **MUST NOT** be treated as implying that the Relay Identity does not exist.

### Rationale

Operational availability remains distinct from identity existence.

### Source
- REM-08-487
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 12

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-239

### Title
Pseudonymous Relay Identity

**Level:** Constitutional  
**Normative Keyword:** **MAY**

### Statement

A valid Relay Identity **MAY** be pseudonymous.

### Rationale

Protocol identity validity does not depend on disclosure of real-world identity.

### Source
- REM-08-488
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 13

### Related Invariants
- CI-01
- CI-04
- AI-05

---

## REL-RES-240

### Title
Moderation and Blocking Are Not Resolution Failure

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Moderation or blocking decisions **MUST NOT** be represented as cryptographic resolution failure.

### Rationale

Policy status and cryptographic resolution status remain distinct.

### Source
- REM-08-489
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 14

### Related Invariants
- CI-03
- CI-08
- AI-10

---

## REL-RES-241

### Title
Terminated Identifier Non-Reassignment Invariant

**Level:** Constitutional  
**Normative Keyword:** **MUST NEVER**

### Statement

A terminated Relay Identifier **MUST NEVER** be assigned to another identity.

### Rationale

The invariant restates the absolute non-reassignment rule for terminated identifiers.

### Source
- REM-08-490
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 15

### Related Invariants
- CI-01
- CI-02
- AI-01

---

# 4. Unresolved and Provisional Material Accounting

`REM-08-475` remains **Open Question / Deferred Design**: the exact endpoint design for the required-equivalent operations is not defined. No endpoint path, transport binding, request schema or response schema is invented.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-08-448`–`490` appears in Source fields, except the explicitly deferred `REM-08-475`, which remains recorded above. All sixteen equivalent operations are consolidated into one complete enumeration; all fifteen invariants remain individually catalogued.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-08-448`–`490`.
- Numbering: `REL-RES-215`–`241`, continuous after `REL-RES-214`.
- Registry directory functions remain separate from identity authority.
- Self-hosting uses the same protocol rules as managed hosting.
- Commercial-Provider independence remains qualified to compatible resolvers.
- All sixteen required-equivalent operations remain represented.
- Exact endpoint design remains explicitly deferred.
- All fifteen invariants retain their source force.
- No endpoint design is invented.

---

# Editorial Review Notes

This part completes the model's resolver interoperability surface while preserving directory, hosting and endpoint-design boundaries and every stated resolution invariant.

This part is ready for founder review and later catalogue assembly.

---

<!-- Part 23 -->

# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 23 — Compliance Scenario, Open Questions and Provisional v0.1 Decisions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This final part records the Discovery and Resolution compliance scenario, preserves the model's unresolved founder questions, accounts for every provisional Relay v0.1 decision without assigning ordinary catalogue identifiers to non-modal assumptions, and states the core principle.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 86–89 and `REM-08-491` through `REM-08-536`, completing the verified REM-08 range.

---

# 3. Requirements

---

## REL-RES-242

### Title
Basic Discovery and Resolution Compliance Scenario

**Level:** Conformance  
**Normative Keyword:** **SHOULD**

### Statement

A basic Discovery and Resolution implementation **SHOULD** pass the Section 86 compliance scenario by demonstrating:

1. a Handle binding confirmed by both the Handle authority and Identity Document;
2. Handle resolution to the Relay Identifier followed by retrieval and verification of the current Identity Document;
3. Record URI resolution through the current Repository Service followed by Record retrieval;
4. a migration Identity Document retaining the existing Relay Identifier;
5. the migration Identity Document referencing its predecessor;
6. the migration Identity Document pointing Repository and authorisation Services to the destination Provider;
7. the migration Identity Document being signed by valid identity authority;
8. a stale application cache being corrected through a signed migration notice, Identity Document refresh, destination-Provider verification and cache update;
9. a preferred-Handle change that does not change the Relay Identifier;
10. existing relationships and Record URIs continuing to reference the unchanged Relay Identifier after the Handle change;
11. Handle reassignment not transferring historical Records, relationships or identity continuity to the new holder;
12. recovery from Provider failure through independent recovery authority publishing a replacement Identity Document;
13. resolver verification of the recovery chain before returning the recovery Provider as current; and
14. completion without creating a new Relay Identity or permanently depending on a former Provider.

### Rationale

The scenario tests end-to-end continuity, authority, migration, Handle and recovery behaviour without standardising its illustrative fixtures.

### Source
- REM-08-491
- REM-08-493
- REM-08-494
- REM-08-495
- REM-08-496
- REM-08-497
- REM-08-498
- REM-08-499
- REM-08-500
- REM-08-501
- REM-08-502
- REM-08-503
- REM-08-504
- REM-08-505
- REM-08-506
- `design-notes/08-discovery-and-resolution-model.md`, Section 86

### Related Invariants
- CI-01
- CI-02
- CI-03
- CI-05
- CI-08
- AI-02
- AI-06

---

## REL-RES-243

### Title
Provisional Hybrid First Implementation

**Level:** Provisional  
**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1 Decision:** the first implementation **MAY** use a hybrid of domain verification, signed document chains and replicated resolver nodes.

### Rationale

The source explicitly permits a hybrid first implementation without selecting a final resolver-network architecture.

### Source
- REM-08-535
- `design-notes/08-discovery-and-resolution-model.md`, Section 88

### Related Invariants
- CI-08
- CI-12
- AI-07

---

## REL-RES-244

### Title
Core Discovery and Resolution Principle

**Level:** Constitutional  
**Normative Keyword:** **MUST / MUST NOT**

### Statement

Relay **MUST** resolve a permanent Relay Identity to its current Services and **MUST NOT** mistake the identity's current name, server or application for the identity itself.

### Rationale

The core rule separates permanent identity from every mutable discovery or hosting surface.

### Source
- REM-08-536
- `design-notes/08-discovery-and-resolution-model.md`, Section 89

### Related Invariants
- CI-01
- CI-02
- CI-03
- CI-05
- AI-01
- AI-02

---

# 4. Non-Normative, Unresolved and Provisional Accounting

## 4.1 Non-normative fixture

`REM-08-492` remains a non-normative test fixture; its named actors, Providers, identifiers, Handles and Record URI do not standardise literal values.

## 4.2 Open questions

The following remain **Open Questions** and are not resolved editorially:

- `REM-08-507`: Relay Identifier method.
- `REM-08-508`: authoritative Identity Document publication.
- `REM-08-509`: resolver-network architecture.
- `REM-08-510`: usable Provider-independent Root Authority custody.
- `REM-08-511`: standard Handle format.
- `REM-08-512`: released-Handle expiration or quarantine.
- `REM-08-513`: Handle-reassignment warning duration.
- `REM-08-514`: competing-chain resolution algorithm.
- `REM-08-515`: public-versus-authorised Service-detail disclosure.
- `REM-08-516`: recovery publication under multi-channel failure.
- `REM-08-517`: independent transparency-log use.
- `REM-08-518`: offline evidence and trust duration.

## 4.3 Provisional v0.1 decisions

The following non-modal assumptions remain explicitly **Provisional v0.1 Decisions** and generate no ordinary `REL-RES` identifier:

- `REM-08-519`: every identity has one permanent, non-semantic Relay Identifier.
- `REM-08-520`: Handles are optional, human-readable and replaceable.
- `REM-08-521`: domain-based Handles are supported.
- `REM-08-522`: Provider-issued Handles are allowed but treated as less portable.
- `REM-08-523`: Handle verification is bidirectional.
- `REM-08-524`: the Identity Document is signed and versioned.
- `REM-08-525`: each Identity Document references its predecessor.
- `REM-08-526`: Service locations are discovered through the current Identity Document.
- `REM-08-527`: applications store Relay Identifiers rather than permanent Provider URLs.
- `REM-08-528`: resolvers return independently verifiable documents.
- `REM-08-529`: multiple compatible resolver Services may exist.
- `REM-08-530`: the active Provider is not the sole identity-update authority.
- `REM-08-531`: migration notices are signed but not independently authoritative.
- `REM-08-532`: conflicting Identity Documents create a visible resolution-conflict state.
- `REM-08-533`: Record URI resolution first resolves the current Repository Service.
- `REM-08-534`: search and discovery remain separate from cryptographic resolution.

`REL-RES-243` preserves the sole explicit modal Section 88 decision, `REM-08-535`, with both its provisional status and `MAY` strength.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-08-491`–`536` appears in Source fields. The non-normative fixture, twelve open questions and sixteen non-modal provisional assumptions remain individually accounted for outside ordinary catalogue numbering. The fourteen scenario behaviours and objective are consolidated under their common SHOULD-level compliance test without changing their force.

---

# 6. Editorial QA

- Coverage: Sections 86–89; `REM-08-491`–`536`.
- Complete EA coverage: Sections 1–89; `REM-08-001`–`536`.
- Numbering: `REL-RES-242`–`244`, continuous after `REL-RES-241`.
- All fourteen scenario behaviours and its implementation objective remain represented.
- The illustrative scenario fixture remains non-normative.
- All twelve open questions remain unresolved.
- All seventeen v0.1 decisions remain explicitly provisional.
- Sixteen non-modal provisional assumptions remain unnumbered.
- The hybrid implementation retains its explicit MAY strength and provisional marker.
- The core principle retains both mandatory resolution and prohibition language.

---

# Editorial Review Notes

This part completes the Discovery and Resolution requirements catalogue without resolving founder questions or converting non-modal provisional v0.1 assumptions into ordinary protocol requirements.

The complete catalogue is ready for independent EA-05-08 review.
