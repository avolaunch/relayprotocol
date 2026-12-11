# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 11 — Migration Recovery and Stable Event Identity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration recovery and stable event identity requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-14-092–096`.

---

# 3. Requirements

---

## REL-TST-088

### Title

Unknown-Schema migration preservation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A destination Provider **MUST** preserve Records unknown to it even when it cannot render them.

### Rationale

This requirement preserves migration recovery, authoritative failure handling and stable Event identity.

### Source

- REM-14-092
- `design-notes/14-conformance-testing-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-089

### Title

Corrupted-transfer migration failure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

When a Blob or Commit is corrupted during transfer, the destination **MUST** detect the failure, refuse activation, preserve the source as authoritative and report the precise failure.

### Rationale

This requirement preserves migration recovery, authoritative failure handling and stable Event identity.

### Source

- REM-14-093
- `design-notes/14-conformance-testing-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-090

### Title

Emergency migration outcomes

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When the source Provider is unavailable and restoration uses a recovery export at an older verified Head, the destination Provider **MUST** preserve the Relay Identifier, disclose the recovered Head, disclose the missing Commit range and publish a valid recovery Identity Document.

### Rationale

This requirement preserves migration recovery, authoritative failure handling and stable Event identity.

### Source

- REM-14-094
- `design-notes/14-conformance-testing-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-091

### Title

Split-brain resolution requirements

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When source and destination Providers accept conflicting Commits, the implementation **MUST** detect the fork, suspend ordinary linear synchronisation, require explicit resolution and preserve branch evidence.

### Rationale

This requirement preserves migration recovery, authoritative failure handling and stable Event identity.

### Source

- REM-14-095
- `design-notes/14-conformance-testing-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-05
- CI-08

---

## REL-TST-092

### Title

Stable Event Identifier across retry

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a failed Event delivery attempt is retried, the Event Identifier **MUST** remain unchanged.

### Rationale

This requirement preserves migration recovery, authoritative failure handling and stable Event identity.

### Source

- REM-14-096
- `design-notes/14-conformance-testing-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-05
- CI-08

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-092–096` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-14-092–096`.
- Numbering: `REL-TST-088–092`, continuous after `REL-TST-087`.
- Normative entries: 5; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 11 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
