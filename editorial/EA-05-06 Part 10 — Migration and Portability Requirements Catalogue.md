# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 10 — Verification Reports, Failure Handling and Final Synchronisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines destination verification reporting, mandatory responses to verification failures, explicit remediation controls and the final synchronisation required before activation.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 26–28 and verified REM-06 entries `REM-06-194` through `REM-06-213`.

The verification-report JSON and controlled-state labels remain non-normative. Sections 29–30 cutover-mode requirements are deferred to Part 11.

---

# 3. Requirements

---

## REL-MIG-173

### Title

Signed Verification Report

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Destination Provider **SHOULD** produce a signed verification report.

### Rationale

A signed report gives the Controller and later auditors attributable evidence of destination verification.

### Source

- REM-06-194
- `design-notes/06-migration-and-portability-model.md`, Section 26

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-174

### Title

Human-readable Verification Summary Before Activation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Controller **SHOULD** be able to inspect a human-readable verification summary before activation.

### Rationale

A human-readable summary makes technical verification results inspectable before the high-authority activation decision.

### Source

- REM-06-196
- `design-notes/06-migration-and-portability-model.md`, Section 26

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-175

### Title

Missing Commits Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects missing commits.

### Rationale

Detection of missing commits prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-197
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-176

### Title

Invalid Signatures Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects invalid signatures.

### Rationale

Detection of invalid signatures prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-198
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-177

### Title

Mismatched Repository Identifiers Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects mismatched Repository Identifiers.

### Rationale

Detection of mismatched repository identifiers prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-199
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-178

### Title

Altered Records Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects altered records.

### Rationale

Detection of altered records prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-200
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-179

### Title

Missing Tombstones Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects missing tombstones.

### Rationale

Detection of missing tombstones prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-201
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-180

### Title

Blob Hash Mismatches Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects blob hash mismatches.

### Rationale

Detection of blob hash mismatches prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-202
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-181

### Title

Falsely Complete Export Triggers Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects an incomplete export represented as complete.

### Rationale

Detection of falsely complete export triggers pause or failure prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-203
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-182

### Title

Unsupported Encryption Triggers Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects unsupported encryption that prevents required preservation, verification or operation.

### Rationale

Detection of unsupported encryption triggers pause or failure prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-204
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-183

### Title

Conflicting Repository Histories Trigger Pause Or Failure

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** pause or fail when verification detects conflicting repository histories.

### Rationale

Detection of conflicting repository histories prevents activation from continuing with a repository whose integrity or compatibility is not established.

### Source

- REM-06-205
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-184

### Title

Invalid Data Must Not Be Silently Repaired

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** silently repair invalid data.

### Rationale

Silent repair would conceal deviation from the exported state and destroy traceability of any corrective transformation.

### Source

- REM-06-206
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-185

### Title

Invalid Data Must Not Be Silently Omitted

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** omit invalid data unless the omission has explicit approval and is documented through a recorded remediation process.

### Rationale

Omission requires explicit approval and a recorded process so that data loss cannot be hidden as successful migration.

### Source

- REM-06-207
- `design-notes/06-migration-and-portability-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-04
- AI-10

---

## REL-MIG-186

### Title

Destination Receives All Valid Post-snapshot Commits

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Before cutover, the Destination Provider **MUST** receive every valid commit created after the Migration Snapshot.

### Rationale

All valid post-snapshot commits must reach the destination before cutover can represent the final repository state.

### Source

- REM-06-208
- `design-notes/06-migration-and-portability-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-187

### Title

Source Enters A Controlled State

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

After post-snapshot commits have been prepared for final synchronisation, the Source Provider **SHOULD** enter a controlled state that prevents conflicting canonical writes.

### Rationale

A controlled Source Provider state prevents new canonical writes from racing the agreed final synchronisation.

### Source

- REM-06-209
- `design-notes/06-migration-and-portability-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-188

### Title

Final Delta Transfer

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The final migration delta **MUST** be transferred to the Destination Provider.

### Rationale

Transferring the final delta closes the state gap after the initial Migration Snapshot.

### Source

- REM-06-211
- `design-notes/06-migration-and-portability-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-189

### Title

Final Delta Verification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The final migration delta **MUST** be verified before activation.

### Rationale

Verification of that delta prevents untrusted final changes from entering the activated repository.

### Source

- REM-06-212
- `design-notes/06-migration-and-portability-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-04

---

## REL-MIG-190

### Title

Final Repository Head Agreement

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Source Provider and Destination Provider **MUST** agree on the same final Repository Head before activation.

### Rationale

A common final Repository Head establishes that both Providers agree on the exact cutover state.

### Source

- REM-06-213
- `design-notes/06-migration-and-portability-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-195 — Verification-report JSON

The example report structure remains **non-normative** and generates no `REL-MIG` identifier.

## REM-06-210 — Controlled-state labels

The labels `migration-freeze` and `read-only` remain **non-normative examples**. Implementations may use other clear state labels while satisfying `REL-MIG-187`.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-194`–`REM-06-213`.
- All twenty REM entries are represented or explicitly accounted for.
- Section 29 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-172`.
- Current range: `REL-MIG-173`–`REL-MIG-190`.
- The 18 identifiers are continuous and unique.

### Normative-strength verification

- Report production and human-readable inspection retain `SHOULD`.
- Every listed verification failure retains mandatory pause-or-fail behaviour.
- Silent repair and unapproved omission retain `MUST NOT`.
- Final delta and Repository Head agreement remain mandatory.
- Examples generate no normative requirement.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section.

---

# Editorial Review Notes

Part 10 makes activation contingent on attributable verification, visible failure handling and agreement on one final Repository Head after the complete migration delta has been transferred.

This part is ready for founder review and later canonical assembly.

