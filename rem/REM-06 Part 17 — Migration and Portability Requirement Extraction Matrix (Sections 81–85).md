# REM-06 Part 17 — Migration and Portability Requirement Extraction Matrix (Sections 81–85)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 81–85 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Removal and certification scenarios remain non-normative, the first-reference-implementation deferral remains provisional, and the Alice compliance scenario remains illustrative.

---

## Extraction scope

This part covers Sections 81–85: forced Provider removal, portability certification, required v0.1 operations, migration invariants and the basic compliance scenario.

Requirement identifiers continue from Part 16, beginning with `REM-06-522`.

---

# 81. Forced provider removal

## REM-06-522 — Provider-removal reasons are non-normative examples

**Source**  
Section 81 lists fraud, security failure, false portability claims, repeated data loss and protocol non-compliance as reasons a Provider may be removed from an ecosystem directory.

**Requirement**  
**Non-normative Example:** an ecosystem directory may remove a Provider because of fraud, security failure, false portability claims, repeated data loss or protocol non-compliance.

**Classification**  
Non-normative; illustrative directory-removal reasons; ecosystem governance.

**Notes**  
Directory removal does not itself determine the status of hosted identities.

---

## REM-06-523 — Directory removal does not terminate hosted identities

**Source**  
Section 81: “Removal from a directory does not terminate identities hosted there.”

**Requirement**  
Removal of a Provider from an ecosystem directory MUST NOT by itself terminate Relay Identities hosted by that Provider.

**Classification**  
Identity-continuity invariant; directory removal; Provider independence.

---

## REM-06-524 — Users retain qualified migration ability

**Source**  
Section 81: “Users must still be able to migrate where technically and legally possible.”

**Requirement**  
Users MUST remain able to migrate from a removed Provider where migration is technically and legally possible.

**Classification**  
Qualified mandatory portability; removed Provider; technical and legal feasibility.

---

# 82. Portability certification

## REM-06-525 — Certification scenarios are non-normative examples

**Source**  
Section 82 lists complete export, independent verification, migration to another implementation, preservation of unknown schemas, Record URI continuity, application reconnection, source-token invalidation and emergency restore as possible compliance tests.

**Requirement**  
**Non-normative Example:** a Provider may be tested through complete export, independent verification, cross-implementation migration, unknown-schema preservation, Record URI continuity, application reconnection, Source Provider token invalidation and emergency restore.

**Classification**  
Non-normative; illustrative certification scenarios; portability compliance.

---

## REM-06-526 — Certification verifies behaviour

**Source**  
Section 82: “Certification should verify behaviour, not merely policy documents.”

**Requirement**  
Portability certification SHOULD verify Provider behaviour rather than merely reviewing policy documents.

**Classification**  
Recommended certification method; behavioural verification; policy-document limitation.

---

# 83. Required v0.1 migration operations

## REM-06-527 — Support request migration

**Source**  
Section 83: “A compliant implementation must support: Request migration”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to request migration.

**Classification**  
Mandatory v0.1 operation; migration request; migration compliance.

---

## REM-06-528 — Support describe migration scope

**Source**  
Section 83: “A compliant implementation must support: Describe migration scope”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to describe the migration scope.

**Classification**  
Mandatory v0.1 operation; scope description; migration compliance.

---

## REM-06-529 — Support verify destination provider

**Source**  
Section 83: “A compliant implementation must support: Verify destination provider”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to verify the Destination Provider.

**Classification**  
Mandatory v0.1 operation; destination verification; migration compliance.

---

## REM-06-530 — Support authorise migration

**Source**  
Section 83: “A compliant implementation must support: Authorise migration”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to authorise migration.

**Classification**  
Mandatory v0.1 operation; migration authorisation; migration compliance.

---

## REM-06-531 — Support create complete export

**Source**  
Section 83: “A compliant implementation must support: Create complete export”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to create a complete export.

**Classification**  
Mandatory v0.1 operation; complete export; migration compliance.

---

## REM-06-532 — Support create migration snapshot

**Source**  
Section 83: “A compliant implementation must support: Create Migration Snapshot”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to create a Migration Snapshot.

**Classification**  
Mandatory v0.1 operation; snapshot creation; migration compliance.

---

## REM-06-533 — Support transfer repository

