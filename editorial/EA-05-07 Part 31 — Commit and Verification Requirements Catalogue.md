# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 31 — Branch Preservation and Merge Resolution

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates rejected-branch historical evidence from canonical state and defines evidence-preserving and Controller-approved merge resolution.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 53–54 and verified REM-07 requirements `REM-07-378` through `REM-07-386`. Repository pruning is deferred to Part 32.

---

# 3. Requirements

---

## REL-COM-157

### Title

Rejected Branch Historical Evidence

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A rejected Fork branch **MAY** remain available as historical evidence.

### Rationale

Preserving the rejected branch can support audit, dispute and compromise analysis without making it canonical.

### Source

- REM-07-378
- `design-notes/07-commit-and-verification-model.md`, Section 53

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-158

### Title

Rejected Branch Is Not Canonical

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A rejected Fork branch **MUST NOT** continue to be served as canonical Repository state.

### Rationale

Historical availability must remain distinct from authoritative current state.

### Source

- REM-07-379
- `design-notes/07-commit-and-verification-model.md`, Section 53

### Related Invariants

- CI-07
- AI-01
- AI-10

---

## REL-COM-159

### Title

Fork Resolution Evidence Preservation

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A Fork resolution **SHOULD** preserve sufficient information to establish:

1. that the Fork existed;
2. which Commits were affected; and
3. why a branch was rejected or reconciled.

### Rationale

Resolution evidence makes the canonical decision and its impact independently reviewable.

### Source

- REM-07-380
- REM-07-381
- REM-07-382
- `design-notes/07-commit-and-verification-model.md`, Section 53

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-10

---

## REL-COM-160

### Title

Legitimate-Branch Merge Resolution

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Where both Fork branches contain legitimate changes, a Resolution Commit **MAY** create a new state incorporating both branches.

### Rationale

A valid resolution need not discard legitimate independent changes merely because they arose on competing branches.

### Source

- REM-07-383
- `design-notes/07-commit-and-verification-model.md`, Section 54

### Related Invariants

- CI-02
- CI-07
- AI-01
- AI-03

---

## REL-COM-161

### Title

Controller-Approved Preservation of Both Branches

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Controller-approved Resolution Commit **MAY** preserve legitimate changes from both Fork branches.

### Rationale

Controller approval supplies the authority needed to reconcile valid changes into one new canonical state.

### Source

- REM-07-385
- `design-notes/07-commit-and-verification-model.md`, Section 54

### Related Invariants

- CI-02
- CI-06
- CI-07
- AI-01
- AI-03

---

## REL-COM-162

### Title

Explicit Same-Record Conflict Resolution

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Conflicting edits to the same Relay Record **MUST** be resolved through explicit merge or branch selection.

### Rationale

Same-Record conflicts cannot be combined implicitly without risking silent data loss or ambiguous canonical content.

### Source

- REM-07-386
- `design-notes/07-commit-and-verification-model.md`, Section 54

### Related Invariants

- CI-02
- CI-05
- CI-07
- AI-01
- AI-03

---

# 4. Non-Normative Material Accounting

`REM-07-384` remains a non-normative example of compatible changes on different branches and does not define a merge algorithm.

---

# 5. Editorial QA

- Covered source: Sections 53–54; `REM-07-378`–`386`.
- Previous endpoint: `REL-COM-156`; current range: `REL-COM-157`–`162`.
- All nine REM entries are represented or explicitly accounted for.
- Historical evidence remains distinct from canonical service.
- Resolution evidence retains `SHOULD`.
- Controller approval remains explicit.
- Same-Record conflicts require explicit merge or selection.
- Section 55 is not included.

---

# Editorial Review Notes

Part 31 preserves rejected history for audit while ensuring only an explicitly resolved branch or merge becomes canonical.
