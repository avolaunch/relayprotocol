# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 8 — Handle Status, Verification Claims and Binding Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines precise Handle-verification claims and the evidence a valid Handle Binding should contain or prove.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 14–15 and verified requirements `REM-08-100` through `REM-08-113`.

Section 16 and later bidirectional-verification requirements are deferred.

---

# 3. Requirements

---

## REL-RES-042

### Title

Precise Handle Verification Badge

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

A displayed Handle-verification badge **SHOULD** identify the property or control that was verified.

### Rationale

A precise badge avoids converting proof of domain or Handle control into an unsupported claim about the person behind the identity.

### Source

- REM-08-101
- `design-notes/08-discovery-and-resolution-model.md`, Section 14

### Related Invariants

- CI-08
- AI-10

---

## REL-RES-043

### Title

Domain Control Is Not Legal-Identity Verification

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat verified domain control alone as automatic verification of legal Identity.

### Rationale

Control of a naming resource proves a scoped technical fact and does not establish the controller's legal identity.

### Source

- REM-08-103
- `design-notes/08-discovery-and-resolution-model.md`, Section 14

### Related Invariants

- CI-08
- AI-10

---

## REL-RES-044

### Title

Handle Binding Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Handle Binding **MUST** link a Handle to a Relay Identifier.

### Rationale

The binding connects a replaceable human-readable reference to the durable protocol identity.

### Source

- REM-08-104
- `design-notes/08-discovery-and-resolution-model.md`, Section 15

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-045

### Title

Handle Binding Evidence Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A valid Handle Binding **SHOULD** contain or prove:

1. the Handle;
2. the Relay Identifier;
3. the issue time;
4. the verification method;
5. the current status;
6. proof from the Handle authority; and
7. acknowledgement in the Identity Document.

### Rationale

The evidence baseline binds name, identity, time, method, lifecycle status and both sides of authority into a verifiable association.

### Source

- REM-08-105
- REM-08-106
- REM-08-107
- REM-08-108
- REM-08-109
- REM-08-111
- REM-08-112
- `design-notes/08-discovery-and-resolution-model.md`, Section 15

### Related Invariants

- CI-01
- CI-08
- AI-01
- AI-02

---

## REL-RES-046

### Title

Optional Handle Binding Expiration

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Handle Binding **MAY** contain or prove an expiration.

### Rationale

Some Handle authorities or naming profiles may support expiry while others may use different lifecycle controls.

### Source

- REM-08-110
- `design-notes/08-discovery-and-resolution-model.md`, Section 15

### Related Invariants

- CI-01
- CI-08
- AI-01

---

# 4. Non-Normative Material Accounting

- `REM-08-100`: asserted, pending, verified, expired, revoked, released, disputed and historical remain illustrative status values rather than a closed enumeration.
- `REM-08-102`: example badge wording remains non-normative.
- `REM-08-113`: the example Handle-Binding JSON and field names remain non-normative.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-042 | REM-08-101 | Badge precision recommendation retained |
| REL-RES-043 | REM-08-103 | Legal-Identity overclaim prohibition retained |
| REL-RES-044 | REM-08-104 | Handle Binding definition retained |
| REL-RES-045 | REM-08-105–109, 111–112 | Seven recommended evidence elements consolidated |
| REL-RES-046 | REM-08-110 | Optional expiration retained separately |

All other covered REM identifiers are explicitly accounted for as non-normative.

---

# 6. Editorial QA

- Coverage: Sections 14–15; `REM-08-100`–`113`.
- Numbering: `REL-RES-042`–`046`, continuous after `REL-RES-041`.
- Badge precision and core binding evidence remain recommendations.
- Domain control is not promoted into legal-Identity verification.
- Binding expiration remains optional.
- No status enumeration or JSON schema is standardised.

---

# Editorial Review Notes

This part makes Handle verification specific and evidence-based without overclaiming legal identity.

This part is ready for founder review and later catalogue assembly.
