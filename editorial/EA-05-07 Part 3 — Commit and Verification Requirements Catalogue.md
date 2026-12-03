# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 3 — Operation Validation and Rejection Classification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the checks a Relay Repository must complete before accepting an Operation into a Commit and preserves the distinction between policy rejection and protocol-invalid authority.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 6 and verified REM-07 requirements `REM-07-076` through `REM-07-082`.

Section 7 and later Commit-structure requirements are intentionally deferred.

---

# 3. Requirements

---

## REL-COM-016

### Title

Pre-Acceptance Operation Validation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Before accepting an Operation into a Commit, a Relay Repository **MUST** validate that:

1. the Operation follows the required protocol format;
2. the resulting Relay Record satisfies its declared Schema;
3. the submitter has permission to perform the Operation;
4. the Operation is compatible with the current Repository state; and
5. the Operation does not violate applicable Repository or Provider policy.

### Rationale

Acceptance must be conditioned on structural, Schema, authority, state and policy validity. Combining the checks in one gate preserves their shared pre-acceptance timing without treating any category as optional.

### Source

- REM-07-076
- REM-07-077
- REM-07-078
- REM-07-079
- REM-07-081
- `design-notes/07-commit-and-verification-model.md`, Section 6

### Related Invariants

- CI-06
- CI-07
- CI-11
- AI-02
- AI-03
- AI-07
- AI-09

---

## REL-COM-017

### Title

Policy and Authority Rejection Distinction

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A policy-based Operation rejection **MUST** remain distinguishable from rejection caused by protocol-invalid authority.

### Rationale

A policy refusal and an authority failure have different protocol and compliance meanings. Conflating them would misstate whether the submitter lacked authority or the Provider declined an otherwise authorised request under policy.

### Source

- REM-07-082
- `design-notes/07-commit-and-verification-model.md`, Section 6.5

### Related Invariants

- CI-06
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

## REM-07-080 — Illustrative State-Validity Checks

Current expected version, unused Record Key, existing target, deleted-key non-reuse and singleton-constraint checks remain non-normative examples. They do not limit other state-validity rules and generate no `REL-COM` identifier.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-016 | REM-07-076–079, REM-07-081 | Five mandatory checks consolidated under their shared pre-acceptance gate |
| REL-COM-017 | REM-07-082 | Policy/authority rejection distinction retained one-to-one |

`REM-07-080` is explicitly accounted for as non-normative. All seven entries in the covered range are represented.

---

# 6. Editorial QA

### Coverage verification

- Source Section 6 is covered.
- REM coverage is `REM-07-076`–`082`.
- No Section 7 requirement is included.

### Numbering verification

- Previous endpoint: `REL-COM-015`.
- Current range: `REL-COM-016`–`017`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- All five validation categories remain `MUST`.
- The policy/authority rejection distinction remains mandatory.
- The state-validation examples remain non-normative.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-07 identifiers and the authoritative design-note subsection.

---

# Editorial Review Notes

Part 3 completes the Operation acceptance gate before the catalogue begins defining a Commit as an accepted atomic history entry.

This part is ready for founder review and later canonical assembly.
