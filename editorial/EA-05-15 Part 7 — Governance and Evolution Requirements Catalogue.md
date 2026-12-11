# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 7 — Conformance Authority, Precedent and Proposal Foundations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines conformance authority, precedent and proposal foundations requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-15-086–097`.

---

# 3. Requirements

---

## REL-GOV-083

### Title

Conformance suite operationalises specification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The conformance suite **MUST** operationalise the specification.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-086
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-084

### Title

No absent normative behaviour from suite

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

The conformance suite **MUST NOT** introduce material normative behaviour absent from the published specification.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-087
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-085

### Title

Normative test traceability

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Every normative test **SHOULD** reference the requirement it tests.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-088
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-086

### Title

Implementation precedent may inform proposals

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Past implementation behaviour **MAY** inform proposals.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-089
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-12

---

## REL-GOV-087

### Title

No protocol law from long use

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Past implementation behaviour **MUST NOT** become permanent protocol law merely through long use.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-090
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-12

---

## REL-GOV-088

### Title

Responses to specification divergence

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Where widespread behaviour diverges from the specification, governance **MAY** update implementations, clarify the specification, formalise a compatible extension, define a migration path or deprecate the behaviour.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-091
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-089

### Title

RIP process for substantive change

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Substantive changes **SHOULD** be introduced through a Relay Improvement Proposal.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-092
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-12

---

## REL-GOV-090

### Title

RIP proposal scope

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A Relay Improvement Proposal **MAY** propose a protocol feature, core Schema, conformance profile, governance change, security improvement, deprecation, clarification or interoperability profile.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-093
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-091

### Title

Proposal contents

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A proposal **SHOULD** include title, authors, status, change category, affected protocol sections, problem statement, proposed behaviour, rationale, alternatives, compatibility impact, migration plan, security, privacy and accessibility impacts, implementation experience, conformance implications and constitutional assessment.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-095
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-092

### Title

Proposal states

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A proposal **MAY** move through Draft, Under Discussion, Experimental, Candidate, Accepted, Rejected, Deferred, Withdrawn, Superseded, Final and Deprecated states.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-096
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-12

---

## REL-GOV-093

### Title

Refinable proposal-state model

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The exact proposal-state model **MAY** be refined.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-097
- `design-notes/15-governance-and-evolution-model.md`, Sections 31–35

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-094`: RIP acronym provisional note remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-086–097` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-15-086–097`.
- Numbering: `REL-GOV-083–093`.
- Normative entries: 11; non-normative entries: 1.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
