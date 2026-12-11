# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 18 — Certification and Security Response

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines certification and security response requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 86–90 and `REM-15-188–194`.

---

# 3. Requirements

---

## REL-GOV-177

### Title

Test-specification conflict response

**Level:** Conformance

**Normative Keyword:** **MUST** / **SHOULD** / **MUST NOT**

### Statement

Where a test conflicts with the specification, the discrepancy **MUST** be reported, affected certification **SHOULD** be reviewed, the test **MUST NOT** silently redefine the protocol and governance **MUST** clarify or amend the specification.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-188
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-178

### Title

Multiple certification providers

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** recognise multiple independent certification providers.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-189
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-GOV-179

### Title

No mandatory commercial certifier

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Certification **MUST NOT** require purchasing services from one mandatory commercial operator.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-190
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-180

### Title

Conformance mark protection

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Governance **MAY** protect official Relay conformance marks against misleading use.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-191
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-181

### Title

Conformance mark meaning

**Level:** Conformance

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

An official Relay conformance mark **MUST** represent tested profile compliance and **MUST NOT** be treated as general endorsement.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-192
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-182

### Title

Security response process

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Relay governance **SHOULD** maintain a process for receiving vulnerability reports, coordinating affected implementations, assessing severity, preparing advisories, managing embargoes, updating tests, publishing mitigations and supporting cryptographic transitions.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-193
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-183

### Title

Security advisory contents

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A security advisory **SHOULD** identify affected versions and profiles, severity, exploitation conditions, mitigations, upgrade guidance, compatibility implications and disclosure timeline.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-194
- `design-notes/15-governance-and-evolution-model.md`, Sections 86–90

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-188–194` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 86–90; `REM-15-188–194`.
- Numbering: `REL-GOV-177–183`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
