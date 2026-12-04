# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 6 — HTTPS and Provider-Issued Handle Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines HTTPS-based Handle publication controls and the continuity rules for Provider-issued Handles.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 11–12 and verified requirements `REM-08-076` through `REM-08-089`.

Sections 13 and later are deferred.

---

# 3. Requirements

---

## REL-RES-031

### Title

HTTPS Identity Information Publication

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A domain **MAY** publish Relay Identity resolution information at a standard HTTPS location.

### Rationale

HTTPS publication provides a domain-controlled path for Handle verification while allowing the exact resource profile to remain provisional.

### Source

- REM-08-076
- `design-notes/08-discovery-and-resolution-model.md`, Section 11

### Related Invariants

- CI-01
- CI-03
- AI-01

---

## REL-RES-032

### Title

HTTPS Transport Security

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

HTTPS-based Handle verification **SHOULD** require valid transport security.

### Rationale

Domain publication cannot provide useful evidence if the transport channel is not authenticated and protected.

### Source

- REM-08-079
- `design-notes/08-discovery-and-resolution-model.md`, Section 11

### Related Invariants

- CI-08
- AI-01
- AI-06

---

## REL-RES-033

### Title

Additional Signed HTTPS Evidence

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

HTTPS-based Handle verification **SHOULD** be supported by additional signed Identity evidence where available.

### Rationale

Signed identity evidence adds defence in depth beyond control of the HTTPS publication channel.

### Source

- REM-08-080
- `design-notes/08-discovery-and-resolution-model.md`, Section 11

### Related Invariants

- CI-08
- AI-01
- AI-06

---

## REL-RES-034

### Title

Provider-Issued Handle

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY** issue a Provider-based Handle.

### Rationale

Provider-issued Handles can simplify onboarding while remaining less portable than independently controlled naming.

### Source

- REM-08-081
- `design-notes/08-discovery-and-resolution-model.md`, Section 12

### Related Invariants

- CI-01
- CI-03
- AI-01

---

## REL-RES-035

### Title

Provider-Handle Departure Outcomes

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

When a user leaves the issuing Provider, the Provider-based Handle **MAY**:

1. be retired;
2. redirect temporarily; or
3. be replaced when the user adopts another Handle.

### Rationale

The Handle lifecycle may vary after departure, but none of these outcomes changes the underlying Relay Identity.

### Source

- REM-08-085
- REM-08-086
- REM-08-087
- `design-notes/08-discovery-and-resolution-model.md`, Section 12

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-RES-036

### Title

Identifier Continuity After Provider-Handle Loss

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Identifier **MUST** remain unchanged when a user leaves the Provider that issued a Handle.

### Rationale

Provider departure changes a naming facility, not the permanent protocol identity.

### Source

- REM-08-088
- `design-notes/08-discovery-and-resolution-model.md`, Section 12

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-RES-037

### Title

Provider-Handle Loss Is Not Identity Loss

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** treat loss of a Provider-issued Handle as loss of the Relay Identity.

### Rationale

Conflating Handle loss with Identity loss would break relationships, Records and continuity during Provider replacement.

### Source

- REM-08-089
- `design-notes/08-discovery-and-resolution-model.md`, Section 12

### Related Invariants

- CI-01
- CI-05
- AI-01
- AI-04

---

# 4. Non-Normative and Provisional Material Accounting

- `REM-08-077`: the well-known URL and example document remain non-normative.
- `REM-08-078`: the exact HTTPS location and structure remain provisional and unresolved.
- `REM-08-082`–`084`: the Provider Handle example and onboarding/independence analysis remain non-normative.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-031 | REM-08-076 | HTTPS publication permission retained |
| REL-RES-032–033 | REM-08-079–080 | Transport and signed-evidence recommendations retained separately |
| REL-RES-034 | REM-08-081 | Provider-Handle permission retained |
| REL-RES-035 | REM-08-085–087 | Three departure outcomes consolidated at shared `MAY` strength |
| REL-RES-036–037 | REM-08-088–089 | Identifier continuity and Application prohibition retained separately |

All covered REM identifiers are represented or explicitly accounted for.

---

# 6. Editorial QA

- Coverage: Sections 11–12; `REM-08-076`–`089`.
- Numbering: `REL-RES-031`–`037`, continuous after `REL-RES-030`.
- HTTPS publication and Provider Handles remain permissions.
- HTTPS security controls remain recommendations.
- Provider departure cannot change the Relay Identifier or be treated as Identity loss.
- The HTTPS resource profile remains provisional.

---

# Editorial Review Notes

This part preserves convenient Provider and domain publication mechanisms without allowing either to become the permanent identity.

This part is ready for founder review and later catalogue assembly.