**Source**  
Section 83: “A compliant implementation must support: Transfer repository”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to transfer the repository.

**Classification**  
Mandatory v0.1 operation; repository transfer; migration compliance.

---

## REM-06-534 — Support transfer blobs

**Source**  
Section 83: “A compliant implementation must support: Transfer blobs”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to transfer blobs.

**Classification**  
Mandatory v0.1 operation; blob transfer; migration compliance.

---

## REM-06-535 — Support resume interrupted transfer

**Source**  
Section 83: “A compliant implementation must support: Resume interrupted transfer”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to resume an interrupted transfer.

**Classification**  
Mandatory v0.1 operation; transfer resumption; migration compliance.

---

## REM-06-536 — Support verify repository history

**Source**  
Section 83: “A compliant implementation must support: Verify repository history”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to verify repository history.

**Classification**  
Mandatory v0.1 operation; history verification; migration compliance.

---

## REM-06-537 — Support verify blob integrity

**Source**  
Section 83: “A compliant implementation must support: Verify blob integrity”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to verify blob integrity.

**Classification**  
Mandatory v0.1 operation; blob verification; migration compliance.

---

## REM-06-538 — Support produce verification report

**Source**  
Section 83: “A compliant implementation must support: Produce verification report”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to produce a verification report.

**Classification**  
Mandatory v0.1 operation; verification reporting; migration compliance.

---

## REM-06-539 — Support transfer incremental commits

**Source**  
Section 83: “A compliant implementation must support: Transfer incremental commits”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to transfer incremental commits.

**Classification**  
Mandatory v0.1 operation; incremental transfer; migration compliance.

---

## REM-06-540 — Support enter write freeze

**Source**  
Section 83: “A compliant implementation must support: Enter write freeze”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to enter a write freeze.

**Classification**  
Mandatory v0.1 operation; write freeze; migration compliance.

---

## REM-06-541 — Support perform final synchronisation

**Source**  
Section 83: “A compliant implementation must support: Perform final synchronisation”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to perform final synchronisation.

**Classification**  
Mandatory v0.1 operation; final synchronisation; migration compliance.

---

## REM-06-542 — Support confirm final repository head

**Source**  
Section 83: “A compliant implementation must support: Confirm final Repository Head”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to confirm the final Repository Head.

**Classification**  
Mandatory v0.1 operation; head confirmation; migration compliance.

---

## REM-06-543 — Support update identity document

**Source**  
Section 83: “A compliant implementation must support: Update Identity Document”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to update the Identity Document.

**Classification**  
Mandatory v0.1 operation; Identity Document update; migration compliance.

---

## REM-06-544 — Support activate destination provider

**Source**  
Section 83: “A compliant implementation must support: Activate destination provider”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to activate the Destination Provider.

**Classification**  
Mandatory v0.1 operation; destination activation; migration compliance.

---

## REM-06-545 — Support deactivate source-provider writes

**Source**  
Section 83: “A compliant implementation must support: Deactivate source-provider writes”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to deactivate Source Provider writes.

**Classification**  
Mandatory v0.1 operation; source write deactivation; migration compliance.

---

## REM-06-546 — Support redirect source requests

**Source**  
Section 83: “A compliant implementation must support: Redirect source requests”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to redirect Source Provider requests.

**Classification**  
Mandatory v0.1 operation; request redirection; migration compliance.

---

## REM-06-547 — Support reissue application credentials

**Source**  
Section 83: “A compliant implementation must support: Reissue application credentials”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to reissue application credentials.

**Classification**  
Mandatory v0.1 operation; credential reissue; migration compliance.

---

## REM-06-548 — Support complete migration

**Source**  
Section 83: “A compliant implementation must support: Complete migration”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to complete migration.

**Classification**  
Mandatory v0.1 operation; migration completion; migration compliance.

---

## REM-06-549 — Support cancel migration before activation

**Source**  
Section 83: “A compliant implementation must support: Cancel migration before activation”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to cancel migration before activation.

**Classification**  
Mandatory v0.1 operation; pre-activation cancellation; migration compliance.

---

## REM-06-550 — Support produce migration receipt

**Source**  
Section 83: “A compliant implementation must support: Produce Migration Receipt”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to produce a Migration Receipt.

