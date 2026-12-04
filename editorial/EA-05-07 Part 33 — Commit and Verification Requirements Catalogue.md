# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 33 — Verification-Retention Disclosure and Claim Accuracy

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part makes a Repository's verification-retention posture discoverable and prevents claims of full historical verification where the evidence required to support them has been discarded.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 56 and verified REM-07 requirements `REM-07-391` through `REM-07-393`.

---

# 3. Requirements

---

## REL-COM-166

### Title

Verification-Retention Mode Disclosure

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Repository **SHOULD** disclose its verification-retention mode.

### Rationale

Verifiers need an accurate statement of retained evidence to understand which historical and current-state verification claims the Repository can support.

### Source

- REM-07-391
- `design-notes/07-commit-and-verification-model.md`, Section 56

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-167

### Title

No Unsupported Full-History Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** claim full historical verification when data required for that verification has been discarded.

### Rationale

Verification claims must remain bounded by the evidence actually retained rather than overstating a pruned Repository's capabilities.

### Source

- REM-07-393
- `design-notes/07-commit-and-verification-model.md`, Section 56

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-392` gives full, checkpointed, metadata-only and limited history as illustrative retention labels. These examples do not establish a closed canonical enumeration.

---

# 5. Editorial QA

- Covered source: Section 56; `REM-07-391`–`393`.
- Previous endpoint: `REL-COM-165`; current range: `REL-COM-166`–`167`.
- All three REM entries are represented or explicitly accounted for.
- Disclosure remains `SHOULD`; the prohibition on unsupported full-history claims remains `MUST NOT`.
- Retention-mode examples remain non-normative and non-exhaustive.
- No retention vocabulary or verification model is newly selected.

---

# Editorial Review Notes

Part 33 couples transparent retention disclosure with a strict boundary on claims, without converting illustrative retention labels into protocol vocabulary.