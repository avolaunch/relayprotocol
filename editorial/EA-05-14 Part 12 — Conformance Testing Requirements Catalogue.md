# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 12 — Event Idempotence, Resumption and Gap Recovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines event idempotence, resumption and gap recovery requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-14-097–102`.

---

# 3. Requirements

---

## REL-TST-093

### Title

Idempotent duplicate Event processing

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When the same Event is delivered more than once, the receiving Client **MUST** process it idempotently.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-097
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

## REL-TST-094

### Title

Ordered cursor resumption

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When a subscriber reconnects and requests Events after its last cursor, the Provider **MUST** return the correct ordered continuation.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-098
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

## REL-TST-095

### Title

Expired-cursor gap response

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

When a requested cursor has expired from retention, the Provider **MUST** report a gap and provide a canonical resynchronisation path.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-099
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

## REL-TST-096

### Title

No false continuity across Event gap

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** imply continuity where Events are missing.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-100
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

## REL-TST-097

### Title

Canonical backfill outcome

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After an Event gap, the Client **MUST** retrieve a snapshot or Commits and reach the current verified Repository Head.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-101
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

## REL-TST-098

### Title

Revoked-subscription effects

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After an Application's Permission Grant is revoked, protected Event delivery **MUST** stop and historical replay under the revoked Grant **MUST** be denied.

### Rationale

This requirement preserves idempotent delivery, ordered resumption, honest gap reporting and canonical backfill.

### Source

- REM-14-102
- `design-notes/14-conformance-testing-model.md`, Sections 56–60

### Related Invariants

- CI-07
- CI-08
- CI-10

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-097–102` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-14-097–102`.
- Numbering: `REL-TST-093–098`, continuous after `REL-TST-092`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 12 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
