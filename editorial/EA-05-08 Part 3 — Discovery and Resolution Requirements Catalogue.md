# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 3 — Resolution Trust Controls

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the minimum trust boundary for accepting an Identity Document and its Service Locations during resolution.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers source Section 6 and verified REM-08 requirements `REM-08-046` through `REM-08-053`.

Section 7 and later Discovery semantics are intentionally deferred.

---

# 3. Requirements

---

## REL-RES-016

### Title

Unauthenticated Service Location Prohibition

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A resolver **MUST NOT** trust a Service Location merely because a server returned it.

### Rationale

Server possession or response delivery does not establish that an endpoint is authorised for the requested Relay Identity.

### Source

- REM-08-046
- `design-notes/08-discovery-and-resolution-model.md`, Section 6

### Related Invariants

- CI-03
- CI-08
- AI-01
- AI-06

---

## REL-RES-017

### Title

Identity Document and Service Verification Checks

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Before trusting resolved operational information, a resolver **SHOULD** verify that:

1. the Identity Document names the requested Relay Identifier;
2. the Identity Document is correctly signed;
3. the signing authority was valid;
4. the Identity Document supersedes the previous valid document;
5. the requested Handle is genuinely linked to the Relay Identity;
6. the Service Locations belong to the current Identity Document; and
7. the Identity Document is not known to be revoked or superseded.

### Rationale

The checks bind the response to the requested identity, valid authority, document continuity, verified naming, current Service authority and acceptable lifecycle status.

### Source

- REM-08-047
- REM-08-048
- REM-08-049
- REM-08-050
- REM-08-051
- REM-08-052
- REM-08-053
- `design-notes/08-discovery-and-resolution-model.md`, Section 6

### Related Invariants

- CI-01
- CI-03
- CI-08
- CI-10
- AI-01
- AI-02
- AI-06

---

# 4. Non-Normative Material Accounting

The covered range contains no independently extracted non-normative entry.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-016 | REM-08-046 | Server-response trust prohibition retained one-to-one |
| REL-RES-017 | REM-08-047–053 | Seven resolver checks consolidated at shared `SHOULD` strength |

Every identifier from `REM-08-046` through `REM-08-053` appears in a Source field.

---

# 6. Editorial QA

### Coverage verification

- Source Section 6 is covered.
- REM coverage begins at `REM-08-046` and ends at `REM-08-053`.
- No Section 7 requirement is included.

### Numbering verification

- Previous catalogue endpoint: `REL-RES-015`.
- Current range: `REL-RES-016` through `REL-RES-017`.
- The cumulative sequence is continuous and unique.

### Normative-strength verification

- Unauthenticated Service Location trust remains prohibited.
- All seven source trust checks remain recommendations rather than unconditional acceptance requirements.

### Traceability verification

Every catalogue requirement cites all contributing verified REM-08 identifiers and Section 6.

---

# Editorial Review Notes

Part 3 establishes that resolution evidence is verified rather than trusted merely because it was returned by a server.

This part is ready for founder review and later assembly into the eventual `EA-05-08 — Discovery and Resolution Requirements Catalogue v1.0`.
