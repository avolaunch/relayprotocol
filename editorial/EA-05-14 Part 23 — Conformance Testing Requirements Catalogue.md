# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 23 — Conformance Invariants and Initial Open Questions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines conformance invariants and initial open questions requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 111–115 and `REM-14-181–195`.

---

# 3. Requirements

---

## REL-TST-172

### Title

Claim scope invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A conformance claim **MUST** apply only to the specified role, profile and Relay version.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-181
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-173

### Title

Self-declaration independence invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Self-declaration **MUST NOT** be treated as equivalent to independent verification.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-182
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-174

### Title

Observable behaviour invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Observable behaviour **MUST** take precedence over marketing language.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-183
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-175

### Title

No unrelated-profile implication invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Passing one conformance profile **MUST NOT** imply passing unrelated profiles.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-184
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-176

### Title

Unknown-Schema round-trip invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Unknown-Schema preservation **MUST** be tested through actual round trips.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-185
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-177

### Title

Operational migration invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Migration conformance **MUST** require operational continuity, not only data download.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-186
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-178

### Title

Application revocation and replacement invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Application conformance **MUST** require correct revocation and replacement behaviour.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-187
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-179

### Title

Resolver verification invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Resolver conformance **MUST** require independently verifiable output.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-188
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-180

### Title

Failure-behaviour invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Failure behaviour **MUST** be part of conformance.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-189
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-181

### Title

Skipped and unsupported requirement disclosure invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A conformance report **MUST** disclose skipped and unsupported requirements.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-190
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-182

### Title

Material-change invalidation invariant

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

Material implementation changes **MAY** invalidate earlier conformance results.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-191
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-183

### Title

Reference-implementation boundary invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The reference implementation **MUST NOT** define conformance beyond the specification.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-192
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-184

### Title

Certification authority invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Certification **MUST NOT** confer ownership of or authority over user Identities.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-193
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-185

### Title

No real-user-data access invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Conformance tests **MUST NOT** require access to real user data.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-194
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-186

### Title

Correctable false-claim invariant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

False compliance claims **MUST** be correctable without harming hosted Identities.

### Rationale

This requirement preserves a constitutional Conformance Invariant without resolving adjacent open design questions.

### Source

- REM-14-195
- `design-notes/14-conformance-testing-model.md`, Sections 111–115

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Open questions and illustrative scenarios remain outside requirement numbering.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-181–195` appears in a Source field. Non-normative and unresolved material remains explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 111–115; `REM-14-181–195`.
- Numbering: `REL-TST-172–186`, continuous after `REL-TST-171`.
- Normative entries: 15; non-normative entries: 0.
- Modal strength, conditions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 23 preserves normative, non-normative, unresolved and provisional boundaries without selecting governance policy.

This part is ready for founder review and later canonical assembly.
