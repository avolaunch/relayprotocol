# REM-13 Part 1 — Application and Client Compliance Requirement Extraction Matrix (Sections 1–5)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 1–5 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part begins the REM-13 sequence.

---

## Extraction scope

This part covers Relay-compatible Application or Client definition, anti-lock-in purpose, Application and Client role boundaries, installations and installation distinction.

Requirement identifiers begin at `REM-13-001`.

---

## REM-13-001 — Relay-compatible Application or Client definition

**Source**  
Section 1 defines a Relay-compatible Application or Client.

**Requirement**  
A Relay-compatible Application or Client **MUST** be treated as software that interacts with Relay Identities, Repositories, Records, Relationships, Permissions or Events while preserving the user's ability to replace that software without losing canonical digital continuity.

**Classification**  
Application compliance; Client compliance; definition; replaceability; canonical digital continuity.

---

## REM-13-002 — Application and Client examples are non-normative

**Source**  
Section 1 lists software forms that Applications and Clients may take.

**Requirement**  
**Non-normative Examples:** Applications and Clients may include web, mobile or desktop applications, browser extensions, command-line tools, AI assistants, automation agents, background services, import and export tools, collaborative editors, feed readers or publishing clients.

**Classification**  
Non-normative; Application forms; Client forms; illustrative software.

---

## REM-13-003 — Differentiated Application experiences

**Source**  
Section 1 permits powerful, proprietary and differentiated Application experiences.

**Requirement**  
A Relay-compatible Application **MAY** create powerful, proprietary and highly differentiated experiences.

**Classification**  
Application experience; proprietary differentiation; permission.

---

## REM-13-004 — No Application-only digital continuity

**Source**  
Section 1 prohibits an Application from becoming the only place where user continuity remains operational.

**Requirement**  
A Relay-compatible Application **MUST NOT** make itself the only place where the user's identity, Records, Relationships or authority remain operational.

**Classification**  
Application replaceability; continuity; anti-lock-in; prohibition.

---

## REM-13-005 — Experience without ownership principle

**Source**  
Section 1 states the central Application requirement: “Applications create experiences, not ownership.”

**Requirement**  
Applications **MUST** create experiences without acquiring ownership merely through providing those experiences.

**Classification**  
Core Application principle; experience layer; ownership boundary.

---

## REM-13-006 — Application and Client Compliance Model scope

**Source**  
Section 2 lists the interactions for which the Compliance Model defines minimum obligations.

**Requirement**  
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

**Classification**  
Compliance Model; minimum obligations; interaction scope.

---

## REM-13-007 — Prevention of application-level lock-in

**Source**  
Section 2 states that the model exists to prevent application-level lock-in.

**Requirement**  
Application and Client compliance obligations **MUST** prevent application-level lock-in.

**Classification**  
Compliance purpose; application-level lock-in; mandatory outcome.

---

## REM-13-008 — Application lock-in failure modes

**Source**  
Section 2 lists ways an Application can trap a user even when a Provider is replaceable.

**Requirement**  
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

**Classification**  
Application lock-in; prohibited outcomes; portability failure modes.

---

## REM-13-009 — API connectivity is insufficient for compatibility

**Source**  
Section 2 states that Relay compatibility requires more than connecting to a Relay API.

**Requirement**  
Relay compatibility **MUST NOT** be established merely by connecting to a Relay API.

**Classification**  
Compatibility claim; API connectivity; insufficiency.

---

## REM-13-010 — Required state distinctions

**Source**  
Section 2 lists state categories that an Application must distinguish.

**Requirement**  
A Relay-compatible Application **MUST** distinguish between:

1. canonical user-owned state;
2. portable Application extensions;
3. derived Application outputs;
4. temporary local state; and
5. interface-specific behaviour.

**Classification**  
Application state; classification; canonicality; portability.

---

## REM-13-011 — Relay Application definition

**Source**  
Section 3 defines a Relay Application.

**Requirement**  
A Relay Application **MUST** be treated as software identified by an Application Identity and described by an Application Manifest.

**Classification**  
Relay Application; definition; Application Identity; Application Manifest.

---

## REM-13-012 — Application capabilities

**Source**  
Section 3 lists actions an Application may perform.

**Requirement**  
A Relay Application **MAY**:

