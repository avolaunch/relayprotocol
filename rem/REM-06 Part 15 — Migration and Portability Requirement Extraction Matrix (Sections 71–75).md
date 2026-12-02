# REM-06 Part 15 — Migration and Portability Requirement Extraction Matrix (Sections 71–75)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 71–75 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Replica and mirror examples remain non-normative, collection-level deferral remains provisional to Relay v0.1, and the example checkpoint remains illustrative.

---

## Extraction scope

This part covers:

71. Collection migration
72. Replication versus migration
73. Mirror service
74. Migration performance
75. Transfer checkpoint

Requirement identifiers continue from Part 14, beginning with `REM-06-450`.

---

# 71. Collection migration

## REM-06-450 — Collection migration requires distributed-repository support

**Source**  
Section 71: “A collection may be moved to another provider only if the identity and repository model supports distributed repositories.”

**Requirement**  
A collection MAY be moved operationally to another Provider only if the Identity and Repository Models support distributed repositories.

**Classification**  
Conditional collection-migration permission; distributed repositories; model dependency.

---

## REM-06-451 — Relay v0.1 may defer collection-level operational migration

**Source**  
Section 71: “Because Relay v0.1 assumes one canonical primary repository, collection-level operational migration may be deferred.”

**Requirement**  
**Provisional — Relay v0.1:** Relay v0.1 MAY defer collection-level operational migration while it assumes one canonical primary repository.

**Classification**  
Provisional version deferral; collection migration; canonical repository.

---

## REM-06-452 — Collection export and backup may remain supported

**Source**  
Section 71: “Collection-level export and backup may still be supported.”

**Requirement**  
Collection-level export and backup MAY remain supported even where collection-level operational migration is deferred.

**Classification**  
Capability permission; collection export; collection backup.

---

# 72. Replication versus migration

## REM-06-453 — Replication definition

**Source**  
Section 72: “Replication creates an additional copy.”

**Requirement**  
For this model, replication is the creation of an additional copy without itself changing operational authority.

**Classification**  
Definition; replication; additional copy.

---

## REM-06-454 — Migration definition distinguishes authority change

**Source**  
Section 72: “Migration changes operational authority.”

**Requirement**  
For this model, migration changes operational authority.

**Classification**  
Definition; migration; operational authority.

---

## REM-06-455 — Replica roles are non-normative examples

**Source**  
Section 72 lists backup, cache, read-only mirror, disaster-recovery copy and search index as possible replica roles.

**Requirement**  
**Non-normative Example:** a replica may operate as a backup, cache, read-only mirror, disaster-recovery copy or search index.

**Classification**  
Non-normative; illustrative replica roles; replication.

---

## REM-06-456 — Complete replica does not become canonical automatically

**Source**  
Section 72: “A replica does not become canonical merely because it has a complete copy.”

**Requirement**  
A replica MUST NOT be treated as canonical merely because it contains a complete copy.

**Classification**  
Canonical-authority invariant; replica completeness; authority separation.

---

## REM-06-457 — Identify canonical provider

**Source**  
Section 72: “The protocol must clearly identify: canonical provider”.

**Requirement**  
The protocol MUST clearly identify the canonical Provider.

**Classification**  
Mandatory replication metadata; canonical Provider; authority discovery.

---

## REM-06-458 — Identify replica provider

**Source**  
Section 72: “The protocol must clearly identify: replica provider”.

**Requirement**  
The protocol MUST clearly identify each Replica Provider.

**Classification**  
Mandatory replication metadata; Replica Provider; provenance.

---

## REM-06-459 — Identify replica freshness

**Source**  
Section 72: “The protocol must clearly identify: replica freshness”.

**Requirement**  
The protocol MUST clearly identify the freshness of each replica.

**Classification**  
Mandatory replication metadata; freshness; state currency.

---

## REM-06-460 — Identify replica activation capability

**Source**  
Section 72: “The protocol must clearly identify: whether the replica may be activated.”

**Requirement**  
The protocol MUST clearly identify whether each replica may be activated.

**Classification**  
Mandatory replication metadata; activation capability; recovery authority.

---

# 73. Mirror service

## REM-06-461 — User may authorise public read-only mirror

**Source**  
Section 73: “A user may authorise a public read-only mirror.”

**Requirement**  
A user MAY authorise a public read-only mirror.

**Classification**  
User permission; public mirror; read-only service.

---

## REM-06-462 — Mirror benefits are non-normative examples

**Source**  
Section 73 states that a mirror may improve availability, geographic performance, resilience and censorship resistance.

**Requirement**  
**Non-normative Example:** a public read-only mirror may improve availability, geographic performance, resilience or censorship resistance.

**Classification**  
Non-normative; illustrative mirror benefits; service resilience.

---

## REM-06-463 — Mirror preserves canonical Record URIs

**Source**  
Section 73: “The mirror must preserve: canonical Record URIs”.

**Requirement**  
A public read-only mirror MUST preserve canonical Record URIs.

**Classification**  
Mandatory mirror property; Record URI continuity; canonical references.

---

## REM-06-464 — Mirror preserves source Repository Identifier

**Source**  
Section 73: “The mirror must preserve: source Repository Identifier”.

**Requirement**  
A public read-only mirror MUST preserve the source Repository Identifier.

**Classification**  
Mandatory mirror property; Repository Identifier; source provenance.

