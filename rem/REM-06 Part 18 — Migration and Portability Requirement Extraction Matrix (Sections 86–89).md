# REM-06 Part 18 — Migration and Portability Requirement Extraction Matrix (Sections 86–89)

## Document status

**Canonical editorial extraction**

This document extracts the final protocol material from Sections 86–89 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. The emergency scenario remains non-normative, all twelve open design questions remain unresolved, and every Relay v0.1 decision remains explicitly provisional. No open question has been silently resolved.

---

## Extraction scope

This part covers Sections 86–89: emergency migration compliance, open design questions, provisional Relay v0.1 decisions and the core migration principle.

Requirement identifiers continue from Part 17, beginning with `REM-06-573`.

---

# 86. Emergency migration compliance scenario

## REM-06-573 — Emergency restore is a non-normative compliance scenario

**Source**  
Section 86 describes Alice restoring a verified recovery export at Repository Head 98 after Provider A disappears, disclosing that commits 99 and 100 are unavailable, retaining the same Relay Identifier and reconnecting applications through Provider B.

**Requirement**  
**Non-normative Example:** an emergency migration may restore the last verified Repository Head, disclose unrecoverable later commits, preserve the Relay Identifier, publish a replacement Identity Document and reconnect applications through the replacement Provider.

**Classification**  
Non-normative; illustrative emergency compliance scenario; incomplete record continuity.

**Notes**  
The scenario demonstrates emergency Identity continuity while explicitly acknowledging incomplete record continuity.

---

# 87. Open design questions

## REM-06-574 — Open question — Identity resolution

**Source**  
Section 87.1: “What mechanism allows a Controller to publish a new Identity Document when the current Provider has disappeared?”

**Requirement**  
**Open Question:** What mechanism allows a Controller to publish a new Identity Document when the current Provider has disappeared?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

## REM-06-575 — Open question — Migration authority

**Source**  
Section 87.2: “What exact combination of keys, devices or Recovery Authorities should be required for migration?”

**Requirement**  
**Open Question:** What exact combination of keys, devices or Recovery Authorities should be required for migration?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

## REM-06-576 — Open question — Grant portability

**Source**  
Section 87.3: “Should Permission Grants be signed portable records, or should each Destination Provider require re-authorisation?”

**Requirement**  
**Open Question:** Should Permission Grants be signed portable records, or should each Destination Provider require re-authorisation?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

## REM-06-577 — Open question — Application transition

**Source**  
Section 87.4: “How long should Source Provider redirects and read-only token support remain active?”

**Requirement**  
**Open Question:** How long should Source Provider redirects and read-only token support remain active?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

## REM-06-578 — Open question — Private encryption

**Source**  
Section 87.5: “How should encryption keys be transferred or rewrapped without exposing private content?”

**Requirement**  
**Open Question:** How should encryption keys be transferred or rewrapped without exposing private content?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

## REM-06-579 — Open question — Blob activation threshold

**Source**  
Section 87.6: “Must every blob be transferred before cutover, or may non-essential blobs remain temporarily remote?”

**Requirement**  
**Open Question:** Must every blob be transferred before cutover, or may non-essential blobs remain temporarily remote?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

## REM-06-580 — Open question — Zero-downtime writes

**Source**  
Section 87.7: “Should the protocol eventually define temporary dual-provider coordination?”

**Requirement**  
**Open Question:** Should the protocol eventually define temporary dual-provider coordination?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

## REM-06-581 — Open question — Recovery replicas

**Source**  
Section 87.8: “Should compliant Providers be required to support an independent backup or user-held recovery export?”

**Requirement**  
**Open Question:** Should compliant Providers be required to support an independent backup or user-held recovery export?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

## REM-06-582 — Open question — Fork resolution

**Source**  
Section 87.9: “What evidence determines which branch had valid authority during split-brain migration?”

**Requirement**  
**Open Question:** What evidence determines which branch had valid authority during split-brain migration?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

## REM-06-583 — Open question — Legal portability limits

**Source**  
Section 87.10: “How should Providers represent records that cannot legally move to a selected jurisdiction?”

**Requirement**  
**Open Question:** How should Providers represent records that cannot legally move to a selected jurisdiction?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

## REM-06-584 — Open question — Partial-service migration

