# REM-06 Part 4 — Migration and Portability Requirement Extraction Matrix (Sections 16–20)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 16–20 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Recommended package content, examples and conditional history requirements retain their original status.

---

## Extraction scope

This part covers:

16. Export package
17. Export manifest
18. Export completeness
19. Export while repository remains active
20. Migration snapshot

Requirement identifiers continue from Part 3, beginning with `REM-06-113`.

---

# 16. Export package

## REM-06-113 — Provider-independent export package

**Source**  
Section 16: “The source provider must produce a provider-independent export package.”

**Requirement**  
The Source Provider MUST produce a provider-independent export package.

**Classification**  
Export requirement; provider independence; data portability.

---

## REM-06-114 — Identity content in a complete export

**Source**  
Section 16: a complete export “should contain” an `identity/` section with the current document and document history.

**Requirement**  
A complete export SHOULD contain the current Identity Document and applicable Identity Document history.

**Classification**  
Recommended export content; identity continuity; history.

---

## REM-06-115 — Repository content in a complete export

**Source**  
Section 16: a complete export “should contain” repository metadata, head, commits, records and tombstones.

**Requirement**  
A complete export SHOULD contain repository metadata, the Repository Head, commits, records and tombstones.

**Classification**  
Recommended export content; repository continuity; canonical state.

---

## REM-06-116 — Blob content in a complete export

**Source**  
Section 16: a complete export “should contain” a blob manifest and blob objects.

**Requirement**  
A complete export SHOULD contain a blob manifest and the blob objects included in the migration scope.

**Classification**  
Recommended export content; blobs; data portability.

---

## REM-06-117 — Schemas in a complete export

**Source**  
Section 16: a complete export “should contain” a `schemas/` section.

**Requirement**  
A complete export SHOULD contain the schemas required to preserve and interpret the exported content.

**Classification**  
Recommended export content; schemas; interoperability.

---

## REM-06-118 — Permission state in a complete export

**Source**  
Section 16: a complete export “should contain” a `permissions/` section.

**Requirement**  
A complete export SHOULD contain permission state included in the authorised migration scope.

**Classification**  
Recommended export content; Permission Grants; application continuity.

---

## REM-06-119 — Relationship state in a complete export

**Source**  
Section 16: a complete export “should contain” a `relationships/` section.

**Requirement**  
A complete export SHOULD contain relationship state included in the authorised migration scope.

**Classification**  
Recommended export content; relationships; relationship portability.

---

## REM-06-120 — Verification material in a complete export

**Source**  
Section 16: a complete export “should contain” a `verification/` section.

**Requirement**  
A complete export SHOULD contain the verification material required to validate the exported content.

**Classification**  
Recommended export content; verification; integrity.

---

## REM-06-121 — Migration material in a complete export

**Source**  
Section 16: a complete export “should contain” a `migration/` section.

**Requirement**  
A complete export SHOULD contain the applicable migration authority and migration-state material.

**Classification**  
Recommended export content; migration provenance; authority.

---

## REM-06-122 — References may replace embedded data where permitted

**Source**  
Section 16: “Some sections may contain references rather than embedded data where the migration model permits remote transfer.”

**Requirement**  
An export section MAY contain references rather than embedded data where the migration model permits remote transfer.

**Classification**  
Qualified export representation; remote transfer; extensibility.

**Notes**  
The use of references does not waive later availability, integrity or completeness requirements.

---

# 17. Export manifest

## REM-06-123 — Export format version declaration

**Source**  
Section 17: “The export manifest should declare: export format version”.

**Requirement**  
The export manifest SHOULD declare the export format version.

**Classification**  
Recommended manifest field; versioning; interoperability.

---

## REM-06-124 — Relay Identifier declaration

**Source**  
Section 17: “The export manifest should declare: Relay Identifier”.

**Requirement**  
The export manifest SHOULD declare the Relay Identifier.

**Classification**  
Recommended manifest field; identity continuity; traceability.

---

## REM-06-125 — Repository Identifier declaration

**Source**  
Section 17: “The export manifest should declare: Repository Identifier”.

**Requirement**  
The export manifest SHOULD declare the Repository Identifier.

**Classification**  
Recommended manifest field; repository continuity; traceability.

---

## REM-06-126 — Source Provider declaration

**Source**  
Section 17: “The export manifest should declare: source provider”.

**Requirement**  
The export manifest SHOULD declare the Source Provider.

**Classification**  
Recommended manifest field; provider provenance; accountability.

---

## REM-06-127 — Export creation-time declaration

**Source**  
Section 17: “The export manifest should declare: export creation time”.

**Requirement**  
The export manifest SHOULD declare the export creation time.

