# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 16 — Translation Provenance and Security-Boundary Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines translation provenance and security-boundary tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-14-118–123`.

---

# 3. Requirements

---

## REL-TST-114

### Title

Translation provenance preservation

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

A Record translated between Schemas **MUST** preserve source provenance and **MUST NOT** be represented as the original unmodified Record.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-118
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

## REL-TST-115

### Title

Provider hosting does not grant Application access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Provider hosting access **MUST NOT** silently grant an Application access to private data, including when one company operates both Provider and Application.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-119
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

## REL-TST-116

### Title

Ordinary Application token root-authority boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An ordinary Application token **MUST NOT** authorise Identity migration, root-key rotation or recovery-authority change.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-120
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

## REL-TST-117

### Title

Independent installation continuity

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

After one Application installation is revoked, other installations **MAY** remain active if separately authorised.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-121
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

## REL-TST-118

### Title

Installation revocation does not affect root authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Revocation of one Application installation **MUST NOT** affect root Identity authority.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-122
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

## REL-TST-119

### Title

Replay rejection or safe deduplication

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A previously valid authorisation message, Event or token replayed outside its valid context **MUST** be rejected or safely deduplicated.

### Rationale

This requirement preserves provenance and separates Provider, Application, installation and root authority across security tests.

### Source

- REM-14-123
- `design-notes/14-conformance-testing-model.md`, Sections 76–80

### Related Invariants

- CI-02
- CI-06
- CI-11

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-118–123` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-14-118–123`.
- Numbering: `REL-TST-114–119`, continuous after `REL-TST-113`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 16 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