**Source**  
Section 87.11: “When should Relay support independent Providers for Identity, repository, vault and blobs?”

**Requirement**  
**Open Question:** When should Relay support independent Providers for Identity, repository, vault and blobs?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

## REM-06-585 — Open question — Migration pricing

**Source**  
Section 87.12: “Should Providers be permitted to charge reasonable transfer costs, and how should anti-lock-in rules be expressed?”

**Requirement**  
**Open Question:** Should Providers be permitted to charge reasonable transfer costs, and how should anti-lock-in rules be expressed?

**Classification**  
Unresolved design question; Migration and Portability Model; founder or later specification decision.

---

# 88. Provisional decisions for v0.1

## REM-06-586 — Provisional v0.1 — One primary active Provider

**Source**  
Section 88 provisionally assumes that one primary active Relay Provider at a time.

**Requirement**  
Relay v0.1 provisionally assumes one primary active Relay Provider at a time.

**Classification**  
Provisional authority model; primary Provider; single active authority.

---

## REM-06-587 — Provisional v0.1 — High-authority Controller approval

**Source**  
Section 88 provisionally assumes that migration is approved through a high-authority controller action.

**Requirement**  
Relay v0.1 provisionally assumes that migration is approved through a high-authority Controller action.

**Classification**  
Provisional authorisation model; Controller action; high authority.

---

## REM-06-588 — Provisional v0.1 — Complete provider-independent export

**Source**  
Section 88 provisionally assumes that the source produces a complete provider-independent export.

**Requirement**  
Relay v0.1 provisionally assumes that the Source Provider produces a complete provider-independent export.

**Classification**  
Provisional export model; provider independence; complete export.

---

## REM-06-589 — Provisional v0.1 — Destination verification before activation

**Source**  
Section 88 provisionally assumes that the destination verifies the repository before activation.

**Requirement**  
Relay v0.1 provisionally assumes that the Destination Provider verifies the repository before activation.

**Classification**  
Provisional activation model; destination verification; repository integrity.

---

## REM-06-590 — Provisional v0.1 — Incremental synchronisation follows initial transfer

**Source**  
Section 88 provisionally assumes that the initial transfer is followed by incremental synchronisation.

**Requirement**  
Relay v0.1 provisionally assumes that the initial transfer is followed by incremental synchronisation.

**Classification**  
Provisional transfer model; incremental synchronisation; final state.

---

## REM-06-591 — Provisional v0.1 — Short write freeze is acceptable

**Source**  
Section 88 provisionally assumes that a short write freeze is acceptable.

**Requirement**  
Relay v0.1 provisionally assumes that a short write freeze is acceptable.

**Classification**  
Provisional cutover model; write freeze; service interruption.

---

## REM-06-592 — Provisional v0.1 — Identity Document update performs cutover

**Source**  
Section 88 provisionally assumes that the Identity Document update performs the authoritative cutover.

**Requirement**  
Relay v0.1 provisionally assumes that the Identity Document update performs the authoritative cutover.

**Classification**  
Provisional cutover model; Identity Document; authority change.

---

## REM-06-593 — Provisional v0.1 — Stable identifiers and Record URIs are preserved

**Source**  
Section 88 provisionally assumes that stable Relay Identifiers, Repository Identifiers and Record URIs are preserved.

**Requirement**  
Relay v0.1 provisionally assumes preservation of stable Relay Identifiers, Repository Identifiers and Record URIs.

**Classification**  
Provisional continuity model; stable identifiers; Record URIs.

---

## REM-06-594 — Provisional v0.1 — Provider-specific tokens are replaced

**Source**  
Section 88 provisionally assumes that provider-specific tokens are replaced after migration.

**Requirement**  
Relay v0.1 provisionally assumes that Provider-specific tokens are replaced after migration.

**Classification**  
Provisional credential model; provider tokens; replacement.

---

## REM-06-595 — Provisional v0.1 — Compatible Permission Grants may continue

**Source**  
Section 88 provisionally assumes that compatible Permission Grants may continue.

**Requirement**  
**Provisional — Relay v0.1:** compatible Permission Grants MAY continue after migration.

**Classification**  
Provisional grant model; Permission Grants; continuity permission.

---

## REM-06-596 — Provisional v0.1 — Unknown schemas must be preserved

**Source**  
Section 88 provisionally assumes that unknown schemas must be preserved.

