# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 23 — Continuity Custodians, Appeals and Disputes

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines continuity custodians, appeals and disputes requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 111–115 and `REM-15-234–243`.

---

# 3. Requirements

---

## REL-GOV-216

### Title

Emergency continuity custodians

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Governance **MAY** designate independent custodians capable of preserving specifications, keys, namespace records, test suites and archives if the Stewardship Body becomes unavailable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-234
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-217

### Title

No ordinary control from preservation

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Custodians **MUST NOT** gain ordinary protocol control merely through preservation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-235
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-12

---

## REL-GOV-218

### Title

Technical-appeal scope

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A contributor or implementation **MAY** appeal proposal rejection, a certification result, a namespace decision, a conformance interpretation or a procedural failure.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-236
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-219

### Title

Documented and time-bound appeals

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

The technical-appeal process **SHOULD** be documented and time-bound.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-237
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-12

---

## REL-GOV-220

### Title

Independent constitutional appeal

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A proposal alleged to violate constitutional principles **MAY** receive independent review.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-238
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-12

---

## REL-GOV-221

### Title

Constitutional-review focus

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Constitutional review **SHOULD** focus on continuity and authority rather than commercial preference.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-239
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-222

### Title

Certification disputes do not affect user authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Certification disputes **MUST NOT** affect hosted users’ identities or repository ownership.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-241
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-01
- CI-11
- CI-12

---

## REL-GOV-223

### Title

Technical and legal naming distinction

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** distinguish technical namespace authority from broader legal naming rights.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-243
- `design-notes/15-governance-and-evolution-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-240`: Certification-dispute examples remains non-normative.
- `REM-15-242`: Namespace-dispute examples remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-234–243` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 111–115; `REM-15-234–243`.
- Numbering: `REL-GOV-216–223`.
- Normative entries: 8; non-normative entries: 2.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
