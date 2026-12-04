# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 12 — Record Granularity, Uniqueness, Lifecycle and Defaults

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part establishes useful Record boundaries, deterministic uniqueness, declared lifecycle and state-transition behaviour, and safe deterministic defaults.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-09-208–225`. Section 61 and later enumeration requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-151

### Title

Balanced Record Granularity

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay Schemas **SHOULD** avoid both one enormous Record containing an entire digital presence and excessive fragmentation into many tiny Records.

### Rationale

Both extremes undermine manageable permissions, updates, verification or transaction efficiency.

### Source

- REM-09-208
- `design-notes/09-schema-and-interoperability-model.md`, Section 56

### Related Invariants

- CI-05
- CI-12

---

## REL-SCH-152

### Title

Meaningful Independently Addressable Object

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Relay Schema **SHOULD** define a meaningful, independently addressable object.

### Rationale

The Record boundary should correspond to a coherent object that can be referenced and governed independently.

### Source

- REM-09-211
- `design-notes/09-schema-and-interoperability-model.md`, Section 56

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-153

### Title

Schema Uniqueness Constraints

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** define uniqueness constraints.

### Rationale

Schemas may express domain-specific singleton or pairwise constraints.

### Source

- REM-09-212
- `design-notes/09-schema-and-interoperability-model.md`, Section 57

### Related Invariants

- CI-10

---

## REL-SCH-154

### Title

Deterministic Repository-Enforceable Uniqueness

**Level:** Repository

**Normative Keyword:** **MUST**

### Statement

Schema uniqueness rules **MUST** be deterministic and enforceable by the Repository.

### Rationale

Uniqueness cannot depend on subjective interpretation or unenforceable client behaviour.

### Source

- REM-09-214
- `design-notes/09-schema-and-interoperability-model.md`, Section 57

### Related Invariants

- CI-07
- CI-10

---

## REL-SCH-155

### Title

Schema Record Lifecycle Declaration

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Relay Schema **SHOULD** declare whether its Records are mutable, immutable, append-only, superseding or state-machine-controlled.

### Rationale

Explicit lifecycle semantics tell implementations which mutations and transitions are valid.

### Source

- REM-09-215
- `design-notes/09-schema-and-interoperability-model.md`, Section 58

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-156

### Title

Application Schema Lifecycle Conformance

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** follow the Record lifecycle declared by the Schema.

### Rationale

Application behaviour cannot override the declared shared lifecycle.

### Source

- REM-09-217
- `design-notes/09-schema-and-interoperability-model.md`, Section 58

### Related Invariants

- CI-04
- CI-10

---

## REL-SCH-157

### Title

Schema State Transition Definition

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** define allowed Record-state transitions.

### Rationale

State machines may make shared lifecycle transitions explicit.

### Source

- REM-09-218
- `design-notes/09-schema-and-interoperability-model.md`, Section 59

### Related Invariants

- CI-10

---

## REL-SCH-158

### Title

Shared-Semantic Invalid Transition Rejection

**Level:** Repository

**Normative Keyword:** **MUST**

### Statement

Invalid Schema state transitions **MUST** be rejected at the Repository-validation level where they affect shared semantics.

### Rationale

Repository rejection protects shared state semantics while retaining the source's qualification.

### Source

- REM-09-220
- `design-notes/09-schema-and-interoperability-model.md`, Section 59

### Related Invariants

- CI-07
- CI-10

---

## REL-SCH-159

### Title

Schema Default Values

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Relay Schemas **MAY** define default values.

### Rationale

Defaults can reduce redundant values where their meaning is unambiguous.

### Source

- REM-09-221
- `design-notes/09-schema-and-interoperability-model.md`, Section 60

### Related Invariants

- CI-10

---

## REL-SCH-160

### Title

Deterministic Schema Defaults

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Schema default values **MUST** be deterministic.

### Rationale

Identical inputs must not yield implementation-dependent defaults.

### Source

- REM-09-222
- `design-notes/09-schema-and-interoperability-model.md`, Section 60

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-161

### Title

Conservative Security-Sensitive Defaults

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Security-sensitive Schema defaults **SHOULD** be conservative.

### Rationale

Security and privacy should fail toward safer behaviour.

### Source

- REM-09-223
- `design-notes/09-schema-and-interoperability-model.md`, Section 60

### Related Invariants

- CI-06
- CI-10

---

## REL-SCH-162

### Title

Explicit Visibility for Private-Capable Schemas

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** require an explicit visibility value for Schemas capable of containing private information.

### Rationale

Private-capable Schemas may require an explicit choice rather than relying on a risky implicit value.

### Source

- REM-09-225
- `design-notes/09-schema-and-interoperability-model.md`, Section 60

### Related Invariants

- CI-06
- AI-07

---

# 4. Non-Normative Material Accounting

- `REM-09-209` and `REM-09-210`: monolithic and fragmented Record drawbacks remain risk analysis.
- `REM-09-213`: uniqueness cases remain examples.
- `REM-09-216`: lifecycle categories in use remain examples rather than a closed vocabulary.
- `REM-09-219`: transition graphs remain illustrative.
- `REM-09-224`: missing-visibility behaviour remains a security example, not a selected universal default.

No Record-size threshold, fragmentation limit, uniqueness vocabulary, transition graph or visibility default is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-208–225` appears in a Source field. All six analysis or example entries remain explicitly non-normative.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-09-208–225`.
- Numbering: `REL-SCH-151–162`, continuous after `REL-SCH-150`.
- Both Record-granularity extremes remain discouraged.
- Meaningful independent addressability remains recommended.
- Uniqueness constraints remain optional but deterministic and Repository-enforceable when used.
- Applications remain bound to declared Schema lifecycle.
- Transition rejection retains the shared-semantics qualification.
- Defaults remain optional but deterministic.
- Security-sensitive defaults remain conservative.
- Explicit visibility retains the private-capable-Schema qualification.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 12 makes lifecycle and validation behaviour predictable without standardising one universal Record size, state graph or visibility default.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
