# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 22 — Governance Replacement and Forks

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines governance replacement and forks requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 106–110 and `REM-15-224–233`.

---

# 3. Requirements

---

## REL-GOV-210

### Title

Replaceable Stewardship Body

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay’s Stewardship Body **MUST** remain replaceable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-224
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-211

### Title

Stewardship-transfer continuity

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A valid stewardship transfer **SHOULD** preserve specification history, reserved namespaces, conformance materials, trademarks where legally possible, security records, the proposal archive and constitutional commitments.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-226
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-212

### Title

Governance-fork possibility

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Because specifications are open, a governance fork **MAY** occur and a forked project **MAY** publish a different protocol direction.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-228
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-213

### Title

Governance-fork differentiation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A governance fork **MUST** use distinguishable versioning, distinguishable governance identity, honest compatibility claims and clear namespace treatment.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-229
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-01
- CI-08
- CI-12

---

## REL-GOV-214

### Title

No deceptive official-continuity impersonation

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A governance fork **MUST NOT** deceptively impersonate official continuity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-230
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-12

---

## REL-GOV-215

### Title

Trademark does not determine technical truth

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Legal trademark alone **SHOULD NOT** determine technical truth after a governance fork.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-232
- `design-notes/15-governance-and-evolution-model.md`, Sections 106–110

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-225`: Replacement-cause examples remains non-normative.
- `REM-15-227`: Transfer-trigger examples remains non-normative.
- `REM-15-231`: Post-fork legitimacy factors remains non-normative.
- `REM-15-233`: Succession model unresolved remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-224–233` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 106–110; `REM-15-224–233`.
- Numbering: `REL-GOV-210–215`.
- Normative entries: 6; non-normative entries: 4.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
