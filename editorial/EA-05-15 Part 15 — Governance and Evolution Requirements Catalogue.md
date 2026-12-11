# EA-05-15 — Governance and Evolution Requirements Catalogue

## Part 15 — Downgrade, Historical Verification and Namespaces

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Governance and Evolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines downgrade, historical verification and namespaces requirements.

The authoritative design source remains `design-notes/15-governance-and-evolution-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-15-161–170`.

---

# 3. Requirements

---

## REL-GOV-152

### Title

No insecure version downgrade

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Version negotiation **MUST NOT** allow an attacker to force an insecure older version.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-161
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-12

---

## REL-GOV-153

### Title

Minimum safe version guidance

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Governance **SHOULD** publish minimum safe version guidance following severe vulnerabilities.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-162
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-12

---

## REL-GOV-154

### Title

Long-term historical verification

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

After deprecation, the ecosystem **SHOULD** retain enough documentation and software to verify historical Records, read old exports, interpret old Identity Documents, understand deprecated Schemas and migrate where feasible.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-163
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-01
- CI-08

---

## REL-GOV-155

### Title

Reserved namespace authority

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay governance **MAY** reserve namespaces required for shared protocol meaning.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-164
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-GOV-156

### Title

Minimal Core admission test

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Schema or Event **MUST** enter the reserved namespace only when multiple unrelated implementations need common meaning, portability materially depends on standardisation, the concept is sufficiently stable, external namespacing would cause harmful fragmentation and governance burden is justified.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-167
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-157

### Title

No central approval for external innovation

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Third-party Schemas, Event types and extensions **SHOULD NOT** require central approval when they use valid external namespaces.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-168
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-12

---

## REL-GOV-158

### Title

Governance coordinates the commons

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Governance **MUST** coordinate the shared commons.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-169
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-12

---

## REL-GOV-159

### Title

Governance does not approve all innovation

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Governance **MUST NOT** approve all innovation.

### Rationale

This requirement preserves constitutionally continuous, open and replaceable Relay governance without expanding steward authority.

### Source

- REM-15-170
- `design-notes/15-governance-and-evolution-model.md`, Sections 71–75

### Related Invariants

- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-15-165`: Reserved namespace examples are non-normative remains non-normative.
- `REM-15-166`: Reserved naming convention unresolved remains non-normative.

No illustrative value, actor, institution, scenario, open question or editorial direction creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-15-161–170` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-GOV` identifier.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-15-161–170`.
- Numbering: `REL-GOV-152–159`.
- Normative entries: 8; non-normative entries: 2.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

This part preserves normative, non-normative, unresolved and provisional boundaries without selecting unsettled institutional or legal policy.

This part is ready for founder review and later canonical assembly.
