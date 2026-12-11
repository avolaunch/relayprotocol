# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 19 — Registries, Expiry and Interoperability Testing

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines registries, expiry and interoperability testing requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-14-142–153`.

---

# 3. Requirements

---

## REL-TST-137

### Title

Public conformance-result registry

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay governance **MAY** maintain a public registry of conformance results.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-142
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-138

### Title

Public registry fields

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A public conformance-result registry **MAY** list actor, role, profile, Relay version, test date, result, report, expiry or retest date and certification status.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-143
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-139

### Title

No registry testing monopoly

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A public conformance-result registry **MUST NOT** become the only way to run or verify conformance tests.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-144
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-140

### Title

Conformance-result expiry conditions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A conformance result **MAY** expire after a defined period, major implementation change, protocol update, security incident, failed surveillance test or material role change.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-145
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-141

### Title

Expired-result meaning

**Level:** Conformance

**Normative Keyword:** **MUST NOT** / **MUST**

### Statement

Expired conformance status **MUST NOT** be treated as automatic non-compliance; it **MUST** mean that the prior evidence is no longer current enough.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-146
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-142

### Title

Governance-coordinated interoperability events

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Relay governance **MAY** coordinate interoperability events where independent implementations test against one another.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-147
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-143

### Title

Interoperability-event ambiguity discovery

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Interoperability events **MAY** identify ambiguities that isolated conformance tests miss.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-149
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-144

### Title

Pairwise ambiguity despite suite success

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Two implementations that pass the same test suite **MAY** still expose an ambiguity.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-150
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-145

### Title

Pairwise interoperability outcomes

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Pairwise tests **SHOULD** confirm cross-Provider migration, cross-Application Record editing, valid Identity-state agreement between Resolvers and cross-implementation export verification.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-151
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-146

### Title

Implementation-diversity testing

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The ecosystem **SHOULD** test implementations built with different programming languages, databases, cryptographic libraries, hosting models, operating systems and organisational structures.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-152
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-147

### Title

No clone-only interoperability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A protocol **MUST NOT** be treated as genuinely interoperable when it works only between clones of one codebase.

### Rationale

This requirement preserves independently runnable testing, evidence currency and interoperability across diverse implementations.

### Source

- REM-14-153
- `design-notes/14-conformance-testing-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-14-148`: Plugfest scenarios are non-normative remains non-normative.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-142–153` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-14-142–153`.
- Numbering: `REL-TST-137–147`, continuous after `REL-TST-136`.
- Normative entries: 11; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 19 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