**Requirement**  
**Provisional — Relay v0.1:** unknown schemas MUST be preserved during migration.

**Classification**  
Provisional schema requirement; unknown schemas; preservation.

---

## REM-06-597 — Provisional v0.1 — Blobs are verified by content hash

**Source**  
Section 88 provisionally assumes that blobs are verified by content hash.

**Requirement**  
Relay v0.1 provisionally assumes that blobs are verified by content hash.

**Classification**  
Provisional blob model; content hash; integrity verification.

---

## REM-06-598 — Provisional v0.1 — Source may provide signed redirects

**Source**  
Section 88 provisionally assumes that the source may provide temporary signed redirects.

**Requirement**  
**Provisional — Relay v0.1:** the Source Provider MAY provide temporary signed redirects.

**Classification**  
Provisional redirect permission; Source Provider; signed redirect.

---

## REM-06-599 — Provisional v0.1 — Source ceases canonical writes

**Source**  
Section 88 provisionally assumes that the source ceases canonical writes after activation.

**Requirement**  
Relay v0.1 provisionally assumes that the Source Provider ceases canonical writes after activation.

**Classification**  
Provisional authority model; Source Provider; write cessation.

---

## REM-06-600 — Provisional v0.1 — User receives Migration Receipt

**Source**  
Section 88 provisionally assumes that the user receives a Migration Receipt.

**Requirement**  
Relay v0.1 provisionally assumes that the user receives a Migration Receipt.

**Classification**  
Provisional receipt model; user evidence; migration outcome.

---

## REM-06-601 — Provisional v0.1 — Emergency restoration is supported

**Source**  
Section 88 provisionally assumes that emergency restoration from a verified export is supported.

**Requirement**  
Relay v0.1 provisionally assumes support for emergency restoration from a verified export.

**Classification**  
Provisional recovery model; verified export; emergency restoration.

---

## REM-06-602 — Provisional v0.1 — Loss of recent commits is disclosed

**Source**  
Section 88 provisionally assumes that loss of unreplicated recent commits must be disclosed.

**Requirement**  
Relay v0.1 provisionally assumes that loss of unreplicated recent commits is disclosed.

**Classification**  
Provisional disclosure requirement; recent commits; incomplete recovery.

---

## REM-06-603 — Provisional v0.1 — Advanced migration modes may be deferred

**Source**  
Section 88 provisionally assumes that advanced zero-downtime and partial-service migration may be deferred.

**Requirement**  
**Provisional — Relay v0.1:** advanced zero-downtime migration and partial-service migration MAY be deferred.

**Classification**  
Provisional implementation deferral; zero downtime; partial-service migration.

---

# 89. Core migration principle

## REM-06-604 — Provider must remain technically replaceable

**Source**  
Section 89: “A Relay Provider may operate a person’s digital continuity, but it must remain technically replaceable without requiring the person to become someone new.”

**Requirement**  
A Relay Provider MAY operate a person’s digital continuity, but it MUST remain technically replaceable without requiring the person to become someone new.

**Classification**  
Core migration principle; Provider replaceability; Identity continuity.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 86–89 of `design-notes/06-migration-and-portability-model.md`.
- Section 89 is the final numbered section of the source model.
- The emergency scenario remains non-normative, all twelve open questions remain unresolved, and all Section 88 decisions remain provisional.

## Numbering verification

- Previous final requirement: `REM-06-572`.
- First requirement in this part: `REM-06-573`.
- Final requirement in this part: `REM-06-604`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Each open question and provisional decision was extracted separately to preserve independent traceability.
- The final core principle retains both Provider operational permission and mandatory technical replaceability.

## Normative-language verification

- No open question was converted into a normative requirement.
- Explicit `MAY` and `MUST` wording within provisional decisions retains its source strength.
- Other Section 88 bullets remain provisional assumptions without invented RFC 2119 strength.
- The core principle preserves its combined `MAY` permission and `MUST` replaceability constraint.

## Editorial verification

- Emergency restoration distinguishes Identity continuity from incomplete record continuity.
- Unresolved authority, encryption, grant, pricing and partial-service issues remain visible.
- Relay v0.1 assumptions remain removable or revisable rather than silently canonical.
- The model ends with Provider replaceability as its controlling portability principle.

