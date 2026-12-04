# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 47 — Source and Destination Migration Comparison

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines recommended cross-Provider comparison values and establishes that cryptographic roots provide stronger migration evidence than count equality alone.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 70 and verified REM-07 requirements `REM-07-481` through `REM-07-487`.

---

# 3. Requirements

---

## REL-COM-231

### Title

Repository Identifier Comparison

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Before migration activation, the Source and Destination Providers **SHOULD** report the same Repository Identifier.

### Rationale

Agreement supplies independently traceable cross-Provider evidence that the Destination represents the intended migrated Repository state.

### Source

- REM-07-481
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-232

### Title

Final Repository Head Comparison

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Before migration activation, the Source and Destination Providers **SHOULD** report the same final Repository Head.

### Rationale

Agreement supplies independently traceable cross-Provider evidence that the Destination represents the intended migrated Repository state.

### Source

- REM-07-482
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-233

### Title

Repository State Root Comparison

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Before migration activation, the Source and Destination Providers **SHOULD** report the same Repository State Root.

### Rationale

Agreement supplies independently traceable cross-Provider evidence that the Destination represents the intended migrated Repository state.

### Source

- REM-07-483
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-234

### Title

Record Count Comparison

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Before migration activation, the Source and Destination Providers **SHOULD** report the same Record count.

### Rationale

Agreement supplies independently traceable cross-Provider evidence that the Destination represents the intended migrated Repository state.

### Source

- REM-07-484
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-235

### Title

Blob Manifest Root Comparison

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

Before migration activation, the Source and Destination Providers **SHOULD** report the same Blob manifest root.

### Rationale

Agreement supplies independently traceable cross-Provider evidence that the Destination represents the intended migrated Repository state.

### Source

- REM-07-485
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-236

### Title

Count Equality Is Not Sufficient Migration Proof

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat equal Record or Blob counts alone as sufficient proof of migrated-state equality.

### Rationale

Equal counts can conceal missing, substituted or altered content and therefore cannot establish state equality without stronger integrity evidence.

### Source

- REM-07-486
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

## REL-COM-237

### Title

Cryptographic Roots as Stronger Migration Evidence

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Migration comparison **SHOULD** use cryptographic roots as stronger evidence than count equality.

### Rationale

State and manifest roots bind the compared content more strongly than aggregate counts and better expose altered or substituted state.

### Source

- REM-07-487
- `design-notes/07-commit-and-verification-model.md`, Section 70

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. This part does not define comparison transport, reporting format or a new root-construction algorithm.

---

# 5. Editorial QA

- Covered source: Section 70; `REM-07-481`–`487`.
- Previous endpoint: `REL-COM-230`; current range: `REL-COM-231`–`237`.
- All seven REM entries are represented.
- All five cross-Provider values remain independently traceable and retain `SHOULD`.
- Count equality remains expressly insufficient at `MUST NOT`.
- Cryptographic roots remain recommended as stronger evidence, not described as the only comparison.
- No comparison API, report schema or root algorithm is invented.

---

# Editorial Review Notes

Part 47 preserves cross-Provider consistency checks while preventing aggregate counts from being mistaken for cryptographic equality.