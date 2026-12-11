# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 25 — Provisional v0.1 Decisions and Core Conformance Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines provisional v0.1 decisions and core conformance principle requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 121–124 and `REM-14-196–214`.

---

# 3. Requirements

---

## REL-TST-187

### Title

Provisional profile-based conformance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** conformance **MUST** be profile-based.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-196
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-188

### Title

Provisional claim-version disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** every conformance claim **MUST** name the Relay version and test-suite version.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-197
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-189

### Title

Provisional black-box baseline

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** automated black-box testing **MUST** be the baseline.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-198
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-190

### Title

Provisional independent-verification distinction

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** independent verification **MUST** remain distinct from self-testing.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-199
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-191

### Title

Provisional certification additions

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** certification **MAY** add operational and security requirements.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-200
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-192

### Title

Provisional multi-role test harness

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** the official test harness **MUST** act as several Relay roles.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-201
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-193

### Title

Provisional unknown-data round trips

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** unknown Records and extensions **MUST** be tested through round-trip scenarios.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-202
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-194

### Title

Provisional independent migration implementations

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** migration **MUST** be tested between independent source and destination implementations.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-203
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-195

### Title

Provisional mandatory Application replacement

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Application replacement **MUST** be a mandatory core scenario.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-204
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-196

### Title

Provisional mandatory failure tests

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** revocation, stale writes, Event gaps and forks **MUST** be mandatory failure tests.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-205
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-197

### Title

Provisional dual-format reports

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** conformance reports **MUST** be machine-readable and human-readable.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-206
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-198

### Title

Provisional skipped-test and limitation disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** conformance results **MUST** disclose skipped tests and limitations.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-207
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-199

### Title

Provisional signed and registered evidence

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** test evidence **MAY** be signed and publicly registered.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-208
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-200

### Title

Provisional expiry and retesting

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** conformance status **MAY** expire or require retesting after material changes.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-209
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-201

### Title

Provisional pairwise interoperability supplement

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** pairwise interoperability testing **MUST** supplement isolated profile tests.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-210
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-202

### Title

Provisional highest-value continuity scenario

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** the complete Identity–Application–Provider continuity scenario **MUST** be the highest-value v0.1 test.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-211
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-203

### Title

Provisional open and independently implementable suite

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** the conformance suite **MUST** be open and independently implementable.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-212
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-204

### Title

Provisional separation from non-protocol qualities

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** legal compliance, general trustworthiness and business quality **MUST** remain separate from protocol conformance.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-213
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-TST-205

### Title

Core conformance principle

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** earn the right to call itself Relay-compatible by proving that another independent implementation can replace it, interact with it and verify its claims without losing the user's continuity.

### Rationale

This requirement preserves the explicitly provisional v0.1 baseline or the non-provisional core conformance principle.

### Source

- REM-14-214
- `design-notes/14-conformance-testing-model.md`, Sections 121–124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Open questions and illustrative scenarios remain outside requirement numbering.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-196–214` appears in a Source field. Non-normative and unresolved material remains explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 121–124; `REM-14-196–214`.
- Numbering: `REL-TST-187–205`, continuous after `REL-TST-186`.
- Normative entries: 19; non-normative entries: 0.
- Modal strength, conditions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 25 preserves normative, non-normative, unresolved and provisional boundaries without selecting governance policy.

This part is ready for founder review and later canonical assembly.