---

## REM-06-465 — Mirror preserves observed Repository Head

**Source**  
Section 73: “The mirror must preserve: observed Repository Head”.

**Requirement**  
A public read-only mirror MUST preserve the observed Repository Head.

**Classification**  
Mandatory mirror property; Repository Head; observed state.

---

## REM-06-466 — Mirror preserves freshness information

**Source**  
Section 73: “The mirror must preserve: freshness information.”

**Requirement**  
A public read-only mirror MUST preserve freshness information.

**Classification**  
Mandatory mirror property; freshness; state currency.

---

## REM-06-467 — Mirror cannot accept canonical writes

**Source**  
Section 73: “It must not accept canonical writes.”

**Requirement**  
A public read-only mirror MUST NOT accept canonical writes.

**Classification**  
Mirror authority invariant; write prohibition; canonical authority.

---

# 74. Migration performance

## REM-06-468 — Support resumable transfers

**Source**  
Section 74: “The protocol should support: resumable transfers”.

**Requirement**  
The protocol SHOULD support resumable migration transfers.

**Classification**  
Recommended performance capability; resumability; transfer recovery.

---

## REM-06-469 — Support chunked blobs

**Source**  
Section 74: “The protocol should support: chunked blobs”.

**Requirement**  
The protocol SHOULD support chunked blob transfer.

**Classification**  
Recommended performance capability; blob chunking; transfer efficiency.

---

## REM-06-470 — Support deduplication

**Source**  
Section 74: “The protocol should support: deduplication”.

**Requirement**  
The protocol SHOULD support deduplication during migration.

**Classification**  
Recommended performance capability; deduplication; transfer efficiency.

---

## REM-06-471 — Support parallel verification

**Source**  
Section 74: “The protocol should support: parallel verification”.

**Requirement**  
The protocol SHOULD support parallel migration verification.

**Classification**  
Recommended performance capability; parallel verification; throughput.

---

## REM-06-472 — Support compression

**Source**  
Section 74: “The protocol should support: compression”.

**Requirement**  
The protocol SHOULD support compression during migration transfer.

**Classification**  
Recommended performance capability; compression; transfer efficiency.

---

## REM-06-473 — Support incremental commits

**Source**  
Section 74: “The protocol should support: incremental commits”.

**Requirement**  
The protocol SHOULD support incremental commits during migration.

**Classification**  
Recommended performance capability; incremental commits; migration progress.

---

## REM-06-474 — Support transfer checkpoints

**Source**  
Section 74: “The protocol should support: transfer checkpoints.”

**Requirement**  
The protocol SHOULD support migration transfer checkpoints.

**Classification**  
Recommended performance capability; checkpoints; resumability.

---

## REM-06-475 — Network failure should not restart large migration

**Source**  
Section 74: “A failed network connection should not require restarting a multi-terabyte migration.”

**Requirement**  
A failed network connection SHOULD NOT require a multi-terabyte migration to restart from the beginning.

**Classification**  
Recommended failure behaviour; network interruption; large migration.

---

# 75. Transfer checkpoint

## REM-06-476 — Destination may record verified checkpoints

**Source**  
Section 75: “A destination may record verified checkpoints”.

**Requirement**  
The Destination Provider MAY record verified migration checkpoints.

**Classification**  
Destination permission; verified checkpoint; transfer progress.

---

## REM-06-477 — Transfer checkpoint is a non-normative example

**Source**  
Section 75 provides an example checkpoint containing a migration identifier, last verified commit, verified-blob count, remaining-blob count and update time.

**Requirement**  
**Non-normative Example:** a verified migration checkpoint may record the migration identifier, last verified commit, verified-blob count, remaining-blob count and update time.

**Classification**  
Non-normative; illustrative checkpoint content; transfer progress.

---

## REM-06-478 — Checkpoint cannot be mistaken for completion

**Source**  
Section 75: “Checkpoints must not be mistaken for completed migration.”

**Requirement**  
A migration checkpoint MUST NOT be treated as evidence that migration is complete.

**Classification**  
Checkpoint invariant; completion status; migration lifecycle.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 71–75 of `design-notes/06-migration-and-portability-model.md`.
- Section 76 and later progress-reporting requirements were excluded.
- Collection migration remains conditional on distributed-repository support, and the Relay v0.1 deferral remains provisional.

## Numbering verification

- Previous final requirement: `REM-06-449`.
- First requirement in this part: `REM-06-450`.
- Final requirement in this part: `REM-06-478`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Replica metadata, mirror invariants and performance capabilities were extracted separately because each is independently verifiable.
- Replica roles, mirror benefits and checkpoint content remain explicitly non-normative examples.

## Normative-language verification

- Collection export, user-authorised mirrors and checkpoint recording remain `MAY` permissions.
- Replica authority, mirror preservation, canonical-write prohibition and checkpoint status remain mandatory.
- Performance capabilities and network-failure behaviour retain `SHOULD` strength.
- Relay v0.1 collection-migration deferral remains explicitly provisional.

## Editorial verification

- Replication remains distinct from migration because copying alone does not change operational authority.
- Complete replicas cannot silently become canonical.
- Mirrors preserve canonical references and freshness while remaining unable to accept canonical writes.
- Large migrations can be resumed and checkpointed without treating intermediate progress as completion.
