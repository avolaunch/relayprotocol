# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 7 — Unknown Record Preservation, Schema Publication and Registry Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part makes preservation without understanding operational across Repository lifecycles, constrains editing of unknown Records, establishes Schema publication expectations and defines Schema Registries as directories without Record ownership.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-09-121–134`. Section 36 and later Registry decentralisation requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-083

### Title

Unknown Record Lifecycle Preservation

**Level:** Repository

**Normative Keyword:** **MUST**

### Statement

A compliant Repository **MUST** preserve every unknown but structurally valid Record during ordinary storage, export, migration, backup and restoration, retaining its Record URI, collection, Schema Identifier, Schema reference, content, extensions, Blob references, visibility, provenance and version history.

### Rationale

Complete preservation across the full portability lifecycle prevents unknown formats from being lost or stripped.

### Source

- REM-09-121
- REM-09-122
- `design-notes/09-schema-and-interoperability-model.md`, Section 31

### Related Invariants

- CI-03
- CI-09
- CI-10

---

## REL-SCH-084

### Title

Opaque Unknown Record Preservation

**Level:** Provider

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** preserve an unknown Record as an opaque object.

### Rationale

Opaque storage permits preservation without format-specific behaviour.

### Source

- REM-09-123
- `design-notes/09-schema-and-interoperability-model.md`, Section 32

### Related Invariants

- CI-09

---

## REL-SCH-085

### Title

Opaque Preservation Metadata Sufficiency

**Level:** Provider

**Normative Keyword:** **MUST**

### Statement

Opaque preservation **MUST** retain enough protocol metadata to verify the Record, maintain its identifier, enforce basic access controls, migrate it and restore it.

### Rationale

Opaque status cannot remove the protocol information needed for continuity, authority and recovery.

### Source

- REM-09-124
- `design-notes/09-schema-and-interoperability-model.md`, Section 32

### Related Invariants

- CI-05
- CI-06
- CI-08
- CI-09

---

## REL-SCH-086

### Title

Opaque Preservation Semantic-Understanding Boundary

**Level:** Provider

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** require semantic understanding of a Record as a condition of opaque preservation.

### Rationale

Semantic support is not a prerequisite for preservation.

### Source

- REM-09-125
- `design-notes/09-schema-and-interoperability-model.md`, Section 32

### Related Invariants

- CI-09

---

## REL-SCH-087

### Title

Unknown Record Rewrite Prohibition

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** rewrite a Record it does not understand.

### Rationale

Unknown semantics must not be silently transformed by a client.

### Source

- REM-09-126
- `design-notes/09-schema-and-interoperability-model.md`, Section 33

### Related Invariants

- CI-04
- CI-09
- CI-10

---

## REL-SCH-088

### Title

Qualified Unknown Record Metadata Update

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** update protocol-level metadata for a Record it does not understand only where the operation does not risk invalidating unknown semantics.

### Rationale

The qualification permits safe protocol maintenance without granting general editing authority.

### Source

- REM-09-127
- `design-notes/09-schema-and-interoperability-model.md`, Section 33

### Related Invariants

- CI-06
- CI-09
- CI-10

---

## REL-SCH-089

### Title

Unknown Record Unchanged Fallback

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

Where a safe qualified protocol-metadata update cannot be established, a Record the Application does not understand **SHOULD** remain unchanged.

### Rationale

When safety cannot be established, preservation takes priority over mutation.

### Source

- REM-09-129
- `design-notes/09-schema-and-interoperability-model.md`, Section 33

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-090

### Title

Schema Publisher Publication Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Schema Publisher **SHOULD** publish:

1. the machine-readable Schema definition;
2. human-readable documentation;
3. namespace proof;
4. version history;
5. integrity hash;
6. compatibility information;
7. migration guidance;
8. security considerations;
9. deprecation status; and
10. contact details.

### Rationale

The baseline makes Schema meaning, authority, evolution, security and support discoverable.

### Source

- REM-09-130
- `design-notes/09-schema-and-interoperability-model.md`, Section 34

### Related Invariants

- CI-08
- CI-10
- AI-09

---

## REL-SCH-091

### Title

Application-Independent Schema Retrieval

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A published Schema **SHOULD** remain retrievable independently of the Schema Publisher's Application interface.

### Rationale

A Schema must not become unavailable merely because one product interface disappears.

### Source

- REM-09-131
- `design-notes/09-schema-and-interoperability-model.md`, Section 34

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-SCH-092

### Title

Schema Registry Directory Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Schema Registry **MUST** be treated as a searchable directory of Schema definitions and metadata.

### Rationale

A Registry is a directory, not an authority that owns Schemas or Records by listing them.

### Source

- REM-09-132
- `design-notes/09-schema-and-interoperability-model.md`, Section 35

### Related Invariants

- CI-08
- CI-11

---

## REL-SCH-093

### Title

Schema Registry Directory Functions

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Schema Registry **MAY** provide Schema lookup, namespace verification, version history, integrity hashes, compatibility declarations, Schema Publisher information, deprecation status and security advisories.

### Rationale

The listed services support discovery and verification without making any one function mandatory.

### Source

- REM-09-133
- `design-notes/09-schema-and-interoperability-model.md`, Section 35

### Related Invariants

- CI-08
- CI-11

---

## REL-SCH-094

### Title

Schema Registry Record-Ownership Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Registry **MUST NOT** be treated as owning user Records.

### Rationale

Directory operation does not confer ownership of data using listed Schemas.

### Source

- REM-09-134
- `design-notes/09-schema-and-interoperability-model.md`, Section 35

### Related Invariants

- CI-02
- CI-11
- AI-07

---

# 4. Non-Normative Material Accounting

`REM-09-128` remains a non-normative visibility-change example. It does not establish a general visibility-update policy or weaken the qualified safety rule in `REL-SCH-088`.

No Schema publication transport or Registry interface is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-121–134` appears in a Source field. `REL-SCH-083` consolidates the preservation lifecycle and complete retained-material list. The sole non-normative entry is explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-09-121–134`.
- Numbering: `REL-SCH-083–094`, continuous after `REL-SCH-082`.
- All five preservation contexts and ten retained Record elements remain explicit.
- Opaque preservation retains verification, identifier, access-control, migration and restoration metadata.
- Semantic understanding is not required for preservation.
- Unknown Records cannot be rewritten.
- Metadata updates retain the “only where” safety qualification.
- Publisher material and independent retrieval remain recommendations.
- Registry functions remain permissions.
- Registry listing does not confer Record ownership.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 7 operationalises the constitutional preservation-without-understanding guarantee while keeping Schema publication and Registry discovery separate from user Record ownership.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
