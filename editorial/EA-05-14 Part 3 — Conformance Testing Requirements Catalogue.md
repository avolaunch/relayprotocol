# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 3 — Independent Verification, Certification and Test Architecture

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines independent verification, certification and test architecture requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 11–15 and `REM-14-030–040`.

---

# 3. Requirements

---

## REL-TST-026

### Title

Independently verified validation level

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The Independently verified validation level **MUST** require a separate authorised or recognised tester to perform the conformance tests.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-030
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-027

### Title

Tester control independence

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

An independent tester **SHOULD NOT** be controlled by the implementation operator.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-031
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-028

### Title

Independent test-report fields

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An independent verification report **MUST** identify:

1. the test environment;
2. the production or staging target;
3. limitations;
4. failures;
5. retests; and
6. scope.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-032
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-029

### Title

Certification evidence scope

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

Certification **MAY** include:

1. automated conformance;
2. independent testing;
3. operational evidence;
4. security controls;
5. migration demonstration; and
6. ongoing compliance obligations.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-033
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-030

### Title

Certification boundary and governance

**Level:** Architectural

**Normative Keyword:** **MUST** / **MAY**

### Statement

Certification **MUST** be treated as broader than protocol conformance and **MAY** be introduced through governance.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-034
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-031

### Title

Certification-mark profile transparency

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A certification mark **MUST NOT** conceal the exact profiles tested.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-035
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-032

### Title

Conformance may change

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Conformance **MAY** change after:

1. software updates;
2. infrastructure changes;
3. new Provider policies;
4. key-management redesign;
5. migration changes;
6. API changes;
7. Schema changes; or
8. role expansion.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-036
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-033

### Title

Continuous automated conformance

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Implementations **SHOULD** run automated conformance continuously where practical.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-037
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-034

### Title

Official conformance-suite contents

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The official Relay Conformance Suite **SHOULD** include:

1. automated protocol tests;
2. interoperability fixtures;
3. reference identities;
4. reference repositories;
5. invalid test cases;
6. migration scenarios;
7. failure simulations;
8. security-boundary tests;
9. round-trip tests; and
10. manual review checklists.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-038
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-035

### Title

Public-interface black-box testing

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The primary conformance suite **SHOULD** test observable behaviour through public protocol interfaces.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-039
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-036

### Title

No internal-access requirement for primary testing

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

A tester **SHOULD NOT** require:

1. source-code access;
2. database access;
3. Provider-admin access; or
4. knowledge of internal architecture.

### Rationale

This requirement preserves independent evidence, certification boundaries and observable public-interface testing.

### Source

- REM-14-040
- `design-notes/14-conformance-testing-model.md`, Sections 11–15

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor or scenario creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-030–040` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 11–15; `REM-14-030–040`.
- Numbering: `REL-TST-026–036`, continuous after `REL-TST-025`.
- Normative entries: 11; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 3 preserves the source's conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
