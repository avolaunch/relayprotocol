# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 17 — Handle Continuity and Portability

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines handle continuity, provider-specific handle limitations and the identity properties preserved when a destination assigns a new display handle.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 43–44 and verified REM-06 entries `REM-06-283` through `REM-06-293`.

The source's provider-based handle string remains illustrative and establishes no handle format.

---

# 3. Requirements

---

## REL-MIG-252

### Title

Handle May Remain Unchanged

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A handle **MAY** remain unchanged during migration.

### Rationale

Migration need not alter a handle whose naming authority and resolution can continue independently.

### Source

- REM-06-283
- `design-notes/06-migration-and-portability-model.md`, Section 43

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-253

### Title

Independent Handle May Need Only Resolution Update

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Where a handle is controlled independently through a domain or separate naming service, migration **MAY** require only an update to the handle's resolution target.

### Rationale

Independent naming can preserve the visible handle while redirecting resolution to destination services.

### Source

- REM-06-284
- `design-notes/06-migration-and-portability-model.md`, Section 43

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-254

### Title

Provider-based Handle May Cease To Be Usable

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A provider-based handle **MAY** cease to be usable after migration unless the Source Provider supports continued redirection.

### Rationale

A handle within the source provider's naming authority cannot be assumed portable without continuing source support.

### Source

- REM-06-285
- `design-notes/06-migration-and-portability-model.md`, Section 43

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-255

### Title

Relay Identifier Is Authoritative Continuity Anchor

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Identifier **MUST** remain the authoritative continuity anchor when handle availability or resolution changes.

### Rationale

The stable Relay Identifier prevents naming changes from being mistaken for identity changes.

### Source

- REM-06-286
- `design-notes/06-migration-and-portability-model.md`, Section 43

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-256

### Title

Warn Users About Provider-specific Handle Portability

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Users **SHOULD** be warned that provider-specific handles are less portable than independently controlled handles.

### Rationale

The warning supports informed selection of naming arrangements with different portability characteristics.

### Source

- REM-06-287
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-257

### Title

Destination May Assign New Display Handle

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Destination Provider **MAY** assign a new display handle during migration.

### Rationale

A destination may need a locally valid display name while preserving the protocol identity and continuity properties.

### Source

- REM-06-288
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-258

### Title

New Handle Preserves Relay Identifier

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If the Destination Provider assigns a new display handle, it **MUST** preserve the Relay Identifier.

### Rationale

A display-name change cannot alter the stable identity that anchors migration continuity.

### Source

- REM-06-289
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-12
- AI-04

---

## REL-MIG-259

### Title

New Handle Preserves Verified External Handles

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If the Destination Provider assigns a new display handle, it **MUST** preserve verified external handles within the migration scope.

### Rationale

Preserving verified external handles retains established naming evidence that remains part of the migrated identity state.

### Source

- REM-06-290
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-260

### Title

New Handle Preserves Historical Handle Metadata

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If the Destination Provider assigns a new display handle, it **MUST** preserve applicable historical handle metadata.

### Rationale

Historical metadata preserves provenance and allows applications to interpret naming changes accurately.

### Source

- REM-06-291
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-261

### Title

New Handle Preserves Repository Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If the Destination Provider assigns a new display handle, it **MUST** preserve repository continuity.

### Rationale

Changing the display handle must not fork or replace the identity's canonical repository history.

### Source

- REM-06-292
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-03
- CI-07

---

## REL-MIG-262

### Title

Changed Visible Handle Is Not Changed Identity

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** treat a changed visible handle as evidence that the Relay Identity has changed.

### Rationale

Applications must use the Relay Identifier, not display-name equality, to determine identity continuity.

### Source

- REM-06-293
- `design-notes/06-migration-and-portability-model.md`, Section 44

### Related Invariants

- CI-01
- CI-12
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-285 — Provider-based handle illustration

The source string `alice.provider-a.example` is illustrative only. It establishes no handle format and adds no requirement beyond `REL-MIG-254`.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-283`–`REM-06-293`.
- All eleven entries are represented.
- Section 45 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-251`.
- Current range: `REL-MIG-252`–`REL-MIG-262`.
- The eleven identifiers are continuous and unique.

### Normative-strength verification

- Handle-continuity possibilities retain `MAY`.
- Portability disclosure retains `SHOULD`.
- Relay Identifier and conditional preservation duties retain `MUST`.
- Applications retain `MUST NOT` treat a display-handle change as an identity change.
- The provider-handle string remains illustrative only.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section. The source-format illustration creates no additional identifier.

---

# Editorial Review Notes

Part 17 allows handle changes and provider-specific limitations without weakening Relay Identifier continuity or the identity, handle-history and repository properties preserved at the destination.

This part is ready for founder review and later canonical assembly.
