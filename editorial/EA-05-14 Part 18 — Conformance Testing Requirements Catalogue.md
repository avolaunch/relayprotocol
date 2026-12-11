# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 18 — Resolver Simulation and Test Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resolver simulation and test evidence requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 86–90 and `REM-14-131–141`.

---

# 3. Requirements

---

## REL-TST-127

### Title

Malicious Resolver simulation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A Resolver simulation **MAY** return forged Documents, stale Documents, false Provider endpoints or downgraded protocol versions.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-131
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-128

### Title

Resolver evidence verification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Clients **MUST** verify evidence returned by a Resolver.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-132
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-129

### Title

Profile-sensitive partial-support testing

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An implementation claiming preserve-only support **MUST** be tested differently from an implementation claiming full editing support.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-133
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-130

### Title

No penalty for honest limited support

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

The conformance suite **SHOULD NOT** penalise honest limited support.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-134
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-131

### Title

Penalty for support misrepresentation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The conformance suite **SHOULD** penalise misrepresentation of support.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-135
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-132

### Title

Machine-readable report fields

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The conformance suite **SHOULD** produce a machine-readable report containing Relay version, profile, suite version, implementation, result, tests passed, tests failed, tests skipped, limitations and test time.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-136
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-133

### Title

Human-readable report contents

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A human-readable conformance report **SHOULD** explain what was tested, what passed, what failed, what was not tested, whether production behaviour may differ, known limitations and retest requirements.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-138
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-134

### Title

Conformance-result signers

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A conformance result **MAY** be signed by the implementation operator, independent tester, certification authority or test harness.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-139
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-135

### Title

Test-result signature attribution

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A conformance-result signature **MUST** prove attribution of the report.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-140
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-136

### Title

No future-compliance guarantee from signature

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A conformance-result signature **MUST NOT** be treated as a guarantee of future compliance.

### Rationale

This requirement preserves profile-accurate testing and attributable, limitation-aware conformance evidence.

### Source

- REM-14-141
- `design-notes/14-conformance-testing-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-14-137`: Machine-readable report example is non-normative remains non-normative.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-131–141` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 86–90; `REM-14-131–141`.
- Numbering: `REL-TST-127–136`, continuous after `REL-TST-126`.
- Normative entries: 10; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 18 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
