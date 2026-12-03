# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 16 — Clock Uncertainty and Temporal Metadata

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines clock-tolerance requirements, optional temporal observations, and ancestry-first Repository ordering.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 28 and verified REM-07 requirements `REM-07-241` through `REM-07-247`. Historical Identity authority begins in Part 17.

---

# 3. Requirements

---

## REL-COM-086

### Title

Clock Inaccuracy Tolerance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Commit verification **MUST** account for the possibility that Provider and device clocks are inaccurate.

### Rationale

Distributed clocks cannot be assumed exact, so verification must not derive canonical validity from an unrealistic clock-accuracy premise.

### Source

- REM-07-241
- `design-notes/07-commit-and-verification-model.md`, Section 28

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-087

### Title

Small Timestamp Difference Is Not Invalidity Proof

**Level:** Compliance

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** treat small timestamp differences alone as proof that a Commit is invalid.

### Rationale

Minor clock skew is expected and does not independently establish malformed authority, ancestry or state.

### Source

- REM-07-242
- `design-notes/07-commit-and-verification-model.md`, Section 28

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-088

### Title

Optional Temporal Observation Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The Relay Protocol **MAY** record:

1. signer-claimed time;
2. Provider-received time;
3. Witness-observed time; and
4. clock source, where available.

### Rationale

Multiple observations can strengthen auditability while preserving the provenance and availability qualification of each value.

### Source

- REM-07-243
- REM-07-244
- REM-07-245
- REM-07-246
- `design-notes/07-commit-and-verification-model.md`, Section 28

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-COM-089

### Title

Ancestry-First Canonical Ordering

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Repository **MUST** establish canonical ordering primarily through Commit ancestry rather than timestamps.

### Rationale

Signed predecessor linkage remains authoritative despite missing, skewed or conflicting clocks.

### Source

- REM-07-247
- `design-notes/07-commit-and-verification-model.md`, Section 28

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

# 4. Editorial QA

- Covered source: Section 28; `REM-07-241`–`247`.
- Previous endpoint: `REL-COM-085`; current range: `REL-COM-086`–`089`.
- All seven REM entries appear in a Source field.
- Clock inaccuracy remains a mandatory verification consideration.
- Small timestamp differences remain insufficient at `SHOULD NOT`.
- Temporal observations remain optional and clock source remains qualified by availability.
- Section 29 is not included.

---

# Editorial Review Notes

Part 16 makes temporal evidence useful without allowing clock uncertainty to displace cryptographic ancestry.
