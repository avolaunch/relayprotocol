# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 60 — Verification and Factual-Truth Boundary

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part limits signature and provenance claims to attributable acceptance and prevents cryptographic provenance from being presented as universal factual truth.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 83 and verified REM-07 requirements `REM-07-554` through `REM-07-556`.

---

# 3. Requirements

---

## REL-COM-290

### Title

Signature Establishes Provenance, Not Factual Truth

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A valid signature on a Relay Record **MUST** be treated as proof that the relevant authority signed or accepted the statement, not as proof that the statement is factually true.

### Rationale

Cryptographic verification establishes attributable provenance but cannot establish the truth of the signed assertion.

### Source

- REM-07-554
- `design-notes/07-commit-and-verification-model.md`, Section 83

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-291

### Title

No Universal-Truth Provenance Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

Relay implementations **MUST NOT** present cryptographic provenance as universal factual truth.

### Rationale

Presenting provenance as truth would overstate the guarantee and could mislead users about disputed or unsupported assertions.

### Source

- REM-07-556
- `design-notes/07-commit-and-verification-model.md`, Section 83

### Related Invariants

- CI-08
- CI-09
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-555` records that factual trust may require external credentials, issuer reputation, supporting evidence, independent verification or dispute records. These are illustrative evidence sources, not selected Relay mechanisms.

---

# 5. Editorial QA

- Covered source: Section 83; `REM-07-554`–`556`.
- Previous endpoint: `REL-COM-289`; current range: `REL-COM-290`–`291`.
- All three REM entries are represented or explicitly accounted for.
- Signature meaning remains limited to provenance or acceptance.
- Universal factual-truth claims remain prohibited.
- External factual-trust evidence remains non-normative.
- No credential, reputation or dispute mechanism is selected.

---

# Editorial Review Notes

Part 60 keeps cryptographic provenance strong and precise without confusing it with factual adjudication.