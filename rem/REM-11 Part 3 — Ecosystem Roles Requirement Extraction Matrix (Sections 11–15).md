# REM-11 Part 3 — Ecosystem Roles Requirement Extraction Matrix (Sections 11–15)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 11–15 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-053`.

---

## Extraction scope

This part covers Blob Storage Provider, Mirror, Backup Provider, Migration Service and Relay Application roles.

Requirement identifiers continue at `REM-11-054`.

---

## REM-11-054 — Blob Storage Provider definition

**Source**  
Section 11 defines a Blob Storage Provider.

**Requirement**  
A Blob Storage Provider **MUST** be treated as a service that stores binary content referenced by Relay Records.

**Classification**  
Blob Storage Provider; definition; referenced binary content.

---

## REM-11-055 — Blob-content examples are non-normative

**Source**  
Section 11 lists examples of binary content.

**Requirement**  
**Non-normative Examples:** Blob content may include images, video, audio, documents, archives and design files.

**Classification**  
Non-normative; Blob content; illustrative media.

---

## REM-11-056 — Blob Storage Provider capabilities

**Source**  
Section 11.1 lists Blob Storage Provider capabilities.

**Requirement**  
A Blob Storage Provider **MAY**:

1. store Blobs;
2. serve Blobs;
3. replicate Blobs;
4. scan for malware;
5. enforce storage limits;
6. support content-addressed retrieval; and
7. transfer Blobs during migration.

**Classification**  
Blob Storage Provider; capabilities; permission.

---

## REM-11-057 — Blob Storage Provider limitations

**Source**  
Section 11.2 lists prohibited Blob Storage Provider actions.

**Requirement**  
A Blob Storage Provider **MUST NOT**:

1. redefine Blob Identifiers;
2. claim Record ownership through storage;
3. change Blob contents without changing integrity references;
4. make Provider URLs permanent Blob identities; or
5. prevent migration through Provider-only encryption.

**Classification**  
Blob Storage Provider; limitations; prohibitions.

---

## REM-11-058 — Blob storage authority boundary

**Source**  
Section 11.3 states that Blob storage does not establish authorship, rights ownership or factual provenance.

**Requirement**  
Blob storage **MUST NOT** by itself establish authorship, rights ownership or factual provenance.

**Classification**  
Blob storage; authority boundary; provenance.

---

## REM-11-059 — Mirror definition

**Source**  
Section 12 defines a Mirror.

**Requirement**  
A Mirror **MUST** be treated as a non-canonical copy of a Repository or selected public Records.

**Classification**  
Mirror; definition; non-canonical copy.

---

## REM-11-060 — Mirror availability benefits

**Source**  
Section 12 lists properties a Mirror may improve.

**Requirement**  
A Mirror **MAY** improve availability, geographic performance, resilience, censorship resistance or archival access.

**Classification**  
Mirror; operational benefits; permission.

---

## REM-11-061 — Mirror capabilities

**Source**  
Section 12.1 lists Mirror capabilities.

**Requirement**  
A Mirror **MAY**:

1. synchronise canonical Commits;
2. serve read-only Records;
3. expose its mirrored Repository Head;
4. provide availability during source disruption; and
5. participate in verification.

**Classification**  
Mirror; capabilities; permission.

---

## REM-11-062 — Mirror limitations

**Source**  
Section 12.2 lists prohibited Mirror actions.

**Requirement**  
A Mirror **MUST NOT**:

1. accept canonical writes;
2. present itself as the active Provider;
3. expand Record visibility;
4. omit its replication status; or
5. silently become authoritative.

**Classification**  
Mirror; limitations; non-canonical boundary.

---

## REM-11-063 — Mirror disclosure

**Source**  
Section 12.3 lists information a Mirror must identify.

**Requirement**  
A Mirror **MUST** identify:

1. its canonical source;
2. its mirrored Repository Head;
3. its synchronisation time;
4. its lag; and
5. its read-only status.

**Classification**  
Mirror; disclosure; replication status.

---

## REM-11-064 — Backup Provider definition

**Source**  
Section 13 defines a Backup Provider.

**Requirement**  
A Backup Provider **MUST** be treated as a service that maintains recoverable copies of Relay data.

**Classification**  
Backup Provider; definition; recoverable copies.

---

## REM-11-065 — Permitted backup contents

**Source**  
Section 13 lists content a backup may include.

**Requirement**  
A backup **MAY** include:

1. Commits;
2. Records;
3. Blobs;
4. Identity Document history;
5. Schemas;
6. verification metadata; and
7. encrypted private data.

**Classification**  
Backup Provider; backup contents; permission.

---

## REM-11-066 — Backup Provider capabilities

**Source**  
Section 13.1 lists Backup Provider capabilities.

**Requirement**  
A Backup Provider **MAY**:

1. receive incremental updates;
2. verify Repository continuity;
3. store encrypted backups;
4. produce recovery exports; and
5. restore data to an authorised destination.

**Classification**  
Backup Provider; capabilities; permission.

---

## REM-11-067 — Backup Provider limitations

**Source**  
Section 13.2 lists prohibited Backup Provider actions.

**Requirement**  
A Backup Provider **MUST NOT**:

1. become canonical automatically;
2. activate a Repository without authority;
3. inspect encrypted private data without permission;
4. issue Application Grants; or
5. publish Records merely because it stores them.

**Classification**  
Backup Provider; limitations; prohibitions.

---

## REM-11-068 — Backup and Mirror distinction

**Source**  
Section 13.3 distinguishes Mirror and Backup Provider purposes.

