# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 3 — Blob, Mirror, Backup, Migration and Application Roles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Blob Storage Provider, Mirror, Backup Provider, Migration Service and Relay Application roles.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 11–15 and `REM-11-054–080`. Section 16 and later Application Controller requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-051

### Title

Blob Storage Provider definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Blob Storage Provider **MUST** be treated as a service that stores binary content referenced by Relay Records.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-054
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-052

### Title

Blob Storage Provider capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Blob Storage Provider **MAY**:

1. store Blobs;
2. serve Blobs;
3. replicate Blobs;
4. scan for malware;
5. enforce storage limits;
6. support content-addressed retrieval; and
7. transfer Blobs during migration.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-056
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-053

### Title

Blob Storage Provider limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Blob Storage Provider **MUST NOT**:

1. redefine Blob Identifiers;
2. claim Record ownership through storage;
3. change Blob contents without changing integrity references;
4. make Provider URLs permanent Blob identities; or
5. prevent migration through Provider-only encryption.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-057
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-054

### Title

Blob storage authority boundary

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Blob storage **MUST NOT** by itself establish authorship, rights ownership or factual provenance.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-058
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-055

### Title

Mirror definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Mirror **MUST** be treated as a non-canonical copy of a Repository or selected public Records.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-059
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-056

### Title

Mirror availability benefits

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Mirror **MAY** improve availability, geographic performance, resilience, censorship resistance or archival access.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-060
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-057

### Title

Mirror capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Mirror **MAY**:

1. synchronise canonical Commits;
2. serve read-only Records;
3. expose its mirrored Repository Head;
4. provide availability during source disruption; and
5. participate in verification.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-061
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-058

### Title

Mirror limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Mirror **MUST NOT**:

1. accept canonical writes;
2. present itself as the active Provider;
3. expand Record visibility;
4. omit its replication status; or
5. silently become authoritative.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-062
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-059

### Title

Mirror disclosure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Mirror **MUST** identify:

1. its canonical source;
2. its mirrored Repository Head;
3. its synchronisation time;
4. its lag; and
5. its read-only status.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-063
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-060

### Title

Backup Provider definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Backup Provider **MUST** be treated as a service that maintains recoverable copies of Relay data.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-064
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-061

### Title

Permitted backup contents

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A backup **MAY** include:

1. Commits;
2. Records;
3. Blobs;
4. Identity Document history;
5. Schemas;
6. verification metadata; and
7. encrypted private data.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-065
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-062

### Title

Backup Provider capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Backup Provider **MAY**:

1. receive incremental updates;
2. verify Repository continuity;
3. store encrypted backups;
4. produce recovery exports; and
5. restore data to an authorised destination.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-066
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-063

### Title

Backup Provider limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Backup Provider **MUST NOT**:

1. become canonical automatically;
2. activate a Repository without authority;
3. inspect encrypted private data without permission;
4. issue Application Grants; or
5. publish Records merely because it stores them.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-067
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-064

### Title

Backup and Mirror distinction

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Mirror **MUST** be treated primarily as serving available copies, while a Backup Provider **MUST** be treated primarily as preserving recoverable copies.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-068
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-065

### Title

Combined Mirror and Backup roles

**Level:** Architectural

**Normative Keyword:** **MAY / MUST**

### Statement

One service **MAY** perform both Mirror and Backup Provider roles, but the distinction **MUST** remain explicit.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-069
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-066

### Title

Migration Service definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Migration Service **MUST** be treated as a service that coordinates or performs movement between Providers.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-070
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-067

### Title

Permitted Migration Service operators

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Migration Service **MAY** be operated by:

1. the source Provider;
2. the destination Provider;
3. an independent company;
4. the Controller; or
5. an open-source tool.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-071
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-068

### Title

Migration Service capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Migration Service **MAY**:

1. request exports;
2. transfer Records and Blobs;
3. verify Repository integrity;
4. synchronise final Commits;
5. produce migration reports;
6. coordinate cutover; and
7. assist with Application reconnection.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-072
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-069

### Title

Migration Service limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Migration Service **MUST NOT**:

1. initiate migration without valid authority;
2. change the Relay Identifier;
3. alter Record URIs;
4. discard unsupported Schemas silently;
5. retain copied private data beyond approved policy; or
6. become the active Provider merely through possession of an export.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-073
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-070

### Title

Migration Service process boundary

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Migration Service **MUST** be treated as performing the migration process rather than holding the Controller's authority.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-074
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-071

### Title

Controller migration-authority boundary

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** authorise the change of operational authority during migration.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-075
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-072

### Title

Relay Application definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Application **MUST** be treated as software that interacts with Relay Identities and Records through public access or valid Permission Grants.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-076
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-073

### Title

Relay Application capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Application **MAY**:

1. request permission;
2. read authorised Records;
3. create Records;
4. update Records;
5. render Records;
6. subscribe to authorised Events;
7. create derived views; and
8. maintain local caches.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-078
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-074

### Title

Relay Application limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Application **MUST NOT**:

1. own the user's identity;
2. expand its own Grant;
3. retain hidden access;
4. convert local copies into canonical truth;
5. delete Repository Records after revocation unless separately authorised;
6. misrepresent unsupported Records; or
7. treat cached Handles as permanent identity references.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-079
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-075

### Title

Relay Application replaceability

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A user **MUST** be able to replace a Relay Application without losing supported canonical Records and Relationships.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-080
- `design-notes/11-ecosystem-roles.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-055`: Blob-content examples are non-normative remains non-normative.
- `REM-11-077`: Relay Application examples are non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-054–080` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 11–15; `REM-11-054–080`.
- Numbering: `REL-ECO-051–075`, continuous after `REL-ECO-050`.
- Normative entries: 25; accounted non-normative, unresolved or provisional entries: 2.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 3 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.
