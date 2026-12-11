# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 5 — Deletion Accuracy, Fork Safety and Standard Export

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines deletion-state accuracy, Repository-fork handling, independent-verification information, Provider-independent export and complete-export contents.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-12-061–070`. Section 26 and later export-completeness requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-057

### Title

Deletion-state distinction

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish between:

1. an active Record;
2. a hidden Record;
3. a logically deleted Record;
4. a content-erased Record;
5. a Provider-restricted Record;
6. a legally withheld Record; and
7. an unavailable Record.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-061
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-058

### Title

No display-based deletion claim

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** report content as deleted merely because the Provider has stopped displaying it.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-062
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-059

### Title

Repository-fork detection and reporting

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** detect and report Repository forks.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-063
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-060

### Title

No unsupported canonical-branch selection

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

During an unresolved fork, a Provider **MUST NOT** silently choose a canonical branch without a valid resolution basis.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-064
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-061

### Title

Fork-safety support

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** support:

1. read-only safety mode;
2. branch inspection;
3. Resolution Commit processing; and
4. Controller-authorised reconciliation.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-065
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-062

### Title

Independent-verification information exposure

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** expose sufficient information for an independent verifier to check:

1. the Identity Document chain;
2. Commit ancestry;
3. Commit signatures;
4. Repository state;
5. Records;
6. Blobs;
7. export integrity; and
8. migration integrity.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-066
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-063

### Title

Provider-controlled dashboard insufficiency

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Provider-controlled dashboard alone **MUST NOT** be treated as independent verification.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-067
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-064

### Title

Provider-independent standard export

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** support a documented Provider-independent Relay export.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-068
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-065

### Title

No source-Provider dependency for export use

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A compliant Relay export **MUST NOT** require:

1. proprietary Provider software to read;
2. an active paid subscription to verify;
3. an Application-specific account;
4. access to undocumented internal APIs; or
5. continued operation of the source Provider.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-069
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

## REL-PRV-066

### Title

Complete-export contents

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A complete Relay export **MUST** include or validly reference:

1. the Relay Identifier;
2. the Repository Identifier;
3. Identity Document information;
4. Repository metadata;
5. the current Repository Head;
6. Commit history required by the declared profile;
7. Records;
8. Tombstones;
9. Blobs or a Blob manifest;
10. Schemas or verifiable Schema references;
11. Application Grant metadata required for continuity;
12. integrity data;
13. an export manifest; and
14. a completeness declaration.

### Rationale

This requirement preserves accurate deletion state, safe fork handling, independent verification and Provider-independent complete export.

### Source

- REM-12-070
- `design-notes/12-provider-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-03
- CI-07
- CI-08
- CI-09

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

No deletion-state encoding, fork-resolution algorithm, verification interface, export serialisation or transport is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-061–070` appears in a Source field. All deletion states, fork controls, verifier inputs, prohibited export dependencies and complete-export content categories remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-12-061–070`.
- Numbering: `REL-PRV-057–066`.
- Normative entries: 10.
- Deletion remains distinct from display suppression.
- Unresolved forks cannot be silently canonicalised without valid resolution basis.
- Fork-safety capabilities retain recommendation strength.
- Provider-controlled dashboards alone do not establish independent verification.
- Complete exports retain declared-profile and continuity qualifications.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 5 makes deletion, canonicality and export completeness independently auditable without choosing fork resolution or export encoding.

This part is ready for founder review and later canonical assembly.
