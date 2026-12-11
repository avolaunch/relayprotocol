# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 20 — User Interfaces and Required Provider Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates user interfaces and required provider operations from the verified Provider Compliance extraction.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 96–100 and `REM-12-204–209`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-200

### Title

Connected-service dashboard content

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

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

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-204
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-201

### Title

Export-interface disclosure

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Provider export interface **SHOULD** state:

1. export scope;
2. included Records;
3. included Blobs;
4. the Repository Head;
5. encryption status;
6. the verification method; and
7. whether the export is complete.

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-205
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-202

### Title

Migration-interface disclosure

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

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

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-206
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-203

### Title

Suspension-interface disclosure

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Where a service is suspended, a Provider **SHOULD** state:

1. which service is suspended;
2. whether the Identity remains active;
3. whether export is available;
4. whether migration is available;
5. whether appeal is available; and
6. whether legal restrictions apply.

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-207
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-204

### Title

Full Relay Provider required operations

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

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

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-208
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-205

### Title

Specialised-profile operation limitation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A specialised Provider profile **MUST** be responsible only for operations relevant to that profile.

### Rationale

This requirement preserves transparent user-facing status and complete, profile-appropriate Provider operational capability.

### Source

- REM-12-209
- `design-notes/12-provider-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

Source operation labels remain equivalence targets rather than prescribed API or wire-level operation names.

No illustrative actor, Identifier, implementation, operation name or test fixture becomes normative.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-204–209` appears in a Source field. Source qualifications and complete lists remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 96–100; `REM-12-204–209`.
- Numbering: `REL-PRV-200–205`.
- Normative entries: 6.
- Normative keyword strength remains source-faithful.
- Non-normative scenarios and examples remain outside catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 20 consolidates its source block without importing later sections or resolving open questions.

This part is ready for founder review and later canonical assembly.
