# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 28 — Provider Equivocation and Fork Definition

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider equivocation and Repository Forks and requires Fork detection and surfacing.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 47–48 and verified REM-07 requirements `REM-07-350` through `REM-07-358`. Canonical-branch ambiguity and detailed detection follow in Part 29.

---

# 3. Requirements

---

## REL-COM-142

### Title

Provider Equivocation Definition

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Provider equivocation **MUST** be understood as serving different claimed canonical Repository histories to different observers.

### Rationale

The definition identifies inconsistent served history rather than relying on a generic Provider-error label.

### Source

- REM-07-350
- `design-notes/07-commit-and-verification-model.md`, Section 47

### Related Invariants

- CI-07
- CI-08
- CI-10
- CI-11
- AI-01
- AI-10

---

## REL-COM-143

### Title

Incompatible Heads as Hidden-Fork Evidence

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

If two served Repository Heads cannot exist in one linear history, a verifier **MAY** treat them as evidence of a hidden Fork.

### Rationale

Incompatible Heads provide an ancestry-based indicator without declaring that every observed difference is automatically a proven malicious act.

### Source

- REM-07-352
- `design-notes/07-commit-and-verification-model.md`, Section 47

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01

---

## REL-COM-144

### Title

Equivocation Exposure Through Witnesses and Cross-Checks

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Witness statements and cross-checks **MAY** expose Provider equivocation.

### Rationale

Comparing independent observations can reveal split views while leaving the detection architecture flexible.

### Source

- REM-07-353
- `design-notes/07-commit-and-verification-model.md`, Section 47

### Related Invariants

- CI-08
- CI-10
- CI-11
- AI-10

---

## REL-COM-145

### Title

Repository Fork Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Fork **MUST** be identified when two distinct Commits claim the same previous Commit.

### Rationale

Sibling successor claims create conflicting candidate continuations of one Repository history point.

### Source

- REM-07-354
- `design-notes/07-commit-and-verification-model.md`, Section 48

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-146

### Title

Mandatory Fork Detection

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay implementation **MUST** detect a Repository Fork.

### Rationale

Conflicting histories cannot be handled safely if they remain technically invisible.

### Source

- REM-07-357
- `design-notes/07-commit-and-verification-model.md`, Section 48

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-06

---

## REL-COM-147

### Title

Mandatory Fork Surfacing

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A Relay implementation **MUST** surface a detected Repository Fork.

### Rationale

Detection without disclosure could still allow silent branch selection or misleading canonical-state claims.

### Source

- REM-07-358
- `design-notes/07-commit-and-verification-model.md`, Section 48

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-10

---

# 4. Non-Normative Material Accounting

- `REM-07-351`: incompatible Heads remain an illustrative equivocation example.
- `REM-07-355`: the sibling-Commit diagram remains illustrative.
- `REM-07-356`: the Fork-cause list remains non-normative and non-exhaustive.

---

# 5. Editorial QA

- Covered source: Sections 47–48; `REM-07-350`–`358`.
- Previous endpoint: `REL-COM-141`; current range: `REL-COM-142`–`147`.
- All nine REM entries are represented or explicitly accounted for.
- Hidden-Fork evidence remains `MAY`.
- Fork detection and surfacing remain separately mandatory.
- No cause or malicious-intent inference is invented.
- Section 49 is not included.

---

# Editorial Review Notes

Part 28 makes split histories detectable and visible without overclaiming the cause of every Fork.
