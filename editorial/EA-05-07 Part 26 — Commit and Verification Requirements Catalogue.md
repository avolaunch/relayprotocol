# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 26 — Witness Privacy and Data Minimisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part protects private Repository activity from automatic public Witness disclosure and requires content-minimised state-existence attestation.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 45 and verified REM-07 requirements `REM-07-343` through `REM-07-345`. Section 46 and later fork requirements are deferred.

---

# 3. Requirements

---

## REL-COM-137

### Title

No Automatic Public Witness Disclosure

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

Private Repository activity **SHOULD NOT** be disclosed automatically to public Witnesses.

### Rationale

Witnessing can strengthen integrity evidence without making private Repository activity publicly observable by default.

### Source

- REM-07-343
- `design-notes/07-commit-and-verification-model.md`, Section 45

### Related Invariants

- CI-06
- CI-11
- AI-07

---

## REL-COM-138

### Title

Content-Minimised State-Existence Attestation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Witnessing of Repository-state existence **MUST NOT** require disclosure of Relay Record contents.

### Rationale

A Witness can attest to cryptographic state evidence without receiving the underlying private content.

### Source

- REM-07-345
- `design-notes/07-commit-and-verification-model.md`, Section 45

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-07

---

# 4. Non-Normative Material Accounting

`REM-07-344` remains a non-normative list of privacy-preserving witnessing approaches. No Repository Head, State Root, Commit Identifier or encrypted-commitment disclosure mechanism is selected.

---

# 5. Editorial QA

- Covered source: Section 45; `REM-07-343`–`345`.
- Previous endpoint: `REL-COM-136`; current range: `REL-COM-137`–`138`.
- All three REM entries are represented or explicitly accounted for.
- Automatic public disclosure retains `SHOULD NOT`.
- Record-content disclosure remains prohibited as a prerequisite.
- No witnessing disclosure mechanism is selected.
- Section 46 is not included.

---

# Editorial Review Notes

Part 26 preserves independent witnessing while applying privacy-by-default and content-minimisation boundaries.
