# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 40 — Required Relay v0.1 Migration Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the operations a compliant Relay v0.1 implementation must support and preserves the provisional first-reference-implementation deferral for advanced partial-service migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 83 and verified REM-06 entries `REM-06-527` through `REM-06-555`.

The required-operation list is retained as independently testable requirements. The final partial-service item remains an explicit provisional implementation deferral rather than a mandatory v0.1 operation.

---

# 3. Requirements

---

## REL-MIG-479

### Title

Request Migration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to request migration.

### Rationale

A defined request operation initiates the migration lifecycle.

### Source

- REM-06-527
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-480

### Title

Describe Migration Scope

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to describe the migration scope.

### Rationale

Scope description makes the authorised transfer boundary explicit.

### Source

- REM-06-528
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-481

### Title

Verify Destination Provider

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to verify the Destination Provider.

### Rationale

Destination verification prevents transfer to an untrusted or unsuitable provider.

### Source

- REM-06-529
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-482

### Title

Authorise Migration

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to authorise migration.

### Rationale

Explicit authorisation binds transfer to valid Controller authority.

### Source

- REM-06-530
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-483

### Title

Create Complete Export

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to create a complete export.

### Rationale

A complete export provides the portable source state required for independent transfer and verification.

### Source

- REM-06-531
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-484

### Title

Create Migration Snapshot

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to create a Migration Snapshot.

### Rationale

A snapshot establishes a stable initial repository boundary for migration.

### Source

- REM-06-532
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-485

### Title

Transfer Repository

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to transfer the repository.

### Rationale

Repository transfer moves canonical history and record state to the destination.

### Source

- REM-06-533
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-486

### Title

Transfer Blobs

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to transfer blobs.

### Rationale

Blob transfer preserves content referenced by migrated repository records.

### Source

- REM-06-534
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-487

### Title

Resume Interrupted Transfer

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to resume an interrupted transfer.

### Rationale

Resumption prevents transient failures from forcing complete transfer restart.

### Source

- REM-06-535
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-488

### Title

Verify Repository History

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to verify repository history.

### Rationale

History verification establishes integrity and continuity of the migrated commit chain.

### Source

- REM-06-536
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-489

### Title

Verify Blob Integrity

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to verify blob integrity.

### Rationale

Blob verification detects missing or corrupted transferred content.

### Source

- REM-06-537
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-490

### Title

Produce Verification Report

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to produce a verification report.

### Rationale

A report records verification outcomes and unresolved migration limitations.

### Source

- REM-06-538
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-491

### Title

Transfer Incremental Commits

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to transfer incremental commits.

### Rationale

Incremental transfer closes changes made after the initial snapshot.

### Source

- REM-06-539
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-492

### Title

Enter Write Freeze

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to enter a write freeze.

### Rationale

A controlled freeze can establish a precise final-cutover boundary.

### Source

- REM-06-540
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-493

### Title

Perform Final Synchronisation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to perform final synchronisation.

### Rationale

Final synchronisation aligns destination state immediately before activation.

### Source

- REM-06-541
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-494

### Title

Confirm Final Repository Head

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to confirm the final Repository Head.

### Rationale

Head confirmation fixes the canonical history boundary accepted for cutover.

### Source

- REM-06-542
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-495

### Title

Update Identity Document

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to update the Identity Document.

### Rationale

The update enables authoritative discovery of destination services.

### Source

- REM-06-543
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-496

### Title

Activate Destination Provider

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to activate the Destination Provider.

### Rationale

Activation establishes destination operational authority.

### Source

- REM-06-544
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-497

### Title

Deactivate Source-provider Writes

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to deactivate Source Provider writes.

### Rationale

Source write deactivation prevents competing canonical histories after cutover.

### Source

- REM-06-545
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-498

### Title

Redirect Source Requests

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to redirect Source Provider requests.

### Rationale

Redirection supports transitional discovery while clients refresh resolution.

### Source

- REM-06-546
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-499

### Title

Reissue Application Credentials

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to reissue application credentials.

### Rationale

Credential reissue binds continued application access to destination authority.

### Source

- REM-06-547
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-500

### Title

Complete Migration

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to complete migration.

### Rationale

Completion closes the migration lifecycle with an explicit outcome.

### Source

- REM-06-548
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-501

### Title

Cancel Migration Before Activation

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to cancel migration before activation.

### Rationale

Pre-activation cancellation preserves Controller choice before authority changes.

### Source

- REM-06-549
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-502

### Title

Produce Migration Receipt

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to produce a Migration Receipt.

### Rationale

The receipt provides durable evidence of moved scope and authority transition.

### Source

- REM-06-550
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-503

### Title

Export Recovery Copy

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to export a recovery copy.

### Rationale

Recovery export reduces dependence on current provider availability.

### Source

- REM-06-551
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-504

### Title

Restore From Recovery Copy

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to restore from a recovery copy.

### Rationale

Restoration enables recovery when ordinary source participation is unavailable.

### Source

- REM-06-552
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-505

### Title

Detect Migration Fork

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to detect a migration fork.

### Rationale

Fork detection identifies conflicting histories and possible split-brain authority.

### Source

- REM-06-553
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-506

### Title

Initiate Explicit Fork Resolution

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support the ability to initiate explicit fork resolution.

### Rationale

Explicit resolution prevents silent loss or arbitrary branch selection.

### Source

- REM-06-554
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-507

### Title

Advanced Partial-service Migration May Remain Outside First Reference Implementation

**Level:** Architectural — **PROVISIONAL First Reference Implementation**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL — First reference implementation:** advanced partial-service migration **MAY** remain outside the first reference implementation.

### Rationale

The provisional deferral limits initial implementation scope without weakening the data-model separation or later partial-service migration direction.

### Source

- REM-06-555
- `design-notes/06-migration-and-portability-model.md`, Section 83

### Related Invariants

- CI-03
- CI-07
- AI-04

---

# 4. Provisional Accounting

`REL-MIG-507` preserves the explicit provisional allowance for advanced partial-service migration to remain outside the first reference implementation. It does not remove the architectural requirement to preserve service separation or promote the deferral beyond the first reference implementation.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-527`–`REM-06-555`.
- All twenty-nine entries are represented.
- Section 84 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-478`.
- Current range: `REL-MIG-479`–`REL-MIG-507`.
- The twenty-nine identifiers are continuous and unique.

### Normative-strength verification

- All twenty-eight required Relay v0.1 operations retain `MUST`.
- Advanced partial-service migration retains provisional `MAY` deferral status for the first reference implementation.
- No required operation is weakened or collapsed into another requirement.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section. Each independently testable operation remains separately catalogued.

---

# Editorial Review Notes

Part 40 provides the complete Relay v0.1 operational migration surface from request and verification through cutover, cancellation, recovery and explicit fork resolution.

This part is ready for founder review and later canonical assembly.

