# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 36 — Public and Private Commit-Stream Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves future Commit-stream separation options, records the qualified single-history permission for Relay v0.1 and prevents permanent architectural dependence on public observability of all activity.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 59 and verified REM-07 requirements `REM-07-405` through `REM-07-409`.

---

# 3. Requirements

---

## REL-COM-172

### Title

Future Commit-Stream Separation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A future implementation **MAY** separate each of the following into a distinct Commit stream:

- public Repository Commits;
- private Repository Commits; and
- Identity-authority Commits.

### Rationale

Future deployments may need different disclosure and verification treatments for public, private and high-authority state.

### Source

- REM-07-405
- REM-07-406
- REM-07-407
- `design-notes/07-commit-and-verification-model.md`, Section 59

### Related Invariants

- CI-08
- CI-09
- AI-09
- AI-10

---

## REL-COM-173

### Title

Qualified Single Logical v0.1 History

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1:** Relay v0.1 **MAY** use one logical Repository history only while keeping private Operation contents encrypted.

### Rationale

A single logical history can simplify the initial architecture, but it cannot remove the confidentiality boundary around private Operation contents.

### Source

- REM-07-408
- `design-notes/07-commit-and-verification-model.md`, Section 59

### Related Invariants

- CI-08
- CI-09
- AI-09
- AI-10

---

## REL-COM-174

### Title

No Permanent Universal Public Observability

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay architecture **SHOULD NOT** permanently require all Repository activity to be publicly observable.

### Rationale

The protocol must retain room for private activity and future disclosure controls rather than embedding universal public observability as a permanent constraint.

### Source

- REM-07-409
- `design-notes/07-commit-and-verification-model.md`, Section 59

### Related Invariants

- CI-08
- CI-09
- AI-09
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. The future separation permission does not choose a stream topology, access model or migration mechanism.

---

# 5. Editorial QA

- Covered source: Section 59; `REM-07-405`–`409`.
- Previous endpoint: `REL-COM-171`; current range: `REL-COM-172`–`174`.
- All five REM entries are represented.
- Three same-strength future separation permissions are consolidated without selecting separation for v0.1.
- The single-history permission remains provisional and expressly conditioned on encryption of private Operation contents.
- The public-observability boundary retains `SHOULD NOT`.
- No stream architecture or endpoint design is invented.

---

# Editorial Review Notes

Part 36 permits an initially simple logical history without making universal public observability permanent or exposing private Operation contents.