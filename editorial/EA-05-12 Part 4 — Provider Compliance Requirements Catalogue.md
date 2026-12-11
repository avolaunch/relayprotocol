# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 4 — Repository Heads, History and Unknown-Data Preservation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines canonical Repository Head exposure, fork disclosure, Commit-history integrity, unknown Schema and extension preservation, and retained Record-version evidence.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 16–20 and `REM-12-049–060`. Section 21 and later deletion-accuracy requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-045

### Title

Canonical Repository Head exposure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** expose the current canonical Repository Head to authorised clients and verifiers.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-049
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-046

### Title

No incompatible canonical heads

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** serve multiple incompatible Repository Heads as one canonical state.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-050
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-047

### Title

Known fork disclosure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** disclose known fork conditions.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-051
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-048

### Title

Commit-history support for verification level

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** preserve enough Commit history and verification data to support its declared verification level.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-052
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-049

### Title

Commit-history integrity prohibitions

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT**:

1. reorder Commits;
2. silently remove accepted Commits;
3. rewrite Commit contents;
4. change signatures;
5. conceal known forks; or
6. fabricate historical ancestry.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-053
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-050

### Title

Unknown valid Schema preservation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Repository Provider **MUST** preserve unknown but structurally valid Schemas.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-054
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-051

### Title

Unknown Schema support classifications

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** classify an unknown Schema as fully supported, read-only, preserve-only or unsupported for rendering.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-055
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-052

### Title

No convenience-based unknown Schema discard

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** discard an unknown but structurally valid Schema merely because:

1. the Provider has no user interface for it;
2. the original Application is unavailable;
3. the Schema is commercially inconvenient; or
4. the Provider prefers another format.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-056
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-053

### Title

Unknown extension-field preservation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** preserve valid unknown extension fields during:

1. read and write operations;
2. export;
3. import;
4. backup;
5. migration; and
6. restoration.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-057
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-054

### Title

No silent extension removal

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** silently remove unsupported extensions when a Record is round-tripped through its API.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-058
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-055

### Title

Record-version preservation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** preserve Record-version information according to the declared history-retention profile.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-059
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

## REL-PRV-056

### Title

Minimum integrity evidence after erasure

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Where earlier content has been erased, a Provider **MUST** retain the minimum permitted integrity evidence, such as:

1. version number;
2. content hash;
3. deletion Commit;
4. Tombstone; and
5. authorising authority.

### Rationale

This requirement preserves independently verifiable Repository history and lossless preservation of valid unknown or retained state.

### Source

- REM-12-060
- `design-notes/12-provider-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-07
- CI-08
- CI-09

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

The “such as” integrity-evidence items remain illustrative of permitted minimum evidence and do not select an exhaustive erasure format.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-049–060` appears in a Source field. Fork controls, declared verification levels, unknown-Schema support classification, round-trip extension preservation and minimum post-erasure integrity evidence remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-12-049–060`.
- Numbering: `REL-PRV-045–056`.
- Normative entries: 12.
- Canonical Repository Head exposure remains authorised-scope limited.
- Commit history remains adequate for the declared verification level.
- Unknown but structurally valid Schemas and fields survive operational round trips.
- Support classification permission does not weaken mandatory preservation.
- Post-erasure evidence remains minimum and permitted rather than a selected exhaustive format.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 4 preserves verifiable Repository continuity and lossless unknown-data handling without choosing support encodings, retention periods or erasure formats.

This part is ready for founder review and later canonical assembly.
