# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 21 — Regression, Surveillance and End-to-End Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines regression, surveillance and end-to-end continuity requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 101–105 and `REM-14-163–174`.

---

# 3. Requirements

---

## REL-TST-156

### Title

Regression-test execution

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Every bug fix or feature change **SHOULD** run the relevant automated tests.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-163
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-157

### Title

No silent requirement regression

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A previously passed requirement **MUST NOT** regress silently.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-164
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-158

### Title

Periodic production surveillance testing

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Certification programmes **MAY** perform periodic limited tests against production behaviour.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-165
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-159

### Title

No real user data in surveillance tests

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Surveillance tests **MUST NOT** use or risk real user data.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-167
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-160

### Title

Incident-triggered review actions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A serious incident **MAY** trigger focused retesting, temporary certification suspension, a public status update or a remediation deadline.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-168
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-161

### Title

Incident-review profile scope

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

An incident-triggered review **SHOULD** remain limited to the affected profiles unless broader risk is established.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-169
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-162

### Title

Voluntary conformance withdrawal

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An operator **MAY** voluntarily withdraw a conformance claim.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-170
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-163

### Title

Withdrawal actions

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An operator withdrawing a conformance claim **SHOULD** update its Manifest, stop displaying the badge, disclose affected profiles and preserve user migration rights.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-171
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-164

### Title

End-to-end continuity test priority

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The strongest Relay v0.1 conformance scenario **SHOULD** test the complete continuity promise.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-172
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

## REL-TST-165

### Title

Successful independent continuity demonstration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If the complete continuity scenario succeeds between independently implemented systems, the core Relay proposition **MUST** be treated as demonstrated.

### Rationale

This requirement preserves current evidence, scoped incident response, migration rights and end-to-end continuity across independent implementations.

### Source

- REM-14-174
- `design-notes/14-conformance-testing-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-04
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-14-166`: Surveillance-test examples are non-normative remains non-normative.
- `REM-14-173`: End-to-end continuity scenario is non-normative remains non-normative.

Open questions and illustrative scenarios remain outside requirement numbering.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-163–174` appears in a Source field. Non-normative and unresolved material remains explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 101–105; `REM-14-163–174`.
- Numbering: `REL-TST-156–165`, continuous after `REL-TST-155`.
- Normative entries: 10; non-normative entries: 2.
- Modal strength, conditions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 21 preserves normative, non-normative, unresolved and provisional boundaries without selecting governance policy.

This part is ready for founder review and later canonical assembly.
