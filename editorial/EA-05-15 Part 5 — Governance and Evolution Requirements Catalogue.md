# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 5 — Stewardship Limits and Governance Bodies

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines stewardship limits and governance bodies requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-15-059–072`.

---

# 3. Requirements

---

## REL-GOV-058

### Title

Stewardship Body limitations

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The Stewardship Body **MUST NOT** own Relay Identities, operate a mandatory global Provider, require all traffic through its infrastructure, approve every third-party Schema, control every Application directory, access private Repositories by default or convert stewardship into commercial platform ownership.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-059
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-04
- CI-01

---

## REL-GOV-059

### Title

Multi-constituency governance

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay governance **SHOULD** include representation from several constituencies.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-060
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-060

### Title

No permanent constituency control

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

No one constituency **SHOULD** permanently control ordinary protocol development.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-062
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-061

### Title

Technical Steering Council scope

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A Technical Steering Council **MAY** oversee specification quality, protocol consistency, version planning, technical proposals, test-suite alignment and implementation feedback.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-063
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-062

### Title

Council conflict disclosure

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Technical Steering Council members **SHOULD** disclose employers, financial interests, Provider affiliations, Application affiliations and relevant conflicts.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-064
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-04
- CI-11

---

## REL-GOV-063

### Title

Constitutional Council review

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A Constitutional Council **MAY** review whether major proposals comply with Relay's foundational guarantees.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-065
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-064

### Title

No API-design responsibility

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Constitutional Council **MUST NOT** be treated as responsible for designing APIs.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-066
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-065

### Title

Constitutional Council evaluation scope

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Constitutional review **MUST** evaluate whether changes weaken continuity, portability, authority, replaceability, openness or role separation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-067
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-GOV-066

### Title

Alternative constitutional-review structures

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Constitutional review **MAY** be performed by a dedicated council or through a formal review stage.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-068
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-067

### Title

Topic-specific Working Groups

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Governance **MAY** establish topic-specific Working Groups.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-069
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-068

### Title

Working Group proposal drafting

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Working Groups **MAY** draft proposals.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-071
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

## REL-GOV-069

### Title

No independent protocol redefinition by Working Group

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Working Group **MUST NOT** independently redefine the official protocol.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-072
- `design-notes/15-governance-and-evolution-model.md`, Sections 21–25

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-061`: Governance constituency examples are non-normative remains non-normative.
- `REM-15-070`: Working Group examples are non-normative remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-059–072` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-15-059–072`.
- Numbering: `REL-GOV-058–069`.
- Normative entries: 12; non-normative entries: 2.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
