# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 5 — Handles and Domain Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the human-readable Handle layer, its authority boundary, and the optional and recommended controls for domain-based Handle verification.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers source Sections 8–10 and verified REM-08 requirements `REM-08-061` through `REM-08-075`.

Section 11 and later HTTPS verification requirements are intentionally deferred.

---

# 3. Requirements

---

## REL-RES-024

### Title

Human-Readable Handle Purpose

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Handle **MUST** be treated as a human-readable usability layer for a Relay Identity.

### Rationale

Handles make identities usable by people while remaining distinct from the permanent protocol identifier.

### Source

- REM-08-061
- `design-notes/08-discovery-and-resolution-model.md`, Section 8

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-025

### Title

Handle Is Not the Permanent Identity Anchor

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Handle **MUST NOT** be treated as the permanent Identity anchor.

### Rationale

Handles can change or be reassigned; treating one as the permanent anchor would break continuity and transfer history incorrectly.

### Source

- REM-08-064
- `design-notes/08-discovery-and-resolution-model.md`, Section 8

### Related Invariants

- CI-01
- CI-05
- AI-01

---

## REL-RES-026

### Title

Handle-to-Identifier Resolution

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Handle **MUST** resolve to a Relay Identifier.

### Rationale

The Relay Identifier supplies the durable identity reference behind the replaceable human-readable Handle.

### Source

- REM-08-065
- `design-notes/08-discovery-and-resolution-model.md`, Section 8

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-027

### Title

Handle Possession Does Not Establish Identifier Authority

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Identifier **MUST NOT** derive its authority solely from continued possession of a Handle.

### Rationale

Loss, expiry, transfer or compromise of a Handle must not transfer or extinguish protocol-level identity authority.

### Source

- REM-08-066
- `design-notes/08-discovery-and-resolution-model.md`, Section 8

### Related Invariants

- CI-01
- CI-08
- CI-11
- AI-01
- AI-06

---

## REL-RES-028

### Title

Domain-Based Handle Verification

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A domain-based Handle **MAY** be verified through DNS or a well-known resource.

### Rationale

Domain-controlled publication can bind a human-readable domain Handle to a Relay Identity without making one Relay Provider the sole naming authority.

### Source

- REM-08-067
- `design-notes/08-discovery-and-resolution-model.md`, Section 9

### Related Invariants

- CI-01
- CI-03
- AI-01
- AI-04

---

## REL-RES-029

### Title

Optional DNS Handle Checks

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

When verifying a domain-based Handle through DNS, a resolver **MAY** verify that:

1. the DNS record is published under the expected domain;
2. the Relay Identifier declared in DNS matches the Identity Document; and
3. the Identity Document also lists the domain as a verified Handle.

### Rationale

The checks test correct publication location, identifier consistency and the identity-side claim while preserving the source's optional verification strength.

### Source

- REM-08-072
- REM-08-073
- REM-08-074
- `design-notes/08-discovery-and-resolution-model.md`, Section 10

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-030

### Title

Bidirectional Domain-Handle Verification

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Domain-based Handle verification **SHOULD** establish both that the domain points to the Relay Identity and that the Relay Identity claims the domain.

### Rationale

Bidirectional evidence reduces impersonation and prevents a one-sided domain or Identity Document claim from being treated as a complete binding.

### Source

- REM-08-075
- `design-notes/08-discovery-and-resolution-model.md`, Section 10

### Related Invariants

- CI-01
- CI-08
- AI-01
- AI-06

---

# 4. Non-Normative and Unresolved Material Accounting

## REM-08-062 — Illustrative Handle Forms

Domain-like, federated and Relay-domain forms remain non-normative examples.

## REM-08-063 — Open Handle Syntax

The final Relay Handle syntax remains unresolved. This catalogue part does not select a domain, federated, Relay-domain or other syntax.

## REM-08-068–071 — Domain and DNS Examples

The example domain Handle, candidate domain-verification methods, Provider-independence analysis and illustrative `_relay` TXT record remain non-normative. No DNS label, record schema, HTTPS resource or mandatory verification mechanism is selected.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-024 | REM-08-061 | Human-usability purpose retained |
| REL-RES-025 | REM-08-064 | Permanent-anchor prohibition retained |
| REL-RES-026 | REM-08-065 | Handle-to-identifier mapping retained |
| REL-RES-027 | REM-08-066 | Handle-possession authority boundary retained |
| REL-RES-028 | REM-08-067 | DNS or well-known verification permission retained |
| REL-RES-029 | REM-08-072–074 | Three optional DNS checks consolidated at shared `MAY` strength |
| REL-RES-030 | REM-08-075 | Bidirectional verification recommendation retained |

`REM-08-062` and `REM-08-068` through `REM-08-071` are accounted for as non-normative. `REM-08-063` remains an Open Question. Every other identifier from `REM-08-061` through `REM-08-075` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 8–10 are covered.
- REM coverage begins at `REM-08-061` and ends at `REM-08-075`.
- No Section 11 requirement is included.

### Numbering verification

- Previous catalogue endpoint: `REL-RES-023`.
- Current range: `REL-RES-024` through `REL-RES-030`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Handle purpose and Handle-to-identifier resolution remain mandatory.
- Permanent-anchor and sole-possession authority interpretations remain prohibited.
- Domain verification and the three DNS checks remain permissions.
- Bidirectional verification remains recommended.

### Status verification

- Final Handle syntax remains unresolved.
- Handle-form, method and DNS-record examples remain non-normative.
- No open syntax question is resolved editorially.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-08 identifiers and the authoritative source section.

---

# Editorial Review Notes

Part 5 preserves Handles as useful, verifiable human-readable references without allowing Handle possession, syntax or search visibility to replace Relay Identifier authority.

This part is ready for founder review and later assembly into the eventual `EA-05-08 — Discovery and Resolution Requirements Catalogue v1.0`.
