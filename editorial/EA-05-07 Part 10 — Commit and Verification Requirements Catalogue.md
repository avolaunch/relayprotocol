# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 10 — Inclusion and Absence Proofs

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider-independent Inclusion Proofs and authenticated-structure-dependent Absence Proofs.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 18–19 and verified REM-07 requirements `REM-07-172` through `REM-07-183`. Commit Signature requirements are deferred.

---

# 3. Requirements

---

## REL-COM-050

### Title

Inclusion Proof Semantics

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Inclusion Proof **MUST** demonstrate that a Relay Record or Record version is represented in a specified Repository State Root.

### Rationale

The proof binds a particular Record representation to a cryptographically summarised Repository state.

### Source

- REM-07-172
- `design-notes/07-commit-and-verification-model.md`, Section 18

### Related Invariants

- CI-05
- CI-08
- CI-10
- AI-01

---

## REL-COM-051

### Title

Inclusion Proof Information

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

An Inclusion Proof **SHOULD** identify:

1. the Repository Identifier;
2. the Repository Head;
3. the Record URI;
4. the Record version or Content Hash;
5. the proof path; and
6. the verification algorithm.

### Rationale

The information binds the proof to Repository, state, Record, representation, authenticated path and algorithm while retaining the source's recommended strength.

### Source

- REM-07-173
- REM-07-174
- REM-07-175
- REM-07-176
- REM-07-177
- REM-07-178
- `design-notes/07-commit-and-verification-model.md`, Section 18

### Related Invariants

- CI-05
- CI-08
- CI-10
- AI-01

---

## REL-COM-052

### Title

Provider-Independent Inclusion Verification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An Inclusion Proof **MUST** enable a verifier to confirm Relay Record inclusion without trusting the serving Provider.

### Rationale

Provider-independent verification is the controlling value of the proof rather than merely a Provider-generated assertion of inclusion.

### Source

- REM-07-179
- `design-notes/07-commit-and-verification-model.md`, Section 18

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-COM-053

### Title

Absence Proof Semantics

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Absence Proof **MUST** demonstrate that no active Relay Record exists at the specified Repository position in the specified state.

### Rationale

Absence verification requires a state-bound negative claim rather than a Provider's unsupported statement that no Record was found.

### Source

- REM-07-180
- `design-notes/07-commit-and-verification-model.md`, Section 19

### Related Invariants

- CI-08
- CI-10
- AI-01

---

## REL-COM-054

### Title

Authenticated-Structure-Dependent Absence Verification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Absence Proof **MUST** be defined and verified according to the authenticated data structure that produces the applicable Repository State Root.

### Rationale

Negative proof semantics depend on the structure's ordering, indexing and proof algorithm and cannot be interpreted independently of it.

### Source

- REM-07-182
- `design-notes/07-commit-and-verification-model.md`, Section 19

### Related Invariants

- CI-08
- CI-09
- CI-10

---

## REL-COM-055

### Title

Optional Relay v0.1 Absence Proof Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay v0.1 **MAY** make Absence Proof support optional.

### Rationale

The permission bounds initial implementation complexity without redefining Inclusion Proof support or selecting an authenticated structure.

### Source

- REM-07-183
- `design-notes/07-commit-and-verification-model.md`, Section 19

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-07-181` remains a non-normative list of possible Absence Proof uses and generates no catalogue identifier.

---

# 5. Editorial QA

- Covered source: Sections 18–19; `REM-07-172`–`183`.
- Previous endpoint: `REL-COM-049`; current range: `REL-COM-050`–`055`.
- All twelve REM entries are represented or explicitly accounted for.
- Inclusion fields remain `SHOULD`; Provider independence remains `MUST`.
- Absence Proof structure dependency remains mandatory; v0.1 support remains optional.
- Section 20 is not included.

---

# Editorial Review Notes

Part 10 preserves the distinction between positive inclusion and structure-dependent absence verification.
