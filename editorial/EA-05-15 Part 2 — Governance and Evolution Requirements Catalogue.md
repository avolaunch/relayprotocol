# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 2 — Technical Choice and Constitutional Change

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines technical choice and constitutional change requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 6–10 and `REM-15-025–036`.

---

# 3. Requirements

---

## REL-GOV-025

### Title

Evolvable non-constitutional technical choices

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Hash and signature algorithms, serialisation, compression, transport protocols, database architecture, Event-delivery mechanisms, Schema language, identifier encoding, storage systems and synchronisation optimisations **MAY** evolve.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-025
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-026

### Title

Technical change continuity constraint

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Changes to non-constitutional technical systems **MUST** preserve constitutional continuity.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-026
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-12

---

## REL-GOV-027

### Title

Constitutional Regression definition

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A proposal **MUST** be treated as a Constitutional Regression when it would materially weaken Controller authority, portability, migration, Application replaceability, Provider replaceability, Permission boundaries, independent verification, durable Record identity or open implementation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-027
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-04
- CI-01

---

## REL-GOV-028

### Title

No ordinary acceptance of Constitutional Regression

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Constitutional Regression **MUST NOT** be accepted through ordinary protocol evolution.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-029
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-12

---

## REL-GOV-029

### Title

Extraordinary amendment mechanism

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** require a mechanism for correcting or redefining a constitutional rule under extraordinary circumstances.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-030
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-12

---

## REL-GOV-030

### Title

Constitutional amendment safeguards

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A constitutional amendment **SHOULD** require clearly identified necessity, public rationale, documented alternatives, compatibility analysis, user-impact analysis, an extended review period, an extraordinary approval threshold, implementation diversity, a migration path and explicit acknowledgement of affected constitutional guarantees.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-031
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-031

### Title

Prohibited purpose-negating changes

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A change **MAY** remain prohibited even with broad support where it would negate Relay's purpose.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-032
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-12

---

## REL-GOV-032

### Title

Persistent Controller principle

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

People and other valid Controllers **MUST** be treated as the persistent entities of Relay.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-033
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-12

---

## REL-GOV-033

### Title

Replaceable participant principle

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Providers and Applications **MUST** be treated as replaceable participants.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-034
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-GOV-034

### Title

Application experience competition

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** differentiate through design, workflow, algorithms, features, community and performance.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-035
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-12

---

## REL-GOV-035

### Title

No Application competition through capture

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** compete by capturing Identity or canonical data.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-036
- `design-notes/15-governance-and-evolution-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-01
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-028`: Constitutional Regression examples are non-normative remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-025–036` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 6–10; `REM-15-025–036`.
- Numbering: `REL-GOV-025–035`.
- Normative entries: 11; non-normative entries: 1.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
