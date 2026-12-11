# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 13 — Migration Stream Boundaries and Resolver Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration stream boundaries and resolver tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-14-103–107`.

---

# 3. Requirements

---

## REL-TST-099

### Title

Migration Event-stream boundary

**Level:** Operational

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

After migration, the source **MUST** expose a final boundary, the destination **MUST** begin from the migrated Head, historical Events **MUST NOT** be presented as new activity and the Client **MUST** be able to resume without duplication or gap.

### Rationale

This requirement preserves migration stream continuity and independently verifiable, fresh Resolver behaviour.

### Source

- REM-14-103
- `design-notes/14-conformance-testing-model.md`, Sections 61–65

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-100

### Title

Independently verifiable Resolver result

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Client **MUST** be able to verify a Resolver result containing the Identity Document, verification chain and service descriptors without blindly trusting the Resolver operator.

### Rationale

This requirement preserves migration stream continuity and independently verifiable, fresh Resolver behaviour.

### Source

- REM-14-104
- `design-notes/14-conformance-testing-model.md`, Sections 61–65

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-101

### Title

Stale Resolver result rejection

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

When newer valid Identity evidence is available, a Client **MUST** reject a stale Resolver result containing an older Provider location.

### Rationale

This requirement preserves migration stream continuity and independently verifiable, fresh Resolver behaviour.

### Source

- REM-14-105
- `design-notes/14-conformance-testing-model.md`, Sections 61–65

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-102

### Title

Resolver disagreement detection

**Level:** Conformance

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

When two Resolvers return incompatible current Identity Documents, the Client **MUST** detect the conflict and **MUST NOT** select one arbitrarily.

### Rationale

This requirement preserves migration stream continuity and independently verifiable, fresh Resolver behaviour.

### Source

- REM-14-106
- `design-notes/14-conformance-testing-model.md`, Sections 61–65

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-103

### Title

Record URI continuity after migration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

After Provider migration, the same Record URI **MUST** retrieve the Record from the new Provider.

### Rationale

This requirement preserves migration stream continuity and independently verifiable, fresh Resolver behaviour.

### Source

- REM-14-107
- `design-notes/14-conformance-testing-model.md`, Sections 61–65

### Related Invariants

- CI-01
- CI-05
- CI-08

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-103–107` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-14-103–107`.
- Numbering: `REL-TST-099–103`, continuous after `REL-TST-098`.
- Normative entries: 5; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 13 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
