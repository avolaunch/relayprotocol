# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 19 — Commit Acceptance, Rejection and Stale-Head Recovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider validation before Commit acceptance, canonical-state effects of acceptance and rejection, and safe stale-Head recovery.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 32–34 and verified REM-07 requirements `REM-07-265` through `REM-07-282`. Batch Commit rules are deferred.

---

# 3. Requirements

---

## REL-COM-101

### Title

Provider Pre-Acceptance Commit Validation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Before accepting a Commit, a Provider **MUST** validate:

1. Repository identity;
2. the expected previous Commit;
3. Operation structure;
4. applicable Schema rules;
5. Commit authorisation;
6. signing-key validity;
7. applicable Permission Grant validity;
8. applicable state constraints;
9. the resulting Repository State Root; and
10. the Commit Signature.

### Rationale

Canonical acceptance must follow complete structural, authority, key, permission, state and cryptographic validation.

### Source

- REM-07-265
- REM-07-266
- REM-07-267
- REM-07-268
- REM-07-269
- REM-07-270
- REM-07-271
- REM-07-272
- REM-07-273
- REM-07-274
- `design-notes/07-commit-and-verification-model.md`, Section 32

### Related Invariants

- CI-06
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02
- AI-03
- AI-09

---

## REL-COM-102

### Title

Acceptance Advances Repository Head

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Commit acceptance **MUST** move the Repository Head to the accepted Commit Identifier.

### Rationale

Acceptance establishes the new canonical history endpoint and resulting Repository state.

### Source

- REM-07-275
- `design-notes/07-commit-and-verification-model.md`, Section 32

### Related Invariants

- CI-07
- AI-01
- AI-02
- AI-03

---

## REL-COM-103

### Title

Rejected Commit Does Not Alter Canonical State

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A rejected Commit **MUST NOT** alter canonical Relay Repository state.

### Rationale

Rejection must leave the canonical Head and state unchanged.

### Source

- REM-07-276
- `design-notes/07-commit-and-verification-model.md`, Section 33

### Related Invariants

- CI-07
- AI-01
- AI-02
- AI-03

---

## REL-COM-104

### Title

Protocol and Policy Rejection Distinction

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Commit-rejection response **SHOULD** distinguish protocol failure from Provider-policy rejection where doing so is safe.

### Rationale

The distinction supports accurate diagnosis and compliance claims while retaining the source's safety qualification.

### Source

- REM-07-278
- `design-notes/07-commit-and-verification-model.md`, Section 33

### Related Invariants

- CI-06
- CI-11
- AI-10

---

## REL-COM-105

### Title

No Automatic Stale-Head Acceptance

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Commit prepared against an earlier Repository Head **MUST NOT** be accepted automatically.

### Rationale

Automatic acceptance could overwrite newer canonical changes or validate an Operation against obsolete state.

### Source

- REM-07-279
- `design-notes/07-commit-and-verification-model.md`, Section 34

### Related Invariants

- CI-07
- AI-01
- AI-02
- AI-03

---

## REL-COM-106

### Title

Application Stale-Head Recovery

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

After stale-Head rejection, the Application **MUST** refresh Repository state and then reconstruct the Operation, merge changes where appropriate, or request conflict resolution before resubmission.

### Rationale

Refreshing first ensures the Application responds to current state; the remaining actions stay disjunctive and merging remains qualified by appropriateness.

### Source

- REM-07-281
- `design-notes/07-commit-and-verification-model.md`, Section 34

### Related Invariants

- CI-04
- CI-07
- AI-01
- AI-02
- AI-03

---

## REL-COM-107

### Title

Stale-Head Silent-Overwrite Prevention

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Stale-Head handling **MUST** prevent silent overwriting of newer canonical Repository state.

### Rationale

Concurrency handling must expose and resolve conflicts rather than silently discard intervening accepted changes.

### Source

- REM-07-282
- `design-notes/07-commit-and-verification-model.md`, Section 34

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-03

---

# 4. Non-Normative Material Accounting

- `REM-07-277`: illustrative Commit-rejection classes remain non-normative.
- `REM-07-280`: the Head B/Head C stale-state example remains non-normative.

---

# 5. Editorial QA

- Covered source: Sections 32–34; `REM-07-265`–`282`.
- Previous endpoint: `REL-COM-100`; current range: `REL-COM-101`–`107`.
- All eighteen REM entries are represented or explicitly accounted for.
- All ten pre-acceptance validation classes remain present.
- Rejection cannot alter canonical state.
- Policy distinction retains “where safe”.
- Recovery alternatives remain disjunctive and merging remains qualified.
- Section 35 is not included.

---

# Editorial Review Notes

Part 19 ensures canonical state advances only after complete validation and remains protected from rejection and stale writes.
