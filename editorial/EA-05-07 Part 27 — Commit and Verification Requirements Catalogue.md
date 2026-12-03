# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 27 — Multiple Witnesses and Ordinary Validity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part permits multiple independent Witnesses while ensuring Relay v0.1 does not require witnessing for ordinary Repository validity.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 46 and verified REM-07 requirements `REM-07-346` through `REM-07-349`. Provider equivocation begins in Part 28.

---

# 3. Requirements

---

## REL-COM-139

### Title

Multiple Independent Witnesses

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A user **MAY** choose several independent Witnesses.

### Rationale

Witness plurality allows the user to diversify observation evidence without imposing a universal Witness set.

### Source

- REM-07-346
- `design-notes/07-commit-and-verification-model.md`, Section 46

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-COM-140

### Title

Relay v0.1 Witness Support

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay v0.1 **SHOULD** permit Witness services and Witness statements.

### Rationale

The recommendation enables independent observation in v0.1 while leaving use optional.

### Source

- REM-07-348
- `design-notes/07-commit-and-verification-model.md`, Section 46

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-COM-141

### Title

Witnessing Not Required for Ordinary Validity

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay v0.1 **SHOULD NOT** require Witness participation for ordinary Relay Repository validity.

### Rationale

Repository validity must not depend on one additional external service layer for ordinary operation.

### Source

- REM-07-349
- `design-notes/07-commit-and-verification-model.md`, Section 46

### Related Invariants

- CI-03
- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-07-347` remains a non-normative explanation of resilience benefits and does not create a dependency on a Provider, registry, jurisdiction or implementation.

---

# 5. Editorial QA

- Covered source: Section 46; `REM-07-346`–`349`.
- Previous endpoint: `REL-COM-138`; current range: `REL-COM-139`–`141`.
- All four REM entries are represented or explicitly accounted for.
- Multiple-Witness choice remains `MAY`.
- v0.1 Witness support remains `SHOULD`.
- Ordinary validity remains independent at `SHOULD NOT`.
- Section 47 is not included.

---

# Editorial Review Notes

Part 27 permits diversified independent evidence without making witnessing a universal validity dependency.
