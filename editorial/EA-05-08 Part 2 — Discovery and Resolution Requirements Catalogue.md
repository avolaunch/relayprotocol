# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 2 — Resolution Inputs, Routing and Successful Output Baseline

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines how Relay Identifiers, Handles, Record URIs, historical Service URLs and Application-local aliases lead to authoritative resolution, and establishes the recommended information baseline for successful Identity resolution.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers source Sections 4–5 and verified REM-08 requirements `REM-08-025` through `REM-08-045`.

It defines normative requirements governing:

- direct Relay Identifier resolution;
- Handle-to-identifier-to-document resolution order;
- Record URI resolution through the current Repository;
- signed migration responses from former Providers;
- Application-local aliases and their authority boundary; and
- the successful Identity-resolution output baseline.

Section 6 and later trust requirements are intentionally deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-RES-009

### Title

Direct Relay Identifier Resolution

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Identifier **SHOULD** resolve directly to its current valid Identity Document.

### Rationale

The permanent identifier should provide the shortest authoritative path to current operational identity state without depending on a Handle or former Provider.

### Source

- REM-08-026
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-010

### Title

Handle Resolution Sequence

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A human-readable Handle **MUST** first resolve to a Relay Identifier and then to the current valid Identity Document.

### Rationale

The sequence keeps the Handle a replaceable name while the Relay Identifier supplies durable identity continuity and the Identity Document supplies current authority.

### Source

- REM-08-027
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-011

### Title

Record URI Resolution Sequence

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

When resolving a Record URI, a resolver **MUST**:

1. extract the Relay Identifier;
2. resolve the Relay Identity's current Repository Service Location; and
3. request the Relay Record from that current Repository.

### Rationale

Resolving the identity before locating the Repository preserves Record URI continuity when the Provider or Repository endpoint changes.

### Source

- REM-08-028
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-01
- CI-05
- CI-08
- AI-04

---

## REL-RES-012

### Title

Historical Service Migration Response

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A former Provider **MAY** return a signed migration response that points from a historical Service URL to the current Identity Document or Service Location.

### Rationale

A signed migration response can help stale clients recover current routing while remaining subordinate to verification of identity authority.

### Source

- REM-08-029
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-RES-013

### Title

Application-Local Identity Alias

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** store a local alias for a Relay Identity.

### Rationale

Applications may offer local naming convenience without changing the protocol identity or requiring a globally standardised alias.

### Source

- REM-08-030
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-014

### Title

Application Alias Authority Boundary

**Level:** Application

**Normative Keyword:** **MUST / MUST NOT**

### Statement

An Application-specific alias **MUST** ultimately resolve to a Relay Identifier and **MUST NOT** become a separate Identity authority.

### Rationale

The alias can improve local usability but cannot fork identity continuity or displace the Relay Identifier's authority role.

### Source

- REM-08-031
- REM-08-032
- `design-notes/08-discovery-and-resolution-model.md`, Section 4

### Related Invariants

- CI-01
- CI-11
- AI-01
- AI-06

---

## REL-RES-015

### Title

Successful Identity Resolution Output Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A successful Identity resolution **SHOULD** return or reference:

1. the Relay Identifier;
2. the current Identity Document;
3. the Identity Document version;
4. the Identity Document integrity hash;
5. the current valid keys;
6. the current Service Locations;
7. the verified Handles;
8. the supported protocol versions;
9. the resolution time;
10. migration or recovery status; and
11. verification evidence.

### Rationale

The baseline supplies durable identity, current authority, integrity, key, routing, naming, version, freshness, continuity and verification information while allowing transport-specific representations.

### Source

- REM-08-033
- REM-08-034
- REM-08-035
- REM-08-036
- REM-08-037
- REM-08-038
- REM-08-039
- REM-08-040
- REM-08-041
- REM-08-042
- REM-08-043
- `design-notes/08-discovery-and-resolution-model.md`, Section 5

### Related Invariants

- CI-01
- CI-03
- CI-08
- AI-01
- AI-04

---

# 4. Non-Normative and Provisional Material Accounting

## REM-08-025 — Illustrative Input Categories

The listed Relay Identifier, Handle, Record URI, historical Service URL and Application-specific alias remain example resolver inputs. The source does not require every resolver profile to expose every input form.

## REM-08-044 — Illustrative Resolution JSON

The example result object and its field names remain non-normative. They do not standardise a response schema.

## REM-08-045 — Provisional Transport Boundary

The exact Discovery and Resolution transport format remains provisional and unresolved. This catalogue part selects no transport, encoding, endpoint or response schema.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-009 | REM-08-026 | Direct identifier resolution retained one-to-one |
| REL-RES-010 | REM-08-027 | Mandatory Handle resolution order retained one-to-one |
| REL-RES-011 | REM-08-028 | Three-step Record URI sequence retained in source order |
| REL-RES-012 | REM-08-029 | Former-Provider migration response retained as permission |
| REL-RES-013 | REM-08-030 | Local-alias storage retained as permission |
| REL-RES-014 | REM-08-031–032 | Durable-reference requirement and authority prohibition combined without weakening either |
| REL-RES-015 | REM-08-033–043 | Eleven successful-resolution output items consolidated at shared `SHOULD` strength |

`REM-08-025` and `REM-08-044` are explicitly accounted for as non-normative material. `REM-08-045` remains explicitly provisional. Every other identifier from `REM-08-026` through `REM-08-043` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Sections 4–5 are covered.
- REM coverage begins at `REM-08-025` and ends at `REM-08-045`.
- No Section 6 trust requirement is included.
- All 21 REM identifiers are represented or explicitly accounted for.

### Numbering verification

- Previous catalogue endpoint: `REL-RES-008`.
- Current range: `REL-RES-009` through `REL-RES-015`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Direct Relay Identifier resolution and the output baseline remain `SHOULD`.
- Handle and Record URI routing order remain `MUST`.
- Historical migration responses and local aliases remain `MAY`.
- Application aliases must resolve to Relay Identifiers and cannot become separate Identity authority.

### Status verification

- The exact transport format remains explicitly provisional and unresolved.
- Illustrative inputs and JSON remain non-normative.
- No transport or schema decision is introduced.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-08 identifiers and the authoritative design-note section.

---

# Editorial Review Notes

Part 2 completes the input-routing and output-baseline layer without selecting a transport representation.

The Sections 4–5 boundary is coherent and ends before Section 6 introduces trust assumptions and authority controls.

This part is ready for founder review and later assembly into the eventual `EA-05-08 — Discovery and Resolution Requirements Catalogue v1.0`.
