# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 24 — Cancellation and Destination Failure

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines pre-activation cancellation cleanup and authority controls following early Destination Provider failure.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 56–57 and verified REM-06 entries `REM-06-351` through `REM-06-359`.

Post-activation recovery alternatives remain subject to their existing authority and verification requirements.

---

# 3. Requirements

---

## REL-MIG-314

### Title

Controller May Cancel Before Activation

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

The Controller **MAY** cancel migration before activation.

### Rationale

Pre-activation cancellation preserves Controller authority before operational authority transfers to the destination.

### Source

- REM-06-351
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-315

### Title

Revoke Destination Transfer Authority On Cancellation

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

Migration cancellation **SHOULD** revoke the Destination Provider's transfer authority.

### Rationale

Revocation closes the authority granted for a migration that will no longer proceed.

### Source

- REM-06-352
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-316

### Title

Handle Imported Private Data According To Policy

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Migration cancellation **SHOULD** delete or quarantine imported private data according to the applicable policy.

### Rationale

Cancelled transfer data must remain governed by applicable privacy and retention policy rather than becoming unbounded destination state.

### Source

- REM-06-353
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-317

### Title

Preserve Migration Audit Records On Cancellation

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Migration cancellation **SHOULD** preserve migration audit records.

### Rationale

Audit preservation keeps an accountable record of attempted transfer and cancellation actions.

### Source

- REM-06-354
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-318

### Title

Return Source Repository To Normal Operation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Migration cancellation **SHOULD** return the Source Provider repository to normal operation.

### Rationale

Restoring normal source operation completes cancellation before destination activation.

### Source

- REM-06-355
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-319

### Title

Invalidate Temporary Migration Tokens

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Migration cancellation **SHOULD** invalidate temporary migration tokens.

### Rationale

Invalidation prevents cancelled migration credentials from retaining usable transfer authority.

### Source

- REM-06-356
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-320

### Title

Destination Cannot Retain Operational Access After Cancellation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** retain operational access after migration cancellation.

### Rationale

Cancellation terminates destination operational authority and access rather than merely pausing migration.

### Source

- REM-06-357
- `design-notes/06-migration-and-portability-model.md`, Section 56

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-321

### Title

Post-activation Recovery Alternatives

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

If the Destination Provider fails shortly after activation, recovery **MAY** use rollback to the Source Provider, emergency migration to another provider, authorised backup-provider activation or restoration from a user-held export.

### Rationale

The alternatives provide multiple recovery paths while each remains governed by its applicable authority and verification controls.

### Source

- REM-06-358
- `design-notes/06-migration-and-portability-model.md`, Section 57

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-322

### Title

Source Cannot Reclaim Authority Automatically

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

The Source Provider **MUST NOT** reclaim operational authority automatically without Controller or Recovery Authority approval.

### Rationale

Destination failure does not itself reverse the prior authority transition or authorise the source to resume control.

### Source

- REM-06-359
- `design-notes/06-migration-and-portability-model.md`, Section 57

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Qualification Accounting

The recovery alternatives in `REL-MIG-321` are not automatic entitlements. Each retains the authority, verification and lifecycle requirements defined for that recovery mechanism.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-351`–`REM-06-359`.
- All nine entries are represented.
- Section 58 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-313`.
- Current range: `REL-MIG-314`–`REL-MIG-322`.
- The nine identifiers are continuous and unique.

### Normative-strength verification

- Controller cancellation and recovery alternatives retain `MAY`.
- Cancellation cleanup retains `SHOULD`.
- Destination access retention and automatic source reclamation retain `MUST NOT`.
- Recovery alternatives retain their authority and verification qualification.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 24 makes cancellation terminate destination access and restore source operation, while preventing destination failure from automatically returning authority to the source.

This part is ready for founder review and later canonical assembly.
