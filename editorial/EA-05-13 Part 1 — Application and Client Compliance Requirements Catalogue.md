# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 1 — Application and Client Foundations, Roles and Installations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Relay-compatible Application and Client foundations, anti-lock-in purpose, role boundaries, installation multiplicity and installation-specific state.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 1–5 and `REM-13-001–021`. Section 6 and later Application compliance-profile requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-001

### Title

Relay-compatible Application or Client definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay-compatible Application or Client **MUST** be treated as software that interacts with Relay Identities, Repositories, Records, Relationships, Permissions or Events while preserving the user's ability to replace that software without losing canonical digital continuity.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-001
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-002

### Title

Differentiated Application experiences

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A Relay-compatible Application **MAY** create powerful, proprietary and highly differentiated experiences.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-003
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-003

### Title

No Application-only digital continuity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay-compatible Application **MUST NOT** make itself the only place where the user's identity, Records, Relationships or authority remain operational.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-004
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-004

### Title

Experience without ownership principle

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** create experiences without acquiring ownership merely through providing those experiences.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-005
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-005

### Title

Application and Client Compliance Model scope

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Application and Client Compliance Model **MUST** define minimum obligations for software that:

1. requests access to a Relay Identity;
2. reads Relay Records;
3. creates or updates Records;
4. renders canonical content;
5. stores local Application state;
6. creates derived data;
7. synchronises Repository state;
8. invokes AI or automation services;
9. handles unknown Schemas; or
10. loses or has its Permission revoked.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-006
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-006

### Title

Prevention of application-level lock-in

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Application and Client compliance obligations **MUST** prevent application-level lock-in.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-007
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-007

### Title

Application lock-in failure modes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Application and Client compliance obligations **MUST** prevent user dependency through:

1. proprietary internal Records;
2. hidden Relationship state;
3. incomplete Relay synchronisation;
4. undocumented extensions;
5. local-only revisions;
6. non-portable formatting;
7. Application-owned identifiers;
8. undisclosed derived profiles; or
9. inaccessible collaborative history.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-008
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-008

### Title

API connectivity is insufficient for compatibility

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Relay compatibility **MUST NOT** be established merely by connecting to a Relay API.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-009
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-009

### Title

Required state distinctions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay-compatible Application **MUST** distinguish between:

1. canonical user-owned state;
2. portable Application extensions;
3. derived Application outputs;
4. temporary local state; and
5. interface-specific behaviour.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-010
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-010

### Title

Relay Application definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Application **MUST** be treated as software identified by an Application Identity and described by an Application Manifest.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-011
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-011

### Title

Application capabilities

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A Relay Application **MAY**:

1. request Permission Grants;
2. retrieve authorised Records;
3. submit Repository operations;
4. create derived views;
5. maintain caches;
6. subscribe to authorised Events;
7. invoke delegated services; and
8. provide user interfaces.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-012
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-012

### Title

Application non-equivalence boundaries

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Application **MUST NOT** be treated as:

1. the Relay Identity;
2. the canonical Repository;
3. the owner of Records created through it;
4. the permanent owner of Relationships created through it; or
5. the authority that defines whether another Application may access compatible Records.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-013
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-013

### Title

Relay Client definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Client **MUST** be treated as an Application or Application component used directly or indirectly to interact with Relay services.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-014
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-014

### Title

Application and Client overlap

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The terms Application and Client **MAY** overlap.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-016
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-015

### Title

Application and Client distinction

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Application and Client Compliance Model **MUST** use **Application** for the registered software actor and **Client** for a particular implementation, interface or installation.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-017
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-016

### Title

Multiple installations

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

One Application **MAY** have multiple installations.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-018
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-017

### Title

Installation-specific state

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Each Application installation **MAY** have its own:

1. device credential;
2. session;
3. local cache;
4. Event cursor;
5. revocation state; and
6. security risk.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-020
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

## REL-CLI-018

### Title

Application Identity and installation distinction

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A compliant Application **SHOULD** distinguish the Application Identity from individual installations where technically relevant.

### Rationale

This requirement preserves replaceable Application experiences while maintaining canonical user continuity, explicit authority and clear Application, Client and installation boundaries.

### Source

- REM-13-021
- `design-notes/13-application-and-client-compliance-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-002`: Application and Client software-form examples remain non-normative.
- `REM-13-015`: Client implementation examples remain non-normative.
- `REM-13-019`: The illustrative writing-client installation set remains non-normative.

No product category, interface, device, installation topology or deployment arrangement is selected by these examples.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-001–021` appears in a Source field. All three non-normative entries remain explicitly accounted for. All ten compliance-model interactions, nine lock-in failure modes, five state distinctions, eight Application capabilities, five Application boundaries and six installation-state categories remain represented.

---

# 6. Editorial QA

- Coverage: Sections 1–5; `REM-13-001–021`.
- Numbering: `REL-CLI-001–018`.
- Normative entries: 18; non-normative entries: 3.
- Application replaceability remains inseparable from canonical digital continuity.
- Proprietary experiences remain permitted without creating ownership.
- Application and Client roles remain distinct while permitted overlap is preserved.
- Installation distinction retains SHOULD strength and its technical-relevance qualification.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 1 establishes Application and Client scope without converting illustrative software forms, Clients or installations into protocol requirements.

This part is ready for founder review and later canonical assembly.
