# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 54 — Multi-Device Commit Submission

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits multi-device submission and device-specific authority controls while retaining one canonical Commit sequence and current-Head concurrency resolution.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 77 and verified REM-07 requirements `REM-07-517` through `REM-07-523`.

---

# 3. Requirements

---

## REL-COM-256

### Title

Multiple Device Operation Submission

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Multiple devices **MAY** submit operations to a Relay Repository.

### Rationale

Repository use may span several authorised devices without granting each device an independent history.

### Source

- REM-07-517
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- CI-11

---

## REL-COM-257

### Title

Device-Specific Authentication Credential

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Each submitting device **MAY** have its own authentication credential.

### Rationale

Independent device authority and lifecycle controls can reduce shared-credential risk without making one device model mandatory.

### Source

- REM-07-518
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-258

### Title

Delegated Device Key

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Each submitting device **MAY** have a delegated device key.

### Rationale

Independent device authority and lifecycle controls can reduce shared-credential risk without making one device model mandatory.

### Source

- REM-07-519
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-259

### Title

Limited Device Authority Scopes

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Each submitting device **MAY** be restricted to limited authority scopes.

### Rationale

Independent device authority and lifecycle controls can reduce shared-credential risk without making one device model mandatory.

### Source

- REM-07-520
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-260

### Title

Independent Device Revocation State

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Each submitting device **MAY** have an independently represented revocation state.

### Rationale

Independent device authority and lifecycle controls can reduce shared-credential risk without making one device model mandatory.

### Source

- REM-07-521
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-261

### Title

Single Canonical Multi-Device Commit Sequence

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A multi-device Relay Repository **MUST** maintain one canonical Commit sequence.

### Rationale

Multiple submitters must not create competing canonical histories for the same Repository.

### Source

- REM-07-522
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

## REL-COM-262

### Title

Concurrent Submission Resolution Against Current Head

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Concurrent Repository-operation submissions **MUST** be resolved against the current Repository Head.

### Rationale

Resolution against the current Head preserves ancestry and prevents stale concurrent submissions from silently bypassing canonical ordering.

### Source

- REM-07-523
- `design-notes/07-commit-and-verification-model.md`, Section 77

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. Device-specific controls remain optional and do not define a credential or revocation format.

---

# 5. Editorial QA

- Covered source: Section 77; `REM-07-517`–`523`.
- Previous endpoint: `REL-COM-255`; current range: `REL-COM-256`–`262`.
- All seven REM entries are represented.
- Device credentials, delegated keys, scopes and revocation state remain separate optional controls.
- One canonical sequence and current-Head resolution retain `MUST`.
- No device credential, delegation or conflict-resolution mechanism is invented.

---

# Editorial Review Notes

Part 54 permits device diversity without fragmenting the Repository's canonical history.