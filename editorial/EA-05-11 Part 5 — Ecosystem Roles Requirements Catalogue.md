# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 5 — Index, Feed, Schema and Verification Roles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Indexer, Feed Generator, Schema Publisher, Schema Registry and Independent Verifier roles.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-11-108–127`. Section 26 and later Witness requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-101

### Title

Indexer definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Indexer **MUST** be treated as a service that processes public or authorised Records into searchable or queryable structures.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-108
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-102

### Title

Indexer capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Indexer **MAY**:

1. ingest public Events;
2. retrieve public Records;
3. maintain search indexes;
4. calculate reverse Relationships;
5. expose derived counts; and
6. process authorised restricted data.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-110
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-103

### Title

Indexer limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Indexer **MUST NOT**:

1. claim indexed Records as canonical;
2. ignore deletion and visibility changes;
3. expose restricted content publicly;
4. present incomplete graph coverage as complete;
5. remove source provenance; or
6. retain private access after revocation.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-111
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-104

### Title

Indexer incompleteness disclosure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Indexer **MUST** disclose that its view may be incomplete, delayed or filtered.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-112
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-105

### Title

Feed Generator definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Feed Generator **MUST** be treated as a service that produces ordered or recommended collections of Relay Records.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-113
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-106

### Title

Permitted feed forms

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Feed Generator **MAY** generate chronological, topic, Relationship, personalised or editorial feeds.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-114
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-107

### Title

Feed Generator capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Feed Generator **MAY**:

1. consume public or authorised Events;
2. retrieve Records;
3. rank Records;
4. apply filters; and
5. produce feed projections.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-115
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-108

### Title

Feed Generator limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Feed Generator **MUST NOT**:

1. become the canonical owner of feed content;
2. alter source Records;
3. imply that ranking is neutral or universal;
4. use private Records without authority; or
5. convert following Relationships into Application-owned audiences.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-116
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-109

### Title

Feed algorithm independence

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Several Feed Generators **MAY** operate over the same underlying Records and Relationships.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-117
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-110

### Title

Schema Publisher definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Schema Publisher **MUST** be treated as an actor that defines and publishes a Relay Schema under a controlled namespace.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-118
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-111

### Title

Schema Publisher capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Schema Publisher **MAY**:

1. publish Schemas;
2. issue revisions;
3. publish major versions;
4. provide conformance fixtures;
5. publish deprecation notices;
6. issue security advisories; and
7. provide conversion guidance.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-119
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-112

### Title

Schema Publisher limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Publisher **MUST NOT**:

1. own Records using its Schema;
2. rewrite published Schema versions silently;
3. remotely invalidate user Records;
4. prevent competing Applications from implementing the Schema; or
5. reassign its namespace without valid authority.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-120
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-113

### Title

Schema Registry definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Schema Registry **MUST** be treated as a service that indexes and distributes Schema definitions.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-121
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-114

### Title

Schema Registry capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Schema Registry **MAY**:

1. resolve Schema Identifiers;
2. verify Publisher identity;
3. retain Schema history;
4. mirror definitions;
5. expose compatibility information; and
6. distribute security notices.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-122
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-115

### Title

Schema Registry limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Registry **MUST NOT**:

1. become the sole owner of Schema meaning;
2. change a signed Schema definition;
3. assign Record ownership;
4. delete historical Schemas silently; or
5. require every Schema to be centrally approved.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-123
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-116

### Title

Independent Verifier definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Independent Verifier **MUST** be treated as an actor that checks Relay identities, Repositories, Commits, exports or migrations without acting as the active Provider.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-124
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-117

### Title

Independent Verifier capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Independent Verifier **MAY**:

1. verify Identity Document chains;
2. verify Commit history;
3. verify Repository Heads;
4. verify Blobs;
5. detect forks;
6. verify exports; and
7. produce reports and receipts.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-125
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-118

### Title

Independent Verifier limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

An Independent Verifier **MUST NOT**:

1. become canonical authority merely through verification;
2. alter Repository state;
3. resolve disputes beyond its evidence;
4. present cryptographic validity as factual truth; or
5. conceal the scope of verification performed.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-126
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-119

### Title

Independent Verifier scope declaration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Independent Verifier **MUST** state whether it performed:

1. full verification;
2. Snapshot verification;
3. Record verification;
4. migration verification; or
5. limited verification.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-127
- `design-notes/11-ecosystem-roles.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-109`: Indexer examples are non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-108–127` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-11-108–127`.
- Numbering: `REL-ECO-101–119`, continuous after `REL-ECO-100`.
- Normative entries: 19; accounted non-normative, unresolved or provisional entries: 1.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 5 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.
