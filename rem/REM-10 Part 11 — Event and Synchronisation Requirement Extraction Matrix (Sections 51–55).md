# REM-10 Part 11 — Event and Synchronisation Requirement Extraction Matrix (Sections 51–55)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 51–55 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-155`.

---

## Extraction scope

This part covers cursor portability, Synchronisation, Synchronisation modes, Synchronisation anchors and incremental Synchronisation.

Requirement identifiers continue at `REM-10-156`.

---

## REM-10-156 — Provider-specific cursor portability boundary

**Source**  
Section 51 states that Provider-specific cursor formats may not be portable.

**Requirement**  
A Provider-specific Event Cursor MUST NOT be assumed to be portable to another Provider.

**Classification**  
Event Cursor; Provider migration; portability boundary.

---

## REM-10-157 — Migration continuity references

**Source**  
Section 51 states that during migration subscribers may use four named continuity references.

**Requirement**  
During migration, subscribers MAY use:

1. the final source Event Cursor;
2. the final source Repository Head;
3. the destination starting Event Cursor; and
4. migration-receipt mapping.

**Classification**  
Migration; subscriber continuity; permitted references.

---

## REM-10-158 — Repository Head as stronger continuity anchor

**Source**  
Section 51 states that the Repository Head is the stronger continuity anchor.

**Requirement**  
A migrated Repository Head SHOULD be preferred over a Provider-specific Event Cursor as the cross-Provider continuity anchor.

**Classification**  
Repository Head; migration continuity; anchor preference.

---

## REM-10-159 — Synchronisation definition

**Source**  
Section 52 defines Synchronisation as bringing a local or remote copy into agreement with canonical Repository state.

**Requirement**  
Synchronisation MUST be treated as the process of bringing a local or remote copy into agreement with canonical Repository state.

**Classification**  
Synchronisation; canonical Repository state; core definition.

---

## REM-10-160 — Synchronising systems are non-normative examples

**Source**  
Section 52 lists Application caches, mobile devices, desktop clients, read-only Mirrors, backup Providers, search Indexes, destination Providers and offline workspaces as possible synchronising systems.

**Requirement**  
**Non-normative Examples:** a synchronising system may be an Application cache, mobile device, desktop client, read-only Mirror, backup Provider, search Index, destination Provider or offline workspace.

**Classification**  
Non-normative; illustrative synchronising systems; Synchronisation.

---

## REM-10-161 — Supported Synchronisation modes

**Source**  
Section 53 states that Relay should support six named Synchronisation modes.

**Requirement**  
Relay SHOULD support:

1. full Synchronisation of the complete Repository or authorised scope;
2. incremental Synchronisation after a known Commit or Event Cursor;
3. collection Synchronisation of selected collections;
4. Record Synchronisation of one specific Record;
5. Snapshot Synchronisation at a declared Repository Head; and
6. Event-assisted Synchronisation that retrieves identified canonical objects.

**Classification**  
Synchronisation modes; protocol support; recommendation.

---

## REM-10-162 — Verifiable Synchronisation anchor

**Source**  
Section 54 states that a synchronising system should store a verifiable anchor and lists five possible forms.

**Requirement**  
A synchronising system SHOULD store a verifiable anchor such as:

1. a Repository Head;
2. the last processed Commit;
3. an Event Cursor;
4. a Snapshot Identifier; or
5. a Record version.

**Classification**  
Synchronisation anchor; verifiability; recommendation.

---

## REM-10-163 — Preferred Repository anchor

**Source**  
Section 54 states that the preferred Repository-level anchor is the last verified Commit Identifier.

**Requirement**  
A synchronising system SHOULD use the last verified Commit Identifier as its Repository-level Synchronisation anchor.

**Classification**  
Repository Synchronisation; Commit Identifier; preferred anchor.

---

## REM-10-164 — Event Cursor insufficiency qualification

**Source**  
Section 54 states that an Event Cursor alone may be insufficient if Event retention expires or streams change Providers.

**Requirement**  
A synchronising system MUST NOT assume that an Event Cursor alone is sufficient when Event retention has expired or the Event Stream has changed Providers.

**Classification**  
Event Cursor; retention and Provider change; anchor limitation.

---

## REM-10-165 — Incremental Synchronisation example is non-normative

**Source**  
Section 55 illustrates a consumer requesting canonical Commits after a verified head, receiving successive Commits, and verifying and applying them in order.

**Requirement**  
**Non-normative Example:** a consumer may request canonical Commits after a verified Repository Head and verify and apply the returned Commits in order.

**Classification**  
Non-normative; incremental Synchronisation; Commit sequence.

---

## REM-10-166 — Incremental Commit verification and ordering

**Source**  
Section 55 states that the consumer verifies and applies returned Commits in order.

**Requirement**  
A consumer performing incremental Repository Synchronisation MUST verify returned Commits and apply them in canonical order.

**Classification**  
Incremental Synchronisation; Commit verification; canonical order.

---

## REM-10-167 — Commit Synchronisation strength is non-normative rationale

**Source**  
Section 55 states that verified incremental Commit Synchronisation is stronger than relying only on Record-update notifications.

**Requirement**  
**Non-normative Rationale:** verified incremental Commit Synchronisation provides stronger canonical continuity than reliance only on Record-update notifications.

**Classification**  
Non-normative; Synchronisation assurance; rationale.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 51–55; Section 56 and later Snapshot requirements are excluded.
- Synchronising-system examples, the incremental exchange and comparative assurance remain non-normative.
- No cursor format, migration-receipt format, Snapshot Identifier or Synchronisation endpoint is selected.

## Numbering verification

- Previous endpoint: `REM-10-155`.
- Current range: `REM-10-156` through `REM-10-167`.
- Twelve identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All four migration references, six Synchronisation modes and five anchor forms remain represented.
- Cursor portability and canonical Commit ordering remain independently traceable.

## Normative-language verification

- Provider-specific cursor portability is not assumed.
- Migration references remain permissions.
- Repository Head and last verified Commit preferences retain recommendation strength.
- Event Cursor insufficiency retains both retention-expiry and Provider-change qualifications.
- Incremental consumers verify Commits and apply canonical order.

## Non-normative verification

- No literal Repository Head, cursor, Commit value, Synchronisation request or response format is standardised.

## Editorial verification

- Synchronisation targets canonical Repository state.
- Events assist Synchronisation without replacing canonical Commit verification.
- Cross-Provider continuity uses stronger anchors than Provider-specific cursors.
