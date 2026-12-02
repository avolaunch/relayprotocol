# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 11 — Write Freeze and Zero-Downtime Cutover

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines final-cutover write-freeze behaviour and the provisional Relay v0.1 treatment of zero-downtime migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 29–30 and verified REM-06 entries `REM-06-214` through `REM-06-224`.

The zero-downtime method list remains non-normative. Both v0.1 and first-reference-implementation decisions retain explicit provisional status.

---

# 3. Requirements

---

## REL-MIG-191

### Title

Short Write Freeze May Be Required

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A short write freeze **MAY** be required during final cutover.

### Rationale

A brief freeze can create a precise final cutover boundary when concurrent write coordination is unavailable.

### Source

- REM-06-214
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-192

### Title

Reads May Continue During Freeze

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** continue reading during a final-cutover write freeze.

### Rationale

Continued reads reduce service disruption without introducing competing canonical writes.

### Source

- REM-06-215
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-193

### Title

New Writes May Be Queued

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

New writes **MAY** be queued during a final-cutover write freeze.

### Rationale

Queuing writes preserves user intent for later authorised application after cutover.

### Source

- REM-06-216
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-194

### Title

New Writes May Be Temporarily Rejected

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

New writes **MAY** be temporarily rejected during a final-cutover write freeze.

### Rationale

Temporary rejection is safer than accepting writes whose canonical destination cannot be established.

### Source

- REM-06-217
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-195

### Title

Users Informed Of Write Freeze

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Users **MUST** be informed of a final-cutover write freeze.

### Rationale

Users must know when write behaviour is restricted during the authority transition.

### Source

- REM-06-218
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-196

### Title

Write-freeze Duration Minimised

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The duration of a final-cutover write freeze **SHOULD** be minimised.

### Rationale

Minimising the freeze limits disruption while retaining a controlled cutover boundary.

### Source

- REM-06-219
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-197

### Title

Queued Writes Cannot Be Accepted Independently By Both Providers

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A queued write **MUST NOT** be accepted independently as canonical by both the Source Provider and Destination Provider.

### Rationale

Independent acceptance by both Providers would create competing canonical histories.

### Source

- REM-06-220
- `design-notes/06-migration-and-portability-model.md`, Section 29

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-198

### Title

Optional Zero-downtime Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An advanced implementation **MAY** support zero-downtime migration.

### Rationale

Advanced implementations may remove downtime where they can preserve every authority and integrity invariant.

### Source

- REM-06-221
- `design-notes/06-migration-and-portability-model.md`, Section 30

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-199

### Title

V0.1 Should Not Require Zero Downtime

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **SHOULD NOT**

### Statement

**PROVISIONAL v0.1:** Relay v0.1 **SHOULD NOT** require zero-downtime migration.

### Rationale

The provisional v0.1 baseline avoids making complex dual-provider coordination a conformance prerequisite.

### Source

- REM-06-223
- `design-notes/06-migration-and-portability-model.md`, Section 30

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-200

### Title

Brief Controlled Freeze Permitted In First Reference Implementation

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** the first reference implementation **MAY** use a brief, controlled write freeze during migration cutover.

### Rationale

A brief controlled freeze provides a bounded first-reference cutover mechanism while zero-downtime coordination remains optional.

### Source

- REM-06-224
- `design-notes/06-migration-and-portability-model.md`, Section 30

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Non-Normative and Provisional Accounting

## REM-06-222 — Zero-downtime methods

Dual delivery, forwarded writes, shadow replication, temporary routing authority and migration coordination remain **non-normative examples**. They generate no catalogue identifier.

## Provisional requirements

- `REL-MIG-199` preserves the provisional decision that Relay v0.1 **SHOULD NOT** require zero downtime.
- `REL-MIG-200` preserves the provisional permission for a brief controlled write freeze in the first reference implementation.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-214`–`REM-06-224`.
- All eleven entries are represented or explicitly accounted for.
- Section 31 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-190`.
- Current range: `REL-MIG-191`–`REL-MIG-200`.
- The ten identifiers are continuous and unique.

### Normative-strength verification

- Freeze, read, queue, rejection and zero-downtime capabilities retain `MAY`.
- User notification remains mandatory.
- Freeze minimisation retains `SHOULD`.
- Dual canonical acceptance retains `MUST NOT`.
- Provisional markers remain explicit.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example methods remain outside normative numbering.

---

# Editorial Review Notes

Part 11 allows a bounded write freeze while prohibiting competing canonical acceptance, and leaves zero-downtime migration as an optional advanced capability rather than a v0.1 requirement.

This part is ready for founder review and later canonical assembly.