**Classification**  
Recommended manifest field; temporal provenance; auditability.

---

## REM-06-128 — Included-services declaration

**Source**  
Section 17: “The export manifest should declare: included services”.

**Requirement**  
The export manifest SHOULD declare the services included in the export.

**Classification**  
Recommended manifest field; scope transparency; completeness.

---

## REM-06-129 — Excluded-services declaration

**Source**  
Section 17: “The export manifest should declare: excluded services”.

**Requirement**  
The export manifest SHOULD declare the services excluded from the export.

**Classification**  
Recommended manifest field; scope transparency; limitation disclosure.

---

## REM-06-130 — Current Repository Head declaration

**Source**  
Section 17: “The export manifest should declare: current Repository Head”.

**Requirement**  
The export manifest SHOULD declare the current Repository Head represented by the export.

**Classification**  
Recommended manifest field; repository state; integrity.

---

## REM-06-131 — Record-count declaration

**Source**  
Section 17: “The export manifest should declare: number of records”.

**Requirement**  
The export manifest SHOULD declare the number of records included in the export.

**Classification**  
Recommended manifest field; record accounting; completeness.

---

## REM-06-132 — Blob-count declaration

**Source**  
Section 17: “The export manifest should declare: number ... of blobs”.

**Requirement**  
The export manifest SHOULD declare the number of blobs included in the export.

**Classification**  
Recommended manifest field; blob accounting; completeness.

---

## REM-06-133 — Total blob-size declaration

**Source**  
Section 17: “The export manifest should declare: ... total size of blobs”.

**Requirement**  
The export manifest SHOULD declare the total size of blobs included in the export.

**Classification**  
Recommended manifest field; blob accounting; transfer planning.

---

## REM-06-134 — Encryption-state declaration

**Source**  
Section 17: “The export manifest should declare: encryption state”.

**Requirement**  
The export manifest SHOULD declare the encryption state of exported material.

**Classification**  
Recommended manifest field; encryption; security metadata.

---

## REM-06-135 — Included grant-state declaration

**Source**  
Section 17: “The export manifest should declare: included grant state”.

**Requirement**  
The export manifest SHOULD declare the Permission Grant state included in the export.

**Classification**  
Recommended manifest field; Permission Grants; application continuity.

---

## REM-06-136 — Integrity-root declaration

**Source**  
Section 17: “The export manifest should declare: integrity root”.

**Requirement**  
The export manifest SHOULD declare an integrity root for the exported content.

**Classification**  
Recommended manifest field; integrity; verification.

---

## REM-06-137 — Completeness declaration

**Source**  
Section 17: “The export manifest should declare: completeness declaration.”

**Requirement**  
The export manifest SHOULD declare the completeness classification of the export.

**Classification**  
Recommended manifest field; completeness; migration status.

---

## REM-06-138 — Export-manifest JSON is non-normative

**Source**  
Section 17 introduces a manifest JSON object with “Example”.

**Requirement**  
**Non-normative Example:** an export manifest may use fields and values resembling the Section 17 JSON object to report format, identity, repository, provider, creation time, head, record and blob totals, completeness and integrity root.

**Classification**  
Non-normative; illustrative serialisation; export manifest.

**Notes**  
The example does not establish final field names or a complete normative schema.

---

# 18. Export completeness

## REM-06-139 — Export completeness classification

**Source**  
Section 18: “An export must identify whether it is” complete, partial, public-only, collection-limited, date-limited, metadata-only or a recovery export.

**Requirement**  
An export MUST identify its completeness classification as `complete`, `partial`, `public-only`, `collection-limited`, `date-limited`, `metadata-only`, `recovery export` or another protocol-defined classification that communicates equivalent scope precisely.

**Classification**  
Completeness; export classification; scope transparency.

**Notes**  
The listed values are source-defined classifications. Any later extension must remain unambiguous and must not weaken the distinction between full and limited exports.

---

## REM-06-140 — Partial export cannot substantiate full migration

**Source**  
Section 18: “A partial export must not be used to claim that full migration has occurred.”

**Requirement**  
A partial export MUST NOT be used to claim that full migration has occurred.

**Classification**  
Compliance boundary; completeness; truthful claims.

---

## REM-06-141 — Reject falsely complete migration

**Source**  
Section 18: “The destination should reject a migration marked complete when required repository components are missing.”

**Requirement**  
The Destination Provider SHOULD reject a migration marked `complete` when required repository components are missing.

**Classification**  
Recommended validation; completeness enforcement; destination responsibility.

---

# 19. Export while repository remains active

## REM-06-142 — Repository may remain writable during initial export

**Source**  
Section 19: “A repository may continue receiving writes while the initial export is produced.”

**Requirement**  
A repository MAY continue receiving writes while the initial export is produced.