1. request Permission Grants;
2. retrieve authorised Records;
3. submit Repository operations;
4. create derived views;
5. maintain caches;
6. subscribe to authorised Events;
7. invoke delegated services; and
8. provide user interfaces.

**Classification**  
Relay Application; capabilities; permission; authority qualification.

---

## REM-13-013 — Application non-equivalence boundaries

**Source**  
Section 3 lists entities and authorities that an Application is not.

**Requirement**  
A Relay Application **MUST NOT** be treated as:

1. the Relay Identity;
2. the canonical Repository;
3. the owner of Records created through it;
4. the permanent owner of Relationships created through it; or
5. the authority that defines whether another Application may access compatible Records.

**Classification**  
Relay Application; role boundary; ownership; access authority; prohibition.

---

## REM-13-014 — Relay Client definition

**Source**  
Section 4 defines a Relay Client.

**Requirement**  
A Relay Client **MUST** be treated as an Application or Application component used directly or indirectly to interact with Relay services.

**Classification**  
Relay Client; definition; Relay services.

---

## REM-13-015 — Client examples are non-normative

**Source**  
Section 4 lists examples of Relay Clients.

**Requirement**  
**Non-normative Examples:** a Relay Client may be a mobile application, desktop editor, website, terminal client, local-first workspace, embedded-device interface or background synchronisation agent.

**Classification**  
Non-normative; Relay Client; illustrative implementations.

---

## REM-13-016 — Application and Client overlap

**Source**  
Section 4 states that the terms Application and Client may overlap.

**Requirement**  
The terms Application and Client **MAY** overlap.

**Classification**  
Terminology; Application; Client; overlap; permission.

---

## REM-13-017 — Application and Client distinction

**Source**  
Section 4 defines the distinction used by the model.

**Requirement**  
The Application and Client Compliance Model **MUST** use **Application** for the registered software actor and **Client** for a particular implementation, interface or installation.

**Classification**  
Terminology; registered actor; implementation; interface; installation.

---

## REM-13-018 — Multiple installations

**Source**  
Section 5 states that one Application may have multiple installations.

**Requirement**  
One Application **MAY** have multiple installations.

**Classification**  
Application installation; multiplicity; permission.

---

## REM-13-019 — Installation example is non-normative

**Source**  
Section 5 provides an illustrative Application and installation set.

**Requirement**  
**Non-normative Example:** an Application such as a writing client may have a web-browser session, desktop application, mobile phone and background publishing worker as installations.

**Classification**  
Non-normative; Application installation; illustrative deployment.

---

## REM-13-020 — Installation-specific state

**Source**  
Section 5 lists state that each installation may hold independently.

**Requirement**  
Each Application installation **MAY** have its own:

1. device credential;
2. session;
3. local cache;
4. Event cursor;
5. revocation state; and
6. security risk.

**Classification**  
Application installation; installation state; permission.

---

## REM-13-021 — Application Identity and installation distinction

**Source**  
Section 5 recommends distinguishing the Application Identity from individual installations where technically relevant.

**Requirement**  
A compliant Application **SHOULD** distinguish the Application Identity from individual installations where technically relevant.

**Classification**  
Application Identity; installation; recommended distinction; technical relevance.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 1–5; Section 6 and later compliance-profile requirements are excluded.
- Software-form, Client and installation examples remain non-normative.
- No Application Identity syntax, Manifest format, installation identifier or deployment topology is selected.

## Numbering verification

- Current range: `REM-13-001` through `REM-13-021`.
- Twenty-one identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All ten model interactions, nine lock-in failure modes, five state distinctions, eight Application capabilities, five Application boundaries and six installation-state categories remain represented.
- Application and Client definitions remain distinct while permitted overlap is preserved.

## Normative-language verification

- Software replaceability remains inseparable from canonical digital continuity.
- Proprietary and differentiated experiences remain permitted without creating ownership.
- API connectivity alone does not establish Relay compatibility.
- Application capabilities remain qualified by authorisation and delegation.
- Installation distinction retains SHOULD strength and the “where technically relevant” qualification.

## Non-normative verification

- Application forms, Client forms and installation examples generate no mandatory product category, interface, device or deployment arrangement.

## Editorial verification

- Application Identity remains distinct from individual installations.
- Applications do not become Relay Identities, canonical Repositories or owners of user-controlled Records and Relationships.
- The anti-lock-in purpose preserves hidden Relationship state, derived profiles and collaborative history alongside Records and synchronisation.