**Classification**  
Mandatory v0.1 operation; receipt production; migration compliance.

---

## REM-06-551 — Support export recovery copy

**Source**  
Section 83: “A compliant implementation must support: Export recovery copy”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to export a recovery copy.

**Classification**  
Mandatory v0.1 operation; recovery export; migration compliance.

---

## REM-06-552 — Support restore from recovery copy

**Source**  
Section 83: “A compliant implementation must support: Restore from recovery copy”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to restore from a recovery copy.

**Classification**  
Mandatory v0.1 operation; recovery restore; migration compliance.

---

## REM-06-553 — Support detect migration fork

**Source**  
Section 83: “A compliant implementation must support: Detect migration fork”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to detect a migration fork.

**Classification**  
Mandatory v0.1 operation; fork detection; migration compliance.

---

## REM-06-554 — Support initiate explicit fork resolution

**Source**  
Section 83: “A compliant implementation must support: Initiate explicit fork resolution”.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the ability to initiate explicit fork resolution.

**Classification**  
Mandatory v0.1 operation; fork resolution; migration compliance.

---

## REM-06-555 — Advanced partial-service migration may remain outside first reference implementation

**Source**  
Section 83: “Advanced partial-service migration may remain outside the first reference implementation.”

**Requirement**  
**Provisional — First reference implementation:** advanced partial-service migration MAY remain outside the first reference implementation.

**Classification**  
Provisional implementation deferral; partial-service migration; reference implementation.

---

# 84. Migration invariants

## REM-06-556 — Migration preserves Relay Identifier

**Source**  
Section 84, Invariant 1: “Migration does not change the Relay Identifier.”

**Requirement**  
Migration MUST NOT change the Relay Identifier.

**Classification**  
Identity invariant; Relay Identifier; migration continuity.

---

## REM-06-557 — Migration preserves Repository Identifier

**Source**  
Section 84, Invariant 2: “Migration does not change the Repository Identifier.”

**Requirement**  
Migration MUST NOT change the Repository Identifier.

**Classification**  
Repository invariant; Repository Identifier; migration continuity.

---

## REM-06-558 — Migration preserves existing Record URIs

**Source**  
Section 84, Invariant 3: “Migration does not change existing Record URIs.”

**Requirement**  
Migration MUST NOT change existing Record URIs.

**Classification**  
Record invariant; Record URI; reference continuity.

---

## REM-06-559 — Destination authority requires Controller approval

**Source**  
Section 84, Invariant 4: “The destination cannot become authoritative without valid controller approval.”

**Requirement**  
The Destination Provider MUST NOT become authoritative without valid Controller approval.

**Classification**  
Authority invariant; Controller approval; destination activation.

---

## REM-06-560 — Destination verifies integrity before activation

**Source**  
Section 84, Invariant 5: “The destination must verify repository integrity before activation.”

**Requirement**  
The Destination Provider MUST verify repository integrity before activation.

**Classification**  
Integrity invariant; pre-activation verification; destination.

---

## REM-06-561 — Download alone does not prove completion

**Source**  
Section 84, Invariant 6: “A data download alone is not proof of completed migration.”

**Requirement**  
A data download alone MUST NOT be treated as proof of completed migration.

**Classification**  
Completion invariant; data download; migration evidence.

---

## REM-06-562 — Single canonical writer after cutover

**Source**  
Section 84, Invariant 7: “Only one provider may accept canonical writes after cutover unless an explicit multi-provider protocol is used.”

**Requirement**  
After cutover, an implementation MUST NOT permit more than one Provider to accept canonical writes unless an explicit multi-provider protocol is used.

**Classification**  
Qualified authority invariant; canonical writes; explicit multi-provider protocol.

---

## REM-06-563 — Provider tokens are not portable identity authority

**Source**  
Section 84, Invariant 8: “Provider-specific access tokens must not be treated as portable identity authority.”

**Requirement**  
Provider-specific access tokens MUST NOT be treated as portable Identity authority.

**Classification**  
Authority invariant; provider token; Identity authority.

---

## REM-06-564 — Unknown valid schemas survive migration

**Source**  
Section 84, Invariant 9: “Unknown valid schemas must survive migration.”

**Requirement**  
Unknown valid schemas MUST survive migration.

