# REM-12 Part 4 — Provider Compliance Requirement Extraction Matrix (Sections 16–20)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 16–20 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-048`.

---

## Extraction scope

This part covers Repository Head availability, Commit-history integrity, unknown Schema and field preservation, and Record-version preservation.

Requirement identifiers continue at `REM-12-049`.

---

## REM-12-049 — Canonical Repository Head exposure

**Source**  
Section 16 states that the Provider must expose the current canonical Repository Head to authorised clients and verifiers.

**Requirement**  
A Provider **MUST** expose the current canonical Repository Head to authorised clients and verifiers.

**Classification**  
Repository compliance; Repository Head; authorised access.

---

## REM-12-050 — No incompatible canonical heads

**Source**  
Section 16 states that the Provider must not serve multiple incompatible heads as one canonical state.

**Requirement**  
A Provider **MUST NOT** serve multiple incompatible Repository Heads as one canonical state.

**Classification**  
Repository compliance; canonical state; fork prohibition.

---

## REM-12-051 — Known fork disclosure

**Source**  
Section 16 states that known fork conditions must be disclosed.

**Requirement**  
A Provider **MUST** disclose known fork conditions.

**Classification**  
Repository compliance; forks; disclosure.

---

## REM-12-052 — Commit-history support for verification level

**Source**  
Section 17 states that the Provider must preserve enough history and verification data for its declared level.

**Requirement**  
A Provider **MUST** preserve enough Commit history and verification data to support its declared verification level.

**Classification**  
Repository compliance; Commit history; verification level.

---

## REM-12-053 — Commit-history integrity prohibitions

**Source**  
Section 17 lists prohibited Commit-history changes.

**Requirement**  
A Provider **MUST NOT**:

1. reorder Commits;
2. silently remove accepted Commits;
3. rewrite Commit contents;
4. change signatures;
5. conceal known forks; or
6. fabricate historical ancestry.

**Classification**  
Repository compliance; Commit history; integrity prohibitions.

---

## REM-12-054 — Unknown valid Schema preservation

**Source**  
Section 18 states that a compliant Repository Provider must preserve unknown but structurally valid Schemas.

**Requirement**  
A compliant Repository Provider **MUST** preserve unknown but structurally valid Schemas.

**Classification**  
Repository compliance; unknown Schema; preservation.

---

## REM-12-055 — Unknown Schema support classifications

**Source**  
Section 18 lists classifications a Provider may apply to unknown Schemas.

**Requirement**  
A Provider **MAY** classify an unknown Schema as fully supported, read-only, preserve-only or unsupported for rendering.

**Classification**  
Repository compliance; Schema support level; permission.

---

## REM-12-056 — No convenience-based unknown Schema discard

**Source**  
Section 18 lists reasons that must not justify discarding an unknown Schema.

**Requirement**  
A Provider **MUST NOT** discard an unknown but structurally valid Schema merely because:

1. the Provider has no user interface for it;
2. the original Application is unavailable;
3. the Schema is commercially inconvenient; or
4. the Provider prefers another format.

**Classification**  
Repository compliance; unknown Schema; discard prohibition.

---

## REM-12-057 — Unknown extension-field preservation

**Source**  
Section 19 lists operations during which valid unknown extension fields must be preserved.

**Requirement**  
A Provider **MUST** preserve valid unknown extension fields during:

1. read and write operations;
2. export;
3. import;
4. backup;
5. migration; and
6. restoration.

**Classification**  
Repository compliance; unknown extensions; round-trip preservation.

---

## REM-12-058 — No silent extension removal

**Source**  
Section 19 states that API round trips must not silently remove unsupported extensions.

**Requirement**  
A Provider **MUST NOT** silently remove unsupported extensions when a Record is round-tripped through its API.

**Classification**  
Repository compliance; API round trip; extension integrity.

---

## REM-12-059 — Record-version preservation

**Source**  
Section 20 states that the Provider must preserve version information according to its declared retention profile.

**Requirement**  
A Provider **MUST** preserve Record-version information according to the declared history-retention profile.

**Classification**  
Repository compliance; Record version; retention profile.

---

## REM-12-060 — Minimum integrity evidence after erasure

**Source**  
Section 20 lists minimum integrity evidence required after earlier content is erased.

**Requirement**  
Where earlier content has been erased, a Provider **MUST** retain the minimum permitted integrity evidence, such as:

1. version number;
2. content hash;
3. deletion Commit;
4. Tombstone; and
5. authorising authority.

**Classification**  
Repository compliance; erased content; integrity evidence.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 16–20; Section 21 and later deletion-accuracy requirements are excluded.
- No fork-resolution algorithm, history period, Schema-support vocabulary encoding or erasure policy is selected.
- Preservation requirements remain qualified by structural validity, declared verification level and declared history-retention profile.

## Numbering verification

- Previous endpoint: `REM-12-048`.
- Current range: `REM-12-049` through `REM-12-060`.
- Twelve identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All fork, Commit-history, unknown-Schema, extension-field and version-evidence controls remain represented.
- Unknown-Schema classification permission remains separate from mandatory preservation.

## Normative-language verification

- Canonical Repository Head exposure remains authorised-scope limited.
- Incompatible heads cannot be presented as one canonical state.
- Commit history supports the declared verification level without rewriting or concealment.
- Unknown but structurally valid Schemas and fields survive operational round trips.
- Erasure retains the minimum permitted integrity evidence.

## Non-normative verification

- “Such as” integrity-evidence items do not select an exhaustive erasure format.

## Editorial verification

- Structural-validity and declared-profile qualifications remain intact.
- Commercial inconvenience does not permit Schema loss.
- Unsupported rendering does not weaken preserve-only behaviour.