**Requirement**  
A Mirror **MUST** be treated primarily as serving available copies, while a Backup Provider **MUST** be treated primarily as preserving recoverable copies.

**Classification**  
Mirror; Backup Provider; role distinction.

---

## REM-11-069 — Combined Mirror and Backup roles

**Source**  
Section 13.3 permits one service to perform both roles while requiring the distinction to remain explicit.

**Requirement**  
One service **MAY** perform both Mirror and Backup Provider roles, but the distinction **MUST** remain explicit.

**Classification**  
Combined roles; Mirror; Backup Provider.

---

## REM-11-070 — Migration Service definition

**Source**  
Section 14 defines a Migration Service.

**Requirement**  
A Migration Service **MUST** be treated as a service that coordinates or performs movement between Providers.

**Classification**  
Migration Service; definition; Provider movement.

---

## REM-11-071 — Permitted Migration Service operators

**Source**  
Section 14 lists actors that may operate a Migration Service.

**Requirement**  
A Migration Service **MAY** be operated by:

1. the source Provider;
2. the destination Provider;
3. an independent company;
4. the Controller; or
5. an open-source tool.

**Classification**  
Migration Service; operator; permission.

---

## REM-11-072 — Migration Service capabilities

**Source**  
Section 14.1 lists Migration Service capabilities.

**Requirement**  
A Migration Service **MAY**:

1. request exports;
2. transfer Records and Blobs;
3. verify Repository integrity;
4. synchronise final Commits;
5. produce migration reports;
6. coordinate cutover; and
7. assist with Application reconnection.

**Classification**  
Migration Service; capabilities; permission.

---

## REM-11-073 — Migration Service limitations

**Source**  
Section 14.2 lists prohibited Migration Service actions.

**Requirement**  
A Migration Service **MUST NOT**:

1. initiate migration without valid authority;
2. change the Relay Identifier;
3. alter Record URIs;
4. discard unsupported Schemas silently;
5. retain copied private data beyond approved policy; or
6. become the active Provider merely through possession of an export.

**Classification**  
Migration Service; limitations; prohibitions.

---

## REM-11-074 — Migration Service process boundary

**Source**  
Section 14.3 states that the Migration Service performs a process.

**Requirement**  
A Migration Service **MUST** be treated as performing the migration process rather than holding the Controller's authority.

**Classification**  
Migration Service; process boundary; Controller authority.

---

## REM-11-075 — Controller migration-authority boundary

**Source**  
Section 14.3 states that the Controller authorises the change of operational authority.

**Requirement**  
The Controller **MUST** authorise the change of operational authority during migration.

**Classification**  
Migration; Controller authority; operational change.

---

## REM-11-076 — Relay Application definition

**Source**  
Section 15 defines a Relay Application.

**Requirement**  
A Relay Application **MUST** be treated as software that interacts with Relay Identities and Records through public access or valid Permission Grants.

**Classification**  
Relay Application; definition; access basis.

---

## REM-11-077 — Relay Application examples are non-normative

**Source**  
Section 15 lists examples of Relay Applications.

**Requirement**  
**Non-normative Examples:** Relay Applications may include social clients, publishing tools, portfolio builders, mobile apps, professional networks, messaging clients, analytics tools and import tools.

**Classification**  
Non-normative; Relay Application; illustrative software.

---

## REM-11-078 — Relay Application capabilities

**Source**  
Section 15.1 lists Relay Application capabilities.

**Requirement**  
A Relay Application **MAY**:

1. request permission;
2. read authorised Records;
3. create Records;
4. update Records;
5. render Records;
6. subscribe to authorised Events;
7. create derived views; and
8. maintain local caches.

**Classification**  
Relay Application; capabilities; permission.

---

## REM-11-079 — Relay Application limitations

**Source**  
Section 15.2 lists prohibited Relay Application actions.

**Requirement**  
A Relay Application **MUST NOT**:

1. own the user's identity;
2. expand its own Grant;
3. retain hidden access;
4. convert local copies into canonical truth;
5. delete Repository Records after revocation unless separately authorised;
6. misrepresent unsupported Records; or
7. treat cached Handles as permanent identity references.

**Classification**  
Relay Application; limitations; prohibitions.

---

## REM-11-080 — Relay Application replaceability

**Source**  
Section 15.3 states that a user must be able to replace an Application without losing supported canonical Records and Relationships.

**Requirement**  
A user **MUST** be able to replace a Relay Application without losing supported canonical Records and Relationships.

**Classification**  
Relay Application; replaceability; data continuity.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 11–15; Section 16 and later Application Controller requirements are excluded.
- Blob-content and Application examples remain non-normative.
- No Blob transport, backup format, Mirror protocol, migration endpoint or Application implementation is selected.

## Numbering verification

- Previous endpoint: `REM-11-053`.
- Current range: `REM-11-054` through `REM-11-080`.
- Twenty-seven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five role definitions, capability lists, limitation lists and authority boundaries remain independently traceable.
- Mirror disclosure and Application replaceability remain independent requirements.

## Normative-language verification

- Blob storage does not create authorship, rights ownership or factual provenance.
- Mirrors remain disclosed, read-only and non-canonical.
- Backup custody does not create canonical or publication authority.
- Migration possession does not create Provider authority.
- Application replacement preserves supported canonical Records and Relationships.

## Non-normative verification

- Binary-content and Application-type illustrations generate no required formats or products.

## Editorial verification

- Mirror and Backup Provider roles may be combined only with an explicit distinction.
- Migration process authority remains distinct from Controller authorisation.
- Revocation, separate authorisation and valid Permission Grant qualifications remain intact.
