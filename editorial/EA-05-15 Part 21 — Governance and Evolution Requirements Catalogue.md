# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 21 — Implementation Licensing and Governance Transparency

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines implementation licensing and governance transparency requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 101–105 and `REM-15-215–223`.

---

# 3. Requirements

---

## REL-GOV-202

### Title

No uniform implementation licence

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require every implementation to use one software licence.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-215
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-12

---

## REL-GOV-203

### Title

Compliance-claim interoperability and conformance

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Protocol interoperability and conformance **MUST** remain mandatory for compliance claims.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-217
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-204

### Title

Public governance records

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** publish proposals, meeting minutes, decisions, votes, objections, conflicts, test changes, specification history and security advisories after appropriate disclosure.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-218
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-205

### Title

Permitted private-session purposes

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Private discussion **MAY** be used when necessary for active vulnerabilities, personnel matters, legal privilege or sensitive negotiations.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-219
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-12

---

## REL-GOV-206

### Title

Limited confidentiality

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The scope and duration of governance confidentiality **SHOULD** be limited.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-220
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-12

---

## REL-GOV-207

### Title

Substantive decision rationale

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Every substantive accepted or rejected proposal **SHOULD** include a rationale explaining the problem, decision, alternatives, major objections, expected effects and review requirements.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-221
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-12

---

## REL-GOV-208

### Title

Governance-record preservation

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Governance records **SHOULD** be preserved through public repositories, signed releases, independent mirrors, institutional archives or content-addressed copies.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-222
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-12

---

## REL-GOV-209

### Title

No single-site specification-history dependency

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Specification history **SHOULD NOT** depend on one website remaining online.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-223
- `design-notes/15-governance-and-evolution-model.md`, Sections 101–105

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-216`: Implementation-licence examples remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-215–223` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 101–105; `REM-15-215–223`.
- Numbering: `REL-GOV-202–209`.
- Normative entries: 8; non-normative entries: 1.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
