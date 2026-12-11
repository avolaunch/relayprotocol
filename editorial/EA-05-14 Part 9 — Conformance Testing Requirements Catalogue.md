# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 9 — Manifest Change, Application Replacement and Shutdown Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines manifest change, application replacement and shutdown tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-14-080–085`.

---

# 3. Requirements

---

## REL-TST-076

### Title

No silent grant expansion after Manifest change

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

When an Application Manifest changes from AI inference only to general model training, existing Permission Grants **MUST NOT** silently expand.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-080
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-TST-077

### Title

Re-authorisation after material Manifest change

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A change from AI inference only to general model training **MUST** require re-authorisation.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-081
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-TST-078

### Title

Application replacement interoperability

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

After one Application creates and updates a Record, another Application connecting independently **MUST** be able to read the Record, edit a supported field, preserve extensions, retain the Record URI and continue Event synchronisation without requiring the original Application.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-082
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-TST-079

### Title

Canonical Record Rule failure condition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** fail the Canonical Record Rule test if material work is silently held only in an inaccessible internal database while the feature is represented as portable.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-083
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-TST-080

### Title

Offline local-save status

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

When an Application loses network access and the user edits a Record, the interface **MUST NOT** represent the change as canonical until Repository acceptance occurs.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-084
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

## REL-TST-081

### Title

Application shutdown continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When an Application is disabled or removed, canonical Records **MUST** remain accessible, extension Schemas **MUST** remain resolvable or bundled, Permission Grants **MUST** remain revocable and another Application **MUST** be able to continue supported operations.

### Rationale

This requirement preserves purpose-specific re-authorisation, Application replaceability, accurate canonical status and shutdown continuity.

### Source

- REM-14-085
- `design-notes/14-conformance-testing-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Test actors, fixture values and scenario ordering remain contextual.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-080–085` appears in a Source field. No non-normative item receives a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-14-080–085`.
- Numbering: `REL-TST-076–081`, continuous after `REL-TST-075`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 9 preserves observable conformance outcomes without selecting wire formats, algorithms or implementation architecture.

This part is ready for founder review and later canonical assembly.
