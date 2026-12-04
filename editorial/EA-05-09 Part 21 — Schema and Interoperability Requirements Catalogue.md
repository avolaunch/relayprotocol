# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 21 — Schema Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part carries all fifteen Schema invariants into independently traceable catalogue requirements.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Section 101 and `REM-09-369–383`. Section 102 and later compliance and design material are deferred.

---

# 3. Requirements

---

## REL-SCH-283

### Title

Schema Meaning and Record Ownership

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

A Relay Schema **MUST** define structure and meaning and **MUST NOT** be treated as owning Records created using it.

### Rationale

Schema definition is separate from ownership of user Records.

### Source

- REM-09-369
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 1

### Related Invariants

- CI-04
- CI-10

---

## REL-SCH-284

### Title

Published Schema Non-Rewrite Invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A published Schema version **MUST NOT** undergo silent rewriting.

### Rationale

Stable published meaning is required for verification and historical interpretation.

### Source

- REM-09-370
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 2

### Related Invariants

- CI-05
- CI-08

---

## REL-SCH-285

### Title

Historical Record Validity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Historical Records **MUST** remain valid against the Schema definition active when they were accepted.

### Rationale

Later Schema evolution cannot retroactively invalidate accepted history.

### Source

- REM-09-371
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 3

### Related Invariants

- CI-05
- CI-09

---

## REL-SCH-286

### Title

Unknown Valid Schema Preservation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** preserve unknown but structurally valid Schemas.

### Rationale

Provider comprehension is not a precondition for portability.

### Source

- REM-09-372
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 4

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-287

### Title

Ununderstood Record Non-Rewrite Invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** rewrite Records it does not understand.

### Rationale

Unsupported data must remain intact for compatible Applications.

### Source

- REM-09-373
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 5

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-288

### Title

Core-Field Extension Protection

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Extensions **MUST NOT** redefine protocol-level core fields.

### Rationale

Extensions cannot change protocol semantics through local redefinition.

### Source

- REM-09-374
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 6

### Related Invariants

- CI-10

---

## REL-SCH-289

### Title

Major Semantic-Change Versioning

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A major semantic change **MUST** require a new major Schema version.

### Rationale

Major meaning changes require distinct version identity.

### Source

- REM-09-375
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 7

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-290

### Title

Deprecation Preservation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Schema deprecation **MUST NOT** invalidate or delete existing Records.

### Rationale

Deprecation guides new use without erasing history.

### Source

- REM-09-376
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 8

### Related Invariants

- CI-05
- CI-09

---

## REL-SCH-291

### Title

Publisher-Disappearance Portability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Schema Publisher disappearance **MUST NOT** make Records non-portable.

### Rationale

Record portability cannot depend on continuing Publisher operation.

### Source

- REM-09-377
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 9

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-292

### Title

Translation Provenance and Loss Disclosure

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Schema translation **MUST** preserve provenance and disclose information loss.

### Rationale

Interpretation must remain attributable and loss must remain visible.

### Source

- REM-09-378
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 10

### Related Invariants

- CI-08
- CI-09

---

## REL-SCH-293

### Title

Registry Preference and Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Search rank or Schema Registry preference **MUST NOT** determine Schema authority.

### Rationale

Discovery ordering is not an authority mechanism.

### Source

- REM-09-379
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 11

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-294

### Title

No Silent Unsupported-Record Conversion

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Unsupported Records **MUST NOT** be converted silently.

### Rationale

Unsupported data cannot be reinterpreted without disclosure.

### Source

- REM-09-380
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 12

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-295

### Title

Schema Validity Safety-and-Truth Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Schema validity **MUST NOT** be treated as guaranteeing content safety or factual truth.

### Rationale

Structural validity does not establish trust, safety or truth.

### Source

- REM-09-381
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 13

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-296

### Title

Broad-Interoperability Core-Scope Invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Core Relay Schemas **MUST** remain limited to concepts necessary for broad interoperability.

### Rationale

A minimal core leaves room for open application-defined Schemas.

### Source

- REM-09-382
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 14

### Related Invariants

- CI-04
- CI-10

---

## REL-SCH-297

### Title

Namespace Non-Reassignment

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Namespace **MUST NOT** be silently reassigned to another Schema Publisher.

### Rationale

Silent reassignment would corrupt Publisher authority and Schema identity.

### Source

- REM-09-383
- `design-notes/09-schema-and-interoperability-model.md`, Section 101, Invariant 15

### Related Invariants

- CI-05
- CI-08

---

# 4. Consolidation and Traceability Record

Every identifier in `REM-09-369–383` appears exactly once in a Source field. All fifteen Section 101 invariants remain separate; the compound structure, meaning and ownership boundary in Invariant 1 remains intact.

---

# 5. Editorial QA

- Coverage: Section 101; `REM-09-369–383`.
- Numbering: `REL-SCH-283–297`, continuous after `REL-SCH-282`.
- All fifteen source invariants retain mandatory or prohibitive force.
- Invariant titles and statements remain uniquely auditable without weakening source-authored repetition.
- Historical validity, unknown-Schema preservation and unknown-Record non-rewrite remain distinct.
- Translation preserves provenance and discloses information loss.
- Schema validity remains separate from safety and factual truth.
- Core scope and namespace-authority boundaries remain explicit.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 21 preserves the constitutional boundary between Schema meaning, Record ownership, historical validity, portability, translation accountability and authority.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
