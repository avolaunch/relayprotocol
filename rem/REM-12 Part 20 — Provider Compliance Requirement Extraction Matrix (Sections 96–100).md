# REM-12 Part 20 — Provider Compliance Requirement Extraction Matrix (Sections 96–100)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 96–100 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-203`.

---

## Extraction scope

This part covers connected-service, export, migration and suspension interfaces, plus required Full Relay Provider operations and specialised-profile limitation.

Requirement identifiers continue at `REM-12-204`.

---

## REM-12-204 — Connected-service dashboard content

**Source**  
Section 96 lists information a Full Relay Provider should offer through a user-accessible view.

**Requirement**  
A Full Relay Provider **SHOULD** offer a user-accessible view of:

1. the Relay Identifier;
2. current handles;
3. current Provider services;
4. connected Applications;
5. Permission Grants;
6. Event subscriptions;
7. recovery authorities;
8. backups;
9. Mirrors;
10. exports;
11. migration status; and
12. recent high-authority activity.

**Classification**  
User-experience compliance; connected-service dashboard; user-accessible view; recommendation.

---

## REM-12-205 — Export-interface disclosure

**Source**  
Section 97 lists information the export interface should state.

**Requirement**  
A Provider export interface **SHOULD** state:

1. export scope;
2. included Records;
3. included Blobs;
4. the Repository Head;
5. encryption status;
6. the verification method; and
7. whether the export is complete.

**Classification**  
User-experience compliance; export interface; disclosure; recommendation.

---

## REM-12-206 — Migration-interface disclosure

**Source**  
Section 98 lists information the migration interface should show.

**Requirement**  
A Provider migration interface **SHOULD** show:

1. the source and destination;
2. compatibility;
3. unsupported Records;
4. data size;
5. private-data handling;
6. expected service interruption;
7. Application continuity;
8. the residual source-data policy; and
9. the activation step.

**Classification**  
User-experience compliance; migration interface; disclosure; recommendation.

---

## REM-12-207 — Suspension-interface disclosure

**Source**  
Section 99 lists information the Provider should state where a service is suspended.

**Requirement**  
Where a service is suspended, a Provider **SHOULD** state:

1. which service is suspended;
2. whether the Identity remains active;
3. whether export is available;
4. whether migration is available;
5. whether appeal is available; and
6. whether legal restrictions apply.

**Classification**  
User-experience compliance; suspension interface; disclosure; recommendation.

---

## REM-12-208 — Full Relay Provider required operations

**Source**  
Section 100 lists operations equivalent to which a compliant Full Relay Provider must provide support.

**Requirement**  
A compliant Full Relay Provider **MUST** support operations equivalent to:

1. create Relay Identity;
2. publish Identity Document;
3. read Identity Document;
4. update service descriptors;
5. create Repository;
6. read Repository Head;
7. submit authorised Commit;
8. verify Commit;
9. read Record;
10. create Record;
11. update Record;
12. delete Record;
13. preserve unknown Record;
14. upload Blob;
15. retrieve Blob;
16. issue Permission Grant;
17. issue short-lived access token;
18. revoke Permission Grant;
19. list connected Applications;
20. create Event subscription;
21. read Events after cursor;
22. report Event gap;
23. create complete export;
24. verify export;
25. initiate migration;
26. transfer Repository;
27. transfer Blobs;
28. synchronise final Commits;
29. activate destination;
30. deactivate source writes;
31. publish migration notice;
32. produce Migration Receipt;
33. create recovery export;
34. restore recovery export;
35. report service status; and
36. publish Provider Manifest.

**Classification**  
Operational compliance; Full Relay Provider; required operation set.

---

## REM-12-209 — Specialised-profile operation limitation

**Source**  
Section 100 states that a specialised Provider profile is responsible only for operations relevant to that profile.

**Requirement**  
A specialised Provider profile **MUST** be responsible only for operations relevant to that profile.

**Classification**  
Operational compliance; specialised Provider; profile scope; limitation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 96–100; Section 101 and later Provider invariants are excluded.
- No dashboard layout, interface technology, operation name, API route, payload, transport or profile definition is selected.
- Interface content retains source-level **SHOULD** strength.
- Full Relay Provider operation coverage remains expressed as equivalence rather than prescribing literal operation names.

## Numbering verification

- Previous endpoint: `REM-12-203`.
- Current range: `REM-12-204` through `REM-12-209`.
- Six identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All dashboard, export, migration, suspension and operation controls remain represented.
- Full Relay Provider breadth remains separate from specialised-profile responsibility.

## Normative-language verification

- Connected-service views retain the complete source-listed visibility set.
- Export, migration and suspension interfaces retain transparent status and scope information.
- Full Relay Providers support operations equivalent to the complete source list.
- Specialised Providers remain responsible only for profile-relevant operations.
- No interface recommendation has been strengthened into a mandatory requirement.

## Non-normative verification

- No illustrative interface layout, operation workflow or API design has been introduced.
- Source operation labels remain equivalence targets rather than prescribed wire-level names.

## Editorial verification

- Full Relay Provider, Relay Identifier, Provider, Application, Permission Grant, Event, Mirror, Record, Blob, Repository Head, Commit, Migration Receipt and Provider Manifest terminology follows established capitalisation.
- “User-accessible,” “equivalent to,” “specialised,” and “relevant to that profile” qualifications remain intact.
- No unsupported API, UI or cross-profile operation mandate has been added.
