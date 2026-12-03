# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 39 — Provider Removal and Portability Certification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines identity continuity after ecosystem-directory removal and behavioural verification for portability certification.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 81–82 and verified REM-06 entries `REM-06-522` through `REM-06-526`.

Directory-removal reasons and certification scenarios remain non-normative examples. Directory removal does not determine the status of hosted identities.

---

# 3. Requirements

---

## REL-MIG-476

### Title

Directory Removal Does Not Terminate Hosted Identities

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Removal of a Provider from an ecosystem directory **MUST NOT** by itself terminate Relay Identities hosted by that Provider.

### Rationale

Directory governance cannot become authority to terminate user identities or collapse provider-independent continuity.

### Source

- REM-06-523
- `design-notes/06-migration-and-portability-model.md`, Section 81

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-477

### Title

Users Retain Qualified Migration Ability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Users **MUST** remain able to migrate from a removed Provider where migration is technically and legally possible.

### Rationale

Directory removal must not itself strand user state, while the technical and legal feasibility qualification remains controlling.

### Source

- REM-06-524
- `design-notes/06-migration-and-portability-model.md`, Section 81

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-478

### Title

Certification Verifies Behaviour

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Portability certification **SHOULD** verify Provider behaviour rather than merely reviewing policy documents.

### Rationale

Behavioural testing establishes practical portability instead of relying only on untested claims.

### Source

- REM-06-526
- `design-notes/06-migration-and-portability-model.md`, Section 82

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-522 — Provider-removal reasons

Fraud, security failure, false portability claims, repeated data loss and protocol non-compliance remain **non-normative examples** of possible ecosystem-directory removal reasons. They do not determine hosted-identity status and generate no catalogue identifier.

## REM-06-525 — Certification scenarios

Complete export, independent verification, cross-implementation migration, unknown-schema preservation, Record URI continuity, application reconnection, Source Provider token invalidation and emergency restore remain **non-normative examples** of certification scenarios. They generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-522`–`REM-06-526`.
- All five entries are represented or explicitly accounted for.
- Section 83 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-475`.
- Current range: `REL-MIG-476`–`REL-MIG-478`.
- The three identifiers are continuous and unique.

### Normative-strength verification

- Identity termination prohibition retains `MUST NOT`.
- Qualified migration ability retains `MUST` and “where technically and legally possible”.
- Behavioural certification retains `SHOULD`.
- Removal reasons and certification scenarios remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example entries remain outside normative numbering.

---

# Editorial Review Notes

Part 39 prevents directory governance from terminating hosted identities, preserves qualified migration ability and makes portability certification behavioural rather than documentary.

This part is ready for founder review and later canonical assembly.
