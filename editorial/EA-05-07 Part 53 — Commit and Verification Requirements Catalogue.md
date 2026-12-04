# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 53 — Local-First Commit Compatibility

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits future local Commit creation without requiring local-first operation in Relay v0.1, while preserving forward compatibility in the v0.1 Commit format.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 76 and verified REM-07 requirements `REM-07-512` through `REM-07-516`.

---

# 3. Requirements

---

## REL-COM-253

### Title

Future Local Commit Creation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A future Relay client **MAY** create Relay Commits locally before synchronising them with a Provider.

### Rationale

The architecture may support offline and user-controlled creation without imposing that capability on the initial version.

### Source

- REM-07-512
- `design-notes/07-commit-and-verification-model.md`, Section 76

### Related Invariants

- CI-08
- CI-09
- CI-11

---

## REL-COM-254

### Title

No Required Local-First Operation in v0.1

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay v0.1 **SHOULD NOT** require local-first operation.

### Rationale

The initial protocol can remain implementable without solving every local conflict, key-storage and multi-device synchronisation concern.

### Source

- REM-07-515
- `design-notes/07-commit-and-verification-model.md`, Section 76

### Related Invariants

- CI-08
- CI-09
- CI-11

---

## REL-COM-255

### Title

v0.1 Commit Format Local-First Compatibility

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

The Relay v0.1 Commit format **SHOULD NOT** prevent future local-first operation.

### Rationale

Avoiding a format-level barrier preserves an evolutionary path to offline and direct user-signed Commit creation.

### Source

- REM-07-516
- `design-notes/07-commit-and-verification-model.md`, Section 76

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-07-513` records possible benefits: offline use, direct user signing, reduced Provider authority and local backup.
- `REM-07-514` records challenges: conflict handling, key storage, multi-device synchronisation and stale Repository Heads.

Both lists remain non-normative design analysis.

---

# 5. Editorial QA

- Covered source: Section 76; `REM-07-512`–`516`.
- Previous endpoint: `REL-COM-252`; current range: `REL-COM-253`–`255`.
- All five REM entries are represented or explicitly accounted for.
- Local creation remains a future `MAY`.
- v0.1 local-first operation remains not required.
- Format forward compatibility remains `SHOULD NOT prevent`.
- Benefits and challenges remain non-normative.
- No synchronisation or conflict algorithm is selected.

---

# Editorial Review Notes

Part 53 keeps Relay v0.1 implementable while protecting the future local-first design path.