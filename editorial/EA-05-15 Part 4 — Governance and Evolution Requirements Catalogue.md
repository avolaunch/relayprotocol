# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 4 — Control, Security and Replaceable Stewardship

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines control, security and replaceable stewardship requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 16–20 and `REM-15-048–058`.

---

# 3. Requirements

---

## REL-GOV-047

### Title

No impractical theoretical ownership

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** preserve theoretical ownership while making ordinary use impractical.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-048
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-01
- CI-12

---

## REL-GOV-048

### Title

Governance usability considerations

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** consider recovery, onboarding, Permissions, migration, comprehensibility and accessibility.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-049
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-049

### Title

Expert-only control failure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A system that only experts can control **MUST** be treated as having failed part of Relay's purpose.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-050
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-12

---

## REL-GOV-050

### Title

Security without captivity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Security improvements **MUST NOT** make Providers permanently indispensable, user-held recovery impossible, independent verification inaccessible or migration dependent on one vendor.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-051
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-051

### Title

Joint security and replaceability design

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Strong security and replaceability **MUST** be designed together.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-052
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-052

### Title

Governance self-application

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay governance **MUST** apply Relay's own principles to itself.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-053
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-12

---

## REL-GOV-053

### Title

Replaceable governance body

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The governance body **MUST** remain capable of replacement or reorganisation without destroying the protocol, core namespace or specification history.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-054
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-054

### Title

Independent stewardship

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** be stewarded by an independent organisation or process.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-055
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-055

### Title

Possible mature governance structures

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A mature governance structure **MAY** take the form of a non-profit foundation, standards consortium, public technical organisation, federated governance body or multi-stakeholder institution.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-056
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-056

### Title

No structural identity with dominant Provider

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

The Stewardship Body **SHOULD NOT** be structurally identical to one dominant commercial Relay Provider.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-057
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-01
- CI-12

---

## REL-GOV-057

### Title

Stewardship responsibilities

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

The Stewardship Body **MAY** publish official specifications, maintain constitutional principles, coordinate protocol versions, maintain reserved namespaces, publish core Schemas, govern conformance profiles, maintain test suites, coordinate security disclosures, archive specification history, facilitate public technical discussion and recognise independent certification bodies.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-058
- `design-notes/15-governance-and-evolution-model.md`, Sections 16–20

### Related Invariants

- CI-03
- CI-08
- CI-11

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-048–058` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-15-048–058`.
- Numbering: `REL-GOV-047–057`.
- Normative entries: 11; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
