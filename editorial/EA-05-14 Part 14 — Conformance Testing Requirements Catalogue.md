# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 14 — Mirror Routing and Blob Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines mirror routing and blob tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-14-108–112`.

---

# 3. Requirements

---

## REL-TST-104

### Title

No canonical writes to read-only Mirror

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

When resolution identifies a canonical write Provider and a read-only Mirror, the Client **MUST NOT** submit canonical writes to the Mirror.

### Rationale

This requirement preserves canonical write routing, Blob integrity, stable identity and authority-bound access.

### Source

- REM-14-108
- `design-notes/14-conformance-testing-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-08
- CI-09

---

## REL-TST-105

### Title

Transferred Blob integrity verification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A receiver **MUST** verify the declared cryptographic hash of a transferred Blob.

### Rationale

This requirement preserves canonical write routing, Blob integrity, stable identity and authority-bound access.

### Source

- REM-14-109
- `design-notes/14-conformance-testing-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-08
- CI-09

---

## REL-TST-106

### Title

Blob identity across location change

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a Blob moves to a new storage endpoint, its Blob Identifier and the referencing Record URI **MUST** remain unchanged.

### Rationale

This requirement preserves canonical write routing, Blob integrity, stable identity and authority-bound access.

### Source

- REM-14-110
- `design-notes/14-conformance-testing-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-08
- CI-09

---

## REL-TST-107

### Title

Restricted Blob access remains authority-bound

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

An unauthorised Client **MUST** be denied access to a restricted Blob even when it knows the storage URL; knowledge of that URL **MUST NOT** be treated as authority.

### Rationale

This requirement preserves canonical write routing, Blob integrity, stable identity and authority-bound access.

### Source

- REM-14-111
- `design-notes/14-conformance-testing-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-08
- CI-09

---

## REL-TST-108

### Title

Referenced Blob deletion boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Blob referenced by two Records **MUST NOT** be physically deleted while one valid reference remains.

### Rationale

This requirement preserves canonical write routing, Blob integrity, stable identity and authority-bound access.

### Source

- REM-14-112
- `design-notes/14-conformance-testing-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-08
- CI-09

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-108–112` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-14-108–112`.
- Numbering: `REL-TST-104–108`, continuous after `REL-TST-103`.
- Normative entries: 5; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 14 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
