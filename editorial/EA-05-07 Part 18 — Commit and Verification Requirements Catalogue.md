# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 18 — Key Revocation and Retroactive Compromise

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part distinguishes prospective key revocation from retroactive compromise declarations and protects Repository history from silent rewriting.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 31 and verified REM-07 requirements `REM-07-258` through `REM-07-264`. Commit acceptance requirements begin in Part 19.

---

# 3. Requirements

---

## REL-COM-096

### Title

Prospective Key Revocation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support prospective key revocation.

### Rationale

Prospective revocation ends future signing authority without automatically changing the validity of earlier Commit history.

### Source

- REM-07-258
- `design-notes/07-commit-and-verification-model.md`, Section 31

### Related Invariants

- CI-02
- CI-06
- CI-10

---

## REL-COM-097

### Title

Prospective Revocation Effect

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

After prospective revocation takes effect, the revoked key **MUST** be invalid for future Commits and the revocation **MUST NOT** invalidate Commits that were valid before it took effect.

### Rationale

The rule terminates future authority while preserving correctly authorised history.

### Source

- REM-07-259
- REM-07-260
- `design-notes/07-commit-and-verification-model.md`, Section 31

### Related Invariants

- CI-02
- CI-07
- CI-10

---

## REL-COM-098

### Title

Retroactive Compromise Declaration

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support a Controller declaration that a signing key was compromised retroactively from a specified point.

### Rationale

A Controller needs a transparent mechanism to challenge potentially unauthorised history after discovering earlier compromise.

### Source

- REM-07-261
- `design-notes/07-commit-and-verification-model.md`, Section 31

### Related Invariants

- CI-02
- CI-06
- CI-10

---

## REL-COM-099

### Title

Potentially Unauthorised Post-Compromise Commits

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

A retroactive compromise declaration **MAY** identify Commits after a specified point as potentially unauthorised.

### Rationale

“Potentially” preserves uncertainty until the affected history is resolved through the applicable authority process.

### Source

- REM-07-262
- `design-notes/07-commit-and-verification-model.md`, Section 31

### Related Invariants

- CI-02
- CI-06
- CI-08
- CI-10

---

## REL-COM-100

### Title

Explicit Compromise Resolution Without Silent Rewrite

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

A Repository fork or recovery event created by retroactive compromise **MUST** be resolved explicitly, and retroactive key invalidation **MUST NOT** silently rewrite Relay Repository history.

### Rationale

Compromise handling must expose contested history and its resolution rather than replace the historical record invisibly.

### Source

- REM-07-263
- REM-07-264
- `design-notes/07-commit-and-verification-model.md`, Section 31

### Related Invariants

- CI-02
- CI-07
- CI-08
- CI-10
- AI-01
- AI-10

---

# 4. Editorial QA

- Covered source: Section 31; `REM-07-258`–`264`.
- Previous endpoint: `REL-COM-095`; current range: `REL-COM-096`–`100`.
- All seven REM entries appear in a Source field.
- Prospective and retroactive revocation remain distinct.
- Earlier valid Commits remain valid under prospective revocation.
- Retroactive scope retains “potentially unauthorised”.
- Explicit resolution and no-silent-rewrite requirements remain mandatory.
- Section 32 is not included.

---

# Editorial Review Notes

Part 18 preserves both security response and transparent historical continuity after key compromise.
