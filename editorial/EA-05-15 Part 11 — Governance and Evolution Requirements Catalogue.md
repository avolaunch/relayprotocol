# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 11 — Review Disciplines

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines review disciplines requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-15-129–135`.

---

# 3. Requirements

---

## REL-GOV-124

### Title

Technical review considerations

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Technical review **SHOULD** consider consistency, implementability, interoperability, complexity, performance, failure modes, migration and testability.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-129
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-125

### Title

Security review considerations

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Security review **SHOULD** consider new authority paths, key compromise, replay, downgrade, privacy leakage, denial of service, role confusion and malicious Provider or Application behaviour.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-130
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-04
- CI-11

---

## REL-GOV-126

### Title

Privacy review considerations

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Privacy review **SHOULD** consider new public metadata, graph exposure, cross-role data use, inference risk, retention, AI processing, Resolver leakage and migration copies.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-131
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-GOV-127

### Title

Portability review question

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Every substantive proposal **SHOULD** answer whether it makes any Provider, Application, registry, governance body or infrastructure operator harder to replace.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-132
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-GOV-128

### Title

Dependency justification and mitigation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A proposal that makes an actor or infrastructure harder to replace **MUST** justify the dependency and provide mitigation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-133
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-129

### Title

Accessibility review scope

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Changes affecting authentication, consent, recovery, migration, user interfaces or Identity presentation **SHOULD** receive accessibility review.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-134
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-01
- CI-12

---

## REL-GOV-130

### Title

Inclusive technical sovereignty

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Technical sovereignty that excludes users with disabilities **MUST** be treated as incomplete sovereignty.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-135
- `design-notes/15-governance-and-evolution-model.md`, Sections 51–55

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-129–135` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-15-129–135`.
- Numbering: `REL-GOV-124–130`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
