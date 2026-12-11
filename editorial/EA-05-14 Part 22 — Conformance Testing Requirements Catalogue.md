# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 22 — Failure Continuity and Required Test Assets

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines failure continuity and required test assets requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 106–110 and `REM-14-175–180`.

---

# 3. Requirements

---

## REL-TST-166

### Title

Provider-failure continuity outcomes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a Provider becomes unavailable without cooperation and restoration uses a valid recovery export, the test **MUST** verify Identity continuity, recoverable Repository state, accurate disclosure of missing Commits, publication of a new Identity Document and Application reconnection.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-175
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-167

### Title

Application-failure continuity outcomes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When an Application disappears, the test **MUST** verify Schema availability, Record availability, extension preservation, Permission Grant revocation and replacement-Application access.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-176
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-168

### Title

Required Relay v0.1 fixtures

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Relay v0.1 **SHOULD** publish fixtures for Identity Documents, valid and invalid Commits, common Record Schemas, unknown-extension Records, Tombstones, migration packages, Permission Grants, revocation Records, Events, Repository forks, Schema versions, Blobs and recovery exports.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-177
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-169

### Title

Reference test-harness actors

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

The test harness **SHOULD** include reference implementations of Controller, Application, source Provider, destination Provider, Resolver, Verifier, Event subscriber and malicious peer.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-178
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-170

### Title

Public test repository contents

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** maintain a repository containing the conformance suite, fixtures, profile definitions, expected results, issue tracker, test proposals and version history.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-179
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-TST-171

### Title

Open reviewability of test suite

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The Relay conformance suite **SHOULD** be openly reviewable.

### Rationale

This requirement preserves Provider- and Application-failure continuity and open, reproducible test assets.

### Source

- REM-14-180
- `design-notes/14-conformance-testing-model.md`, Sections 106–110

### Related Invariants

- CI-08
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Open questions and illustrative scenarios remain outside requirement numbering.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-175–180` appears in a Source field. Non-normative and unresolved material remains explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 106–110; `REM-14-175–180`.
- Numbering: `REL-TST-166–171`, continuous after `REL-TST-165`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 22 preserves normative, non-normative, unresolved and provisional boundaries without selecting governance policy.

This part is ready for founder review and later canonical assembly.