**Classification**  
Schema invariant; unknown valid schemas; preservation.

---

## REM-06-565 — Disclose missing, unsupported or unverified data

**Source**  
Section 84, Invariant 10: “A migration must disclose missing, unsupported or unverified data.”

**Requirement**  
A migration MUST disclose missing, unsupported or unverified data.

**Classification**  
Disclosure invariant; incomplete data; verification status.

---

## REM-06-566 — Source suspension does not terminate Identity

**Source**  
Section 84, Invariant 11: “Source-provider suspension does not automatically terminate the Relay Identity.”

**Requirement**  
Source Provider suspension MUST NOT automatically terminate the Relay Identity.

**Classification**  
Identity continuity; provider suspension; termination boundary.

---

## REM-06-567 — Source cannot retain control through provider-only keys

**Source**  
Section 84, Invariant 12: “A source provider must not retain permanent control through provider-only encryption keys.”

**Requirement**  
A Source Provider MUST NOT retain permanent control through provider-only encryption keys.

**Classification**  
Cryptographic portability; provider-only keys; control boundary.

---

## REM-06-568 — Rollback cannot create competing canonical repositories

**Source**  
Section 84, Invariant 13: “A rollback must not create two competing canonical repositories.”

**Requirement**  
A rollback MUST NOT create two competing canonical repositories.

**Classification**  
Rollback invariant; canonical repository; split-brain prevention.

---

## REM-06-569 — Relationships reference stable identities

**Source**  
Section 84, Invariant 14: “Relationships continue to reference stable identities rather than provider locations.”

**Requirement**  
Relationships MUST continue to reference stable identities rather than Provider locations.

**Classification**  
Relationship invariant; stable Identity; Provider independence.

---

## REM-06-570 — Failure leaves clear authoritative state

**Source**  
Section 84, Invariant 15: “A migration failure must leave a clearly identified authoritative repository state.”

**Requirement**  
A migration failure MUST leave a clearly identified authoritative repository state.

**Classification**  
Failure invariant; authoritative state; recovery clarity.

---

# 85. Compliance scenario

## REM-06-571 — Basic implementation should pass compliance test

**Source**  
Section 85: “A basic migration implementation should pass the following test.”

**Requirement**  
A basic migration implementation SHOULD pass the Section 85 compliance test without changing the Relay Identity, record identifiers, relationships or canonical history.

**Classification**  
Recommended compliance test; basic migration; continuity outcomes.

---

## REM-06-572 — Alice migration is a non-normative compliance scenario

**Source**  
Section 85 describes Alice migrating from Provider A at Repository Head 100 to Provider B at final Repository Head 102, including continued activity, final synchronisation, activation, application continuity, Record URI continuity and Source Provider cleanup.

**Requirement**  
**Non-normative Example:** the Alice scenario demonstrates complete export, incremental synchronisation, Controller-approved activation, single-writer cutover, application reconnection, unchanged Record URI resolution and policy-governed Source Provider cleanup.

**Classification**  
Non-normative; illustrative compliance scenario; end-to-end migration.

**Notes**  
The concrete identifiers, Providers, Repository Heads and application names are examples and do not add protocol requirements.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 81–85 of `design-notes/06-migration-and-portability-model.md`.
- Section 86 and later emergency and open-question material were excluded.
- Removal reasons, certification scenarios and the Alice scenario remain explicitly non-normative.

## Numbering verification

- Previous final requirement: `REM-06-521`.
- First requirement in this part: `REM-06-522`.
- Final requirement in this part: `REM-06-572`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- All 28 required v0.1 operations and all 15 migration invariants were extracted separately because each is independently testable.
- Technical, legal, explicit-multi-provider and first-reference-implementation qualifications remain visible.

## Normative-language verification

- Required v0.1 operations and migration invariants retain mandatory strength.
- Certification remains behavioural and retains `SHOULD` strength.
- Advanced partial-service migration remains an explicitly provisional `MAY` deferral.
- Worked scenarios remain non-normative.

## Editorial verification

- Directory removal cannot silently terminate hosted identities.
- Certification tests behaviour rather than policy claims alone.
- Required operations cover request through completion, cancellation, recovery and fork resolution.
- Invariants preserve identifiers, authority, schema, encryption and failure-state clarity.

