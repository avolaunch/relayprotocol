# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 35 — Commit-Metadata Privacy Qualification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves the qualified Relay v0.1 permission to accept some Commit-metadata leakage only where that leakage is made explicit.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 58 and verified REM-07 requirements `REM-07-402` through `REM-07-404`.

---

# 3. Requirements

---

## REL-COM-171

### Title

Documented Initial Commit-Metadata Leakage

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1:** Relay v0.1 **MAY** initially accept some Commit-metadata leakage only if that leakage is clearly documented.

### Rationale

Early implementations may not eliminate every metadata side channel, but affected parties and verifiers must be able to understand the privacy exposure rather than encountering an undisclosed limitation.

### Source

- REM-07-404
- `design-notes/07-commit-and-verification-model.md`, Section 58

### Related Invariants

- CI-08
- CI-09
- AI-09
- AI-10

---

# 4. Non-Normative Material Accounting

- `REM-07-402` illustrates that Commit metadata may expose timing, Record counts, Application use, Relationship activity or Repository growth even when content is encrypted.
- `REM-07-403` illustrates possible protections including encrypted Operation details, padding, batched timing, private Witness arrangements and separated streams.

Neither list is exhaustive, and no protection mechanism is selected as mandatory architecture.

---

# 5. Editorial QA

- Covered source: Section 58; `REM-07-402`–`404`.
- Previous endpoint: `REL-COM-170`; current range: `REL-COM-171`.
- All three REM entries are represented or explicitly accounted for.
- The permission remains both provisional to v0.1 and conditioned on clear documentation.
- Leakage examples and mitigation approaches remain non-normative.
- No privacy control, Witness arrangement or stream architecture is selected.

---

# Editorial Review Notes

Part 35 records a narrow, transparent v0.1 accommodation; it does not normalize undocumented leakage or weaken content-encryption requirements.