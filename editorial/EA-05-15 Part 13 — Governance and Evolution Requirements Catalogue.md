# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 13 — Independent Implementation and Public Review

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines independent implementation and public review requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-15-144–153`.

---

# 3. Requirements

---

## REL-GOV-137

### Title

Implementation evidence for major additions

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Major technical additions **SHOULD** normally require at least two independent implementations or one implementation and one independent prototype, interoperability testing and draft conformance tests.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-144
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-138

### Title

Independent implementation definition

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Two implementations **MUST** be treated as independent only when they are not merely deployments of the same codebase, controlled by one organisation, dependent on one hidden proprietary service or sharing the same unreviewed internal library for the tested feature.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-145
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-139

### Title

Honest diversity assessment

**Level:** Architectural

**Normative Keyword:** **MUST NOT** / **SHOULD**

### Statement

Shared open libraries **MUST NOT** automatically eliminate independence, but implementation diversity **SHOULD** be assessed honestly.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-146
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

## REL-GOV-140

### Title

Public proposal review period

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Substantive proposals **SHOULD** remain publicly reviewable for a defined minimum period.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-147
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

## REL-GOV-141

### Title

Category-specific review period

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A public review period **MAY** vary by change category.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-148
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

## REL-GOV-142

### Title

Emergency restricted review and later transparency

**Level:** Operational

**Normative Keyword:** **MAY** / **MUST**

### Statement

A Security Emergency **MAY** initially use restricted review but **MUST** receive later transparent review.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-149
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

## REL-GOV-143

### Title

Published objection record

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Serious unresolved objections **SHOULD** be published with the final decision to preserve minority reasoning, future reconsideration, implementation warnings and institutional accountability.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-150
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

## REL-GOV-144

### Title

Protocol-version components

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Official Relay versions **SHOULD** identify a major version, minor version and revision or errata level.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-151
- `design-notes/15-governance-and-evolution-model.md`, Sections 61–65

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-152`: Version example is non-normative remains non-normative.
- `REM-15-153`: Versioning scheme remains unresolved remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-144–153` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-15-144–153`.
- Numbering: `REL-GOV-137–144`.
- Normative entries: 8; non-normative entries: 2.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
