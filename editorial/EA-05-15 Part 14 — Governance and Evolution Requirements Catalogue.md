# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 14 — Version Semantics and Support

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines version semantics and support requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-15-154–160`.

---

# 3. Requirements

---

## REL-GOV-145

### Title

Major-version contents

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A major version **MAY** include breaking technical changes, major architectural change, a revised conformance baseline or replacement of foundational mechanisms.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-154
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-146

### Title

Major-version migration planning

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A major version **MUST** require explicit migration and compatibility planning.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-155
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-147

### Title

Minor-version contents

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A minor version **MAY** add backward-compatible capabilities, optional profiles, new Schemas, new service descriptors or non-breaking security improvements.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-156
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-148

### Title

Revision contents

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A revision **MAY** include Clarifications, Editorial Changes, non-behavioural improvements and errata.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-157
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-12

---

## REL-GOV-149

### Title

Published version-support status

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** publish active, supported, maintenance, deprecated and security-only versions and end-of-support guidance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-158
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-12

---

## REL-GOV-150

### Title

Multi-version implementation support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During transitions, Providers and Applications **MAY** support several Relay versions.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-159
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-GOV-151

### Title

Declared version support

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Identity Documents and service Manifests **SHOULD** declare supported versions, preferred version and minimum secure version.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-160
- `design-notes/15-governance-and-evolution-model.md`, Sections 66–70

### Related Invariants

- CI-01
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-154–160` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-15-154–160`.
- Numbering: `REL-GOV-145–151`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
