# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 17 — Historical Identity and Key Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines verification against Identity authority valid at signing time and the historical interpretation of rotated or revoked keys.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 29–30 and verified REM-07 requirements `REM-07-248` through `REM-07-257`. Section 31 revocation-effect requirements are deferred.

---

# 3. Requirements

---

## REL-COM-090

### Title

Signing-Time Identity Authority Verification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Every Relay Commit **MUST** be verifiable against the Relay Identity authority that was valid when the Commit was signed.

### Rationale

Historical Commit validity depends on authority at acceptance time rather than only the current key set.

### Source

- REM-07-248
- `design-notes/07-commit-and-verification-model.md`, Section 29

### Related Invariants

- CI-01
- CI-02
- CI-06
- CI-08
- CI-10

---

## REL-COM-091

### Title

Historical Identity Authority Reference

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Commit **SHOULD** reference the relevant Identity Document version or provide enough key-validity information to resolve the authority valid at signing time.

### Rationale

The alternatives permit direct document-version binding or equivalent historical authority resolution.

### Source

- REM-07-249
- `design-notes/07-commit-and-verification-model.md`, Section 29

### Related Invariants

- CI-01
- CI-02
- CI-06
- CI-08
- CI-10

---

## REL-COM-092

### Title

Post-Rotation Identity Authority Verification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Identity authority references **MUST** support later Commit verification after signing keys have rotated.

### Rationale

Key rotation must not erase the evidence needed to verify valid earlier history.

### Source

- REM-07-251
- `design-notes/07-commit-and-verification-model.md`, Section 29

### Related Invariants

- CI-01
- CI-08
- CI-10

---

## REL-COM-093

### Title

Revoked Key Historical Validity

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A revoked key **MAY** remain valid evidence for a Commit created during the key's valid authority period.

### Rationale

Revocation ordinarily ends future authority and does not necessarily invalidate correctly authorised earlier Commits.

### Source

- REM-07-252
- `design-notes/07-commit-and-verification-model.md`, Section 30

### Related Invariants

- CI-02
- CI-08
- CI-10

---

## REL-COM-094

### Title

Historical Key-Authority Determination

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Historical key verification **MUST** determine:

1. when the signing key became valid;
2. when the signing key was revoked;
3. whether the Commit falls within the key's authority period; and
4. whether revocation was declared retroactive because of compromise.

### Rationale

Historical authority requires the complete validity interval and any retroactive compromise declaration rather than a present-state key lookup.

### Source

- REM-07-253
- REM-07-254
- REM-07-255
- REM-07-256
- `design-notes/07-commit-and-verification-model.md`, Section 30

### Related Invariants

- CI-02
- CI-06
- CI-08
- CI-10
- AI-10

---

## REL-COM-095

### Title

Current Key Status Is Insufficient

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Relay Protocol **MUST NOT** determine historical Commit authority solely from whether the signing key is currently active.

### Rationale

A current-status-only test would reject valid pre-rotation history or miss a retroactive compromise determination.

### Source

- REM-07-257
- `design-notes/07-commit-and-verification-model.md`, Section 30

### Related Invariants

- CI-02
- CI-08
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-250` remains an illustrative Identity Document hash reference and does not select canonical field names or representation.

---

# 5. Editorial QA

- Covered source: Sections 29–30; `REM-07-248`–`257`.
- Previous endpoint: `REL-COM-089`; current range: `REL-COM-090`–`095`.
- All ten REM entries are represented or explicitly accounted for.
- Signing-time authority and post-rotation verification remain mandatory.
- Identity Document or equivalent key-validity information remains an alternative at `SHOULD`.
- A revoked key's historical validity remains conditional.
- Current key status alone remains prohibited.
- Section 31 is not included.

---

# Editorial Review Notes

Part 17 preserves valid history across key rotation and revocation while allowing retroactive compromise declarations to affect historical authority.