**Classification**  
Qualified migration behaviour; active repository; availability.

---

## REM-06-143 — Active-repository export represents a specific head

**Source**  
Section 19: “In that case, the export represents a specific Repository Head.”

**Requirement**  
Where a repository continues receiving writes during export, the export MUST represent a specific Repository Head.

**Classification**  
Snapshot boundary; repository state; integrity.

---

## REM-06-144 — Initial export-head notation is non-normative

**Source**  
Section 19 introduces an “Initial export head” hash with “Example”.

**Requirement**  
**Non-normative Example:** an initial export may identify its Repository Head using a content-hash notation resembling the Section 19 example.

**Classification**  
Non-normative; illustrative notation; repository head.

---

## REM-06-145 — Post-export-head commits transfer during final synchronisation

**Source**  
Section 19: “Any commits created after that head must be transferred during final synchronisation.”

**Requirement**  
Every valid commit created after the initial export’s Repository Head MUST be transferred during final synchronisation.

**Classification**  
Commit continuity; final synchronisation; migration completeness.

---

## REM-06-146 — Ordered migration delta

**Source**  
Section 19: “The source must retain an ordered migration delta.”

**Requirement**  
The Source Provider MUST retain an ordered migration delta for commits created after the initial export head.

**Classification**  
Source responsibility; commit ordering; synchronisation.

---

# 20. Migration snapshot

## REM-06-147 — Initial export creates a Migration Snapshot

**Source**  
Section 20: “The initial export creates a Migration Snapshot.”

**Requirement**  
The initial export MUST create a Migration Snapshot.

**Classification**  
Snapshot model; initial export; migration state.

---

## REM-06-148 — Snapshot state at a defined commit

**Source**  
Section 20: “The snapshot contains the complete repository state as of a defined commit.”

**Requirement**  
The Migration Snapshot MUST contain the complete repository state represented by a defined commit.

**Classification**  
Snapshot content; commit boundary; completeness.

---

## REM-06-149 — Snapshot internal consistency

**Source**  
Section 20: “The snapshot must be: internally consistent”.

**Requirement**  
The Migration Snapshot MUST be internally consistent.

**Classification**  
Snapshot integrity; consistency; verification.

---

## REM-06-150 — Snapshot verifiability

**Source**  
Section 20: “The snapshot must be: verifiable”.

**Requirement**  
The Migration Snapshot MUST be verifiable.

**Classification**  
Snapshot integrity; verifiability; migration assurance.

---

## REM-06-151 — Snapshot linkage to Repository Head

**Source**  
Section 20: “The snapshot must be: linked to a Repository Head”.

**Requirement**  
The Migration Snapshot MUST be linked to a Repository Head.

**Classification**  
Snapshot integrity; Repository Head; traceability.

---

## REM-06-152 — Snapshot reproducibility where required

**Source**  
Section 20: “The snapshot must be: reproducible from the included commit history where required.”

**Requirement**  
Where commit-history reproducibility is required, the Migration Snapshot MUST be reproducible from the included commit history.

**Classification**  
Conditional requirement; reproducibility; commit history.

---

## REM-06-153 — Snapshot import precedes final synchronisation

**Source**  
Section 20: “The destination imports the snapshot before final synchronisation.”

**Requirement**  
The Destination Provider MUST import the Migration Snapshot before final synchronisation.

**Classification**  
Migration ordering; destination responsibility; synchronisation precondition.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 16–20 of `design-notes/06-migration-and-portability-model.md`.
- Section 21 and later incremental-transfer requirements were excluded as independent requirements.
- Directory trees, JSON and hash notation introduced as examples remain non-normative or recommended rather than silently finalised as schemas.

## Numbering verification

- Previous final requirement: `REM-06-112`.
- First requirement in this part: `REM-06-113`.
- Final requirement in this part: `REM-06-153`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Manifest fields were extracted separately because each is independently reportable and verifiable.
- Notes preserve remote-reference, completeness and conditional-reproducibility qualifications.

## Normative-language verification

- The provider-independent export-package obligation remains `MUST`.
- Package contents and manifest declarations introduced by “should” remain `SHOULD` requirements.
- Remote references and continued writes introduced by “may” remain `MAY` permissions.
- Examples remain explicitly non-normative.
- “Where required” remains attached to snapshot reproducibility.

## Editorial verification

- Export portability is independent of the Source Provider’s proprietary representation.
- Export and manifest scope remain explicit, including exclusions and completeness.
- Partial exports cannot substantiate full-migration claims.
- Writes after the export head remain ordered and transferable through final synchronisation.
- Migration Snapshots remain consistent, verifiable, head-linked and imported before final synchronisation.
