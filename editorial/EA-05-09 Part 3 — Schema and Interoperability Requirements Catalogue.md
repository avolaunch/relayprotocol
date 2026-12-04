# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 3 — Compatible Revisions, Immutability, Integrity and Schema-Language Capability

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines compatible minor revision behaviour, protects published and historical Schema definitions from silent replacement, establishes integrity references and content expectations, and specifies the capabilities required from a machine-readable Schema language.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers source Sections 11–15 and verified REM-09 requirements `REM-09-043` through `REM-09-057`.

Section 16 and later semantic-definition requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-SCH-026

### Title

Permitted Minor Schema Revision Changes

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A minor Schema revision **MAY** add optional fields, clarify constraints, add non-breaking enumerated values, improve documentation or add optional extension points.

### Rationale

These changes permit compatible evolution without crossing the major-version boundary.

### Source

- REM-09-043
- `design-notes/09-schema-and-interoperability-model.md`, Section 11

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-027

### Title

Unknown Optional Field Handling

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

An Application supporting a Schema **SHOULD** ignore unknown optional fields unless the Schema marks those fields as security-critical.

### Rationale

Ignoring ordinary unknown optional fields supports forward compatibility, while the security-critical exception prevents unsafe omission.

### Source

- REM-09-044
- `design-notes/09-schema-and-interoperability-model.md`, Section 11

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-028

### Title

Published Schema Version Immutability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A published Schema version **MUST NOT** be silently rewritten.

### Rationale

Silent rewriting would make historical interpretation depend on mutable Publisher infrastructure and undermine independent verification.

### Source

- REM-09-045
- `design-notes/09-schema-and-interoperability-model.md`, Section 12

### Related Invariants

- CI-08
- CI-10
- CI-12
- AI-09

---

## REL-SCH-029

### Title

Material Schema Change Versioning

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

If a Schema's meaning or validation rules change materially, the Schema Publisher **MUST** issue a new Schema revision or new major version.

### Rationale

A new version boundary makes material semantic or validation change explicit and traceable.

### Source

- REM-09-046
- `design-notes/09-schema-and-interoperability-model.md`, Section 12

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-030

### Title

Historical Schema Verification and Publisher Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

Historical Relay Records **MUST** remain verifiable against the Schema definition that applied when they were accepted, and a Schema Publisher **MUST NOT** invalidate those Records by replacing the online definition with different rules.

### Rationale

Historical validity must depend on the applicable accepted definition rather than the Publisher's current online content.

### Source

- REM-09-047
- REM-09-048
- `design-notes/09-schema-and-interoperability-model.md`, Section 12

### Related Invariants

- CI-08
- CI-10
- AI-09

---

## REL-SCH-031

### Title

Schema Definition Integrity Hash

**Level:** Verification

**Normative Keyword:** **SHOULD**

### Statement

Every Schema definition **SHOULD** have a cryptographic integrity hash.

### Rationale

An integrity hash enables independent identification and comparison of the exact Schema definition.

### Source

- REM-09-049
- `design-notes/09-schema-and-interoperability-model.md`, Section 13

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-032

### Title

Record and Commit Schema References

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Record or Commit **MAY** reference the Schema Identifier, Schema revision and Schema integrity hash.

### Rationale

Explicit references can retain the precise interpretation context needed for later validation.

### Source

- REM-09-051
- `design-notes/09-schema-and-interoperability-model.md`, Section 13

### Related Invariants

- CI-08
- CI-10
- AI-02

---

## REL-SCH-033

### Title

Schema Definition Content Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Schema definition **SHOULD** contain:

1. Schema Identifier;
2. title;
3. description;
4. Schema Publisher;
5. version;
6. publication date;
7. field definitions;
8. required fields;
9. allowed data types;
10. validation constraints;
11. default visibility rules;
12. mutability rules;
13. uniqueness rules;
14. reference rules;
15. Blob rules;
16. compatibility declaration;
17. extension points;
18. security considerations;
19. human-readable documentation;
20. integrity hash; and
21. Publisher signature.

### Rationale

The full baseline combines identity, meaning, validation, lifecycle, compatibility, security, documentation and verification information.

