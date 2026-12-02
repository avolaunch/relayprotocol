# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 6 — Provider-Independent Export, Manifest and Completeness

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the provider-independent export package, its recommended content, export-manifest declarations and the completeness controls that prevent limited exports from being represented as full migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 16–18 and verified REM-06 entries `REM-06-113` through `REM-06-141`.

The Section 17 JSON object is accounted for as non-normative. Sections 19–20 live-export and Migration Snapshot requirements are deferred to Part 7.

---

# 3. Requirements

---

## REL-MIG-095

### Title

Provider-independent Export Package

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Source Provider **MUST** produce a provider-independent export package.

### Rationale

A provider-independent package prevents export format dependence from becoming another form of Source Provider lock-in.

### Source

- REM-06-113
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-03
- CI-09
- AI-04

---

## REL-MIG-096

### Title

Identity Content In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain the current Identity Document and applicable Identity Document history.

### Rationale

Including identity content allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-114
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-097

### Title

Repository Content In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain repository metadata, the Repository Head, commits, records and tombstones.

### Rationale

Including repository content allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-115
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-098

### Title

Blob Content In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain a blob manifest and the blob objects included in the migration scope.

### Rationale

Including blob content allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-116
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-099

### Title

Schemas In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain the schemas required to preserve and interpret the exported content.

### Rationale

Including schemas allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-117
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-100

### Title

Permission State In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain permission state included in the authorised migration scope.

### Rationale

Including permission state allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-118
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-101

### Title

Relationship State In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain relationship state included in the authorised migration scope.

### Rationale

Including relationship state allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-119
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-102

### Title

Verification Material In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain the verification material required to validate the exported content.

### Rationale

Including verification material allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-120
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-103

### Title

Migration Material In A Complete Export

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A complete export **SHOULD** contain the applicable migration authority and migration-state material.

### Rationale

Including migration material allows the Destination Provider and verifier to reconstruct and validate the authorised migration scope.

### Source

- REM-06-121
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-104

### Title

References May Replace Embedded Data Where Permitted

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An export section **MAY** contain references rather than embedded data where the migration model permits remote transfer.

### Rationale

Permitting references supports remote and staged transfer where embedding all data is unnecessary or impractical.

### Source

- REM-06-122
- `design-notes/06-migration-and-portability-model.md`, Section 16

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-105

### Title

Export Format Version Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the export format version.

### Rationale

Declaring export format version makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-123
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-106

### Title

Relay Identifier Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the Relay Identifier.

### Rationale

Declaring relay identifier makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-124
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-107

### Title

Repository Identifier Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the Repository Identifier.

### Rationale

Declaring repository identifier makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-125
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-108

### Title

Source Provider Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the Source Provider.

### Rationale

Declaring source provider makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-126
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-109

### Title

Export Creation-time Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the export creation time.

### Rationale

Declaring export creation-time makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-127
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-110

### Title

Included-services Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the services included in the export.

### Rationale

Declaring included-services makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-128
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-111

### Title

Excluded-services Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the services excluded from the export.

### Rationale

Declaring excluded-services makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-129
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-112

### Title

Current Repository Head Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the current Repository Head represented by the export.

### Rationale

Declaring current repository head makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-130
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-113

### Title

Record-count Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the number of records included in the export.

### Rationale

Declaring record-count makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-131
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-114

### Title

Blob-count Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the number of blobs included in the export.

### Rationale

Declaring blob-count makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-132
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-115

### Title

Total Blob-size Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the total size of blobs included in the export.

### Rationale

Declaring total blob-size makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-133
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-116

### Title

Encryption-state Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the encryption state of exported material.

### Rationale

Declaring encryption-state makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-134
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-117

### Title

Included Grant-state Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the Permission Grant state included in the export.

### Rationale

Declaring included grant-state makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-135
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-118

### Title

Integrity-root Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare an integrity root for the exported content.

### Rationale

Declaring integrity-root makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-136
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-119

### Title

Completeness Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The export manifest **SHOULD** declare the completeness classification of the export.

### Rationale

Declaring completeness makes export scope, provenance or integrity independently assessable before import.

### Source

- REM-06-137
- `design-notes/06-migration-and-portability-model.md`, Section 17

### Related Invariants

- CI-08
- CI-09
- AI-04

---

## REL-MIG-120

### Title

Export Completeness Classification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

An export **MUST** identify its completeness classification as `complete`, `partial`, `public-only`, `collection-limited`, `date-limited`, `metadata-only`, `recovery export` or another protocol-defined classification that communicates equivalent scope precisely.

### Rationale

An explicit completeness classification prevents consumers from confusing limited exports with full repository coverage.

### Source

- REM-06-139
- `design-notes/06-migration-and-portability-model.md`, Section 18

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-121

### Title

Partial Export Cannot Substantiate Full Migration

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A partial export **MUST NOT** be used to claim that full migration has occurred.

### Rationale

A limited export cannot substantiate the continuity and completeness claims required for full migration.

### Source

- REM-06-140
- `design-notes/06-migration-and-portability-model.md`, Section 18

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-122

### Title

Reject Falsely Complete Migration

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Destination Provider **SHOULD** reject a migration marked `complete` when required repository components are missing.

### Rationale

Rejecting a falsely complete package prevents activation on an export whose declared scope is contradicted by missing required components.

### Source

- REM-06-141
- `design-notes/06-migration-and-portability-model.md`, Section 18

### Related Invariants

- CI-08
- AI-04
- AI-10

---

# 4. Non-Normative Accounting

## REM-06-138 — Export-manifest JSON example

The Section 17 JSON object remains a **non-normative example**. It generates no `REL-MIG` identifier. Its illustrative field names and sample values do not replace the normative manifest declarations.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-113`–`REM-06-141`.
- All 29 REM entries are represented or explicitly accounted for.
- Sections 19–20 are excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-094`.
- Current range: `REL-MIG-095`–`REL-MIG-122`.
- The 28 identifiers are continuous and unique.

### Normative-strength verification

- Provider-independent export remains mandatory.
- Export contents and manifest fields retain `SHOULD`.
- Permitted remote references retain `MAY`.
- Completeness identification retains `MUST`.
- False full-migration claims retain `MUST NOT`.
- The manifest example remains non-normative.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section. No later snapshot requirement is imported.

---

# Editorial Review Notes

Part 6 ensures an export can be transferred and interpreted independently of the Source Provider, while making its scope, integrity and completeness visible before import.

This part is ready for founder review and later canonical assembly.

