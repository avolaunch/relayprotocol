# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 2 — Core Components and Operation Baseline

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the required component vocabulary of the Commit and Verification Model and the Relay v0.1 Operation baseline.

It identifies the components the model must define and support, establishes an Operation as one requested Repository change, preserves the extensible recommended operation-type baseline, and specifies the information every Operation must identify.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 4–5 and verified REM-07 requirements `REM-07-042` through `REM-07-075`.

It defines normative requirements governing:

- the fourteen core Commit and Verification components;
- the semantic boundary of one Operation;
- eleven recommended Relay v0.1 Operation types; and
- seven mandatory Operation information elements.

Section 6 and later validation requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-COM-012

### Title

Commit and Verification Core Components

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Commit and Verification Model **MUST** define and support:

1. Operation;
2. Relay Commit;
3. Commit Identifier;
4. Previous Commit Reference;
5. Repository Head;
6. Content Hash;
7. Commit Signature;
8. Authorising Key;
9. Authenticated Repository Structure;
10. Verification Proof;
11. Checkpoint;
12. Witness;
13. Fork; and
14. Resolution Commit.

### Rationale

The component set supplies the vocabulary required to represent requested changes, accepted history, cryptographic identity, authority, current state, authenticated evidence, acceleration, observation and conflict resolution.

### Source

- REM-07-042
- REM-07-043
- REM-07-044
- REM-07-045
- REM-07-046
- REM-07-047
- REM-07-048
- REM-07-049
- REM-07-050
- REM-07-051
- REM-07-052
- REM-07-053
- REM-07-054
- REM-07-055
- `design-notes/07-commit-and-verification-model.md`, Section 4

### Related Invariants

- CI-06
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02
- AI-03
- AI-06

---

## REL-COM-013

### Title

Single Requested Change per Operation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Operation **MUST** represent one requested change to a Relay Repository.

### Rationale

An Operation describes a request rather than an accepted history entry. Keeping its requested change explicit allows independent validation before one or more Operations are accepted atomically through a Commit.

### Source

- REM-07-056
- `design-notes/07-commit-and-verification-model.md`, Section 5

### Related Invariants

- CI-06
- CI-07
- AI-02
- AI-03

---

## REL-COM-014

### Title

Relay v0.1 Operation-Type Baseline

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay v0.1 **SHOULD** support at least the following Operation types:

1. `create`;
2. `update`;
3. `delete`;
4. `restore`;
5. `attach-blob`;
6. `detach-blob`;
7. `change-visibility`;
8. `change-audience`;
9. `change-rights`;
10. `supersede`; and
11. `resolve-conflict`.

### Rationale

The list supplies a practical v0.1 baseline across Record lifecycle, Blob association, visibility, audience, rights, supersession and conflict handling while “at least” preserves an extensible Operation vocabulary.

### Source

- REM-07-057
- REM-07-058
- REM-07-059
- REM-07-060
- REM-07-061
- REM-07-062
- REM-07-063
- REM-07-064
- REM-07-065
- REM-07-066
- REM-07-067
- `design-notes/07-commit-and-verification-model.md`, Section 5

### Related Invariants

- CI-05
- CI-06
- CI-07
- CI-12
- AI-02
- AI-07

---

## REL-COM-015

### Title

Operation Information Requirements

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Operation **MUST** identify:

1. its Operation type;
2. its target Relay Record or collection;
3. the expected current Repository state, where applicable;
4. the resulting content or its Content Hash;
5. the submitting Application or authority;
6. the relevant Permission Grant; and
7. its Operation-specific conditions.

### Rationale

These information elements make the requested change targetable, attributable and independently validatable while preserving the source alternatives and the “where applicable” qualification for expected state.

### Source

- REM-07-068
- REM-07-069
- REM-07-070
- REM-07-071
- REM-07-072
- REM-07-073
- REM-07-074
- `design-notes/07-commit-and-verification-model.md`, Section 5

### Related Invariants

- CI-05
- CI-06
- CI-07
- CI-08
- AI-02
- AI-03
- AI-07

---

# 4. Non-Normative Material Accounting

## REM-07-075 — Illustrative Operation JSON

The example update Operation and its illustrative field names remain non-normative. It does not select a canonical serialisation or constrain equivalent protocol representations, and it generates no `REL-COM` identifier.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-012 | REM-07-042–055 | Fourteen source-defined core components retained as one complete enumerated component requirement |
| REL-COM-013 | REM-07-056 | Operation definition retained one-to-one |
| REL-COM-014 | REM-07-057–067 | Eleven baseline Operation types consolidated at their shared `SHOULD` strength; “at least” retains extensibility |
| REL-COM-015 | REM-07-068–074 | Seven mandatory Operation information elements consolidated with alternatives and applicability qualification retained |

`REM-07-075` is explicitly accounted for as non-normative material. Every other identifier from `REM-07-042` through `REM-07-074` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 4–5 are covered.
- REM coverage begins at `REM-07-042` and ends at `REM-07-075`.
- No Section 6 validation requirement is included.
- All 34 REM identifiers are normatively represented or explicitly accounted for.

### Numbering verification

- Previous catalogue endpoint: `REL-COM-011`.
- Current range: `REL-COM-012` through `REL-COM-015`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Core components and Operation information remain `MUST`.
- The v0.1 Operation baseline remains `SHOULD`.
- “At least”, “where applicable”, content-or-hash and Application-or-authority alternatives remain visible.

### Status verification

- The covered range contains no open design question or provisional v0.1 decision.
- The illustrative JSON remains non-normative and does not select canonical field names or serialisation.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-07 identifiers and the authoritative design-note section.

---

# Editorial Review Notes

Part 2 establishes the complete component inventory and Operation baseline without importing the validation process defined in Section 6.

The Sections 4–5 boundary is coherent: it completes the model vocabulary and requested-change structure before the Repository evaluates acceptance.

This part is ready for founder review and later assembly into the eventual `EA-05-07 — Commit and Verification Requirements Catalogue v1.0`.
