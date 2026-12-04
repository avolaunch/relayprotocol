# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 32 — Repository Pruning and Verification Preservation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits operational pruning only where the declared verification capability survives and excludes an indefinite hot-storage mandate from Relay v0.1.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 55 and verified REM-07 requirements `REM-07-387` through `REM-07-390`. Section 56 pruning-declaration requirements are deferred.

---

# 3. Requirements

---

## REL-COM-163

### Title

Repository Pruning Permission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Providers **MAY** prune old operational Repository data subject to preservation of the verification capability required by the declared verification model.

### Rationale

Storage optimisation is permitted only when it does not silently remove the verification guarantees the Repository claims to provide.

### Source

- REM-07-387
- `design-notes/07-commit-and-verification-model.md`, Section 55

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-164

### Title

Pruning Preserves Declared Current-State Verification

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Repository pruning **MUST NOT** destroy the ability to verify current state to the extent required by the declared verification model.

### Rationale

A Provider cannot claim a verification model while deleting the evidence needed to satisfy it.

### Source

- REM-07-388
- `design-notes/07-commit-and-verification-model.md`, Section 55

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-165

### Title

No Indefinite Hot-Storage Mandate

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay v0.1 **SHOULD NOT** require indefinite hot storage of every prior Relay Record body.

### Rationale

Historical verification can use preserved integrity evidence and archival mechanisms without requiring every old body to remain continuously hot.

### Source

- REM-07-390
- `design-notes/07-commit-and-verification-model.md`, Section 55

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-07-389` remains a non-normative list of possible pruning and archival approaches. No retention, Checkpoint or independent-archive architecture is selected.

---

# 5. Editorial QA

- Covered source: Section 55; `REM-07-387`–`390`.
- Previous endpoint: `REL-COM-162`; current range: `REL-COM-163`–`165`.
- All four REM entries are represented or explicitly accounted for.
- Pruning remains conditional on verification preservation.
- The declared-verification-model qualification remains explicit.
- Indefinite hot storage remains outside the v0.1 recommendation.
- No archival architecture is invented.
- Section 56 is not included.

---

# Editorial Review Notes

Part 32 permits storage efficiency without allowing pruning to invalidate the Repository's declared verification guarantees.
