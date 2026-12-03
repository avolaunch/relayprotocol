# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 20 — Batch Commits and Resource Limits

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits atomic multi-Operation Commits while preserving bounded resource use and reasonable Provider limits.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 35 and verified REM-07 requirements `REM-07-283` through `REM-07-288`. Section 36 system-generated Commit requirements are deferred.

---

# 3. Requirements

---

## REL-COM-108

### Title

Batch Commit Permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Commit **MAY** contain several Operations.

### Rationale

Multi-Operation Commits support atomic workflows and shared acceptance without requiring every change to use a separate Commit.

### Source

- REM-07-283
- `design-notes/07-commit-and-verification-model.md`, Section 35

### Related Invariants

- CI-07
- AI-02
- AI-03

---

## REL-COM-109

### Title

No Single-Operation-Only Requirement

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** require exactly one Operation per Commit.

### Rationale

A universal single-Operation restriction would prevent source-authorised batching and atomic workflows.

### Source

- REM-07-286
- `design-notes/07-commit-and-verification-model.md`, Section 35

### Related Invariants

- CI-12
- AI-02
- AI-03

---

## REL-COM-110

### Title

No Unbounded Commit Size

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** permit unbounded Commit size.

### Rationale

Unbounded Commits can undermine validation, failure handling, audit review and synchronisation resilience.

### Source

- REM-07-287
- `design-notes/07-commit-and-verification-model.md`, Section 35

### Related Invariants

- CI-12
- AI-03
- AI-06

---

## REL-COM-111

### Title

Reasonable Provider Commit Limits

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

Providers **MAY** define reasonable Commit-size or Operation-count limits.

### Rationale

Provider limits can protect service resources while the reasonableness qualification prevents this permission from becoming arbitrary protocol lock-in.

### Source

- REM-07-288
- `design-notes/07-commit-and-verification-model.md`, Section 35

### Related Invariants

- CI-03
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-07-284`: batching benefits remain illustrative.
- `REM-07-285`: large-Commit trade-offs remain illustrative.

No fixed size or Operation-count limit is invented.

---

# 5. Editorial QA

- Covered source: Section 35; `REM-07-283`–`288`.
- Previous endpoint: `REL-COM-107`; current range: `REL-COM-108`–`111`.
- All six REM entries are represented or explicitly accounted for.
- Batching remains optional.
- Single-Operation-only and unbounded-size designs remain discouraged at `SHOULD NOT`.
- Provider limits remain optional and qualified as reasonable.
- Section 36 is not included.

---

# Editorial Review Notes

Part 20 balances atomic batching with implementation and service-resource safety.
