# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 29 — Schema Preservation and Conversion

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines preservation of unknown or unsupported schemas and the controls applicable when a destination offers schema conversion.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 64–65 and verified REM-06 entries `REM-06-412` through `REM-06-422`.

Schema classification does not authorise discarding valid records, and conversion remains optional and separately approved when lossy.

---

# 3. Requirements

---

## REL-MIG-373

### Title

Preserve Unknown But Valid Schemas

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** preserve records using unknown but valid schemas.

### Rationale

Provider capability cannot determine whether valid protocol state survives migration.

### Source

- REM-06-412
- `design-notes/06-migration-and-portability-model.md`, Section 64

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-374

### Title

Destination May Classify Migrated Schemas

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** classify migrated schemas as supported, read-only, preserved, unsupported or invalid.

### Rationale

Classification communicates destination capability without changing the preservation duty for valid records.

### Source

- REM-06-413
- `design-notes/06-migration-and-portability-model.md`, Section 64

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-375

### Title

Unsupported Records Cannot Be Discarded For Interface Absence

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** discard unsupported records merely because it lacks an interface for them.

### Rationale

Interface absence is a presentation limitation, not authority to destroy portable state.

### Source

- REM-06-414
- `design-notes/06-migration-and-portability-model.md`, Section 64

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-376

### Title

Preserve Records For Subsequent Migration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be able to migrate again later with unsupported records intact.

### Rationale

Onward portability requires preservation beyond the destination's current application support.

### Source

- REM-06-415
- `design-notes/06-migration-and-portability-model.md`, Section 64

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-377

### Title

Destination May Offer Schema Conversion

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** offer schema conversion.

### Rationale

Conversion can improve destination usability while remaining an optional service rather than a migration prerequisite.

### Source

- REM-06-416
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-378

### Title

Schema Conversion Is Optional

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Schema conversion **MUST** be optional.

### Rationale

Optionality prevents a destination from requiring representation changes as the price of portability.

### Source

- REM-06-417
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-11
- AI-01

---

## REL-MIG-379

### Title

Schema Conversion Is Attributable

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Schema conversion **MUST** be attributable.

### Rationale

Attribution distinguishes destination conversion from the original Controller-authored record state.

### Source

- REM-06-418
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-07
- CI-11

---

## REL-MIG-380

### Title

Schema Conversion Is Reversible Where Possible

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Schema conversion **MUST** be reversible where possible.

### Rationale

Reversibility limits lock-in to a destination-specific converted representation while preserving the source feasibility qualification.

### Source

- REM-06-419
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-381

### Title

Schema Conversion Preserves Provenance

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Schema conversion **MUST** preserve provenance.

### Rationale

Preserved provenance allows converted state to remain traceable to its source record and transformation.

### Source

- REM-06-420
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-07
- CI-11

---

## REL-MIG-382

### Title

Lossy Conversion Requires Separate Approval

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Schema conversion **MUST** be separately approved when information may be lost.

### Rationale

Separate approval prevents a general migration authorisation from silently permitting lossy transformation.

### Source

- REM-06-421
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-11
- AI-01

---

## REL-MIG-383

### Title

Preserve Original Record Absent Explicit Replacement Approval

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The original record **SHOULD** normally remain preserved unless the Controller explicitly approves its replacement.

### Rationale

Default preservation protects the original representation while retaining both “normally” and the explicit-approval exception.

### Source

- REM-06-422
- `design-notes/06-migration-and-portability-model.md`, Section 65

### Related Invariants

- CI-03
- CI-11
- AI-01

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-412`–`REM-06-422`.
- All eleven entries are represented.
- Section 66 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-372`.
- Current range: `REL-MIG-373`–`REL-MIG-383`.
- The eleven identifiers are continuous and unique.

### Normative-strength verification

- Schema preservation and conversion properties retain `MUST` or `MUST NOT`.
- Classification and conversion offerings retain `MAY`.
- Onward portability and original preservation retain `SHOULD`.
- Reversibility retains “where possible”; original preservation retains “normally” and the Controller-approval exception.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section.

---

# Editorial Review Notes

Part 29 preserves valid unsupported state for onward migration and permits conversion only under optional, attributable, provenance-preserving and loss-aware controls.

This part is ready for founder review and later canonical assembly.
