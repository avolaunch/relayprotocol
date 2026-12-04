# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 4 — Discovery and Resolution Semantics

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates candidate-finding Discovery from cryptographically established Resolution and protects identity authority from search ranking.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers source Section 7 and verified REM-08 requirements `REM-08-054` through `REM-08-060`.

Section 8 and later Handle requirements are intentionally deferred.

---

# 3. Requirements

---

## REL-RES-018

### Title

Discovery and Resolution Distinction

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** distinguish Discovery from Resolution.

### Rationale

Candidate information and search results have different assurance from cryptographically established current identity state.

### Source

- REM-08-054
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-019

### Title

Discovery Semantic Boundary

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Discovery **MUST** be treated as finding possible information about a Relay Identity and **MUST NOT** be represented as cryptographic Resolution.

### Rationale

Discovery can identify candidates but does not by itself establish which current operational identity state is valid.

### Source

- REM-08-055
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-08
- AI-01
- AI-10

---

## REL-RES-020

### Title

Resolution Semantic Boundary

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Resolution **MUST** be treated as cryptographically establishing the current operational Identity Document for a specific Relay Identifier or verified Handle.

### Rationale

Resolution converts a durable or verified reference into authenticated current operational state rather than merely returning a plausible search candidate.

### Source

- REM-08-057
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-01
- CI-08
- AI-01
- AI-02

---

## REL-RES-021

### Title

Multiple Discovery Candidates

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Discovery **MAY** return several possible Identity results.

### Rationale

Names and profile information are not necessarily unique, so candidate discovery may legitimately be ambiguous.

### Source

- REM-08-058
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-022

### Title

Resolution Result Determinacy

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Resolution **SHOULD** produce one verified Identity result or a clear failure.

### Rationale

Consumers need to distinguish authenticated current identity state from ambiguity, conflict or inability to resolve.

### Source

- REM-08-059
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-08
- CI-10
- AI-01

---

## REL-RES-023

### Title

Search Ranking Authority Prohibition

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Search ranking **MUST NOT** become or determine Identity authority.

### Rationale

Relevance, popularity or commercial placement cannot replace cryptographic identity evidence.

### Source

- REM-08-060
- `design-notes/08-discovery-and-resolution-model.md`, Section 7

### Related Invariants

- CI-08
- CI-11
- AI-01
- AI-10

---

# 4. Non-Normative Material Accounting

## REM-08-056 — Illustrative Discovery Activities

Visible-name search, Handle discovery, public-profile location and possible-match identification remain non-normative examples. They do not limit Discovery methods or create additional catalogue requirements.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-018 | REM-08-054 | Discovery/Resolution distinction retained one-to-one |
| REL-RES-019 | REM-08-055 | Discovery definition and assurance boundary retained |
| REL-RES-020 | REM-08-057 | Cryptographic Resolution definition retained |
| REL-RES-021 | REM-08-058 | Multiple-candidate permission retained |
| REL-RES-022 | REM-08-059 | Verified-result-or-failure recommendation retained |
| REL-RES-023 | REM-08-060 | Search-ranking authority prohibition retained |

`REM-08-056` is explicitly accounted for as non-normative material. Every other identifier from `REM-08-054` through `REM-08-060` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Section 7 is covered.
- REM coverage begins at `REM-08-054` and ends at `REM-08-060`.
- No Section 8 Handle requirement is included.

### Numbering verification

- Previous catalogue endpoint: `REL-RES-017`.
- Current range: `REL-RES-018` through `REL-RES-023`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Relay's distinction remains `SHOULD`.
- Discovery and Resolution semantic definitions remain mandatory boundaries.
- Multiple Discovery results remain permitted.
- Resolution determinacy remains recommended.
- Search ranking remains prohibited from becoming Identity authority.

### Traceability verification

Every catalogue requirement cites its verified REM-08 source and Section 7.

---

# Editorial Review Notes

Part 4 prevents search and candidate discovery from being confused with cryptographically verified current identity state.

This part is ready for founder review and later assembly into the eventual `EA-05-08 — Discovery and Resolution Requirements Catalogue v1.0`.
