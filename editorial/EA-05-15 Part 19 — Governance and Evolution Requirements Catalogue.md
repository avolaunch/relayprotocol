# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 19 — Disclosure, Emergency Change and Conflicts

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines disclosure, emergency change and conflicts requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-15-195–203`.

---

# 3. Requirements

---

## REL-GOV-184

### Title

Temporary security confidentiality

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Temporary confidentiality **MAY** be used while patches are prepared, Providers are notified, active exploitation is assessed or users are protected.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-195
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-12

---

## REL-GOV-185

### Title

Limited accountable confidentiality

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Security confidentiality **MUST** remain limited and accountable.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-196
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-12

---

## REL-GOV-186

### Title

Emergency specification actions

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

An emergency specification update **MAY** temporarily disable an unsafe feature, raise minimum versions, deprecate a key algorithm, require additional verification or alter conformance status.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-197
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-187

### Title

Ordinary review after emergency

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Emergency specification changes **MUST** later receive ordinary review.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-198
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-188

### Title

Planned cryptographic transition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Governance **MUST** support planned transition when a hash or signature system weakens, canonical encoding becomes unsafe or key sizes become inadequate.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-199
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-12

---

## REL-GOV-189

### Title

Cryptographic-transition continuity

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

A cryptographic transition **SHOULD** preserve historical verification, stable logical identifiers, migration and dual-signature or checkpoint paths where needed.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-200
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-GOV-190

### Title

Conflict-of-interest disclosure

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Governance participants **SHOULD** disclose relevant employment, ownership, investment, Provider or Application operation, patent interests, certification revenue and consulting relationships.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-201
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-04
- CI-01

---

## REL-GOV-191

### Title

Recusal requirement

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A governance participant **MAY** be required to recuse from decisions directly affecting a significant private interest.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-202
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-11
- CI-12

---

## REL-GOV-192

### Title

Recusal and technical input

**Level:** Operational

**Normative Keyword:** **SHOULD NOT** / **MAY**

### Statement

Recusal **SHOULD NOT** prevent technical input but **MAY** restrict formal decision authority.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-203
- `design-notes/15-governance-and-evolution-model.md`, Sections 91–95

### Related Invariants

- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-195–203` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-15-195–203`.
- Numbering: `REL-GOV-184–192`.
- Normative entries: 9; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
