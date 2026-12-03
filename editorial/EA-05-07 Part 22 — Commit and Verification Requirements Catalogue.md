# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 22 — Verification Modes and Full Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Full, Snapshot, Record, Export and Migration verification modes, their mandatory controls, and their assurance boundaries.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 38–39 and verified REM-07 requirements `REM-07-296` through `REM-07-315`. Checkpoints are defined in Part 23.

---

# 3. Requirements

---

## REL-COM-117

### Title

Relay Verification Modes

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** support Full, Snapshot, Record, Export and Migration verification modes.

### Rationale

The modes provide complete-history, trusted-Checkpoint, selective-Record, export-integrity and migration-equivalence assurance profiles.

### Source

- REM-07-296
- REM-07-302
- REM-07-306
- REM-07-308
- REM-07-310
- `design-notes/07-commit-and-verification-model.md`, Section 38

### Related Invariants

- CI-03
- CI-08
- CI-10
- AI-04

---

## REL-COM-118

### Title

Full Verification Controls

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Full verification **MUST** check:

1. the complete Commit history;
2. every Commit Signature;
3. every Operation;
4. every resulting Repository State Root; and
5. all Relay Records and Blobs.

### Rationale

Full verification derives its assurance from comprehensive history, authority, operation, state and content checking.

### Source

- REM-07-297
- REM-07-298
- REM-07-299
- REM-07-300
- REM-07-301
- `design-notes/07-commit-and-verification-model.md`, Section 38.1

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-02
- AI-03

---

## REL-COM-119

### Title

Snapshot Verification Controls

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Snapshot verification **MUST** validate the selected trusted Checkpoint, all Commits after that Checkpoint, and the current Repository state.

### Rationale

Snapshot verification relies on an explicit trust anchor and verifies every later transition to current state.

### Source

- REM-07-303
- REM-07-304
- REM-07-305
- `design-notes/07-commit-and-verification-model.md`, Section 38.2

### Related Invariants

- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-120

### Title

Record Verification Control

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Record verification **MUST** check the selected Relay Record against a Repository Head using an Inclusion Proof.

### Rationale

Selective verification remains bound to a specific canonical state and authenticated proof.

### Source

- REM-07-307
- `design-notes/07-commit-and-verification-model.md`, Section 38.3

### Related Invariants

- CI-05
- CI-08
- CI-10
- AI-01

---

## REL-COM-121

### Title

Export Verification Control

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Export verification **MUST** confirm that the Repository export matches its manifest and declared Repository Head.

### Rationale

The manifest and Head bind the exported material to its claimed scope and canonical state.

### Source

- REM-07-309
- `design-notes/07-commit-and-verification-model.md`, Section 38.4

### Related Invariants

- CI-03
- CI-08
- CI-10
- AI-04

---

## REL-COM-122

### Title

Migration Verification Control

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration verification **MUST** confirm that the imported Repository state matches the source state.

### Rationale

Destination activation requires independent state equivalence rather than trust in transfer completion claims.

### Source

- REM-07-311
- `design-notes/07-commit-and-verification-model.md`, Section 38.5

### Related Invariants

- CI-03
- CI-08
- CI-10
- AI-04

---

## REL-COM-123

### Title

Use-Case-Proportionate Verification

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay use case **MAY** require a verification level appropriate to its assurance needs.

### Rationale

Different operations and risk profiles can justify different verification cost and assurance without changing each mode's declared controls.

### Source

- REM-07-312
- `design-notes/07-commit-and-verification-model.md`, Section 38

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-COM-124

### Title

Full Verification Assurance Level

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Full verification **SHOULD** be treated as the strongest independent Relay Repository verification mode.

### Rationale

Its comprehensive checks provide stronger independent assurance than modes scoped to a Checkpoint, Record, export or migration comparison.

### Source

- REM-07-313
- `design-notes/07-commit-and-verification-model.md`, Section 39

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-125

### Title

Reference Full-Verification Interface

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Relay reference implementation **SHOULD** provide a command or service capable of Full verification.

### Rationale

A reference interface makes the strongest verification mode implementable, testable and available to independent users and tools.

### Source

- REM-07-315
- `design-notes/07-commit-and-verification-model.md`, Section 39

### Related Invariants

- CI-08
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-07-314` remains a non-normative list of possible Full-verification inputs and retains the source observation that complete verification may be expensive for large Repositories.

---

# 5. Editorial QA

- Covered source: Sections 38–39; `REM-07-296`–`315`.
- Previous endpoint: `REL-COM-116`; current range: `REL-COM-117`–`125`.
- All twenty REM entries are represented or explicitly accounted for.
- Mode support remains `SHOULD`; controls within a selected mode remain `MUST`.
- Snapshot trust remains explicit rather than universal.
- Use-case variation remains `MAY`.
- Full-verification inputs remain illustrative.
- Section 40 is not included.

---

# Editorial Review Notes

Part 22 preserves proportional verification while defining exactly what each selected mode must check.
