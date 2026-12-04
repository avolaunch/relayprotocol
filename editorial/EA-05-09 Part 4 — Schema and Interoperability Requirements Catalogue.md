# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 4 — Semantic Meaning, Presentation Independence and Unknown Field Preservation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates structural validity from semantic meaning, protects presentation independence, minimises required fields and establishes preservation and integrity duties for unrecognised optional fields.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers source Sections 16–20 and verified REM-09 requirements `REM-09-058` through `REM-09-076`.

Section 21 and later extension-container requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-SCH-036

### Title

Structural Validation Semantic Boundary

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** treat structural validation alone as sufficient to establish the semantics of a Relay Record.

### Rationale

A structurally valid value can remain ambiguous about protocol meaning, authority or behaviour.

### Source

- REM-09-058
- `design-notes/09-schema-and-interoperability-model.md`, Section 16

### Related Invariants

- CI-10
- AI-07

---

## REL-SCH-037

### Title

Schema Semantic Definition

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Each Relay Schema **SHOULD** contain a semantic definition explaining the meaning of the Record and its fields.

### Rationale

Shared structure is interoperable only when independent implementations can also determine shared meaning.

### Source

- REM-09-060
- `design-notes/09-schema-and-interoperability-model.md`, Section 16

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-038

### Title

Field Meaning Definition

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** define the meaning of a field.

### Rationale

Field semantics can support consistent interpretation while remaining separate from presentation.

### Source

- REM-09-061
- `design-notes/09-schema-and-interoperability-model.md`, Section 17

### Related Invariants

- CI-10

---

## REL-SCH-039

### Title

Single Interface Non-Prescription

**Level:** Application

**Normative Keyword:** **SHOULD NOT**

### Statement

A Relay Schema **SHOULD NOT** prescribe a single Application interface.

### Rationale

Schemas standardise meaning and validation, not one product's presentation or interaction design.

### Source

- REM-09-062
- `design-notes/09-schema-and-interoperability-model.md`, Section 17

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-040

### Title

Shared Meaning and Presentation Independence

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

Relay interoperability **MUST** preserve shared Record meaning and **MUST NOT** require identical presentation across Applications.

### Rationale

Independent Applications need semantic compatibility without losing freedom to provide different user experiences.

### Source

- REM-09-064
- `design-notes/09-schema-and-interoperability-model.md`, Section 17

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-041

### Title

Required Field Identification

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Relay Schema **MUST** identify the fields required for a valid Record.

### Rationale

Explicit required fields let implementations determine the minimum structurally valid representation.

### Source

- REM-09-065
- `design-notes/09-schema-and-interoperability-model.md`, Section 18

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-042

### Title

Required Field Minimisation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Required Schema fields **SHOULD** be limited to information genuinely necessary for shared understanding.

### Rationale

A minimal required set improves adoption and extension while retaining the meaning needed for interoperability.

### Source

- REM-09-067
- `design-notes/09-schema-and-interoperability-model.md`, Section 18

### Related Invariants

- CI-12

---

## REL-SCH-043

### Title

Compatible Optional Fields

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** define optional fields that support richer Application behaviour without breaking basic interoperability.

### Rationale

Optional enrichment allows specialised behaviour without making every implementation support every field.

### Source

- REM-09-069
- `design-notes/09-schema-and-interoperability-model.md`, Section 19

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-044

### Title

Unrecognised Optional Field Preservation and Integrity

**Level:** Application

**Normative Keyword:** **MUST / MUST NOT**

### Statement

An Application that does not understand an optional field **MUST** preserve that field, **MUST NOT** modify it accidentally and **MUST NOT** misrepresent its meaning.

### Rationale

Opaque preservation protects forward compatibility and prevents unfamiliar data from being corrupted or semantically rewritten.

### Source

- REM-09-071
- REM-09-072
- REM-09-073
- `design-notes/09-schema-and-interoperability-model.md`, Section 19

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-045

### Title

Unknown Field Policy Definition

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** define whether unknown fields are permitted, prohibited or permitted only inside extension containers.

### Rationale

An explicit policy is needed for consistent validation and preservation across implementations.

### Source

- REM-09-074
- `design-notes/09-schema-and-interoperability-model.md`, Section 20

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-046

### Title

Preferred Core and Extension Field Model

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

For portability, Relay **SHOULD** use strict validation for core fields and namespaced extensions for unknown Application-specific data.

### Rationale

The preferred model protects core semantics while giving independent Applications collision-resistant extension space.

### Source

- REM-09-075
- `design-notes/09-schema-and-interoperability-model.md`, Section 20

### Related Invariants

- CI-09
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-09-059`: relationship-semantics questions remain an illustrative example.
- `REM-09-063`: feed, blog, timeline, notification and audio presentations remain illustrative.
- `REM-09-066`: the required-field JSON remains non-normative.
- `REM-09-068`: excessive-required-field adoption risk remains explanatory analysis.
- `REM-09-070`: language, warnings, location, attachments and reading time remain optional-field examples.
- `REM-09-076`: collision prevention remains rationale for the preferred model rather than a selected syntax.

No relationship semantics, presentation, required-field encoding, optional-field vocabulary or extension-container grammar is standardised.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-SCH-036 | REM-09-058 | Source effect retained at its original modal strength |
| REL-SCH-037 | REM-09-060 | Source effect retained at its original modal strength |
| REL-SCH-038 | REM-09-061 | Source effect retained at its original modal strength |
| REL-SCH-039 | REM-09-062 | Source effect retained at its original modal strength |
| REL-SCH-040 | REM-09-064 | Source effect retained at its original modal strength |
| REL-SCH-041 | REM-09-065 | Source effect retained at its original modal strength |
| REL-SCH-042 | REM-09-067 | Source effect retained at its original modal strength |
| REL-SCH-043 | REM-09-069 | Source effect retained at its original modal strength |
| REL-SCH-044 | REM-09-071, REM-09-072, REM-09-073 | Preservation and two prohibitions consolidated without weakening any effect |
| REL-SCH-045 | REM-09-074 | Source effect retained at its original modal strength |
| REL-SCH-046 | REM-09-075 | Source effect retained at its original modal strength |

All six non-normative entries are explicitly accounted for above. Every other identifier from `REM-09-058` through `REM-09-075` appears in a Source field.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-09-058–076`.
- Numbering: `REL-SCH-036–046`, continuous after `REL-SCH-035`.
- Structural validation remains insufficient to establish semantics.
- Shared meaning remains mandatory without identical presentation.
- Required-field identification remains mandatory and minimisation remains recommended.
- Optional fields remain permitted.
- Unrecognised optional fields remain preserved, unmodified and not misrepresented.
- Unknown-field policy and the strict-core/namespaced-extension model remain recommendations.
- All examples and rationale remain non-normative.
- Every normative requirement cites verified REM evidence and the authoritative design-note section.

---

# Editorial Review Notes

Part 4 preserves the central interoperability distinction between shared meaning and identical presentation while protecting unknown optional data from loss or semantic corruption.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
