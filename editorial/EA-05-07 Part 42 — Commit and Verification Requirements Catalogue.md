# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 42 — Historical Schema Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part binds historical Record validation to the Schema version applicable at acceptance time, protects historical validity from unintended retroactive change and states the recommended properties that make Schemas independently verifiable.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 65 and verified REM-07 requirements `REM-07-447` through `REM-07-452`.

---

# 3. Requirements

---

## REL-COM-204

### Title

Historical Schema-Version Validation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A verifier **MUST** validate a Relay Record against the Schema version applicable when that Record was accepted.

### Rationale

Historical validity must be evaluated using the interpretation rules in force for the accepted Record rather than only the latest Schema.

### Source

- REM-07-447
- `design-notes/07-commit-and-verification-model.md`, Section 65

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

## REL-COM-205

### Title

No Unspecified Retroactive Schema Invalidation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A later Schema change **MUST NOT** retroactively invalidate a historical Relay Record unless the Schema explicitly defines that behaviour.

### Rationale

Schema evolution must not silently rewrite the validity of accepted history, while preserving an explicitly declared retroactivity rule.

### Source

- REM-07-448
- `design-notes/07-commit-and-verification-model.md`, Section 65

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-206

### Title

Independently Verifiable Schema Properties

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Schema **SHOULD** be:

- versioned;
- integrity-addressed;
- retrievable; and
- attributable to its publisher.

### Rationale

These properties allow a verifier to identify, obtain, authenticate and attribute the exact Schema used for historical validation.

### Source

- REM-07-449
- REM-07-450
- REM-07-451
- REM-07-452
- `design-notes/07-commit-and-verification-model.md`, Section 65

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. The recommended properties do not select a Schema registry, addressing algorithm, retrieval protocol or publisher-identity mechanism.

---

# 5. Editorial QA

- Covered source: Section 65; `REM-07-447`–`452`.
- Previous endpoint: `REL-COM-203`; current range: `REL-COM-204`–`206`.
- All six REM entries are represented.
- Historical validation remains `MUST` and tied to the Schema version applicable at acceptance.
- The retroactivity prohibition preserves the explicit-Schema-definition exception.
- Four same-subject `SHOULD` properties are consolidated without changing their strength.
- No Schema registry, retrieval protocol, integrity algorithm or attribution mechanism is invented.

---

# Editorial Review Notes

Part 42 preserves historical interpretation and controlled Schema evolution while keeping discovery and transport choices open.