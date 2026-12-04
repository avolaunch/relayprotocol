# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 5 — Extensions, Field Ownership and Validation Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part governs namespaced Record extensions, protects core and security-sensitive fields, preserves Application replaceability and defines the distinct levels and boundaries of Schema validation.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers source Sections 21–25 and verified REM-09 requirements `REM-09-077` through `REM-09-098`.

Section 26 and later security-sensitive-field requirements are intentionally deferred.

---

# 3. Requirements

---

## REL-SCH-047

### Title

Extension Container Permission

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Record **MAY** include an extension container.

### Rationale

Extension containers provide a defined location for Application-specific data without changing core fields.

### Source

- REM-09-077
- `design-notes/09-schema-and-interoperability-model.md`, Section 21

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-048

### Title

Controlled Extension Namespace

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Each Record extension **MUST** use a controlled Schema Namespace.

### Rationale

Controlled namespaces make extension authorship attributable and reduce field-name collisions.

### Source

- REM-09-079
- `design-notes/09-schema-and-interoperability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-09

---

## REL-SCH-049

### Title

Ignored Extension Preservation

**Level:** Application

**Normative Keyword:** **MAY / MUST**

### Statement

An Application **MAY** ignore an unknown extension but **MUST** preserve every extension it ignores.

### Rationale

Interpretation remains optional while preservation prevents unfamiliar data from being destroyed.

### Source

- REM-09-080
- `design-notes/09-schema-and-interoperability-model.md`, Section 21

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-050

### Title

Core Field Override Prohibition

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Record extension **MUST NOT** redefine or override a core field.

### Rationale

Extensions may add namespaced meaning but cannot change protocol-level semantics.

### Source

- REM-09-081
- `design-notes/09-schema-and-interoperability-model.md`, Section 22

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-051

### Title

Security-Sensitive Field Governance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Security-sensitive protocol fields **MUST** remain governed by the Relay Record Model.

### Rationale

Schema extension cannot displace the Record Model's authority over protocol security fields.

### Source

- REM-09-083
- `design-notes/09-schema-and-interoperability-model.md`, Section 22

### Related Invariants

- CI-06
- CI-12

---

## REL-SCH-052

### Title

Field Introduction Ownership Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** be treated as owning a stored field value merely because it introduced that field.

### Rationale

Defining an extension does not transfer ownership of user-controlled Record data.

### Source

- REM-09-084
- `design-notes/09-schema-and-interoperability-model.md`, Section 23

### Related Invariants

- CI-04
- CI-11
- AI-07

---

## REL-SCH-053

### Title

Authorised Cross-Application Field Update

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

A compatible Application **MAY** update a supported field where the update is authorised.

### Rationale

Compatible clients may remain replaceable editors, but only within valid delegated authority.

### Source

- REM-09-085
- `design-notes/09-schema-and-interoperability-model.md`, Section 23

### Related Invariants

- CI-04
- CI-06

---

## REL-SCH-054

### Title

Unsupported Extension Field Preservation

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

Unsupported extension fields **SHOULD** normally be preserved unchanged.

### Rationale

The normal-preservation qualification protects unknown data without inventing an absolute rule beyond the source.

### Source

- REM-09-086
- `design-notes/09-schema-and-interoperability-model.md`, Section 23

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-055

### Title

Multiple Schema Validation Levels

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Schema validation **MAY** occur at multiple validation levels.

### Rationale

Separate levels distinguish structure, constraints, references, semantics and external information.

### Source

- REM-09-087
- `design-notes/09-schema-and-interoperability-model.md`, Section 24

### Related Invariants

- CI-10

---

## REL-SCH-056

### Title

Structural Validation Scope

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Structural validation **MUST** be treated as checking field presence and data types.

### Rationale

A stable scope makes structural results comparable across implementations.

### Source

- REM-09-088
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.1

### Related Invariants

- CI-10

---

## REL-SCH-057

### Title

Constraint Validation Scope

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Constraint validation **MUST** be treated as checking lengths, ranges, patterns, enumerated values and uniqueness.

### Rationale

Constraint validation applies declared field rules beyond basic type and presence checks.

### Source

- REM-09-089
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.2

### Related Invariants

- CI-10

---

## REL-SCH-058

### Title

Reference Validation Scope

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Reference validation **MUST** be treated as checking whether referenced identifiers and Record forms are syntactically valid.

### Rationale

Reference validation verifies reference form without silently promoting it into authority or external truth.

### Source

- REM-09-090
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.3

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-059

### Title

Semantic Validation Scope

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Semantic validation **MUST** be treated as checking Schema-defined state rules.

### Rationale

Semantic validation applies meaning-dependent rules that structural checks cannot establish.

### Source

- REM-09-091
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.4

### Related Invariants

- CI-10

---

## REL-SCH-060

### Title

External Validation Scope

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

External validation **MUST** be treated as checking information outside the Relay Record.

### Rationale

External validation depends on state or evidence beyond the Record itself.

### Source

- REM-09-093
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.5

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-061

### Title

External and Core Schema Validity Separation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

External validation **MUST NOT** be treated as core Schema validity.

### Rationale

A changing external condition must not redefine whether a Record satisfies the core Schema.

### Source

- REM-09-095
- `design-notes/09-schema-and-interoperability-model.md`, Section 24.5

### Related Invariants

- CI-10
- AI-07

---

## REL-SCH-062

### Title

Deterministic Validation Convergence

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Protocol-level Schema validation **SHOULD** be deterministic, and compliant implementations given the same Record, Schema, Repository state and protocol version **SHOULD** reach the same validity result.

### Rationale

Deterministic convergence makes conformance observable while retaining every source input qualification.

### Source

- REM-09-096
- REM-09-097
- `design-notes/09-schema-and-interoperability-model.md`, Section 25

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-063

### Title

Application Policy and Core Validity Separation

**Level:** Application

**Normative Keyword:** **SHOULD NOT**

### Statement

Application-specific moderation or business rules **SHOULD NOT** alter core protocol validity.

### Rationale

Application policy may affect presentation or service behaviour without rewriting protocol validity.

### Source

- REM-09-098
- `design-notes/09-schema-and-interoperability-model.md`, Section 25

### Related Invariants

- CI-11
- AI-07

---

# 4. Non-Normative Material Accounting

- `REM-09-078`: extension-container JSON remains illustrative.
- `REM-09-082`: protected core-field names remain examples rather than an exhaustive vocabulary.
- `REM-09-092`: reply-target, singleton-profile and immutable-credential rules remain semantic-validation examples.
- `REM-09-094`: domain, credential-issuer and Blob checks remain external-validation examples.

No extension encoding, protected-field vocabulary, semantic-rule set or external-check set is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-077–098` appears in a Source field. The four non-normative entries are explicitly accounted for above. `REL-SCH-062` consolidates the common deterministic-validation recommendation while retaining all four fixed validation inputs.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-09-077–098`.
- Numbering: `REL-SCH-047–063`, continuous after `REL-SCH-046`.
- Ignored and unsupported extensions retain their preservation qualifications.
- Extensions cannot redefine core fields.
- Introducing a field does not confer value ownership.
- Cross-Application update remains conditioned on authorisation.
- All five validation scopes remain independently defined.
- External validation remains separate from core Schema validity.
- Determinism and same-input convergence remain recommendations.
- Application moderation and business rules remain separate from core validity.
- Every normative requirement cites verified REM evidence and the authoritative design-note section.

---

# Editorial Review Notes

Part 5 allows extensibility without allowing extension ownership, core-field capture or validation-category conflation.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
