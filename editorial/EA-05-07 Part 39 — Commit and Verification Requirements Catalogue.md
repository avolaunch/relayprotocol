# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 39 — Independent Verification Tooling

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part establishes support for verification tooling independent of the Repository Provider and connects its output to demonstrable portability.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 62 and verified REM-07 requirements `REM-07-427` through `REM-07-430`.

---

# 3. Requirements

---

## REL-COM-186

### Title

Independent Repository-Verification Tool Support

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** support an independent Repository-verification tool.

### Rationale

Independent tooling reduces reliance on Provider assertions and makes verification results reproducible outside the serving implementation.

### Source

- REM-07-427
- `design-notes/07-commit-and-verification-model.md`, Section 62

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-187

### Title

Verifier Operational Independence

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An independent verification tool **MUST NOT** be operated by the Provider of the Repository being verified.

### Rationale

Operational separation is necessary for the tool to provide evidence independent of the party whose Repository implementation and claims are under examination.

### Source

- REM-07-428
- `design-notes/07-commit-and-verification-model.md`, Section 62

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-10

---

## REL-COM-188

### Title

Portability Assessment Evidence

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

An independent verification tool **SHOULD** provide evidence usable to assess Relay portability.

### Rationale

Portability is stronger when a separate verifier can evaluate the exported Repository rather than relying only on a successful transfer claim.

### Source

- REM-07-430
- `design-notes/07-commit-and-verification-model.md`, Section 62

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

`REM-07-429` illustrates reporting Repository identity, Commit history, current Head, content counts, signature failures, missing Commits, unknown Schemas and detected Forks. It does not define a mandatory report schema or exhaustive field set.

---

# 5. Editorial QA

- Covered source: Section 62; `REM-07-427`–`430`.
- Previous endpoint: `REL-COM-185`; current range: `REL-COM-186`–`188`.
- All four REM entries are represented or explicitly accounted for.
- Tool support and portability evidence retain `SHOULD`.
- Provider operation of a purportedly independent verifier remains prohibited.
- Example report contents remain non-normative.
- No verifier implementation, output schema or certification authority is selected.

---

# Editorial Review Notes

Part 39 distinguishes independently operated verification from Provider self-attestation and keeps report shape open.