# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 43 — Schema-Publisher Disappearance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves historical Records and their verifiability when a Schema publisher disappears, and prevents an Application from invalidating user Records merely by deleting an online Schema definition.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 66 and verified REM-07 requirements `REM-07-453` through `REM-07-456`.

---

# 3. Requirements

---

## REL-COM-207

### Title

Historical Record Survival After Schema-Publisher Disappearance

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Historical Relay Records **MUST** remain both preservable and verifiable if their Schema publisher disappears.

### Rationale

A user's accepted history cannot depend on the continued operation of an Application or Schema publisher.

### Source

- REM-07-453
- REM-07-454
- `design-notes/07-commit-and-verification-model.md`, Section 66

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- CI-12

---

## REL-COM-208

### Title

Durable Schema Evidence in Exports

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Repository export **SHOULD** include at least one of:

- the applicable Schema;
- a verifiable copy of the applicable Schema; or
- a stable integrity-addressed reference to the applicable Schema.

### Rationale

Portable verification requires durable access to the interpretation material used by historical Records, while allowing equivalent forms of Schema evidence.

### Source

- REM-07-455
- `design-notes/07-commit-and-verification-model.md`, Section 66

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- CI-12

---

## REL-COM-209

### Title

No Record Invalidation by Online Schema Deletion

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

An Application **SHOULD NOT** be able to invalidate user Relay Records by deleting its online Schema definition.

### Rationale

Application-controlled online availability must not become unilateral control over the validity of user history.

### Source

- REM-07-456
- `design-notes/07-commit-and-verification-model.md`, Section 66

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. The alternative forms of Schema evidence are normative options and do not select a Schema registry or retrieval mechanism.

---

# 5. Editorial QA

- Covered source: Section 66; `REM-07-453`–`456`.
- Previous endpoint: `REL-COM-206`; current range: `REL-COM-207`–`209`.
- All four REM entries are represented.
- Preservation and verifiability remain co-equal `MUST` outcomes.
- Export evidence retains three alternatives rather than becoming a cumulative requirement.
- Application deletion retains `SHOULD NOT`.
- No Schema registry, persistence service or retrieval protocol is invented.

---

# Editorial Review Notes

Part 43 prevents disappearance or deletion of an online Schema source from erasing the durability or verifiability of accepted user history.