### Source

- REM-09-053
- `design-notes/09-schema-and-interoperability-model.md`, Section 14

### Related Invariants

- CI-08
- CI-10
- AI-09

---

## REL-SCH-034

### Title

Machine-Readable Schema Language

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay v0.1 **SHOULD** use a machine-readable Schema language.

### Rationale

Machine readability enables consistent validation and tooling across independent implementations without selecting the final language.

### Source

- REM-09-054
- `design-notes/09-schema-and-interoperability-model.md`, Section 15

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-035

### Title

Required Schema-Language Capabilities

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

The Relay Schema language **MUST** support:

1. objects;
2. arrays;
3. strings;
4. numbers;
5. booleans;
6. nullability;
7. enumerated values;
8. pattern constraints;
9. length constraints;
10. date and time types;
11. Relay Identifiers;
12. Record URIs;
13. Blob Identifiers;
14. references; and
15. extensions.

### Rationale

The capability set covers common data structures, validation constraints and Relay-specific reference types needed for interoperable Records.

### Source

- REM-09-055
- `design-notes/09-schema-and-interoperability-model.md`, Section 15

### Related Invariants

- CI-05
- CI-09
- CI-12

---

# 4. Non-Normative and Unresolved Material Accounting

## REM-09-050 — Illustrative Integrity Hash and JSON

The SHA-256-form value and structured metadata example remain non-normative. This part selects no hash algorithm or Schema-reference encoding.

## REM-09-052 — Historical Validation Rationale

The benefit of retaining Identifier, revision and hash references after Registry or Publisher infrastructure changes remains explanatory rationale rather than an additional obligation.

## REM-09-056 — Final Schema Language

The final Relay Schema language remains an **Open Question / Deferred Design**. No JSON Schema profile, CDDL variant or custom language is selected.

## REM-09-057 — JSON-Compatible Starting Point

A JSON-compatible Schema system remains a non-normative likely starting point, not a settled v0.1 selection.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-SCH-026 | REM-09-043 | Source effect retained at its original modal strength |
| REL-SCH-027 | REM-09-044 | Source effect retained at its original modal strength |
| REL-SCH-028 | REM-09-045 | Source effect retained at its original modal strength |
| REL-SCH-029 | REM-09-046 | Source effect retained at its original modal strength |
| REL-SCH-030 | REM-09-047, REM-09-048 | Historical verification and the Publisher invalidation prohibition retained together |
| REL-SCH-031 | REM-09-049 | Source effect retained at its original modal strength |
| REL-SCH-032 | REM-09-051 | Source effect retained at its original modal strength |
| REL-SCH-033 | REM-09-053 | Source effect retained at its original modal strength |
| REL-SCH-034 | REM-09-054 | Source effect retained at its original modal strength |
| REL-SCH-035 | REM-09-055 | Source effect retained at its original modal strength |

`REM-09-050`, `REM-09-052` and `REM-09-057` remain non-normative. `REM-09-056` remains unresolved. Every other identifier from `REM-09-043` through `REM-09-055` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 11–15 are covered.
- REM coverage begins at `REM-09-043` and ends at `REM-09-057`.
- No Section 16 semantic-definition requirement is included.
- All 15 REM identifiers are normatively represented or explicitly accounted for.

### Numbering verification

- Previous catalogue endpoint: `REL-SCH-025`.
- Current range: `REL-SCH-026` through `REL-SCH-035`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Minor-revision changes and Schema references remain permissions.
- Unknown optional fields retain the security-critical exception.
- Silent rewriting and historical invalidation remain prohibited.
- Material changes retain mandatory new-version treatment.
- Integrity hashes, definition content and machine-readable language retain recommendation strength.
- All fifteen required Schema-language capabilities remain mandatory.

### Status verification

- The final Schema language remains unresolved.
- Hash syntax, metadata encoding and the JSON-compatible starting direction remain non-normative.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-09 identifiers and the authoritative design-note section.

---

# Editorial Review Notes

Part 3 protects historical interpretation from Publisher-side rewriting while allowing compatible revision and leaving the final Schema language unresolved.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
