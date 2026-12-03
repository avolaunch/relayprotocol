# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 6 — Commit Identifier and Signed-Field Sensitivity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Commit Identifier derivation, signed-field sensitivity and permitted signature handling within the eventual canonical format.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 11 and verified REM-07 requirements `REM-07-111` through `REM-07-121`. Section 12 canonical-serialisation rules are deferred.

---

# 3. Requirements

---

## REL-COM-024

### Title

Deterministic Commit Identifier Derivation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Commit Identifier **SHOULD** be derived from a deterministic cryptographic hash of the Commit's canonical representation.

### Rationale

Deterministic derivation allows independent parties to reproduce the identifier from the same canonical Commit while retaining the source's recommended rather than mandatory strength.

### Source

- REM-07-111
- `design-notes/07-commit-and-verification-model.md`, Section 11

### Related Invariants

- CI-08
- CI-10
- AI-02

---

## REL-COM-025

### Title

Signed-Field Identifier Sensitivity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If any signed Commit field changes, the Commit Identifier **MUST** change, including a change to:

1. the Operation list;
2. the previous-Commit reference;
3. the Repository Identifier;
4. the resulting Repository State Root;
5. authorisation data;
6. the signed timestamp; or
7. the protocol version.

### Rationale

Identifier sensitivity binds the Commit's cryptographic identity to its accepted changes, ancestry, Repository, resulting state, authority, time metadata and protocol interpretation.

### Source

- REM-07-113
- REM-07-114
- REM-07-115
- REM-07-116
- REM-07-117
- REM-07-118
- REM-07-119
- REM-07-120
- `design-notes/07-commit-and-verification-model.md`, Section 11

### Related Invariants

- CI-05
- CI-06
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-026

### Title

Canonical Signature-Handling Rule

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The chosen canonical format **MAY** exclude the signature itself from the hashed signing payload or define another explicit signature-handling rule.

### Rationale

The model permits different circularity-safe signature treatments but requires the eventual format to make the treatment explicit rather than leaving implementations to hash different representations.

### Source

- REM-07-121
- `design-notes/07-commit-and-verification-model.md`, Section 11

### Related Invariants

- CI-06
- CI-08
- CI-10
- AI-02

---

# 4. Non-Normative Material Accounting

## REM-07-112 — Illustrative Commit Identifier

The `sha256:4be1...` form remains non-normative and does not mandate SHA-256 or a textual digest syntax.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-024 | REM-07-111 | Identifier derivation retained at `SHOULD` |
| REL-COM-025 | REM-07-113–120 | General sensitivity rule and seven listed signed-field cases consolidated |
| REL-COM-026 | REM-07-121 | Both permitted signature-handling approaches retained without selection |

All eleven REM entries are represented or explicitly accounted for.

---

# 6. Editorial QA

- Covered source: Section 11; `REM-07-111`–`121`.
- Previous endpoint: `REL-COM-023`; current range: `REL-COM-024`–`026`.
- Identifier derivation remains `SHOULD`; sensitivity remains `MUST`; signature handling remains `MAY`.
- The example digest remains non-normative.
- No Section 12 encoding rule is imported.

---

# Editorial Review Notes

Part 6 binds Commit identity to the signed representation without prematurely selecting the canonical encoding or signature layout.
