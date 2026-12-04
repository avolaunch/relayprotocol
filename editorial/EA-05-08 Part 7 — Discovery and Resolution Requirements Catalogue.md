# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 7 — Multiple Handles and Durable Application References

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines multiple-Handle support, Handle-specific metadata and the durable reference Applications retain beneath changing display names.

The authoritative design source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Section 13 and verified requirements `REM-08-090` through `REM-08-099`.

Section 14 and later status requirements are deferred.

---

# 3. Requirements

---

## REL-RES-038

### Title

Multiple Handles per Relay Identity

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** have multiple Handles.

### Rationale

An identity may need different human-readable references for domains, Providers or contexts without creating separate protocol identities.

### Source

- REM-08-090
- `design-notes/08-discovery-and-resolution-model.md`, Section 13

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-039

### Title

Handle-Specific Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Each Handle **MAY** have its own:

1. verification method;
2. status;
3. issue time;
4. expiration;
5. intended context; and
6. priority.

### Rationale

Independent metadata allows each Handle to carry its own evidence, lifecycle and presentation semantics.

### Source

- REM-08-092
- REM-08-093
- REM-08-094
- REM-08-095
- REM-08-096
- REM-08-097
- `design-notes/08-discovery-and-resolution-model.md`, Section 13

### Related Invariants

- CI-01
- CI-08
- AI-01

---

## REL-RES-040

### Title

Preferred Display Handle

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

One Handle **MAY** be designated as preferred for display.

### Rationale

A display preference helps Applications present one primary human-readable name without changing identifier authority.

### Source

- REM-08-098
- `design-notes/08-discovery-and-resolution-model.md`, Section 13

### Related Invariants

- CI-01
- AI-01

---

## REL-RES-041

### Title

Durable Application Identity Reference

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** store the Relay Identifier as the durable reference when displaying or using Handles.

### Rationale

Storing the Relay Identifier preserves continuity when a preferred, expired, revoked or Provider-issued Handle changes.

### Source

- REM-08-099
- `design-notes/08-discovery-and-resolution-model.md`, Section 13

### Related Invariants

- CI-01
- CI-05
- AI-01
- AI-04

---

# 4. Non-Normative Material Accounting

## REM-08-091 — Illustrative Multiple-Handle Forms

Domain-based, Provider-issued and short-form Handles remain examples and do not establish a closed Handle-form vocabulary.

---

# 5. Consolidation and Traceability Record

| Catalogue requirement | REM coverage | Treatment |
|---|---|---|
| REL-RES-038 | REM-08-090 | Multiple-Handle permission retained |
| REL-RES-039 | REM-08-092–097 | Six Handle-specific metadata permissions consolidated |
| REL-RES-040 | REM-08-098 | Preferred-display permission retained |
| REL-RES-041 | REM-08-099 | Durable-reference recommendation retained |

`REM-08-091` is explicitly accounted for as non-normative.

---

# 6. Editorial QA

- Coverage: Section 13; `REM-08-090`–`099`.
- Numbering: `REL-RES-038`–`041`, continuous after `REL-RES-037`.
- Multiple Handles, per-Handle metadata and preferred display remain permissions.
- Application storage of the Relay Identifier remains a recommendation.
- No example Handle form is standardised.

---

# Editorial Review Notes

This part permits flexible human-readable naming while keeping the Relay Identifier as the durable Application reference.

This part is ready for founder review and later catalogue assembly.
