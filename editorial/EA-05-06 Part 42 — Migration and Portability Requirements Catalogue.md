# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 42 — Basic Compliance Scenario

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the recommended outcome of the basic migration compliance test and accounts for the non-normative worked scenario.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 85 and verified REM-06 entries `REM-06-571` through `REM-06-572`.

The concrete Alice scenario remains illustrative and adds no independent protocol requirements.

---

# 3. Requirements

---

## REL-MIG-523

### Title

Basic Implementation Passes Compliance Test

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

A basic migration implementation **SHOULD** pass the Section 85 compliance test without changing the Relay Identity, record identifiers, relationships or canonical history.

### Rationale

The test validates an end-to-end migration outcome while preserving the core continuity properties independently specified by the model.

### Source

- REM-06-571
- `design-notes/06-migration-and-portability-model.md`, Section 85

### Related Invariants

- CI-01
- CI-03
- CI-07

---

# 4. Non-Normative Accounting

## REM-06-572 — Alice compliance scenario

The scenario involving Alice, Provider A, Provider B, Repository Heads 100 and 102, continued activity, final synchronisation, activation, application continuity, Record URI continuity and Source Provider cleanup remains a **non-normative example**.

Its concrete identities, Providers, Repository Heads and application names add no protocol requirements and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-571`–`REM-06-572`.
- Both entries are represented or explicitly accounted for.
- Section 86 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-522`.
- Current identifier: `REL-MIG-523`.
- The identifier is continuous and unique.

### Normative-strength verification

- Basic compliance-test success retains `SHOULD`.
- Identity, record, relationship and canonical-history outcomes remain explicit.
- The Alice scenario remains non-normative.

### Traceability verification

The normative requirement cites its verified REM-06 entry and source section. The worked scenario remains outside normative numbering.

---

# Editorial Review Notes

Part 42 concludes the basic compliance scenario without converting its illustrative actors, identifiers or repository heads into normative protocol text.

This part is ready for founder review and later canonical assembly.
