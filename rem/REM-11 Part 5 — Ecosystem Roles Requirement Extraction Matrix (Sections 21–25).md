# REM-11 Part 5 — Ecosystem Roles Requirement Extraction Matrix (Sections 21–25)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 21–25 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-107`.

---

## Extraction scope

This part covers Indexer, Feed Generator, Schema Publisher, Schema Registry and Independent Verifier roles.

Requirement identifiers continue at `REM-11-108`.

---

## REM-11-108 — Indexer definition

**Source**  
Section 21 defines an Indexer.

**Requirement**  
An Indexer **MUST** be treated as a service that processes public or authorised Records into searchable or queryable structures.

**Classification**  
Indexer; definition; searchable structures.

---

## REM-11-109 — Indexer examples are non-normative

**Source**  
Section 21 lists examples of indexes and indexing services.

**Requirement**  
**Non-normative Examples:** Indexers may provide public search engines, follower indexes, professional graph indexes, topic indexes or content archives.

**Classification**  
Non-normative; Indexer; illustrative indexes.

---

## REM-11-110 — Indexer capabilities

**Source**  
Section 21.1 lists Indexer capabilities.

**Requirement**  
An Indexer **MAY**:

1. ingest public Events;
2. retrieve public Records;
3. maintain search indexes;
4. calculate reverse Relationships;
5. expose derived counts; and
6. process authorised restricted data.

**Classification**  
Indexer; capabilities; permission.

---

## REM-11-111 — Indexer limitations

**Source**  
Section 21.2 lists prohibited Indexer actions.

**Requirement**  
An Indexer **MUST NOT**:

1. claim indexed Records as canonical;
2. ignore deletion and visibility changes;
3. expose restricted content publicly;
4. present incomplete graph coverage as complete;
5. remove source provenance; or
6. retain private access after revocation.

**Classification**  
Indexer; limitations; prohibitions.

---

## REM-11-112 — Indexer incompleteness disclosure

**Source**  
Section 21.3 states that an Indexer must disclose possible incompleteness, delay or filtering.

**Requirement**  
An Indexer **MUST** disclose that its view may be incomplete, delayed or filtered.

**Classification**  
Indexer; disclosure; incomplete view.

---

## REM-11-113 — Feed Generator definition

**Source**  
Section 22 defines a Feed Generator.

**Requirement**  
A Feed Generator **MUST** be treated as a service that produces ordered or recommended collections of Relay Records.

**Classification**  
Feed Generator; definition; ordered collections.

---

## REM-11-114 — Permitted feed forms

**Source**  
Section 22 lists feed forms a Feed Generator may generate.

**Requirement**  
A Feed Generator **MAY** generate chronological, topic, Relationship, personalised or editorial feeds.

**Classification**  
Feed Generator; feed forms; permission.

---

## REM-11-115 — Feed Generator capabilities

**Source**  
Section 22.1 lists Feed Generator capabilities.

**Requirement**  
A Feed Generator **MAY**:

1. consume public or authorised Events;
2. retrieve Records;
3. rank Records;
4. apply filters; and
5. produce feed projections.

**Classification**  
Feed Generator; capabilities; permission.

---

## REM-11-116 — Feed Generator limitations

**Source**  
Section 22.2 lists prohibited Feed Generator actions.

**Requirement**  
A Feed Generator **MUST NOT**:

1. become the canonical owner of feed content;
2. alter source Records;
3. imply that ranking is neutral or universal;
4. use private Records without authority; or
5. convert following Relationships into Application-owned audiences.

**Classification**  
Feed Generator; limitations; prohibitions.

---

## REM-11-117 — Feed algorithm independence

**Source**  
Section 22.3 states that several Feed Generators may operate over the same Records and Relationships.

**Requirement**  
Several Feed Generators **MAY** operate over the same underlying Records and Relationships.

**Classification**  
Feed Generator; algorithm independence; permission.

---

## REM-11-118 — Schema Publisher definition

**Source**  
Section 23 defines a Schema Publisher.

**Requirement**  
A Schema Publisher **MUST** be treated as an actor that defines and publishes a Relay Schema under a controlled namespace.

**Classification**  
Schema Publisher; definition; controlled namespace.

---

## REM-11-119 — Schema Publisher capabilities

**Source**  
Section 23.1 lists Schema Publisher capabilities.

**Requirement**  
A Schema Publisher **MAY**:

1. publish Schemas;
2. issue revisions;
3. publish major versions;
4. provide conformance fixtures;
5. publish deprecation notices;
6. issue security advisories; and
7. provide conversion guidance.

**Classification**  
Schema Publisher; capabilities; permission.

---

## REM-11-120 — Schema Publisher limitations

**Source**  
Section 23.2 lists prohibited Schema Publisher actions.

**Requirement**  
A Schema Publisher **MUST NOT**:

1. own Records using its Schema;
2. rewrite published Schema versions silently;
3. remotely invalidate user Records;
4. prevent competing Applications from implementing the Schema; or
5. reassign its namespace without valid authority.

**Classification**  
Schema Publisher; limitations; prohibitions.

---

## REM-11-121 — Schema Registry definition

**Source**  
Section 24 defines a Schema Registry.

**Requirement**  
A Schema Registry **MUST** be treated as a service that indexes and distributes Schema definitions.

**Classification**  
Schema Registry; definition; Schema distribution.

---

## REM-11-122 — Schema Registry capabilities

**Source**  
Section 24.1 lists Schema Registry capabilities.

**Requirement**  
A Schema Registry **MAY**:

1. resolve Schema Identifiers;
2. verify Publisher identity;
3. retain Schema history;
4. mirror definitions;
5. expose compatibility information; and
6. distribute security notices.

**Classification**  
Schema Registry; capabilities; permission.

---

## REM-11-123 — Schema Registry limitations

**Source**  
Section 24.2 lists prohibited Schema Registry actions.

**Requirement**  
A Schema Registry **MUST NOT**:

1. become the sole owner of Schema meaning;
2. change a signed Schema definition;
3. assign Record ownership;
4. delete historical Schemas silently; or
5. require every Schema to be centrally approved.

**Classification**  
Schema Registry; limitations; prohibitions.

---

## REM-11-124 — Independent Verifier definition

**Source**  
Section 25 defines an Independent Verifier.

**Requirement**  
An Independent Verifier **MUST** be treated as an actor that checks Relay identities, Repositories, Commits, exports or migrations without acting as the active Provider.

**Classification**  
Independent Verifier; definition; non-Provider verification.

---

## REM-11-125 — Independent Verifier capabilities

**Source**  
Section 25.1 lists Independent Verifier capabilities.

**Requirement**  
An Independent Verifier **MAY**:

1. verify Identity Document chains;
2. verify Commit history;
3. verify Repository Heads;
4. verify Blobs;
5. detect forks;
6. verify exports; and
7. produce reports and receipts.

**Classification**  
Independent Verifier; capabilities; permission.

---

## REM-11-126 — Independent Verifier limitations

**Source**  
Section 25.2 lists prohibited Independent Verifier actions.

**Requirement**  
An Independent Verifier **MUST NOT**:

1. become canonical authority merely through verification;
2. alter Repository state;
3. resolve disputes beyond its evidence;
4. present cryptographic validity as factual truth; or
5. conceal the scope of verification performed.

**Classification**  
Independent Verifier; limitations; prohibitions.

---

## REM-11-127 — Independent Verifier scope declaration

**Source**  
Section 25.3 lists the verification scopes a Verifier must distinguish.

**Requirement**  
An Independent Verifier **MUST** state whether it performed:

1. full verification;
2. Snapshot verification;
3. Record verification;
4. migration verification; or
5. limited verification.

**Classification**  
Independent Verifier; scope declaration; required disclosure.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 21–25; Section 26 and later Witness requirements are excluded.
- Indexer examples remain non-normative.
- No search algorithm, feed algorithm, Registry topology, Schema language or verification implementation is selected.

## Numbering verification

- Previous endpoint: `REM-11-107`.
- Current range: `REM-11-108` through `REM-11-127`.
- Twenty identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All role definitions, capability lists, limitation lists and disclosure requirements remain independently traceable.
- Feed-algorithm independence and verification-scope declaration remain independent requirements.

## Normative-language verification

- Index results and feed projections do not become canonical truth.
- Deletion, visibility, provenance and revocation remain binding on Indexers.
- Feed ranking does not become neutral, universal or Application-owned audience authority.
- Schema publication and Registry operation do not create Record ownership or sole control of meaning.
- Verification does not create canonical authority or factual truth.

## Non-normative verification

- Index examples generate no required search product or graph implementation.

## Editorial verification

- Public or authorised scope qualifications remain intact.
- The source permission for multiple Feed Generators retains MAY strength.
- Verification scope remains explicitly disclosed.
