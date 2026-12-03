# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 7 — Canonical Serialisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines deterministic canonical serialisation for hashing and signing while preserving representation neutrality until Relay v0.1 selects or defines its encoding.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 12 and verified REM-07 requirements `REM-07-122` through `REM-07-135`. Section 13 Content Hash requirements are deferred.

---

# 3. Requirements

---

## REL-COM-027

### Title

Deterministic Commit Bytes

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Commit representations used for cryptographic hashing **MUST** be deterministic, and the same logical Commit **MUST** produce the same bytes before hashing and signing.

### Rationale

Independent hashing and signature verification require implementations to derive identical bytes from the same logical Commit.

### Source

- REM-07-122
- REM-07-123
- `design-notes/07-commit-and-verification-model.md`, Section 12

### Related Invariants

- CI-08
- CI-10
- AI-02

---

## REL-COM-028

### Title

Canonical Serialisation Rules

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay canonical serialisation rules **MUST** define:

1. field ordering;
2. string encoding;
3. number representation;
4. date formatting;
5. Unicode normalisation;
6. omitted-value treatment;
7. null-value treatment;
8. array treatment; and
9. binary-reference treatment.

### Rationale

These dimensions can otherwise produce different byte sequences for logically equivalent data, breaking identifier, hash and signature interoperability.

### Source

- REM-07-124
- REM-07-125
- REM-07-126
- REM-07-127
- REM-07-128
- REM-07-129
- REM-07-130
- REM-07-131
- REM-07-132
- `design-notes/07-commit-and-verification-model.md`, Section 12

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12
- AI-02
- AI-09

---

## REL-COM-029

### Title

Developer-Facing JSON Representation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** use JSON as a developer-facing Commit representation.

### Rationale

Developer-facing JSON can improve implementation usability without making ordinary JSON serialisation the canonical signed byte representation.

### Source

- REM-07-133
- `design-notes/07-commit-and-verification-model.md`, Section 12

### Related Invariants

- CI-12

---

## REL-COM-030

### Title

Unconstrained JSON Is Not Canonical

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat ordinary unconstrained JSON serialisation alone as a sufficiently deterministic canonical Commit representation.

### Rationale

JSON does not independently settle ordering, encoding, number, Unicode, omission or null rules and therefore cannot ensure reproducible bytes without an additional canonical profile.

### Source

- REM-07-134
- `design-notes/07-commit-and-verification-model.md`, Section 12

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-031

### Title

Relay v0.1 Canonical Encoding Decision

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay v0.1 **MUST** select or define a canonical encoding.

### Rationale

Interoperable Commit identifiers and signatures require one reproducible v0.1 encoding decision even though the authoritative source has not yet selected the encoding.

### Source

- REM-07-135
- `design-notes/07-commit-and-verification-model.md`, Section 12

### Related Invariants

- CI-08
- CI-10
- CI-12
- AI-02

---

# 4. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-COM-027 | REM-07-122–123 | Deterministic representation and identical-byte outcome combined |
| REL-COM-028 | REM-07-124–132 | Nine required canonicalisation dimensions consolidated |
| REL-COM-029 | REM-07-133 | Developer-facing JSON permission retained |
| REL-COM-030 | REM-07-134 | Unconstrained-JSON prohibition retained |
| REL-COM-031 | REM-07-135 | v0.1 encoding-selection obligation retained without selecting an answer |

All fourteen covered REM entries appear in a Source field.

---

# 5. Editorial QA

- Covered source: Section 12; `REM-07-122`–`135`.
- Previous endpoint: `REL-COM-026`; current range: `REL-COM-027`–`031`.
- Determinism and encoding selection remain `MUST`.
- JSON remains permitted only as a developer-facing representation; unconstrained JSON remains insufficient.
- No canonical encoding is invented.
- No Section 13 requirement is included.

---

# Editorial Review Notes

Part 7 defines the interoperability constraints an eventual encoding must satisfy while leaving the encoding choice unresolved.
