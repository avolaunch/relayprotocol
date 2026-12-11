# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 20 — Badges, False Claims and Retesting

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines badges, false claims and retesting requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 96–100 and `REM-14-154–162`.

---

# 3. Requirements

---

## REL-TST-148

### Title

Profile-scoped conformance badge

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A Provider or Application **MAY** display a conformance badge only for the exact tested profile.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-154
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-149

### Title

Badge report linkage

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A conformance badge **SHOULD** link to or reference the test report.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-155
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-150

### Title

Avoid undefined trust labels

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** avoid vague labels such as “Safe”, “Trusted”, “Approved” or “Official” unless their exact criteria are defined.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-157
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-151

### Title

Conformance is not general trustworthiness

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Protocol conformance **MUST NOT** be treated as general trustworthiness.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-158
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-152

### Title

Consequences for materially false claims

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An implementation making materially false conformance claims **MAY** face removal from official directories, revoked certification, public correction, a retesting requirement or governance action.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-159
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-153

### Title

False-claim action does not terminate Identity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Action responding to a materially false conformance claim **MUST NOT**, by itself, terminate user Identities hosted by the implementation.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-160
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-154

### Title

Validation before formal claim

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** complete testing before making a formal compliance claim.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-161
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

## REL-TST-155

### Title

Routine retesting conditions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Retesting **MAY** occur on a schedule, after major releases, after material infrastructure changes, after security incidents or after failed interoperability reports.

### Rationale

This requirement preserves exact claim scope, correctable false claims, Identity continuity and evidence renewal.

### Source

- REM-14-162
- `design-notes/14-conformance-testing-model.md`, Sections 96–100

### Related Invariants

- CI-02
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-14-156`: Conformance badge example is non-normative remains non-normative.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-154–162` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 96–100; `REM-14-154–162`.
- Numbering: `REL-TST-148–155`, continuous after `REL-TST-147`.
- Normative entries: 8; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 20 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
