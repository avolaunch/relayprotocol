# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 29 — Valid-Looking Forks and Detection

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines canonical ambiguity when both Fork branches appear cryptographically valid and specifies the detailed ancestry test and Provider disclosure behaviour.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 49–50 and verified REM-07 requirements `REM-07-359` through `REM-07-365`. Section 51 Fork-state requirements are deferred.

---

# 3. Requirements

---

## REL-COM-148

### Title

Cryptographically Valid Fork Branches

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Both branches of a Repository Fork **MAY** contain cryptographically valid signatures.

### Rationale

Signature validity can establish authority over each signed representation without resolving which competing history is canonical.

### Source

- REM-07-359
- `design-notes/07-commit-and-verification-model.md`, Section 49

### Related Invariants

- CI-06
- CI-07
- CI-08
- CI-10
- AI-01

---

## REL-COM-149

### Title

Cryptographic Validity Alone Cannot Select Branch

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** select a canonical Fork branch solely because that branch is cryptographically valid.

### Rationale

Canonical selection can require authority and lifecycle evidence beyond signature validity.

### Source

- REM-07-360
- `design-notes/07-commit-and-verification-model.md`, Section 49

### Related Invariants

- CI-02
- CI-06
- CI-07
- CI-08
- AI-01
- AI-10

---

## REL-COM-150

### Title

Contextual Fork Resolution

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Fork resolution **MAY** depend on applicable authority and lifecycle context beyond cryptographic validity.

### Rationale

The permission preserves the relevance of migration, revocation, activation, Controller and recovery context without selecting a universal resolution policy.

### Source

- REM-07-361
- `design-notes/07-commit-and-verification-model.md`, Section 49

### Related Invariants

- CI-02
- CI-03
- CI-06
- CI-07
- AI-01
- AI-04

---

## REL-COM-151

### Title

Detailed Fork Detection Test

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A verifier **MUST** detect a Fork when two distinct Commits in the same Repository reference the same previous Commit and neither Commit descends from the other.

### Rationale

Repository identity, shared predecessor and non-descendance together define the conflicting-history condition precisely.

### Source

- REM-07-363
- `design-notes/07-commit-and-verification-model.md`, Section 50

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-152

### Title

Provider Fork-Status Disclosure

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Providers **SHOULD** expose detected Repository Fork status.

### Rationale

Status disclosure lets Controllers, Applications and verifiers respond to canonical ambiguity.

### Source

- REM-07-364
- `design-notes/07-commit-and-verification-model.md`, Section 50

### Related Invariants

- CI-07
- CI-08
- CI-10
- CI-11
- AI-10

---

## REL-COM-153

### Title

No Silent Fork-Branch Selection

**Level:** Compliance

**Normative Keyword:** **SHOULD NOT**

### Statement

Providers **SHOULD NOT** silently select one Fork branch without exposing the Fork.

### Rationale

Silent selection would conceal canonical ambiguity and could enable equivocation or loss of valid changes.

### Source

- REM-07-365
- `design-notes/07-commit-and-verification-model.md`, Section 50

### Related Invariants

- CI-07
- CI-08
- CI-10
- CI-11
- AI-01
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-362` remains a non-normative, non-exhaustive list of possible Fork-resolution factors. No authority rule is selected here.

---

# 5. Editorial QA

- Covered source: Sections 49–50; `REM-07-359`–`365`.
- Previous endpoint: `REL-COM-147`; current range: `REL-COM-148`–`153`.
- All seven REM entries are represented or explicitly accounted for.
- Signature validity does not become canonical selection.
- Contextual resolution remains `MAY` and unresolved.
- The detailed detection test retains all three conditions.
- Provider disclosure remains `SHOULD`; silent selection remains `SHOULD NOT`.
- Section 51 is not included.

---

# Editorial Review Notes

Part 29 preserves canonical ambiguity until an applicable authority process resolves a valid-looking Fork.
