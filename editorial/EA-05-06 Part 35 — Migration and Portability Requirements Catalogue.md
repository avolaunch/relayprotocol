# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 35 — Destination Provider Comparison

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part catalogues optional dimensions for comparing Destination Providers while preserving the source boundary that comparison remains outside the core protocol.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 77 and verified REM-06 entries `REM-06-489` through `REM-06-498`.

The comparison layer may improve practical Provider competition but remains outside the core protocol.

---

# 3. Requirements

---

## REL-MIG-444

### Title

Compare Supported Relay Version

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by supported Relay version.

### Rationale

Version comparison exposes protocol-capability compatibility.

### Source

- REM-06-489
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-445

### Title

Compare Storage Offering

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by storage offering.

### Rationale

Storage comparison helps evaluate destination capacity and service fit.

### Source

- REM-06-490
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-446

### Title

Compare Price

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by price.

### Rationale

Price comparison supports informed provider selection without becoming a protocol requirement.

### Source

- REM-06-491
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-447

### Title

Compare Jurisdiction

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by jurisdiction.

### Rationale

Jurisdiction comparison surfaces potential differences in protections and obligations.

### Source

- REM-06-492
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-448

### Title

Compare Recovery Options

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by recovery options.

### Rationale

Recovery comparison exposes resilience and authority-restoration capabilities.

### Source

- REM-06-493
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-449

### Title

Compare Private-vault Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by private-vault support.

### Rationale

Private-vault comparison identifies whether protected state can remain supported.

### Source

- REM-06-494
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-450

### Title

Compare Portability Guarantees

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by portability guarantees.

### Rationale

Portability guarantees help users evaluate future exit and migration readiness.

### Source

- REM-06-495
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-451

### Title

Compare Backup Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by backup support.

### Rationale

Backup comparison exposes independently recoverable-state capabilities.

### Source

- REM-06-496
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-452

### Title

Compare Content Policies

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by content policies.

### Rationale

Policy comparison helps identify records that may be restricted, preserved without service or excluded.

### Source

- REM-06-497
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-453

### Title

Compare Application Compatibility

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A migration interface **MAY** compare Destination Providers by application compatibility.

### Rationale

Compatibility comparison helps users anticipate application-continuity consequences.

### Source

- REM-06-498
- `design-notes/06-migration-and-portability-model.md`, Section 77

### Related Invariants

- CI-04
- CI-05
- CI-12

---

# 4. Qualification Accounting

Provider comparison remains outside the core protocol. Every dimension is an optional `MAY` capability and is not promoted into a conformance requirement.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-489`–`REM-06-498`.
- All ten entries are represented.
- Section 78 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-443`.
- Current range: `REL-MIG-444`–`REL-MIG-453`.
- The ten identifiers are continuous and unique.

### Normative-strength verification

- Every comparison dimension retains `MAY`.
- The comparison layer remains outside the core protocol.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 35 allows practical provider comparison across capability, cost, jurisdiction, policy and continuity dimensions without making comparison part of core protocol conformance.

This part is ready for founder review and later canonical assembly.
