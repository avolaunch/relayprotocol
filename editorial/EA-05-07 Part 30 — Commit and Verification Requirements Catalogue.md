# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 30 — Fork Response and Resolution Commit

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines optional containment during unresolved high-risk Forks and the explicit canonical outcome and actions of a Resolution Commit.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 51–52 and verified REM-07 requirements `REM-07-366` through `REM-07-377`. Branch preservation begins in Part 31.

---

# 3. Requirements

---

## REL-COM-154

### Title

High-Risk Unresolved-Fork Controls

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During an unresolved high-risk Fork, a Provider **MAY**:

1. permit read-only access;
2. reject ordinary writes;
3. require Controller review; and
4. isolate suspicious branches.

### Rationale

The controls allow risk containment while canonical authority remains unresolved without requiring one response for every Fork.

### Source

- REM-07-367
- REM-07-368
- REM-07-369
- REM-07-370
- `design-notes/07-commit-and-verification-model.md`, Section 51

### Related Invariants

- CI-02
- CI-07
- CI-08
- CI-11
- AI-01

---

## REL-COM-155

### Title

Resolution Commit Canonical Outcome

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Resolution Commit **MUST** explicitly identify the canonical outcome of a Repository Fork.

### Rationale

Resolution must make the authoritative outcome visible rather than allowing silent or ambiguous branch selection.

### Source

- REM-07-371
- `design-notes/07-commit-and-verification-model.md`, Section 52

### Related Invariants

- CI-02
- CI-06
- CI-07
- CI-08
- AI-01
- AI-02

---

## REL-COM-156

### Title

Resolution Commit Actions

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Resolution Commit **MAY**:

1. select one Fork branch;
2. merge compatible Relay Records from different branches;
3. invalidate unauthorised Commits;
4. restore from a trusted Checkpoint; or
5. rotate compromised keys.

### Rationale

The actions support selection, reconciliation, authority enforcement and recovery without prescribing one universal Fork-resolution algorithm.

### Source

- REM-07-372
- REM-07-373
- REM-07-374
- REM-07-375
- REM-07-376
- `design-notes/07-commit-and-verification-model.md`, Section 52

### Related Invariants

- CI-02
- CI-06
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

# 4. Non-Normative Material Accounting

- `REM-07-366`: illustrative Fork-state labels remain non-canonical and non-exhaustive.
- `REM-07-377`: Resolution Commit JSON remains illustrative and does not select canonical representation.

---

# 5. Editorial QA

- Covered source: Sections 51–52; `REM-07-366`–`377`.
- Previous endpoint: `REL-COM-153`; current range: `REL-COM-154`–`156`.
- All twelve REM entries are represented or explicitly accounted for.
- High-risk controls remain optional.
- The canonical outcome remains explicit and mandatory.
- Resolution actions remain `MAY`.
- No state vocabulary or merge algorithm is selected.
- Section 53 is not included.

---

# Editorial Review Notes

Part 30 contains unresolved-Fork risk while requiring the eventual canonical outcome to be explicit.
