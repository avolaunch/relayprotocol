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
