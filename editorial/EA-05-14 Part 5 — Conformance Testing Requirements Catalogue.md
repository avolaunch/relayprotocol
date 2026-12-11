# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 5 — Identity Continuity and Resolution Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines identity continuity and resolution tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-14-052–058`.

---

# 3. Requirements

---

## REL-TST-048

### Title

Stable Relay Identifier across Identity changes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Identifier **MUST** remain unchanged when the associated handle, Provider, service endpoint or signing key changes.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-052
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-049

### Title

Bidirectional handle binding verification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A handle-resolution test **MUST** verify the bidirectional binding between the verified handle, Relay Identifier and retrieved Identity Document.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-053
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-050

### Title

Handle is not the Identity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat a handle as the Identity itself.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-054
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-051

### Title

Handle reassignment isolation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a handle is released from one Identity and assigned to another, an implementation **MUST** ensure that:

1. historical Records remain linked to the former Identity;
2. Relationships do not transfer;
3. credentials do not transfer;
4. cached resolution refreshes; and
5. the new Identity does not inherit continuity.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-055
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-052

### Title

Identity Document chain verification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Identity Document chain test **MUST** verify:

1. signatures;
2. predecessor references;
3. key validity;
4. the current version; and
5. service descriptors.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-056
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-053

### Title

Forged higher Identity Document version

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A forged higher Identity Document version **MUST NOT** override a valid Identity Document chain.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-057
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

## REL-TST-054

### Title

Provider-disappearance resolution independence

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When an active Provider is unavailable and a replacement Identity Document has been published under valid independent authority, Resolvers **MUST** return the new Provider without requiring cooperation from the unavailable Provider.

### Rationale

This requirement preserves stable Identity, verifiable resolution and Provider-independent continuity under change and failure.

### Source

- REM-14-058
- `design-notes/14-conformance-testing-model.md`, Sections 21–25

### Related Invariants

- CI-01
- CI-05
- CI-08

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative value, actor or scenario creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-052–058` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-14-052–058`.
- Numbering: `REL-TST-048–054`, continuous after `REL-TST-047`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 5 preserves the source's conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
