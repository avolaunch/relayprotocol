# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 24 — Checkpoint Purpose and Trust Policy

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines optional Checkpoint purposes, history-transparency constraints, permitted signers and verifier-controlled trust policy.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 41–42 and verified REM-07 requirements `REM-07-319` through `REM-07-333`. Witness requirements begin in Part 25.

---

# 3. Requirements

---

## REL-COM-128

### Title

Checkpoint Purposes

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Checkpoint **MAY** support:

1. faster verification;
2. backup validation;
3. migration verification;
4. Repository recovery;
5. cryptographic algorithm upgrade;
6. pruning old operational history; and
7. independent witnessing.

### Rationale

The purposes describe optional uses of a signed state assertion without requiring every Checkpoint to serve every use.

### Source

- REM-07-319
- REM-07-320
- REM-07-321
- REM-07-322
- REM-07-323
- REM-07-324
- REM-07-325
- `design-notes/07-commit-and-verification-model.md`, Section 41

### Related Invariants

- CI-03
- CI-08
- CI-10
- CI-12
- AI-04

---

## REL-COM-129

### Title

Checkpoint Cannot Conceal Invalid History

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Checkpoint **MUST NOT** conceal a known Repository fork or known invalid history.

### Rationale

Verification optimisation cannot become a mechanism for hiding known conflicts or invalid state transitions.

### Source

- REM-07-326
- `design-notes/07-commit-and-verification-model.md`, Section 41

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-10

---

## REL-COM-130

### Title

Permitted Checkpoint Signers

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Checkpoint **MAY** be signed by:

1. the Relay Identity;
2. the active Provider;
3. an independent backup Provider;
4. a Witness service; or
5. several authorised parties.

### Rationale

Multiple signer models support different assurance and trust policies without establishing one mandatory global authority.

### Source

- REM-07-327
- REM-07-328
- REM-07-329
- REM-07-330
- REM-07-331
- `design-notes/07-commit-and-verification-model.md`, Section 42

### Related Invariants

- CI-02
- CI-03
- CI-06
- CI-08
- CI-11

---

## REL-COM-131

### Title

Verifier Checkpoint-Signature Policy

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A verifier **MUST** be able to determine which Checkpoint signatures it requires.

### Rationale

Checkpoint trust belongs to the verifier's assurance policy rather than being imposed universally by one signer or service.

### Source

- REM-07-332
- `design-notes/07-commit-and-verification-model.md`, Section 42

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-COM-132

### Title

No Mandatory Global Checkpoint Service

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

The Relay Protocol **SHOULD NOT** require all users to trust one global Checkpoint service.

### Rationale

A compulsory global trust point would undermine independent verification and replaceable infrastructure.

### Source

- REM-07-333
- `design-notes/07-commit-and-verification-model.md`, Section 42

### Related Invariants

- CI-03
- CI-08
- CI-11
- CI-12

---

# 4. Editorial QA

- Covered source: Sections 41–42; `REM-07-319`–`333`.
- Previous endpoint: `REL-COM-127`; current range: `REL-COM-128`–`132`.
- All fifteen REM entries appear in Source fields.
- Purposes and signer options remain `MAY`.
- Known invalid history cannot be concealed.
- Verifier signature policy remains autonomous.
- Global-service trust remains discouraged rather than silently mandated.
- Section 43 is not included.

---

# Editorial Review Notes

Part 24 makes Checkpoints useful across verification, migration and recovery without centralising trust or hiding known history defects.
