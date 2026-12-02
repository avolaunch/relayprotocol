# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 16 — Relationship and Record-reference Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines relationship and Record URI continuity when an identity or record changes provider location.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 41–42 and verified REM-06 entries `REM-06-275` through `REM-06-282`.

The follow-target and external Record URI forms remain non-normative examples.

---

# 3. Requirements

---

## REL-MIG-246

### Title

Relationships Survive Migration Automatically

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relationships **SHOULD** survive migration automatically.

### Rationale

Provider movement should not require users or applications to reconstruct relationships that target stable protocol identities.

### Source

- REM-06-275
- `design-notes/06-migration-and-portability-model.md`, Section 41

### Related Invariants

- CI-01
- CI-10
- CI-12

---

## REL-MIG-247

### Title

Relationship Continuity Uses Stable References

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relationship continuity **SHOULD** be anchored to stable Relay Identifiers and Record URIs rather than provider locations.

### Rationale

Stable protocol references allow relationships to remain meaningful when physical hosting changes.

### Source

- REM-06-276
- `design-notes/06-migration-and-portability-model.md`, Section 41

### Related Invariants

- CI-01
- CI-10
- AI-04

---

## REL-MIG-248

### Title

Provider Change Does Not Change Relationship Target

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A provider change **MUST NOT**, by itself, change the Relay Identity targeted by an existing relationship.

### Rationale

The target is the stable Relay Identity, not the provider currently hosting it.

### Source

- REM-06-278
- `design-notes/06-migration-and-portability-model.md`, Section 41

### Related Invariants

- CI-01
- CI-10
- AI-04

---

## REL-MIG-249

### Title

Provider Change Does Not Require New Relationship Record

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A target identity's provider change **MUST NOT**, by itself, require creation of a new relationship record.

### Rationale

Recreating the relationship would incorrectly bind its existence to provider tenancy rather than stable identity.

### Source

- REM-06-279
- `design-notes/06-migration-and-portability-model.md`, Section 41

### Related Invariants

- CI-01
- CI-10
- CI-12

---

## REL-MIG-250

### Title

Record URI Continues Resolving After Provider Change

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An existing Record URI **MUST** continue resolving after the referenced identity changes providers.

### Rationale

Stable resolution preserves external references and record identity independently of physical hosting.

### Source

- REM-06-281
- `design-notes/06-migration-and-portability-model.md`, Section 42

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-251

### Title

Physical Relocation Does Not Require Referring-record Update

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A referring record **MUST NOT** require updating merely because the referenced record's physical hosting location changed.

### Rationale

Provider-independent references must survive relocation without rewriting otherwise unchanged records.

### Source

- REM-06-282
- `design-notes/06-migration-and-portability-model.md`, Section 42

### Related Invariants

- CI-01
- CI-03
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-277 — Follow relationship

The example follow target `rid:relay:bob` remains a **non-normative example** of a stable relationship target and generates no catalogue identifier.

## REM-06-280 — External Record URI

The illustrated `relay://` external Record URI remains a **non-normative example** and does not establish the final Record URI grammar or generate a catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-275`–`REM-06-282`.
- All eight entries are represented or explicitly accounted for.
- Section 43 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-245`.
- Current range: `REL-MIG-246`–`REL-MIG-251`.
- The six identifiers are continuous and unique.

### Normative-strength verification

- Automatic relationship survival and stable-reference anchoring retain `SHOULD`.
- Target-identity, relationship-record and reference-continuity rules retain `MUST` or `MUST NOT`.
- Both illustrative reference forms remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example entries remain outside normative numbering.

---

# Editorial Review Notes

Part 16 keeps relationships and Record URIs anchored to stable protocol identities, preventing provider relocation from changing targets or forcing record rewrites.

This part is ready for founder review and later canonical assembly.
