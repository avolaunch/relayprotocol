# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 8 — Proposal Lifecycle States

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines proposal lifecycle states requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-15-098–106`.

---

# 3. Requirements

---

## REL-GOV-094

### Title

Draft proposal definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Draft **MUST** be treated as incomplete and open to substantial change.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-098
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-12

---

## REL-GOV-095

### Title

No normative effect from Draft

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Draft **MUST NOT** have normative effect.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-099
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-12

---

## REL-GOV-096

### Title

Experimental implementation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Experimental proposal **MAY** be implemented for learning without becoming part of core Relay compliance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-100
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-12

---

## REL-GOV-097

### Title

Experimental feature constraints

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Experimental features **MUST** be namespaced, optional, non-destructive, clearly identified and unable to weaken existing compliant behaviour.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-101
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-098

### Title

Candidate proposal definition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Candidate proposal **MUST** be treated as technically mature enough for implementation trials, interoperability testing, security review and conformance-draft preparation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-102
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-099

### Title

Candidate remains non-final

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Candidate proposal **MUST** remain non-final.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-103
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-12

---

## REL-GOV-100

### Title

Accepted proposal definition

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Accepted proposal **MUST** have completed the required review and approval process.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-104
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-12

---

## REL-GOV-101

### Title

Accepted proposal integration boundary

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Accepted proposal **MAY** still require integration into a versioned specification before becoming normative.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-105
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-102

### Title

Final proposal definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Final proposal **MUST** have been incorporated into an official Relay specification, profile or governance document.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-106
- `design-notes/15-governance-and-evolution-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-098–106` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-15-098–106`.
- Numbering: `REL-GOV-094–102`.
- Normative entries: 9; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
