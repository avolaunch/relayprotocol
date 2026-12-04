# REM-09 Part 7 — Schema and Interoperability Requirement Extraction Matrix (Sections 31–35)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 31–35 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-120`.

---

## Extraction scope

This part covers Sections 31–35: preservation rules, opaque preservation, editing unknown Records, Schema publication and Schema registries.

Requirement identifiers continue at `REM-09-121`.

---

## REM-09-121 — Preserve unknown structurally valid Records

**Source**  
Section 31 requires a compliant Repository to preserve unknown but structurally valid Records during ordinary storage, export, migration, backup and restoration.

**Requirement**  
A compliant Repository MUST preserve unknown but structurally valid Records during ordinary storage, export, migration, backup and restoration.

**Classification**  
Repository compliance; unknown Record; lifecycle preservation.

---

## REM-09-122 — Preserved Record material

**Source**  
Section 31 states that preservation includes Record URI, collection, Schema Identifier, Schema reference, content, extensions, Blob references, visibility, provenance and version history.

**Requirement**  
Preservation of an unknown but structurally valid Record MUST retain its Record URI, collection, Schema Identifier, Schema reference, content, extensions, Blob references, visibility, provenance and version history.

**Classification**  
Preservation completeness; Record material; mandatory retention.

---

## REM-09-123 — Opaque Record preservation permitted

**Source**  
Section 32: “A provider may preserve an unknown record as an opaque object.”

**Requirement**  
A Provider MAY preserve an unknown Record as an opaque object.

**Classification**  
Opaque preservation; unknown Record; Provider permission.

---

## REM-09-124 — Opaque-preservation protocol metadata

**Source**  
Section 32 requires opaque preservation to retain enough protocol metadata to verify, identify, control access to, migrate and restore the Record.

**Requirement**  
Opaque preservation MUST retain enough protocol metadata to verify the Record, maintain its identifier, enforce basic access controls, migrate it and restore it.

**Classification**  
Opaque preservation; protocol metadata; required capabilities.

---

## REM-09-125 — Opaque preservation requires no semantic understanding

**Source**  
Section 32: “Opaque preservation does not require semantic understanding.”

**Requirement**  
A Provider MUST NOT require semantic understanding of a Record as a condition of opaque preservation.

**Classification**  
Semantic-understanding boundary; opaque preservation; Provider requirement.

---

## REM-09-126 — No rewrite of unknown Record

**Source**  
Section 33: “An application must not rewrite a record it does not understand.”

**Requirement**  
An Application MUST NOT rewrite a Record it does not understand.

**Classification**  
Unknown Record; Application editing; prohibition.

---

## REM-09-127 — Qualified protocol-metadata update

**Source**  
Section 33 states that an Application may safely update protocol-level metadata only where the operation does not risk invalidating unknown semantics.

**Requirement**  
An Application MAY update protocol-level metadata for a Record it does not understand only where the operation does not risk invalidating unknown semantics.

**Classification**  
Protocol metadata; unknown semantics; qualified permission.

---

## REM-09-128 — Visibility-change conditions are non-normative

**Source**  
Section 33 gives a visibility change as an example where the user authorises it, the Schema permits it and the Application understands the security implications.

**Requirement**  
**Non-normative Example:** an Application may change visibility when the user authorises the change, the Schema permits it and the Application understands the security implications.

**Classification**  
Non-normative; illustrative metadata update; visibility.

---

## REM-09-129 — Otherwise preserve unknown Record unchanged

**Source**  
Section 33: “Otherwise, the record should remain unchanged.”

**Requirement**  
Where a safe qualified protocol-metadata update cannot be established, a Record the Application does not understand SHOULD remain unchanged.

**Classification**  
Unknown Record; unchanged preservation; conditional recommendation.

---

## REM-09-130 — Schema publication material

**Source**  
Section 34 states that a Schema Publisher should publish ten named information categories.

**Requirement**  
A Schema Publisher SHOULD publish:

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

**Classification**  
Schema publication; publisher transparency; recommended material.

---

## REM-09-131 — Schema retrieval independent of Application interface

**Source**  
Section 34: “The schema should remain retrievable independently of the publisher’s application interface.”

**Requirement**  
A published Schema SHOULD remain retrievable independently of the Schema Publisher's Application interface.

**Classification**  
Schema availability; Application independence; recommendation.

---

## REM-09-132 — Schema Registry definition

**Source**  
Section 35 defines a Schema Registry as a searchable directory of Schema definitions and metadata.

**Requirement**  
A Schema Registry MUST be treated as a searchable directory of Schema definitions and metadata.

**Classification**  
Schema Registry; searchable directory; core definition.

---

## REM-09-133 — Schema Registry functions permitted

**Source**  
Section 35 states that a registry may provide lookup, namespace verification, version history, hashes, compatibility, publisher information, deprecation status and security advisories.

**Requirement**  
A Schema Registry MAY provide Schema lookup, namespace verification, version history, integrity hashes, compatibility declarations, Schema Publisher information, deprecation status and security advisories.

**Classification**  
Schema Registry; directory functions; permission.

---

## REM-09-134 — Schema Registry does not own user Records

**Source**  
Section 35: “The registry does not own user records.”

**Requirement**  
A Schema Registry MUST NOT be treated as owning user Records.

**Classification**  
Registry ownership boundary; user Record; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 31–35; Section 36 and later registry-decentralisation requirements are excluded.
- The visibility-change scenario remains a non-normative example.

## Numbering verification

- Previous endpoint: `REM-09-120`.
- Current range: `REM-09-121` through `REM-09-134`.
- Fourteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Preservation contexts and all ten preserved Record elements remain represented.
- The “only where” qualification remains explicit for protocol-metadata updates.

## Normative-language verification

- Unknown but structurally valid Records remain preserved throughout storage and portability operations.
- Opaque preservation remains permitted without semantic understanding.
- Applications cannot rewrite unknown Records.
- Publication and independent retrieval retain recommendation strength.
- Registry functions remain permissions and do not confer Record ownership.

## Non-normative verification

- No visibility-update policy, Schema publication transport or Registry interface is standardised.

## Editorial verification

- Opaque preservation retains verification, identifier, access-control, migration and restoration metadata.
- Schema availability remains independent of the Publisher's Application interface.
- Registry directory functions remain separate from user Record ownership.
