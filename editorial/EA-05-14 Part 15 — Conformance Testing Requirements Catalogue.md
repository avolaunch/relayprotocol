# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 15 — Portable Encryption and Schema Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines portable encryption and schema tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-14-113–117`.

---

# 3. Requirements

---

## REL-TST-109

### Title

Provider-only encryption migration failure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** fail conformance if the destination receives encrypted content that only the source Provider can decrypt and no valid portable decryption path exists.

### Rationale

This requirement preserves portable decryption, immutable Schema resolution, historical validity and disclosed conversion loss.

### Source

- REM-14-113
- `design-notes/14-conformance-testing-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-110

### Title

Schema revision immutability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The same Schema identifier and revision **MUST NOT** resolve to materially different signed definitions.

### Rationale

This requirement preserves portable decryption, immutable Schema resolution, historical validity and disclosed conversion loss.

### Source

- REM-14-114
- `design-notes/14-conformance-testing-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-111

### Title

Historical Schema validity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Record created under one Schema revision **MUST** remain valid after a later revision is published.

### Rationale

This requirement preserves portable decryption, immutable Schema resolution, historical validity and disclosed conversion loss.

### Source

- REM-14-115
- `design-notes/14-conformance-testing-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-112

### Title

Schema-disappearance verification continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When the original Schema Publisher is unavailable, a Record **MUST** remain verifiable using a bundled Schema copy, registry Mirror, content-addressed Schema or another valid preservation path.

### Rationale

This requirement preserves portable decryption, immutable Schema resolution, historical validity and disclosed conversion loss.

### Source

- REM-14-116
- `design-notes/14-conformance-testing-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-TST-113

### Title

Lossy conversion disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

When a conversion removes fields, the implementation **MUST** disclose the omitted fields, information loss, source Record, conversion tool and user approval.

### Rationale

This requirement preserves portable decryption, immutable Schema resolution, historical validity and disclosed conversion loss.

### Source

- REM-14-117
- `design-notes/14-conformance-testing-model.md`, Sections 71–75

### Related Invariants

- CI-08
- CI-09
- CI-10

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-113–117` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-14-113–117`.
- Numbering: `REL-TST-109–113`, continuous after `REL-TST-108`.
- Normative entries: 5; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 15 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
