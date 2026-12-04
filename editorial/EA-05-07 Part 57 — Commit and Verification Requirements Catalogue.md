# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 57 — Recovery Commit Requirements

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits a Recovery Commit to establish new canonical state after compromise or Provider failure, recommends traceable recovery metadata and requires transparency about lost or rejected history.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 80 and verified REM-07 requirements `REM-07-533` through `REM-07-541`.

---

# 3. Requirements

---

## REL-COM-270

### Title

Recovery Commit Establishes New Canonical State

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Recovery Commit **MAY** establish a new canonical Repository state after compromise or Provider failure.

### Rationale

Recovery needs an attributable protocol transition when prior canonical operation can no longer be trusted or continued.

### Source

- REM-07-533
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-271

### Title

Recovery Commit Identifies Trusted Prior Checkpoint

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the trusted prior Checkpoint.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-534
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-272

### Title

Recovery Commit Identifies Recovered Repository Head

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the recovered Repository Head.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-535
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-273

### Title

Recovery Commit Identifies Missing or Invalidated Commits

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify missing or invalidated Relay Commits.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-536
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-274

### Title

Recovery Commit Identifies New Recovery Keys

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the new keys established by recovery.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-537
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-275

### Title

Recovery Commit Identifies Recovery Authority

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the authority under which recovery occurred.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-538
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-276

### Title

Recovery Commit Identifies Recovery Reason

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the reason for recovery.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-539
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-277

### Title

Recovery Commit Identifies Resulting Repository State

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Recovery Commit **SHOULD** identify the resulting Repository state.

### Rationale

This metadata makes the recovery transition and its authority independently auditable.

### Source

- REM-07-540
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-278

### Title

Transparency About Lost or Rejected History

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Recovery **MUST** preserve transparency about any lost or rejected Repository history.

### Rationale

Recovery cannot become a mechanism for silently erasing evidence of gaps, compromise or rejected canonical history.

### Source

- REM-07-541
- `design-notes/07-commit-and-verification-model.md`, Section 80

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. Recommended metadata does not prescribe a Recovery Commit serialisation or recovery authority mechanism.

---

# 5. Editorial QA

- Covered source: Section 80; `REM-07-533`–`541`.
- Previous endpoint: `REL-COM-269`; current range: `REL-COM-270`–`278`.
- All nine REM entries are represented.
- Recovery state establishment remains `MAY`.
- All seven metadata recommendations remain independently traceable at `SHOULD`.
- Lost or rejected history transparency retains `MUST`.
- No recovery workflow, authority mechanism or serialisation is invented.

---

# Editorial Review Notes

Part 57 permits canonical recovery while preventing the recovery event from concealing damaged, missing or rejected history.