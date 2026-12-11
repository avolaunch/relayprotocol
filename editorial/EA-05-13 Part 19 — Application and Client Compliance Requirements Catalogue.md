# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 19 — Presentation Integrity, Shutdown and Schema Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines presentation integrity, shutdown and schema continuity requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-13-220–230`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-205

### Title

Canonical source reference for transformed presentation

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

When displaying a transformed, shortened or moderated version of a Record, an Application **SHOULD** retain the canonical source reference.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-220
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-206

### Title

Clear material presentation transformation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** materially alter the apparent meaning or attribution of a Record without making the transformation clear.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-221
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-207

### Title

Durable-compatibility exit plan

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

An Application claiming durable Relay compatibility **SHOULD** publish an exit plan addressing:

1. final Application Manifest status;
2. key revocation;
3. user notification;
4. local-data export;
5. externally retained data;
6. Event-subscription closure;
7. delegated-key revocation;
8. Schema preservation; and
9. open-source or replacement options where offered.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-223
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-208

### Title

Canonical Record survival after Application disappearance

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If an Application disappears, canonical Relay Records **MUST** remain in user Repositories.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-224
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-209

### Title

Continued reading by other Applications

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

If an Application disappears, other Applications **MAY** continue reading supported Schemas.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-225
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-210

### Title

Unsupported extension preservation after disappearance

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If an Application disappears, unsupported extension Records **MUST** remain preserved.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-226
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-211

### Title

Grant expiry or revocability after disappearance

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

If an Application disappears, active Permission Grants **SHOULD** expire or remain revocable.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-227
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-212

### Title

Delegated-key cessation after disappearance

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

If an Application disappears, delegated keys **SHOULD** cease to function.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-228
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-213

### Title

No published-Schema disappearance that strands Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application shutting down **MUST NOT** make published Schemas disappear where doing so would strand user Records.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-229
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-214

### Title

Schema continuity material

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Application shutting down **SHOULD** preserve or mirror:

1. Schema definitions;
2. documentation;
3. integrity hashes;
4. conformance fixtures; and
5. migration guidance.

### Rationale

This requirement preserves presentation integrity, effective shutdown and continuity across schema evolution.

### Source

- REM-13-230
- `design-notes/13-application-and-client-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-04
- CI-09
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-222`: Presentation-transformation examples are non-normative remains non-normative.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-220–230` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-13-220–230`.
- Numbering: `REL-CLI-205–214`, continuous after `REL-CLI-204`.
- Normative entries: 10; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 19 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.
