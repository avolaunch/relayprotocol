# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 51 — Repository-Local Authority and Consensus Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part keeps ordinary Repository history under Repository-specific authority, rejects global consensus for every event and limits any consensus need to narrow authority and continuity questions.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 74 and verified REM-07 requirements `REM-07-499` through `REM-07-502`.

---

# 3. Requirements

---

## REL-COM-246

### Title

Repository-Specific History Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Repository history **MUST** remain controlled according to the authority applicable to that individual Repository rather than by global transaction consensus.

### Rationale

Relay models independently controlled histories, not one globally ordered transaction system.

### Source

- REM-07-499
- `design-notes/07-commit-and-verification-model.md`, Section 74

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-10

---

## REL-COM-247

### Title

No Global Consensus for Ordinary Repository Events

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require global network consensus for every post, update or private Relay Record.

### Rationale

Ordinary Repository events do not require worldwide agreement and may include private state unsuitable for global publication.

### Source

- REM-07-500
- `design-notes/07-commit-and-verification-model.md`, Section 74

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-09

---

## REL-COM-248

### Title

Narrow Consensus Scope

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Any consensus requirement in this model **MUST** be limited to authority or continuity questions such as:

- which Identity authority is valid;
- which Repository Head the controller recognises; or
- whether a migration cutover occurred.

### Rationale

Only questions that determine legitimate authority or continuity need shared resolution in this model.

### Source

- REM-07-501
- `design-notes/07-commit-and-verification-model.md`, Section 74

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-249

### Title

Signed Authority as Consensus Alternative

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** resolve scoped Identity-authority, Repository-Head and migration-cutover questions through signed Identity authority instead of global network consensus.

### Rationale

Signed authority can provide attributable resolution for the narrow questions that affect Repository legitimacy and continuity.

### Source

- REM-07-502
- `design-notes/07-commit-and-verification-model.md`, Section 74

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

The examples under the narrow-consensus requirement illustrate its permitted scope; they do not introduce a global consensus mechanism or an exhaustive authority-resolution protocol.

---

# 5. Editorial QA

- Covered source: Section 74; `REM-07-499`–`502`.
- Previous endpoint: `REL-COM-245`; current range: `REL-COM-246`–`249`.
- All four REM entries are represented.
- Repository-specific authority remains mandatory.
- Global consensus for ordinary events remains prohibited.
- Any consensus need remains limited to authority or continuity.
- Signed Identity authority remains a permitted alternative, not a mandatory mechanism.
- No consensus protocol or network is invented.

---

# Editorial Review Notes

Part 51 makes global consensus unnecessary for ordinary Relay activity while retaining a narrow path for resolving authority and continuity.